---
title: "파이썬 정수는 왜 오버플로가 나지 않을까: 30비트씩 이어 붙이는 int를 sys.getsizeof로 보기"
description: "C의 int는 2^31에서 넘치는데 파이썬 2**64는 멀쩡하다. sys.getsizeof로 정수 크기가 2**30마다 4바이트씩 늘어나는 것을 확인하고, struct.pack에서만 범위 오류가 나는 이유를 본다."
date: 2026-12-26 20:00:00 +0900
categories: [전산학, 컴퓨터 구조]
tags: [python, 정수-표현, struct]
---

**파이썬의 `int`는 고정 폭이 아니라 "30비트 조각을 필요한 만큼 이어 붙인 값"이라서 넘칠 일이 없다.** 대신 값이 커질수록 메모리를 더 쓴다. 고정 폭 정수가 필요해지는 순간(`struct`, 파일 포맷, 다른 언어와의 통신)에만 범위 오류가 난다.

[int8에서 127 + 1이 -128이 되는 글](/posts/int8-127-plus-1-minus-128/)에서는 고정 폭 정수가 넘치는 모습을 봤다. 여기서는 그 반대편, 안 넘치는 쪽을 본다.

> 실행 환경: Python 3.13.18, Linux x86_64 샌드박스. 크기 값은 CPython 구현과 빌드에 따라 다를 수 있다.
{: .prompt-info }

## 크기가 계단처럼 늘어난다

```python
import sys
for e in [0, 29, 30, 59, 60, 64, 100, 1000]:
    print(e, sys.getsizeof(2**e))
```

```
0 28
29 28
30 32
59 32
60 36
64 36
100 40
1000 160
```

`2**29`까지는 28바이트, `2**30`에서 32바이트, `2**60`에서 36바이트로 **4바이트씩 계단**이 생긴다. 경계를 더 정확히 잡으면 다음과 같다.

```python
print(sys.getsizeof(2**30-1), sys.getsizeof(2**30), sys.getsizeof(2**60-1), sys.getsizeof(2**60))
```

```
28 32 32 36
```

`sys.int_info`가 이유를 알려 준다.

```
sys.int_info(bits_per_digit=30, sizeof_digit=4, default_max_str_digits=4300, str_digits_check_threshold=640)
```

숫자 한 조각(digit)이 **30비트**이고 4바이트(32비트)에 담긴다. 값이 2^30을 넘으면 조각이 하나 더 붙는다. 28바이트는 객체 머리 부분과 첫 조각이고, 이후 조각마다 4바이트가 더해진다. 이 구현은 [`sys.int_info` 문서](https://docs.python.org/3/library/sys.html#sys.int_info)에 공개된 필드로 확인할 수 있다.

## 넘치는 곳은 파이썬 밖이다

```python
import struct
print(struct.pack('<q', 2**63-1).hex())
try:
    struct.pack('<q', 2**63)
except Exception as e:
    print(type(e).__name__, e)
```

```
ffffffffffffff7f
error 'q' format requires -9223372036854775808 <= number <= 9223372036854775807
```

`'<q'`는 부호 있는 64비트 정수다. 파이썬 안에서는 `2**63`이 아무 문제 없는 값이지만, 8바이트 칸에 넣으려는 순간 범위 오류가 난다. 같은 2의 보수 규칙이 여기서 다시 나타난다([struct 문서](https://docs.python.org/3/library/struct.html)).

## 함정: 문자열로 바꿀 때의 4300자리 제한

정수 자체는 무한해도, 십진 문자열로 바꾸는 길에는 제한이 있다.

```python
str(2**15000)
```

```
ValueError: Exceeds the limit (4300 digits) for integer string conversion; use sys.set_int_max_str_digits() to increase the limit
```

`2**14000`(4215자리)은 변환되고 `2**15000`은 막힌다. 이것은 오버플로가 아니라 **서비스 거부 방지용 설정**이며 기본값이 4300자리다. 정수 크기 한계가 아니라 변환 한계라는 점이 판별 기준이다. 연산(`2**64 * 2**64`)은 되는데 `str()`/`int("...")`에서만 나면 이 제한이다([문서](https://docs.python.org/3/library/stdtypes.html#int-max-str-digits)).

## 정리

| 상황 | 결과 |
|---|---|
| 파이썬 안의 `int` 연산 | 넘치지 않음, 30비트 조각이 늘어남 |
| `struct.pack('<q', ...)` 등 고정 폭 | 범위 밖이면 `struct.error` |
| 4300자리 넘는 `str()` | `ValueError` (변환 제한) |
