---
title: "파이썬 print 출력이 파이프나 로그 파일에서는 한참 뒤에 나오는 이유: stdout 버퍼링을 strace로 보기"
description: "python3 script.py | tee log 로 돌리면 print가 끝날 때 한꺼번에 나오고, stderr가 stdout보다 먼저 찍힌다. 파이프로 연결된 stdout은 8KB 버퍼에 모였다가 write() 한 번으로 나간다. strace로 write 횟수를 세고, -u와 flush=True로 달라지는 점과 SIGKILL 때 사라지는 출력을 확인했다."
date: 2026-12-05 20:00:00 +0900
categories: [전산학, 운영체제]
tags: [stdout, 버퍼링, strace, python]
---

터미널에서는 `print`가 바로바로 보이는데 `python3 job.py | tee job.log`나 `> job.log`로 돌리면 **아무것도 안 나오다가 프로그램이 끝날 때 한꺼번에 나온다.** `print`가 느린 게 아니다. stdout이 터미널이 아니라 파이프나 파일일 때 파이썬은 출력을 메모리 버퍼에 모아 두었다가, 버퍼가 차거나 프로그램이 끝날 때 `write()` 한 번으로 내보낸다. `print`마다 바로 내보내려면 `python3 -u`, `PYTHONUNBUFFERED=1`, `print(..., flush=True)` 중 하나를 쓴다.

> 실행 환경: Ubuntu 24.04.5, Linux 6.18.44, Python 3.13.18, strace, 4코어 샌드박스. 다른 환경에서는 다를 수 있다.
{: .prompt-info }

> 이 샌드박스는 기본으로 `PYTHONUNBUFFERED=1`이 설정돼 있어서, 처음에는 아래 현상이 **전혀 재현되지 않았다.** 아래 결과는 모두 `unset PYTHONUNBUFFERED` 뒤에 돌린 것이다. CI나 컨테이너 이미지에서 "내 로컬과 로그 출력이 다르다"면 이 환경변수부터 확인한다.
{: .prompt-warning }

## 판별: 버퍼링 때문인가, 정말 멈춘 건가

증상은 같은데 원인이 다르다. "출력이 안 나온다"가 (a) 버퍼에 쌓여 있는 것인지 (b) 프로그램이 실제로 멈춘 것인지는 `strace`로 가른다.

```bash
strace -f -e trace=write -p <PID>
```

- 아무 `write(1, ...)`도 안 보이고 CPU를 쓰고 있다 → 일은 하고 있고 출력만 버퍼에 있다 (a)
- `futex`, `read` 등에서 멈춰 있다 → 실제로 기다리는 중이다 (b)

## 같은 코드, write 횟수

```python
# a.py
for i in range(3):
    print("line", i)
```

stdout을 `cat`으로 보냈을 때(파이프) `write(1, ...)` 시스템 콜:

```console
$ strace -f -e trace=write -o t1.txt python3 a.py | cat
line 0
line 1
line 2
$ grep -E 'write\(1' t1.txt
368   write(1, "line 0\nline 1\nline 2\n", 21) = 21
```

세 줄이 **write 한 번(21바이트)** 으로 나갔다. 같은 코드를 `python3 -u`로 돌리면 `write(1, ...)`가 12번이다. `print("line", i)`가 `"line"`, `" "`, `"0"`, `"\n"`을 따로 쓰기 때문이다(3줄 × 4조각).

버퍼 크기는 어디서 정해지나. 한 줄이 11바이트인 줄을 3000개(33000바이트) 쓰고 파이프로 보냈을 때:

```console
$ strace -f -e trace=write -o t3.txt python3 -c '
for i in range(3000): print("x"*10)' | cat >/dev/null
$ grep -E 'write\(1' t3.txt | sed -E 's/.*= //'
8194
8195
8195
8195
221
```

