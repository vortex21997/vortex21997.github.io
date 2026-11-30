---
title: "1GB를 할당했는데 RSS가 8MB뿐인 이유: 페이지는 처음 건드릴 때 배정된다"
description: "mmap으로 1GiB를 잡아도 VmRSS는 7.7MB에서 거의 안 늘고 minor fault도 0이다. 4KiB마다 한 바이트씩 256MiB를 건드리자 fault 65536번과 함께 RSS가 올랐다. 요구 페이징을 /proc과 getrusage로 확인했다."
date: 2026-11-30 20:00:00 +0900
categories: [전산학, 운영체제]
tags: [mmap, page-fault, vmrss]
---

결론부터: 프로세스가 메모리를 "할당"받는 것은 주소 범위를 예약하는 일이고, **물리 메모리(RAM)는 그 주소를 처음 읽거나 쓸 때 한 페이지씩 배정**된다(요구 페이징, demand paging). 그래서 1GiB를 잡아도 `VmSize`(예약한 주소 크기)만 1GiB로 늘고, 실제로 RAM을 쓰는 `VmRSS`는 건드린 만큼만 는다. 건드릴 때마다 일어나는 사건이 페이지 폴트(page fault)다.

> 측정 환경: Linux 6.18.44, Python 3.11.18, 4코어, RAM 16GB 샌드박스. 값은 이 환경의 것이며 일반화하지 않는다.
{: .prompt-info }

## 실험

`mmap(-1, 1GiB)`(익명 매핑)으로 주소 공간만 잡고, `/proc/self/status`의 `VmSize`·`VmRSS`와 `getrusage`의 `ru_minflt`(minor page fault 횟수)를 단계별로 찍었다.

```python
import mmap, os, resource
def rss():
    for l in open('/proc/self/status'):
        if l.startswith(('VmSize','VmRSS')): print('  ', l.strip())
def flt(): return resource.getrusage(resource.RUSAGE_SELF).ru_minflt
N = 1 << 30
print('start'); rss(); f0 = flt()
m = mmap.mmap(-1, N)
print('after mmap 1GiB (no touch)'); rss(); print('   minflt +', flt() - f0)
f1 = flt()
for i in range(0, N//4, 4096): m[i] = 1      # 4KiB 페이지마다 1바이트
print('after touching 256MiB, 1 byte per 4KiB page'); rss(); print('   minflt +', flt() - f1)
f2 = flt()
for i in range(0, N//4, 4096): m[i] = 2      # 같은 페이지를 다시
print('touch same pages again'); print('   minflt +', flt() - f2)
print('pagesize', os.sysconf('SC_PAGE_SIZE'))
```

실제 출력:

```
start
   VmSize:	   14120 kB
   VmRSS:	    7700 kB
after mmap 1GiB (no touch)
   VmSize:	 1062696 kB
   VmRSS:	    7924 kB
   minflt + 0
after touching 256MiB, 1 byte per 4KiB page
   VmSize:	 1062696 kB
   VmRSS:	  270068 kB
   minflt + 65536
touch same pages again
   minflt + 0
pagesize 4096
```

## 읽는 법

| 단계 | VmSize | VmRSS | minor fault |
|---|---|---|---|
| 시작 | 14MB | 7.7MB | - |
| 1GiB `mmap` 직후 | **1,062MB** | 7.9MB | 0 |
| 256MiB 분량 페이지를 1바이트씩 쓴 뒤 | 1,062MB | **270MB** | **65,536** |
| 같은 페이지를 다시 쓸 때 | 그대로 | 그대로 | 0 |

- `mmap` 직후 `VmSize`는 약 1GiB 늘었지만 `VmRSS`는 0.2MB만 늘었다. 아직 어떤 페이지도 RAM에 없다.
- 256MiB ÷ 4KiB = 65,536 페이지이고, fault도 정확히 65,536번이었다. **페이지당 한 번**이다. 한 바이트만 써도 그 페이지 4KiB 전체가 배정되어 RSS는 262,144KiB(256MiB)만큼 올랐다(출력의 증가분은 262,144kB에 가깝다).
- 이미 배정된 페이지를 다시 쓰면 fault는 0이다. 폴트는 "처음 건드릴 때"의 비용이다.

## 왜 이게 중요한가

- `top`/`ps`에서 **VIRT(VmSize)가 크다고 메모리를 많이 쓰는 게 아니다.** 실제 사용량의 척도는 RSS 쪽이다. 같은 오해가 [메모리 사용량 90% 글](/posts/memory-free-low-but-fine/)의 캐시와 "사용 가능"에도 있다.
- 큰 배열을 만들고 앞부분만 채우는 프로그램은 만든 크기가 아니라 **채운 크기**만큼 RAM을 쓴다. 반대로 한 번에 다 채우면 그때 fault가 몰려 느려질 수 있다.
- 이 실험의 `VmRSS` 증가는 "배정된 페이지 수 × 페이지 크기"로 계산이 맞아떨어진다. 부모·자식이 페이지를 공유하는 경우의 계산은 [fork Copy-on-Write 글](/posts/fork-copy-on-write-smaps/)에서 다뤘다.

## 확인하지 못한 것

- 운영체제 설정(`vm.overcommit_memory` 등)에 따라 너무 큰 예약이 거절될 수 있는데, 이 샌드박스의 값은 `0`(휴리스틱)이었고 거절되는 크기까지는 재 보지 않았다.
- 투명 대형 페이지(THP)가 켜진 영역에서는 폴트 한 번에 4KiB보다 큰 덩어리가 배정될 수 있다. 이 환경은 `madvise` 모드였고 이 실험의 `mmap`은 THP를 요청하지 않아 4KiB 단위로 관찰됐다.

## 근거

- `/proc/PID/status`의 `VmSize`·`VmRSS`: [proc_pid_status(5)](https://man7.org/linux/man-pages/man5/proc_pid_status.5.html)
- 익명 매핑과 `mmap`: [mmap(2)](https://man7.org/linux/man-pages/man2/mmap.2.html)
- `ru_minflt`: [getrusage(2)](https://man7.org/linux/man-pages/man2/getrusage.2.html)
