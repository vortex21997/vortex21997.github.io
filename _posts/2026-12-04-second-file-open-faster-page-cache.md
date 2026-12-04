---
title: "같은 파일을 두 번째 열면 더 빠른 이유: 메모리에 남아 있는 읽기 캐시"
description: "1GiB 파일을 세 번 읽었더니 첫 번째는 0.31초, 두 번째부터 0.12초였습니다. 한 번 읽은 파일은 운영체제가 메모리(페이지 캐시)에 남겨 두기 때문이고, /proc/meminfo의 Cached 증가로 확인했습니다."
date: 2026-12-04 13:00:00 +0900
categories: [컴퓨터 기초, 하드웨어]
tags: [페이지 캐시, 메모리, 읽기 속도]
---

같은 파일을 두 번째 열 때 더 빠른 것은, 처음 읽을 때 운영체제가 그 내용을 **남는 메모리에 복사해 두기** 때문입니다. 두 번째부터는 저장장치까지 가지 않고 메모리에서 읽습니다. 이 메모리 영역을 페이지 캐시(page cache)라고 부르며, 리눅스 매뉴얼은 `Cached`를 "디스크에서 읽은 파일의 인메모리 캐시"라고 설명합니다([proc_meminfo(5)](https://man7.org/linux/man-pages/man5/proc_meminfo.5.html)).

"메모리 16GB인데 왜 사진을 더 못 넣나"와는 반대 방향의 이야기입니다. 메모리는 저장 공간이 아니라 **저장장치를 거치지 않으려고 잠깐 쓰는 작업대**이기도 합니다. 그래서 컴퓨터를 켜 둘수록 "사용 중 메모리"가 아니라 "캐시" 쪽이 늘어납니다.

## 직접 재 보기

환경: 클라우드 샌드박스(KVM 가상머신, CPU 4개, 메모리 16GiB, Linux 6.18, Python 3.13). 1GiB짜리 무작위 파일을 만들고, 읽기 전에 `posix_fadvise(POSIX_FADV_DONTNEED)`로 캐시를 비웠습니다. 이 호출은 "지정한 구간의 캐시된 페이지를 해제하려 시도"합니다([posix_fadvise(2)](https://man7.org/linux/man-pages/man2/posix_fadvise.2.html)). 쓰고 나서 아직 저장되지 않은 페이지는 해제되지 않을 수 있어서, 파일을 만든 뒤 `sync`를 먼저 했습니다.

```python
import os, time
p = 'big.bin'

def evict():
    fd = os.open(p, os.O_RDONLY)
    os.posix_fadvise(fd, 0, 0, os.POSIX_FADV_DONTNEED)
    os.close(fd)

def read():
    t = time.perf_counter(); n = 0
    with open(p, 'rb', buffering=0) as f:
        while b := f.read(1 << 20):
            n += len(b)
    return time.perf_counter() - t, n
```

실제 출력입니다(`Cached`는 `/proc/meminfo`에서 읽은 값).

```text
evict후 Cached:           234284 kB
읽기1: 0.310s 3303 MiB/s
Cached:          1283148 kB
읽기2: 0.120s 8538 MiB/s
Cached:          1283148 kB
읽기3: 0.120s 8526 MiB/s
Cached:          1283148 kB
evict 후 다시: 0.294s 3480 MiB/s
```

읽는 동안 `Cached`가 234,284kB에서 1,283,148kB로 약 1GiB 늘었고, 그 뒤에는 늘지 않았습니다. 같은 파일을 더 읽어도 새로 올릴 게 없다는 뜻입니다. 캐시를 다시 비우고 읽으면 처음 속도(0.29초)로 돌아갑니다. 속도 변화의 원인이 파일이 아니라 캐시라는 확인입니다.

## 읽는 법과 주의

- **이 차이는 이 샌드박스의 값입니다.** 첫 읽기도 3.3GiB/s로 빠른데, 가상 디스크라서 호스트 쪽 캐시가 이미 끼어 있을 수 있습니다. 하드디스크나 느린 USB라면 첫 읽기가 훨씬 느리고 격차는 더 커지겠지만, 그 수치는 직접 재지 않았으므로 말하지 않습니다.
- **캐시는 `사용 중` 메모리가 아닙니다.** `free -m`에서 `buff/cache`로 따로 나오고, 메모리가 모자라면 운영체제가 먼저 비웁니다. 이 샌드박스에서도 읽은 뒤 `buff/cache` 1,265MiB와 `available` 15,605MiB가 함께 보였습니다.
- **"방금 껐다 켠 프로그램이 빨리 뜨는 이유"도 같은 현상**일 수 있지만, 프로그램 시작에는 다른 요인도 섞여 이 글의 측정만으로는 단정하지 않습니다.

> 반대로 쓰는 쪽 이야기는 [USB를 안전하게 제거해야 하는 이유](/posts/usb-safely-remove-write-cache/)에 있습니다. 읽기는 캐시 덕에 빨라지지만, 쓰기는 캐시에만 있고 장치에는 아직 없는 순간이 생깁니다.
{: .prompt-info }
