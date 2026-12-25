---
title: "재귀 피보나치 fib(30)이 호출 269만 번인 이유: 같은 계산을 반복하는 걸 세어 보기"
description: "fib(n)을 재귀로 풀면 호출 횟수가 n과 함께 거의 1.6배씩 늘어난다. 호출을 직접 세고, functools.cache를 걸면 31번으로 줄어드는 것까지 실행 결과로 확인했다."
date: 2026-12-25 20:00:00 +0900
categories: [전산학, 자료구조·알고리즘]
tags: [재귀, 메모이제이션, functools]
---

**결론부터:** `fib(n) = fib(n-1) + fib(n-2)`를 그대로 재귀로 쓰면 같은 `fib(k)`를 수없이 다시 계산한다. 호출 횟수는 `2 × fib(n+1) − 1`이라 n이 1 늘 때마다 약 1.6배가 된다. 이미 계산한 값을 저장해 두면(메모이제이션) 호출은 `n+1`번으로 줄어든다.

## 호출 횟수를 세어 보기

전역 카운터를 두고 호출될 때마다 올렸다.

```python
calls = 0
def fib(n):
    global calls; calls += 1
    return n if n < 2 else fib(n-1) + fib(n-2)
```

실행 결과 (Python 3.13.18, Xeon 2.10GHz 샌드박스, 4코어):

```
n   fib(n)   호출 횟수   시간
10  55       177         0.000s
20  6765     21891       0.001s
25  75025    242785      0.012s
30  832040   2692537     0.136s
```

n이 10 늘 때마다 호출은 약 120배다. `fib(30)`의 값은 83만인데 호출은 269만 번이다. 값 하나를 만들려고 수백만 번 같은 일을 하는 셈이다. 호출 횟수가 `2 × fib(n+1) − 1`이라는 건 `fib(31) = 1346269`로 확인된다(2 × 1346269 − 1 = 2692537).

시간은 이 샌드박스의 한 번 측정값이라 다른 환경에서는 달라진다. 늘어나는 비율(호출 횟수)이 핵심이다.

## 캐시를 걸면

[`functools.cache`](https://docs.python.org/3/library/functools.html#functools.cache)는 인자별 반환값을 저장하는 데코레이터다.

```python
import functools
@functools.cache
def g(n):
    global calls; calls += 1
    return n if n < 2 else g(n-1) + g(n-2)
```

```
n   g(n)                  본문 실행 횟수
10  55                    11
20  6765                  21
30  832040                31
90  2880067194370816120   91
```

`g.cache_info()`는 `CacheInfo(hits=88, misses=91, maxsize=None, currsize=91)`이었다. 처음 보는 인자 91개만 계산하고 나머지는 저장된 값을 돌려줬다. 지수로 늘던 일이 n에 비례하는 일이 됐다.

## 판별법: 내 재귀가 같은 계산을 반복하는가

- 재귀 호출이 **2개 이상**이고, 인자가 `n-1`, `n-2`처럼 **서로 겹치는 범위**로 줄어든다면 의심한다.
- 함수 첫 줄에 카운터나 `print(n)`을 넣어 같은 인자가 여러 번 찍히는지 본다.
- 같은 인자가 반복되면 캐시를 건다. 반복되지 않으면(예: 병합 정렬처럼 구간이 겹치지 않는 분할) 캐시는 메모리만 쓴다.

> 캐시를 건 재귀도 깊이 제한은 그대로다. 같은 방식으로 `g(2000)`을 부르자 `RecursionError: maximum recursion depth exceeded`가 났다. 이 한계는 [파이썬 재귀 깊이 1000 글](/posts/python-recursionerror-limit-1000-stack/)에서 다뤘다.
{: .prompt-info }
