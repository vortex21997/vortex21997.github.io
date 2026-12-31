---
title: "바이트 0xFF를 printf로 찍었더니 ffffffff가 나오는 이유: char의 부호 확장"
description: "char 배열을 %02x로 찍었더니 ff 대신 ffffffff가 나온다. char가 부호 있는 타입이라 int로 승격될 때 부호 비트가 채워지기 때문이고, unsigned char로 캐스팅하면 풀린다. gcc 13.3 x86_64에서 실제 출력으로 확인."
date: 2026-12-31 20:00:00 +0900
categories: [전산학, 컴퓨터 구조]
tags: [부호확장, char, printf]
---

바이트 `0xFF`를 16진수로 찍으려고 `printf("%02x", c)`를 썼는데 `ff`가 아니라 `ffffffff`가 나온다면, 원인은 `char`가 부호 있는 타입으로 동작하고 있어서다. `printf`에 넘기는 순간 `char`가 `int`로 승격되는데, 이때 최상위 비트(부호 비트)가 위쪽 24비트를 전부 채운다. 이것을 **부호 확장**(sign extension)이라 한다. `(unsigned char)`로 캐스팅하면 사라진다.

> 환경: gcc 13.3.0 (Ubuntu 24.04), x86_64. `char`가 부호 있는지는 구현마다 다르다(아래).
{: .prompt-info }

## 재현

```c
#include <stdio.h>
int main(void){
  char buf[] = {'\x48','\xff','\xfe','\x80'};
  for (int i=0;i<4;i++) printf("%02x ", buf[i]);
  printf("\n");
  for (int i=0;i<4;i++) printf("%02x ", (unsigned char)buf[i]);
  printf("\n");
  char c=(char)0xFF; int a=c; unsigned int b=c;
  printf("int a=%d  unsigned b=%u (0x%x)\n", a, b, b);
  return 0;}
```

```text
48 ffffffff fffffffe ffffff80 
48 ff fe 80 
int a=-1  unsigned b=4294967295 (0xffffffff)
```

`0x48`처럼 최상위 비트가 0인 값은 멀쩡하고, `0x80` 이상(최상위 비트가 1)만 앞에 `ffffff`가 붙는다. 이것이 판별법이다. **앞이 `ffffff`로 채워지는 것은 최상위 비트가 1인 바이트뿐**이다.

## 무슨 일이 일어나나

`0xFF`는 8비트로 `1111 1111`이다. 부호 있는 8비트 정수로 읽으면 2의 보수에서 `-1`이다([int8 글](/posts/int8-127-plus-1-minus-128/)). `printf`처럼 가변 인자를 받는 함수에 `char`를 넘기면 `int`(여기서는 32비트)로 승격된다. 값 `-1`을 보존하려면 32비트로 `-1`, 즉 `0xffffffff`가 되어야 하므로 위쪽 24비트가 부호 비트(1)로 채워진다. `%x`는 그 `int`를 부호 없는 값으로 해석해 `ffffffff`를 찍는다.

`unsigned char`로 캐스팅하면 값이 255로 읽히고, 승격해도 위쪽은 0으로 채워져 `ff`만 남는다. `c & 0xFF`로 위쪽을 잘라내도 같은 결과다.

## 부호 확장이 값에 미치는 다른 영향

같은 원리로 오른쪽 시프트 결과도 달라진다.

```text
signed char 0x80 -> int: -128, >>4 : -8
unsigned char 0x80 >>4 : 8
```

부호 있는 쪽은 부호 비트가 계속 채워져(`-128 >> 4 == -8`) 산술 시프트처럼 보이고, 부호 없는 쪽은 `0x80 >> 4 == 8`이다. 바이트를 비트 연산으로 다룰 때 `char`를 그대로 쓰면 이런 차이가 조용히 섞여 들어온다.

## 컴파일러마다 다르다

C 표준에서 plain `char`가 부호 있는지는 구현이 정한다. gcc는 `-funsigned-char` 옵션으로 바꿀 수 있고([GCC 문서: C Dialect Options](https://gcc.gnu.org/onlinedocs/gcc/C-Dialect-Options.html)), 같은 코드를 이 옵션으로 다시 빌드해 보면 문제가 사라진다.

```text
48 ff fe 80 
48 ff fe 80 
int a=255  unsigned b=255 (0xff)
```

이 샌드박스(x86_64 gcc)의 기본값은 부호 있는 `char`였다(`char t=-1; t<0`이 참). 다른 플랫폼에서의 기본값은 직접 확인하지 않았다. 그래서 어느 쪽 기본값이든 안전하도록 바이트 데이터에는 처음부터 `unsigned char`(또는 `uint8_t`)를 쓰고, 이미 `char`로 받은 값을 찍을 때는 `(unsigned char)` 캐스팅을 거치는 것이 안전하다.

## 정리

- `ffffffff`, `ffffff80`처럼 앞이 `ffffff`로 채워지면 부호 확장이다. 최상위 비트가 1인 바이트에서만 생긴다.
- 원인은 `char` → `int` 승격에서 부호 비트가 위쪽을 채우는 것이다.
- 해결은 `(unsigned char)` 캐스팅, `& 0xFF`, 또는 처음부터 `unsigned char`/`uint8_t` 사용.
