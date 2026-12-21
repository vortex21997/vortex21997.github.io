---
title: "TypeError: unhashable type: 'list'가 날 때: 딕셔너리 키와 set 원소가 바뀌면 안 되는 이유"
description: "리스트를 딕셔너리 키나 set 원소로 넣으면 나는 unhashable 에러를, 키가 바뀐 뒤 조회가 실패하는 실험으로 설명하고 tuple·frozenset으로 푸는 법과 __eq__만 정의했을 때 생기는 함정을 정리한다."
date: 2026-12-21 20:00:00 +0900
categories: [전산학, 자료구조·알고리즘]
tags: [python, 해시, unhashable]
---

딕셔너리 키나 set 원소로 리스트를 넣으면 이렇게 나온다. 이유는 **리스트는 내용이 바뀔 수 있어서, 내용으로 계산하는 해시값이 보장되지 않기 때문**이다. 키는 `tuple`이나 `frozenset`으로 바꿔서 넣으면 된다.

> 2026-12 기준, Python 3.13.18 샌드박스(Linux)에서 실행한 결과다.
{: .prompt-info }

## 에러 메시지

{% raw %}
```text
{[1,2]: 'a'} -> TypeError: unhashable type: 'list'
{[1,2]}      -> TypeError: unhashable type: 'list'
{(1,[2]): 'a'} -> TypeError: unhashable type: 'list'
{{}: 1}      -> TypeError: unhashable type: 'dict'
```
{% endraw %}

세 번째 줄을 주의해서 본다. **튜플이어도 안에 리스트가 있으면 해시를 구할 수 없다.** 튜플의 해시는 원소의 해시로 계산하는데, 원소 중 하나가 해시 불가라서 전체가 실패한다. `hash((1, 2))`는 `-3550055125485641917`처럼 정상 값이 나온다(값은 실행 환경마다 다를 수 있다).

## 왜 막아 두었나: 키가 바뀌면 찾지 못한다

딕셔너리와 set은 해시값으로 칸을 정해 저장한다([해시로 직접 잰 글](/posts/python-in-list-vs-set-hash/)). 넣은 뒤 내용이 바뀌어 해시값이 달라지면 어떻게 되는지, 값에서 해시를 계산하는 클래스로 확인했다.

```python
class P:
    def __init__(self, x): self.x = x
    def __eq__(self, o): return self.x == o.x
    def __hash__(self): return hash(self.x)

p = P(1); s = {p}
print('before', p in s)
p.x = 2
print('after mutate: p in s =', p in s, '| len =', len(s))
print('P(1) in s =', P(1) in s, '| P(2) in s =', P(2) in s)
```

```text
before True
after mutate: p in s = False | len = 1 | list(s)[0].x = 2
P(1) in s = False | P(2) in s = False
```

원소는 분명히 set 안에 있다(`len`이 1). 그런데 **어떤 방법으로도 찾을 수 없다.** 바뀐 객체의 새 해시(`2`)로 가 보면 그 칸은 비어 있고, 옛 해시(`1`)의 칸으로 가면 `__eq__`가 `False`다. 리스트가 키가 되지 못하는 이유가 이것이다. 파이썬은 "바뀔 수 있는 내장 컨테이너"에는 아예 해시를 주지 않는 쪽을 택했다. 공식 용어집의 [hashable](https://docs.python.org/3/glossary.html#term-hashable) 항목도 해시값이 수명 동안 변하지 않아야 한다고 쓴다.

## 해결

| 하고 싶은 것 | 바꾸는 법 |
|---|---|
| 리스트를 키로 | `tuple(lst)` |
| 순서 없는 묶음을 키로 | `frozenset(lst)` |
| 안쪽에 리스트가 든 중첩 구조 | 안쪽도 튜플로: `tuple(tuple(r) for r in rows)` |

```python
{tuple([1,2]): 'ok'}        # {(1, 2): 'ok'}
{frozenset([1,2]): 'ok'}    # {frozenset({1, 2}): 'ok'}
```

## 직접 만든 클래스에서 나는 경우

클래스에 `__eq__`만 정의하면 같은 에러가 난다.

```python
class D:
    def __init__(self, x): self.x = x
    def __eq__(self, o): return self.x == o.x

{D(1)}                 # TypeError: unhashable type: 'D'
print(D.__hash__)      # None
```

같다고 판정하는 기준을 바꿨는데 해시를 옛 방식(객체 주소)으로 두면 "같은 객체인데 해시가 다른" 모순이 생기므로, 파이썬이 `__hash__`를 `None`으로 지워 버린다. 판별은 `X.__hash__ is None`이다. 필요하면 `__hash__`를 직접 정의하되, 위 실험처럼 **해시에 쓴 필드는 넣은 뒤 바꾸지 않아야 한다.** 규칙은 [데이터 모델 문서의 `__hash__`](https://docs.python.org/3/reference/datamodel.html#object.__hash__)에 있다.

## 판별

- 메시지의 따옴표 안 이름이 `list`·`dict`·`set`이면 내장 가변 타입이다 → 튜플·frozenset으로 변환.
- 이름이 직접 만든 클래스이면 `__eq__`만 있고 `__hash__`가 없는 경우다 → `__hash__` 정의, 또는 `@dataclass(frozen=True)` 등으로 불변 처리.
- 튜플인데 에러가 나면 **안에** 가변 원소가 있는지 본다.
