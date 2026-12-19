---
title: "C 재귀 함수가 에러 메시지도 없이 Segmentation fault(139)로 죽는 이유: 스택 8MB를 다 쓴 경우"
description: "종료 코드 139와 Segmentation fault만 남기고 죽은 C 재귀 프로그램을 ulimit -s 8192와 1024로 돌려 비교했다. 스택이 한도에서 끝나는 깊이(약 74000단계)와 프레임 크기, strace의 SIGSEGV 줄로 스택 소진을 가려낸다."
date: 2026-12-19 20:00:00 +0900
categories: [전산학, 운영체제]
tags: [segfault, ulimit, 스택]
---

C에서 재귀가 끝없이 깊어지면 파이썬의 `RecursionError` 같은 메시지 없이 `Segmentation fault`와 종료 코드 139만 남기고 죽는다. 원인은 프로세스의 **스택**(함수 호출마다 지역 변수와 복귀 주소를 쌓는 메모리 영역)이 한도(`ulimit -s`, 기본 8MB)를 넘어선 것이다. 한도를 낮추면 더 일찍, 같은 방식으로 죽는다.

> 환경: Ubuntu 24.04, Linux 6.18, gcc 13.3.0 (`-O0`), bash. 깊이·바이트 수는 컴파일러 옵션과 환경에 따라 달라진다.
{: .prompt-info }

파이썬 쪽 재귀 한도는 [RecursionError 글]({% post_url 2026-12-09-python-recursionerror-limit-1000-stack %})에서 다뤘다. 여기서는 그런 안전장치가 없는 C에서 같은 상황이 어떻게 보이는지 본다.

## 재현

끝없이 자기 자신을 부르는 함수다. 한 단계마다 지역 배열을 하나 두고, 1000단계마다 깊이와 스택 사용량(첫 프레임 주소와 현재 프레임 주소의 차이)을 stderr로 찍는다.

```c
#include <stdio.h>
long depth = 0;
long f(long n) {
    volatile char pad[64];
    pad[0] = (char)n;
    depth = n;
    if (n==1||n%1000==0) {
        static char *top;
        if (n==1) top = (char*)__builtin_frame_address(0);
        dprintf(2, "%ld %ld\n", n, (long)(top-(char*)__builtin_frame_address(0)));
    }
    return f(n + 1) + pad[0];
}
int main(void) { f(1); return 0; }
```

```console
$ gcc -O0 -o rec2 rec2.c
$ ulimit -s
8192
$ ./rec2 >/dev/null; echo exit=$?
Segmentation fault
exit=139
```

메시지는 셸이 찍은 `Segmentation fault` 한 줄이 전부다. 139는 `128 + 11`이고, 11이 `SIGSEGV`의 번호다([signal(7)](https://man7.org/linux/man-pages/man7/signal.7.html)).

## 스택이 한도에서 끝난다

마지막으로 찍힌 줄을 `ulimit -s` 값별로 비교했다.

```console
$ (ulimit -s 8192; ./rec2 2>&1 >/dev/null | tail -1)
74000 8287888
$ (ulimit -s 1024; ./rec2 2>&1 >/dev/null | tail -1)
9000 1007888
```

- 8192KB = 8388608바이트. 마지막 출력 시점 사용량 8287888바이트로, 한도 직전이다.
- 1024KB = 1048576바이트. 사용량 1007888바이트로 역시 한도 직전이다.
- 단계당 약 112바이트(8287888 / 74000)가 쌓인다. 한도를 8배 줄였더니 도달 깊이도 약 8분의 1(74000 → 9000)이 됐다.

즉 죽는 지점은 코드가 아니라 `ulimit -s`가 정한다. 한도는 [getrlimit(2)](https://man7.org/linux/man-pages/man2/getrlimit.2.html)의 `RLIMIT_STACK`이다.

## 판별: 스택 소진인가, 다른 널 포인터 접근인가

같은 `Segmentation fault`라도 원인이 다르다. `strace`로 시그널 줄을 보면 가려낼 수 있다.

```console
$ strace ./rec2 2>&1 >/dev/null | grep -E 'SIGSEGV|killed'
--- SIGSEGV {si_signo=SIGSEGV, si_code=SEGV_MAPERR, si_addr=0x7ffd8a294fe8} ---
+++ killed by SIGSEGV +++
```

- `si_addr`(접근하려던 주소)가 `0x7ffd...`처럼 **스택 영역 주소**이고, 직전까지 재귀가 깊어지고 있었다면 스택 소진이다.
- 널 포인터를 역참조한 경우의 `si_addr`는 `0x0` 부근의 작은 값이다. 이 글에서 직접 재현하지는 않았고, 주소 값의 모양으로 구분한다는 점만 적는다.

## 풀기

- 재귀 종료 조건을 먼저 의심한다. 위 코드처럼 종료 조건이 없으면 한도를 얼마로 올려도 결국 죽는다.
- 깊은 재귀가 정말 필요하면 반복문과 명시적 스택(배열)으로 바꾼다. 힙은 `ulimit -s`의 영향을 받지 않는다.
- `ulimit -s`를 올리는 건 임시방편이다. 이 실험에서 `ulimit -s unlimited`로 같은 코드를 돌리자 죽지 않고 메모리를 계속 먹다가 샌드박스의 메모리 한도에서 프로세스가 강제 종료됐다. 종료 조건이 없는 코드는 한도를 풀면 오히려 위험하다.
