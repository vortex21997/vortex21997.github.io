---
title: "-7 % 3이 C에서는 -1, 파이썬에서는 2인 이유: 음수 나눗셈은 0 쪽으로 자르나 내림하나"
description: "같은 -7을 3으로 나눠도 C는 몫 -2·나머지 -1, 파이썬은 몫 -3·나머지 2가 나온다. 몫을 어느 쪽으로 버리는지가 갈린 것이고, 인덱스·시계 계산에서 어떻게 달라지는지 직접 돌려 확인했다."
date: 2026-12-02 20:00:00 +0900
categories: [전산학, 컴퓨터 구조]
tags: [나머지연산, 정수나눗셈, floor-division]
---

**결론부터:** 음수를 나누면 몫이 정수로 떨어지지 않는데, 이때 **C는 0 쪽으로 버리고(truncation), 파이썬은 음의 무한대 쪽으로 내린다(floor).** 나머지는 `몫 × 나누는 수 + 나머지 = 나누어지는 수`가 항상 성립하도록 따라서 정해진다. 그래서 `-7 % 3`이 C에서는 `-1`, 파이썬에서는 `2`다.

> 실행 환경: Linux 6.18, gcc 13.3.0, Python 3.11.18, Node 22.23.5 (2026-12 기준). 연산 규칙은 언어 규격이라 환경에 따라 달라지지 않는다.
{: .prompt-info }

## C에서 돌려 보기

```c
#include <stdio.h>
int main(void){ int a[]={7,-7}; int b[]={2,3};
 for(int i=0;i<2;i++)for(int j=0;j<2;j++)
  printf("C: %d / %d = %d, %d %% %d = %d\n",a[i],b[j],a[i]/b[j],a[i],b[j],a[i]%b[j]);
 return 0;}
```

```text
C: 7 / 2 = 3, 7 % 2 = 1
C: 7 / 3 = 2, 7 % 3 = 1
C: -7 / 2 = -3, -7 % 2 = -1
C: -7 / 3 = -2, -7 % 3 = -1
```

-7 ÷ 3 = -2.33…에서 소수 부분을 그냥 잘라 `-2`가 되고, 나머지는 `-7 - (-2×3) = -1`이다. GCC 문서는 "GCC always follows the C99 and later requirement that the result of division is truncated towards zero."라고 적고 있다([GCC: Integers implementation](https://gcc.gnu.org/onlinedocs/gcc/Integers-implementation.html), 2026-12 확인). 나머지 부호에 대한 문장은 그 페이지에 없고, 위 출력은 직접 확인한 값이다.

## 파이썬에서 돌려 보기

```python
import math
for a in (7,-7):
    for b in (2,3):
        print(f"Python: {a} // {b} = {a//b}, {a} % {b} = {a%b}, int({a}/{b}) = {int(a/b)}, math.fmod = {math.fmod(a,b)}")
print(divmod(-7,3), (-7//3)*3 + (-7%3))
```

```text
Python: 7 // 2 = 3, 7 % 2 = 1, int(7/2) = 3, math.fmod = 1.0
Python: 7 // 3 = 2, 7 % 3 = 1, int(7/3) = 2, math.fmod = 1.0
Python: -7 // 2 = -4, -7 % 2 = 1, int(-7/2) = -3, math.fmod = -1.0
Python: -7 // 3 = -3, -7 % 3 = 2, int(-7/3) = -2, math.fmod = -1.0
(-3, 2) -7
```

파이썬 공식 문서는 `//`를 "the result is that of mathematical division with the 'floor' function applied to the result"로, `%`를 "always yields a result with the same sign as its second operand (or zero)"로, 둘의 관계를 `x == (x//y)*y + (x%y)`로 설명한다([Python 레퍼런스: Binary arithmetic operations](https://docs.python.org/3/reference/expressions.html#binary-arithmetic-operations), 2026-12 확인). `-7 // 3 = -3`, `-7 % 3 = 2`이고 `(-3)*3 + 2 = -7`로 항등식이 맞는다.

같은 출력에서 보이는 것:

- `int(-7/3)`은 `-2`로 C의 `/`와 같다. 실수 나눗셈 뒤 `int()`는 0 쪽으로 자르기 때문이다.
- `math.fmod(-7, 3)`은 `-1.0`으로 C의 `%`와 같다. C 쪽 나머지가 필요하면 이 함수를 쓴다(결과는 실수).
- Node(JavaScript)의 `%`도 `-7 % 3`이 `-1`이었다. `Math.floor(-7/3)`은 `-3`, `Math.trunc(-7/3)`은 `-2`.

## 판별법: 내 언어는 어느 쪽인가

`-7`과 `3`으로 `//`(또는 `/`)와 `%`를 한 번만 찍어 보면 된다.

| `-7`, `3` 결과 | 몫 | 나머지 부호 | 이 블로그에서 확인한 언어 |
|---|---|---|---|
| 몫 `-2`, 나머지 `-1` | 0 쪽으로 자름 | 나누어지는 수를 따름 | C(gcc 13.3), JavaScript의 `%` |
| 몫 `-3`, 나머지 `2` | 내림 | 나누는 수를 따름 | Python 3.11 |

어느 쪽이든 `몫 × 나누는 수 + 나머지 = 나누어지는 수`는 지켜진다. 갈리는 건 몫을 어느 쪽으로 버렸느냐뿐이다.

## 실제로 어디서 문제가 되나

시각이나 배열 인덱스를 "한 칸 뒤로"로 돌릴 때다.

```python
print("hour:", (-1) % 24, "idx:", [10,20,30][(-1)%3])
```

```text
hour: 23 idx: 30
```

파이썬에서는 `(-1) % 24`가 `23`이라 "0시에서 1시간 전 = 23시", `(-1) % 3`이 `2`라 순환 인덱스가 마지막 칸으로 돌아간다. 같은 식을 C에서 쓰면 `-1`이 나와 배열 범위를 벗어난다. 그래서 C에서는 `((x % n) + n) % n`처럼 한 번 더 보정한다.

> 반대로 C 코드를 파이썬으로 옮길 때, 음수가 들어올 수 있는 자리의 `%`는 결과가 달라질 수 있다. 입력이 항상 0 이상이면 두 언어의 결과는 같다.
{: .prompt-warning }

정수를 비트로 어떻게 표현하는지는 [int8에서 127 + 1이 -128이 되는 이유](/posts/int8-127-plus-1-minus-128/)에서 다룬다. 이 글은 표현이 아니라 나눗셈의 반올림 규칙 얘기다.
