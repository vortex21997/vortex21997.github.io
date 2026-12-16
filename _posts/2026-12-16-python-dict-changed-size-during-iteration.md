---
title: "RuntimeError: dictionary changed size during iteration: 딕셔너리를 돌면서 지울 때"
description: "for 문으로 dict를 순회하며 del 하면 나는 에러 두 가지(changed size / keys changed)의 차이와, list(d)로 복사해 지우거나 컴프리헨션으로 새로 만드는 해결법을 파이썬 3.13에서 돌려 확인했다."
date: 2026-12-16 20:00:00 +0900
categories: [전산학, 자료구조·알고리즘]
tags: [python, dict, RuntimeError]
---

딕셔너리를 `for`로 돌면서 키를 지우거나 넣으면 파이썬이 `RuntimeError`를 낸다. 순회 중인 `dict`는 크기가 바뀌면 안 되기 때문이다. 순회 대상을 `list(d)`로 복사해서 돌거나, 컴프리헨션으로 새 딕셔너리를 만들면 된다. 값만 바꾸는 건 괜찮다.

환경: Python 3.13.18, Linux 샌드박스(4코어).

## 에러 메시지 두 가지

```python
d = {'a': 1, 'b': 2, 'c': 3}
for k in d:
    if d[k] == 2:
        del d[k]
```

```text
RuntimeError('dictionary changed size during iteration')
```

키를 추가해도 같은 메시지가 나온다.

```python
for k in d:
    d[k + 'x'] = 0
```

```text
RuntimeError('dictionary changed size during iteration')
```

그런데 **지우고 바로 하나를 넣어 크기를 그대로 두면** 메시지가 달라진다.

```python
for k in d:
    if k == 'a':
        del d['a']; d['z'] = 9
```

```text
RuntimeError('dictionary keys changed during iteration')
```

크기만 보는 게 아니라 키 구성이 바뀐 것도 잡아낸다는 뜻이다. 에러 문자열이 `size`냐 `keys`냐로 "개수가 바뀌었나, 같은 개수로 바뀌었나"를 구분할 수 있다.

## 마지막 원소를 지워도 난다

"맨 끝 것을 지우면 다음 칸이 없으니 괜찮지 않을까" 싶지만, 실제로는 에러가 난다.

```python
d = {'a': 1, 'b': 2, 'c': 3}
for k in d:
    if k == 'c':
        del d['c']
```

```text
RuntimeError('dictionary changed size during iteration')
```

## 되는 경우: 값만 바꾸기

키 구성이 그대로면 순회 중 값을 바꿔도 된다.

```python
for k in d:
    d[k] *= 10
print(d)   # {'a': 10, 'b': 20, 'c': 30}
```

## 해결

**1. 키를 먼저 복사해서 돈다**

```python
for k in list(d):
    if d[k] == 2:
        del d[k]
print(d)   # {'a': 1, 'c': 3}
```

**2. 조건에 맞는 것만 모아 새로 만든다**

```python
d = {k: v for k, v in d.items() if v != 2}
print(d)   # {'a': 1, 'c': 3}
```

개수가 많으면 2번이 보통 더 읽기 쉽다. 1번은 원본 객체를 그대로 유지해야 할 때(다른 곳에서 같은 `dict`를 참조 중일 때) 쓴다.

## 같은 계열

`set`도 같은 규칙이고 메시지만 `Set changed size during iteration`이다.

```python
s = {1, 2, 3}
for x in s:
    s.add(x + 10)
```

```text
RuntimeError('Set changed size during iteration')
```

반면 **리스트는 에러 없이 조용히 틀린다.**

```python
l = [1, 2, 2, 3]
for x in l:
    if x == 2:
        l.remove(x)
print(l)   # [1, 2, 3]  ← 2가 하나 남았다
```

지운 자리로 뒤 원소가 당겨져서 이터레이터가 다음 `2`를 건너뛴다. 에러가 나는 쪽이 오히려 안전하다. 리스트도 `[x for x in l if x != 2]`로 새로 만든다.

## 근거

[파이썬 공식 문서의 딕셔너리 뷰 객체](https://docs.python.org/3/library/stdtypes.html#dictionary-view-objects)에는 딕셔너리 크기가 바뀌는 동안 뷰를 순회하면 `RuntimeError`가 날 수 있다고 적혀 있다. 위 출력은 모두 이 글을 쓰며 직접 돌린 결과이고, 에러 문자열은 3.13.18 기준이다. 다른 버전에서는 문구가 다를 수 있다.
