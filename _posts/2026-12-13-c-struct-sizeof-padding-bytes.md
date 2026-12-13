---
title: "char 2개와 int 1개짜리 구조체의 sizeof가 6이 아니라 12인 이유: 정렬 패딩을 바이트로 보기"
description: "struct { char; int; char; }가 6바이트가 아닌 12바이트인 것을 offsetof와 메모리 덤프로 확인하고, 멤버 순서를 바꾸면 8바이트로 줄어드는 이유와 패딩 바이트에 쓰레기 값이 남는 문제를 정리한다."
date: 2026-12-13 20:00:00 +0900
categories: [전산학, 컴퓨터 구조]
tags: [패딩, sizeof, 메모리-정렬]
---

결론부터: 컴파일러는 각 멤버를 **자기 크기의 배수 주소**에 놓는다(정렬). 그래서 멤버 사이와 구조체 끝에 빈 바이트(패딩)가 끼고, `char` 2개 + `int` 1개(합 6바이트)가 12바이트가 된다. 멤버 순서만 바꿔도 크기가 달라진다.

> 환경: x86_64 Linux, gcc 13.3.0 (Ubuntu 24.04), 4코어 샌드박스. 패딩 규칙은 ABI·컴파일러에 따라 다르므로 아래 숫자는 이 환경의 값이다.
{: .prompt-info }

## 직접 재 보기

```c
#include <stdio.h>
#include <stddef.h>
struct A { char a; int b; char c; };
struct B { int b; char a; char c; };
struct C { char a; double d; char c; };
struct D { double d; char a; char c; };
struct __attribute__((packed)) P { char a; int b; char c; };
int main(void){
 printf("A sizeof=%zu alignof=%zu a=%zu b=%zu c=%zu\n",sizeof(struct A),_Alignof(struct A),offsetof(struct A,a),offsetof(struct A,b),offsetof(struct A,c));
 printf("B sizeof=%zu b=%zu a=%zu c=%zu\n",sizeof(struct B),offsetof(struct B,b),offsetof(struct B,a),offsetof(struct B,c));
 printf("C sizeof=%zu d=%zu c=%zu\n",sizeof(struct C),offsetof(struct C,d),offsetof(struct C,c));
 printf("D sizeof=%zu d=%zu a=%zu c=%zu\n",sizeof(struct D),offsetof(struct D,d),offsetof(struct D,a),offsetof(struct D,c));
 printf("P sizeof=%zu b=%zu c=%zu\n",sizeof(struct P),offsetof(struct P,b),offsetof(struct P,c));
}
```

실행 결과:

```
A sizeof=12 alignof=4 a=0 b=4 c=8
B sizeof=8 b=0 a=4 c=5
C sizeof=24 d=8 c=16
D sizeof=16 d=0 a=8 c=9
P sizeof=6 b=1 c=5
```

`struct A`는 `a`가 0번, `int b`는 4의 배수인 4번, `c`가 8번이다. 1~3번이 패딩이다. 구조체 전체의 정렬은 가장 큰 멤버(`int`, 4)를 따르므로 끝은 4의 배수가 되도록 9~11번이 패딩으로 채워져 12가 된다. 같은 멤버를 큰 것부터 놓은 `struct B`는 `b`(0~3), `a`(4), `c`(5) 뒤에 2바이트 패딩만 붙어 8이다. `double`이 들어가면 차이가 더 크다(24 대 16).

`-Wpadded`를 주면 컴파일러가 직접 알려 준다.

```
warning: padding struct to align 'b' [-Wpadded]
warning: padding struct size to alignment boundary with 3 bytes [-Wpadded]
```

## 패딩을 없애는 `packed`와 그 대가

`__attribute__((packed))`를 붙인 `struct P`는 6바이트다. `b`가 1번 주소에 놓여 4의 배수가 아니다. 이 속성은 [GCC 문서](https://gcc.gnu.org/onlinedocs/gcc/Common-Type-Attributes.html)에 정의되어 있고, 정렬이 맞지 않는 주소를 읽는 비용과 동작은 CPU마다 다르다. 이 글에서는 속도를 재지 않았으므로 빠르다·느리다는 말하지 않는다.

## 패딩에는 쓰레기가 남는다

`struct A x = {'x', 0x01020304, 'y'};`를 바이트로 찍어 보면:

```
78 7f 00 00 04 03 02 01 79 7f 00 00
```

`78`(`'x'`), `04 03 02 01`(`int`, 리틀 엔디언은 [엔디언 글]({% post_url 2026-11-14-endianness-0x12345678-bytes %}) 참고), `79`(`'y'`)가 있고, 그 사이 패딩 자리에는 `7f 00 00` 같은 **스택에 남아 있던 값**이 그대로 있다. 멤버 값이 같은 두 구조체라도 `memcmp`나 바이트 단위 해시·파일 저장을 하면 패딩 때문에 다르게 나올 수 있다. 비교는 멤버별로 하거나, 쓰기 전에 `memset`으로 비우는 것이 안전하다.

## 정리

- `sizeof`가 멤버 합보다 크면 패딩을 의심하고 `offsetof`로 위치를 찍어 본다.
- 크기가 큰 멤버부터 선언하면 패딩이 줄어드는 경우가 많다(여기서는 12 → 8).
- 구조체를 통째로 `fwrite`·`memcmp`하지 않는다. 패딩 값은 정해져 있지 않다.
