---
title: "float('nan') == float('nan')이 False인 이유: NaN은 자기 자신과도 같지 않다"
description: "NaN은 비교하면 항상 False이고 != 만 True다. 비트로 보면 지수 칸이 전부 1인 값이며, 그래서 리스트 검색·정렬·max/min이 에러 없이 이상해진다."
date: 2026-12-20 20:00:00 +0900
categories: [전산학, 컴퓨터 구조]
tags: [nan, ieee-754, 부동소수점]
---

`x == x`가 `False`가 되는 값이 있다. 부동소수점의 **NaN**(Not a Number, 숫자가 아님)이다. 0을 0으로 나누거나 `inf - inf`처럼 결과를 정할 수 없는 계산이 만드는 값이고, 어떤 값과 비교해도 같지 않다고 답한다. 자기 자신도 예외가 아니다. 그래서 NaN 여부는 `==`가 아니라 `isnan()`으로 본다.

> 측정 환경: Python 3.13.18, gcc 13.3.0, Linux x86_64 샌드박스. 비교 결과는 이 환경에서 실행한 출력이다.
{: .prompt-info }

## 비교는 전부 False

```python
nan = float('nan')
print(nan == nan, nan != nan, nan < 1, nan > 1)
```

```
False True False False
```

`!=`만 `True`다. C도 같다.

```c
volatile double z = 0.0; double n = z/z;
printf("%d %d %d\n", n==n, n!=n, isnan(n));
```

```
0 1 1
```

`==`는 0, `!=`는 1, `isnan`은 1. 언어가 아니라 부동소수점 비교 규칙이 이렇다. 파이썬 문서도 NaN과의 순서 비교는 항상 거짓이라고 따로 적어 둔다([Python 언어 레퍼런스: 값 비교](https://docs.python.org/3/reference/expressions.html#value-comparisons), [`math.isnan`](https://docs.python.org/3/library/math.html#math.isnan)).

## 비트로 보면

```python
import struct
for v in (float('nan'), float('inf'), -float('inf')):
    print(v, struct.pack('>d', v).hex())
```

```
nan 7ff8000000000000
inf 7ff0000000000000
-inf fff0000000000000
```

64비트 double에서 지수 11칸이 모두 1(`7ff`)이면 특수값이다. 가수가 0이면 무한대, 0이 아니면 NaN이다. 파이썬의 `float('nan')`은 가수 맨 앞 비트만 켜진 `7ff8…`이고, 그 뒤 가수 비트는 얼마든 달라도 전부 NaN이다. `7ff8000000000001`을 double로 읽어 출력해도 그냥 `nan`이다.

`inf - inf`를 계산시키면 `fff8000000000000`이 나왔다. 부호 비트가 켜진 NaN인데, 이 부호는 CPU가 정한 것이라 환경에 따라 다를 수 있으므로 일반화하지 않는다.

## 에러 없이 이상해지는 곳

NaN이 섞이면 예외가 나지 않고 결과만 어긋난다.

```python
print(sorted([3, nan, 1, 2]))
print(sorted([3, 1, nan, 2, 0]))
print(max(1, nan), max(nan, 1), min(1, nan), min(nan, 1))
```

```
[3, nan, 1, 2]
[0, 1, nan, 2, 3]
1 nan 1 nan
```

- 정렬이 안 된 채 끝난다. 비교가 전부 False라 NaN 앞뒤를 가를 근거가 없다.
- `max`/`min`은 **인자 순서**에 따라 답이 달라진다.

## 같은 객체면 `in`은 True

```python
x = nan
print(x in [x], [x] == [x], x == x)
print([float('nan')] == [float('nan')], float('nan') in [float('nan')])
```

```
True True False
False False
```

`x == x`는 `False`인데 `x in [x]`와 `[x] == [x]`는 `True`다. 리스트·딕셔너리의 포함 검사는 `==` 전에 **같은 객체인지(`is`)** 를 먼저 보기 때문이다. 새로 만든 `float('nan')`끼리는 다른 객체라 `False`다. 딕셔너리와 집합도 마찬가지다.

```python
d = {nan: 1}
print(nan in d, float('nan') in d)
print(len({float('nan'), float('nan')}))
```

```
True False
2
```

같은 NaN을 두 번 넣었는데 집합 크기가 2다.

## 판별법

| 확인하고 싶은 것 | 쓸 것 |
|---|---|
| 값이 NaN인가 | `math.isnan(x)` (또는 `x != x`) |
| 리스트에 NaN이 섞였는가 | `any(math.isnan(v) for v in xs)` |
| NaN이 있을 때 정렬·max·min | 먼저 걸러낸다. 비교 기반 함수에 그대로 넘기지 않는다 |

`x in [...]`이 `True`를 줬다고 NaN이 `==`로 같다는 뜻이 아니다. 같은 객체였을 뿐이다.
