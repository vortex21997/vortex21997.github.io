---
title: "컨테이너 안 프로세스가 SIGTERM에 안 죽을 때: PID 1은 핸들러가 없는 신호를 무시한다"
description: "kill -TERM을 보냈는데 프로세스가 멀쩡하다면 그 프로세스가 PID 네임스페이스의 PID 1일 수 있다. unshare로 직접 재현해, 핸들러가 없으면 TERM이 버려지고 안에서 보낸 KILL도 소용없다는 걸 확인했다."
date: 2026-12-11 20:00:00 +0900
categories: [전산학, 운영체제]
tags: [pid-namespace, sigterm, unshare]
---

> **결론.** 어떤 프로세스가 PID 네임스페이스 안에서 PID 1이면, 커널은 그 프로세스가 **핸들러를 등록하지 않은 신호**를 같은 네임스페이스의 다른 프로세스가 보낼 때 전달하지 않는다. 기본 동작(종료)이 일어나지 않으니 `kill -TERM`이 "성공"하는데도 프로세스는 계속 산다. 도커 컨테이너의 첫 프로세스가 같은 처지다.
{: .prompt-info }

환경: Linux 6.18.44, Python 3.13.18, root, `unshare` 사용. `2026-12 기준`, 직접 돌린 결과다.

## 판별법: 내 프로세스가 PID 1인가

증상은 같아도 원인이 둘이다. 구분은 `NSpid`로 한다.

```bash
grep -E '^(NSpid|SigCgt)' /proc/<호스트에서 본 PID>/status
```

```text
NSpid:	634	1
SigCgt:	0000000000000002
```

- `NSpid` 끝 값이 **1**이면 그 네임스페이스의 init다. 이 글의 경우다.
- 값이 하나뿐이거나 1이 아니면 init가 아니다. 그때 TERM에 안 죽는 건 프로세스가 직접 `SIGTERM`을 무시하거나 핸들러에서 종료하지 않는 쪽이다. `SigCgt`/`SigIgn`(비트마스크, 신호 N은 N번째 비트)로 확인한다.

위 `SigCgt`의 `2`는 SIGINT(2번 신호) 비트이고 SIGTERM(15번)은 없다. 즉 TERM 핸들러가 없다.

## 재현: 핸들러 유무만 바꾼다

새 PID 네임스페이스를 만들고, 안에서 PID 1이 된 파이썬이 자식(PID 2)에게 TERM과 KILL을 받게 했다.

```bash
unshare --pid --fork --mount-proc python3 init_plain.py plain     # 핸들러 없음
unshare --pid --fork --mount-proc python3 init_plain.py handler   # SIGTERM 핸들러 있음
```

```text
== plain
pid 1
child sent TERM
child sent KILL
pid1 still alive after 3s
exit=0
== handler
pid 1
child sent TERM
got SIGTERM, exit
exit=0
```

- `plain`: 같은 네임스페이스의 자식이 보낸 TERM뿐 아니라 **KILL도 무시**됐다. 3초 뒤에도 살아 있다(`exit=0`은 스스로 끝난 것).
- `handler`: 핸들러가 있으니 TERM이 전달돼 종료한다.

## 바깥(호스트)에서 보내면

```text
after TERM:
State:	S (sleeping)       ← 핸들러가 없어 TERM은 여전히 무시
after KILL:
gone                       ← 상위 네임스페이스에서 보낸 KILL은 통한다
```

이 동작은 man 페이지에 그대로 적혀 있다. [pid_namespaces(7)](https://man7.org/linux/man-pages/man7/pid_namespaces.7.html)는 init에는 핸들러를 등록한 신호만 같은 네임스페이스의 다른 프로세스가 보낼 수 있고(권한 있는 프로세스도 마찬가지), `SIGKILL`/`SIGSTOP`은 **상위 네임스페이스에서 보낼 때만** 강제로 전달된다고 설명한다.

## 실무 결론

- 컨테이너에서 `docker stop`이 기본 대기 시간 뒤에야 끝나는 전형적 원인이다. 앱이 PID 1이고 SIGTERM 핸들러가 없으면 TERM이 버려지고 마지막에 KILL이 나간다. 이 글에서 도커를 직접 돌려보지는 않았으므로 도커 쪽은 위 man 페이지의 규칙에서 따른 추론이다.
- 해결은 둘 중 하나다: 앱에서 SIGTERM 핸들러를 등록하거나, PID 1 자리에 신호를 전달해 주는 init를 두는 것.
- 같은 이유로 PID 1이 자식을 `wait`하지 않으면 좀비가 쌓인다. 좀비 쪽은 [ps에 `<defunct>`로 뜨는 좀비 프로세스](/posts/zombie-defunct-kill-9/)를 본다.
