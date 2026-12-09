---
title: "RecursionError: maximum recursion depth exceeded가 1000번째에서 나는 이유: 재귀 한도와 호출 스택"
description: "재귀 함수가 n=1000에서 RecursionError로 멈춘다. 한도 1000은 파이썬이 정한 호출 스택 깊이 제한이고, setrecursionlimit으로 올릴 수 있지만 반복문으로 바꾸는 쪽이 한도를 건드리지 않는다. 직접 돌려 확인했다."
date: 2026-12-09 20:00:00 +0900
categories: [전산학, 자료구조·알고리즘]
tags: [recursionerror, 재귀, 호출 스택]
---

재귀 함수가 `n=1000`부터 `RecursionError: maximum recursion depth exceeded`로 멈추는 건 코드가 틀려서가 아니라, 파이썬이 **함수 호출이 겹겹이 쌓이는 깊이(호출 스택)를 기본 1000으로 제한**하기 때문이다. 한도를 올리거나 반복문으로 바꾸면 풀린다.

> 환경: Python 3.13.18, Linux, `ulimit -s` = 8192(KB). 다른 버전·OS에서는 숫자가 다를 수 있다.
{: .prompt-info }

## 증상

```python
import sys
print(sys.getrecursionlimit())

def f(n):
    return 0 if n == 0 else 1 + f(n - 1)

for n in (900, 990, 1000, 2000):
    try: print(n, f(n))
    except RecursionError as e: print(n, "RecursionError:", e)
```

```
1000
900 900
990 990
1000 RecursionError: maximum recursion depth exceeded
2000 RecursionError: maximum recursion depth exceeded
```

`f(1000)`은 `f(1000)`부터 `f(0)`까지 1001개 호출이 동시에 쌓여야 하는데, 이미 한도에 걸린다. 바깥에서 부르는 호출과 모듈 수준의 프레임도 깊이에 들어간다. 무한 재귀의 트레이스백은 이렇게 끝난다.

```
    def f(n): return f(n+1)
                     ~^^^^^
  [Previous line repeated 996 more times]
RecursionError: maximum recursion depth exceeded
```

## 판별: 무한 재귀인가, 그냥 깊은 재귀인가

증상은 같지만 원인이 둘이다.

- **종료 조건이 없거나 도달하지 못함** — 한도를 올려도 똑같이 터진다. 한도를 올리기 전에 `n`이 줄어드는지부터 본다.
- **정상이지만 깊이가 1000을 넘음** — 입력 크기가 깊이가 되는 경우(리스트·연결 리스트 순회, 깊은 트리). 작은 입력에서는 되고 큰 입력에서만 터진다.

위 실험에서 `n=990`은 되고 `n=1000`은 안 된다. 입력을 줄였을 때 통과하면 후자다.

## 해결 1: 한도를 올린다

```python
sys.setrecursionlimit(100000)
print(f(50000))   # 50000
```

[공식 문서](https://docs.python.org/3/library/sys.html#sys.setrecursionlimit)는 이 한도가 "C 스택 오버플로로 파이썬이 죽는 것을 막는" 장치라고 하고, "가능한 최대값은 플랫폼에 따라 다르며 너무 높이면 크래시할 수 있다"고 경고한다. 

이 환경(3.13)에서는 한도를 `10**9`로 올리고 깊이 1,000만까지 돌려도 죽지 않았다. 다만 그것은 이 버전·이 코드(순수 파이썬 함수끼리의 재귀)에서 본 결과일 뿐이고, 모든 환경에서 안전하다는 증거는 아니다. 문서의 경고를 기준으로 삼는다.

## 해결 2: 반복문으로 바꾼다

```python
def g(n):
    s = 0
    while n:
        s += 1
        n -= 1
    return s
print(g(100000))   # 100000
```

호출이 쌓이지 않으므로 한도와 상관이 없다. 깊이가 입력 크기에 비례하는 문제라면 이쪽이 근본 해결이다.
