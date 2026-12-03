---
title: "heapq에 넣은 리스트를 출력했더니 정렬이 안 돼 있을 때: 힙은 '맨 앞만' 최솟값이다"
description: "heappush한 리스트를 print하면 [1, 3, 2, 5, 9, 8, 7]처럼 정렬이 안 되어 보인다. 버그가 아니라 힙의 불변식이고, heap[0]만 최솟값이다. 직접 돌려 확인하고, 순서가 필요하면 heappop을 쓰는 이유와 (우선순위, dict) 튜플이 TypeError를 내는 경우까지 정리했다."
date: 2026-12-03 20:00:00 +0900
categories: [전산학, 자료구조·알고리즘]
tags: [heapq, 우선순위-큐, python]
---

**결론: `heapq`가 만든 리스트는 정렬된 리스트가 아니다.** 보장되는 건 `heap[0]`이 최솟값이라는 것, 그리고 "부모는 자식보다 작거나 같다"는 규칙뿐이다. 순서대로 꺼내려면 리스트를 읽을 게 아니라 `heappop`을 반복해야 한다.

> 환경: Python 3.11.18, Linux 6.18 (샌드박스, 4코어). 공식 문서: <https://docs.python.org/3/library/heapq.html>
{: .prompt-info }

## 증상: 넣은 순서대로 찍어 보면 정렬이 아니다

```python
import heapq
h = []
for x in [5, 3, 8, 1, 9, 2, 7]:
    heapq.heappush(h, x)
    print('push', x, h)
print('final', h, 'sorted?', h == sorted(h))
```

실제 출력:

```text
push 5 [5]
push 3 [3, 5]
push 8 [3, 5, 8]
push 1 [1, 3, 8, 5]
push 9 [1, 3, 8, 5, 9]
push 2 [1, 3, 2, 5, 9, 8]
push 7 [1, 3, 2, 5, 9, 8, 7]
final [1, 3, 2, 5, 9, 8, 7] sorted? False
```

`[1, 3, 2, 5, 9, 8, 7]`에서 `3` 뒤에 `2`가 온다. 그래도 정상이다.

## 왜 정상인가: 불변식은 부모–자식 관계뿐

문서는 최소 힙을 이렇게 정의한다.

> "For min-heaps, this implementation uses lists for which `heap[k] <= heap[2*k+1]` and `heap[k] <= heap[2*k+2]` for all *k* for which the compared elements exist."

인덱스 `k`의 자식은 `2k+1`, `2k+2`다. 위 리스트에 적용하면:

| 인덱스 | 값 | 자식(인덱스) |
|---|---|---|
| 0 | 1 | 3(1), 2(2) |
| 1 | 3 | 5(3), 9(4) |
| 2 | 2 | 8(5), 7(6) |

모든 부모가 자식보다 작다. 형제끼리(`3`과 `2`)는 비교하지 않으므로 순서가 보장되지 않는다. 직접 검사한 결과도 같다.

```python
def ok(a): return all(a[(i-1)//2] <= a[i] for i in range(1, len(a)))
a = [5, 3, 8, 1, 9, 2, 7]; heapq.heapify(a)
print(a, ok(a))   # [1, 3, 2, 5, 9, 8, 7] True
```

`heapify`로 한 번에 만들어도 `heappush` 7번과 같은 배열이 나왔다(이 입력에서). 보장되는 것은 규칙을 만족한다는 점이지 배열이 하나로 정해진다는 점이 아니다.

## 판별법: 내 코드가 틀렸나, 힙이 정상인가

| 확인 | 정상 힙 | 진짜 문제 |
|---|---|---|
| `h[0]` | 항상 최솟값 | 최솟값이 아님 |
| 위 `ok(h)` | `True` | `False` — 리스트를 `append`/`sort(reverse=True)` 등으로 직접 건드렸을 가능성 |
| `h[-1]` | 최댓값이 아닐 수 있음 (위에서 `7`, 최댓값은 `9`) | — |

`h[-1]`을 최댓값으로 읽거나 `h[:3]`을 "작은 3개"로 읽는 코드가 이 증상의 실제 원인인 경우가 많다.

## 순서가 필요할 때

`heappop`을 반복하면 오름차순이 나온다.

```python
print([heapq.heappop(h) for _ in range(len(h))])
# [1, 2, 3, 5, 7, 8, 9]
```

상위 k개만 필요하면 전체 정렬 대신 `heapq.nsmallest(k, data)`가 있다. 10만 개 무작위 정수에서 `nsmallest(3, data) == sorted(data)[:3]`는 `True`였다.

## 같이 만나는 함정 둘

**최대 힙은 없다.** 부호를 뒤집어 넣는다. `[5, 3, 8]`을 `-x`로 넣고 `-m[0]`을 읽으니 `8`이 나왔다.

**`(우선순위, 작업)` 튜플에서 우선순위가 같으면 작업끼리 비교한다.**

```python
p = []
heapq.heappush(p, (1, {'a': 1}))
heapq.heappush(p, (1, {'b': 2}))
```

```text
TypeError: '<' not supported between instances of 'dict' and 'dict'
```

문서도 같은 문제를 적고 있다: "Tuple comparison breaks for (priority, task) pairs if the priorities are equal and the tasks do not have a default comparison order." 해법으로 `[priority, next(counter), task]`처럼 중간에 증가하는 번호를 끼우는 방법이 소개된다. 이러면 동순위는 넣은 순서대로 나온다(문서의 설명).

## 정리

- `heapq` 리스트 = "부모 ≤ 자식"을 지키는 배열. 정렬 배열이 아니다.
- 믿어도 되는 건 `heap[0]`뿐. 순서는 `heappop`으로.
- 비슷한 오해로 정렬되지 않은 리스트에 `bisect`를 쓰는 경우가 있다: [bisect에 정렬 안 된 리스트를 넣으면]({% post_url 2026-11-26-python-bisect-unsorted-list-wrong-index %}).
