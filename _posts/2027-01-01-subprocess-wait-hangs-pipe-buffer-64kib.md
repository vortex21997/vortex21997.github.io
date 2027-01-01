---
title: "subprocess의 wait()가 영원히 끝나지 않을 때: 파이프 버퍼 64KiB가 차면 자식은 write에서 멈춘다"
description: "stdout=PIPE로 띄운 자식 프로세스가 출력이 65537바이트부터 종료되지 않고 wait()가 멈추는 현상을 재현하고, 파이프 용량(65536)과 communicate()로 푸는 이유를 strace로 확인했다."
date: 2027-01-01 20:00:00 +0900
categories: [전산학, 운영체제]
tags: [subprocess, pipe, deadlock]
---

`subprocess.Popen(..., stdout=PIPE)`로 띄운 뒤 `p.wait()`를 호출했는데, 출력이 적을 땐 잘 되다가 **출력이 어느 크기를 넘으면 영원히 끝나지 않는다.** 원인은 자식이 느린 게 아니라, 파이프가 가득 차서 자식이 `write`에서 멈춰 있기 때문이다. 부모는 자식이 끝나길 기다리고, 자식은 부모가 읽어 주길 기다린다. `communicate()`로 바꾸면 풀린다.

> 환경: Linux 6.18.44, Python 3.13.18, 4코어 샌드박스. 파이프 용량은 커널·설정에 따라 다를 수 있다.
{: .prompt-info }

## 재현: 65536바이트까지는 되고 65537부터 멈춘다

자식이 `n`바이트를 stdout에 쓰고 끝나게 하고, 부모는 읽지 않은 채 `wait(timeout=3)`만 한다.

```python
import subprocess, sys, fcntl
n = int(sys.argv[1])
p = subprocess.Popen([sys.executable, "-c",
    f"import sys;sys.stdout.write('x'*{n});sys.stdout.flush()"], stdout=subprocess.PIPE)
try:
    print("wait:", p.wait(timeout=3))
except subprocess.TimeoutExpired:
    print("TIMEOUT after 3s, child still running, returncode =", p.poll())
print("pipe capacity (F_GETPIPE_SZ):", fcntl.fcntl(p.stdout.fileno(), 1032))
p.kill(); p.wait()
```

```text
== 65535
wait: 0
pipe capacity (F_GETPIPE_SZ): 65536
== 65536
wait: 0
pipe capacity (F_GETPIPE_SZ): 65536
== 65537
TIMEOUT after 3s, child still running, returncode = None
pipe capacity (F_GETPIPE_SZ): 65536
```

경계가 파이프 용량 65536바이트(64KiB)와 정확히 일치한다. 용량은 `F_GETPIPE_SZ`(값 1032)로 읽었고, 사용자가 늘릴 수 있는 상한은 `/proc/sys/fs/pipe-max-size`(이 환경에서 1048576)다. 동작은 [pipe(7)](https://man7.org/linux/man-pages/man7/pipe.7.html)에 "파이프가 가득 차면 write는 읽는 쪽이 비울 때까지 막힌다"고 적혀 있다.

## 판별: 자식이 진짜 멈춘 곳은 write다

`strace -f`로 보면 자식의 마지막 시스템 콜이 끝나지 않은 채 남아 있다.

```text
20525 write(1, "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"..., 70000 <unfinished ...>
```

70000바이트를 쓰는 `write`가 `<unfinished ...>`로 끝나지 않는다. 부모 쪽에는 읽기 호출이 없다. 같은 "안 끝남"이라도 다음으로 가른다.

- 자식이 `write(1, ...)`에서 멈췄다 → 파이프가 찼다. 이 글의 경우.
- 자식이 계산 중이거나 `read`/`poll`에서 멈췄다 → 다른 원인(일이 오래 걸림, 입력 대기).

출력이 적은 테스트에서는 통과하고 운영에서 큰 출력이 나올 때만 걸리기 때문에 발견이 늦다.

## 해결: 기다리는 동안 읽는다

`communicate()`는 자식이 끝날 때까지 stdout을 계속 읽어 비운다. 같은 자식에 1MB를 쓰게 해도 끝난다.

```text
== communicate 1MB
1000000 0
```

읽은 바이트 수 1000000, 종료 코드 0이다. [subprocess 공식 문서](https://docs.python.org/3/library/subprocess.html)도 `Popen.wait()`에 대해 `stdout=PIPE`나 `stderr=PIPE`를 쓰면서 출력이 파이프 버퍼를 채우면 **교착(deadlock)** 이 날 수 있으니 `communicate()`를 쓰라고 경고한다. 출력이 필요 없으면 `stdout=subprocess.DEVNULL`이나 파일로 보내면 파이프 자체가 없다.

`subprocess.run(..., capture_output=True)`는 내부적으로 `communicate()`를 쓰므로 이 문제가 없다.
