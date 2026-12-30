---
title: "메모리가 다 차면 프로그램이 느려지다 말고 갑자기 'Killed'로 사라지는 이유"
description: "메모리가 모자라면 운영체제는 쓰는 프로세스 하나를 강제로 종료한다(OOM killer). 200MB로 제한한 공간에서 50MB씩 메모리를 요구하는 프로그램이 Killed와 종료 코드 137로 죽는 과정을 직접 돌려 확인했다."
date: 2026-12-30 13:00:00 +0900
categories: [컴퓨터 기초, 하드웨어]
tags: [메모리, oom, killed]
---

**메모리(RAM)가 끝까지 차면 컴퓨터는 "조금 더 기다려 달라"고 하지 않고, 쓰고 있는 프로그램 하나를 골라 강제로 종료한다.** 리눅스에서는 이 일을 하는 부분을 **OOM killer**(Out Of Memory killer, 메모리 부족 시 프로세스를 죽이는 커널 기능)라고 부른다. 그래서 프로그램이 오류 창 하나 없이 `Killed`라는 한 단어만 남기고 사라진다. 윈도우·맥은 이 앞 단계로 디스크를 임시 메모리처럼 쓰기 때문에 먼저 느려지는 경우가 많지만, 그것도 한계가 있다. (이 글은 리눅스에서 직접 돌려 본 결과다.)

> 용어: **프로세스**는 실행 중인 프로그램 하나, **종료 코드**는 프로그램이 끝날 때 운영체제에 남기는 숫자다. 0이면 정상, 그 외는 비정상이다.
{: .prompt-info }

## 직접 확인: 200MB 한도에서 계속 달라고 하기

환경: 리눅스 6.18, 메모리 15GiB, **스왑(디스크를 임시 메모리로 쓰는 영역) 0B**, Python 3.13. 컴퓨터 전체를 채우면 샌드박스가 위험하므로, 리눅스의 cgroup(프로세스 묶음에 자원 한도를 거는 기능)으로 이 프로그램에만 **200MB 한도**를 걸었다. 한도가 찼을 때 일어나는 일은 시스템 전체가 찼을 때와 같은 방식이다(커널 문서는 아래 링크).

프로그램은 50MB를 확보해서 실제로 값을 쓰는 일을 20번 반복한다.

```python
b=[]
for i in range(1,21):
    b.append(bytearray(50*1024*1024))
    for j in range(0,len(b[-1]),4096): b[-1][j]=1   # 실제로 써야 메모리가 배정된다
    print(f"{i*50}MB 확보", flush=True)
```

실행 결과:

```
50MB 확보
100MB 확보
150MB 확보
bash: line 1:  3102 Killed                  python3 hog.py
exit=137
```

200MB를 넘기는 네 번째 요청에서 오류 메시지도 없이 `Killed`가 떴고, 종료 코드는 **137**이었다. 137은 128 + 9인데, 9번 신호(SIGKILL, 프로그램이 거부하거나 정리할 틈 없이 즉시 끝내는 신호)로 죽었다는 뜻이다. 그래서 `try/except`로 잡을 수도 없다.

## 커널은 뭐라고 기록했나

`dmesg`(커널이 남긴 기록)에는 이렇게 남아 있었다.

```
oom-kill:constraint=CONSTRAINT_MEMCG,...,task=python3,pid=3102,uid=0
Memory cgroup out of memory: Killed process 3102 (python3) total-vm:240476kB, anon-rss:204160kB, ...
```

`anon-rss:204160kB`는 이 프로그램이 실제로 쓰던 메모리가 약 200MB(한도)였다는 뜻이다. 그룹의 `memory.oom_control`에도 `oom_kill 1`이 올라갔다.

## 판별법: "느려진 것"과 "죽은 것"

둘 다 "메모리 부족"이 원인이지만 보이는 증상이 다르다.

| 증상 | 의미 |
|---|---|
| 점점 느려지고 디스크 불빛이 계속 켜져 있다 | 스왑을 쓰는 중. 아직 살아 있다 |
| 터미널에 `Killed`, 종료 코드 137 | OOM killer가 죽였다 |
| 파이썬이 `MemoryError`를 낸다 | 운영체제가 아니라 프로그램/한도 설정(`ulimit -v` 등)이 요청을 거절한 것 |

스왑이 있는 컴퓨터에서 느려지는 쪽은 이 샌드박스에 스왑이 없어 직접 재현하지 못했다. 이 부분은 문서에서 읽은 내용이다.

죽을 프로세스는 아무거나 고르지 않고 점수로 정한다. 쓰는 메모리 비율이 클수록 점수가 높고, 사용자가 `/proc/<pid>/oom_score_adj`로 가중을 줄 수 있다 ([man7: proc_pid_oom_score_adj(5)](https://man7.org/linux/man-pages/man5/proc_pid_oom_score_adj.5.html)). 그래서 **메모리를 가장 많이 쓰는 프로그램**(브라우저 탭, 빌드, 편집기)이 대개 희생된다.

## 정리

- 메모리가 다 차면 프로그램 하나가 **경고 없이** 강제 종료될 수 있다. 증상은 `Killed`와 137이다.
- 느려지는 건 스왑을 쓰는 상태, 사라지는 건 이미 OOM killer가 일한 뒤다.
- 파일 캐시로 채워진 "메모리 90%"는 이 상황이 아니다. 그 차이는 [메모리 사용량이 90%로 뜨는데 정말 부족한 걸까](/posts/memory-free-low-but-fine/)에서 확인했다.

참고: [Linux kernel — Memory Resource Controller (cgroup v1)](https://docs.kernel.org/admin-guide/cgroup-v1/memory.html)의 `memory.oom_control` 항목.