write 5번, 합이 33000이다. **8KB 안팎이 찰 때마다 나가고 나머지는 종료할 때 나간다.** 8192는 `io.DEFAULT_BUFFER_SIZE`다(`python3 -c 'import io; print(io.DEFAULT_BUFFER_SIZE)'` → `8192`). 쓴 데이터가 8192를 넘은 시점에 내보내서 한 번에 8194~8195바이트가 되는 것으로 보이지만, 정확한 경계 규칙은 문서로 확인하지 못했다.

## 시간으로 보기

```python
# c.py
import time
print("start")
time.sleep(2)
print("end")
```

각 줄이 읽힌 시각(초.소수 앞 두 자리)을 찍었다.

```console
$ python3 c.py | while read l; do echo "$(date +%S.%N | cut -c1-5) $l"; done
56.00 start
56.00 end
$ python3 -u c.py | while read l; do echo "$(date +%S.%N | cut -c1-5) $l"; done
56.02 start
58.02 end
```

버퍼링일 때는 `start`가 2초 늦게, `end`와 같은 시각에 도착했다. `-u`를 주면 `start`가 바로 온다.

## stderr가 stdout보다 먼저 찍힌다

stderr는 버퍼 없이 바로 나가므로, 둘을 `2>&1`로 합치면 순서가 뒤집힌다.

```python
# b.py
import sys
print("out1")
print("err1", file=sys.stderr)
print("out2")
```

```console
$ python3 b.py 2>&1 | cat
err1
out1
out2
$ python3 -u b.py 2>&1 | cat
out1
err1
out2
```

코드에서 `out1`이 먼저인데 로그에는 `err1`이 앞선다. 에러 로그와 일반 로그 시간 순서가 안 맞는다면 이것부터 의심한다.

## 죽으면 버퍼가 사라진다

버퍼는 프로세스 메모리에 있으므로, 정리 코드가 돌 기회 없이 죽으면 쌓인 출력도 같이 사라진다.

```console
$ python3 -c 'import os,signal;print("lost?");os.kill(os.getpid(),signal.SIGKILL)' | cat
$ echo "rc=${PIPESTATUS[0]}"
rc=137
$ python3 -c 'import os,signal;print("kept",flush=True);os.kill(os.getpid(),signal.SIGKILL)' | cat
kept
```

`SIGKILL`(종료 코드 137 = 128 + 9)로 죽은 첫 번째는 `lost?`가 **끝내 출력되지 않았다.** `flush=True`를 준 두 번째는 남았다. 컨테이너가 OOM이나 타임아웃으로 강제 종료됐는데 마지막 로그가 없다면, 그 로그는 쓰이지 않은 것이 아니라 버퍼에서 사라졌을 가능성이 있다.

## 어떻게 고치나

| 방법 | 범위 |
|---|---|
| `python3 -u job.py` | 프로그램 전체 |
| `PYTHONUNBUFFERED=1 python3 job.py` | 프로그램 전체 (환경변수) |
| `print(..., flush=True)` | 그 호출만 |

`-u`와 `PYTHONUNBUFFERED`는 stdout·stderr를 버퍼 없이 만든다고 [공식 문서](https://docs.python.org/3/using/cmdline.html#cmdoption-u)에 적혀 있다. 대가로 write 횟수가 늘어난다(위 3줄 예제에서 1회 → 12회). 로그를 많이 찍는 반복문이면 필요한 곳에만 `flush=True`를 주는 편이 낫다.

터미널일 때는 줄 단위로 나가는 것이 기본이라고 [`sys.stdout` 문서](https://docs.python.org/3/library/sys.html#sys.stdout)에 있다. 이 글에서는 터미널(tty) 출력은 직접 돌려 보지 않았고, 위 실험은 모두 stdout이 파이프일 때의 결과다.

같은 파이프를 다루는 글로 [SIGPIPE와 종료 코드 141](/posts/sigpipe-exit-141-pipe-head/)이 있다.
