---
title: "df에는 공간이 남았는데 'No space left on device'가 날 때: 용량이 아니라 inode가 다 찬 경우"
description: "빈 파일 하나 못 만들고 No space left on device(ENOSPC)가 나는데 df -h는 1%였다. df -i로 inode 사용률을 보면 100%이고, 파일이 아주 많은 디렉터리를 찾아 지우면 풀린다. 직접 만든 ext4에서 재현한 결과."
date: 2026-12-10 20:00:00 +0900
categories: [전산학, 운영체제]
tags: [enospc, inode, df]
---

**결론:** `No space left on device`는 "바이트가 모자란다"는 뜻이 아니라 **파일 시스템이 새 것을 만들 자리가 없다**는 뜻이다. 자리는 두 종류다. 데이터를 담는 **블록**과, 파일 하나마다 필요한 **inode**(파일의 크기·권한·블록 위치를 적어 두는 관리 항목)다. `df -h`는 블록만 보여 준다. 블록이 남아 있어도 inode가 0이면 같은 에러가 난다. 이럴 땐 **`df -i`** 를 본다.

## 재현

ext4에서 inode가 유난히 적은 작은 이미지를 만들어 마운트했다. (환경: Linux 6.18, `mke2fs`, 16MB 이미지를 루프 마운트, `-N 256`으로 inode를 256개로 제한)

```console
$ truncate -s 16M img && mke2fs -q -t ext4 -N 256 img && mount -o loop img mnt
$ df -h mnt | tail -1
/dev/loop0       12M   24K   11M   1% .../mnt
$ df -i mnt | tail -1
/dev/loop0        256    11   245    5% .../mnt
```

빈 파일을 계속 만든다.

```console
$ i=0; while touch d/f$i; do i=$((i+1)); done; echo "created=$i"
touch: cannot touch 'd/f244': No space left on device
created=244
```

이 시점의 `df`는 이렇다.

```console
$ df -h mnt | tail -1
/dev/loop0       12M   28K   11M   1% .../mnt
$ df -i mnt | tail -1
/dev/loop0        256   256     0  100% .../mnt
```

용량 사용률은 **1%**, inode 사용률은 **100%**. 파일 내용은 한 바이트도 없는데(빈 파일) 새 파일, 새 디렉터리, 파이썬의 `open(..., 'w')`이 전부 실패한다.

```console
$ echo hi > d/new
bash: d/new: No space left on device
$ mkdir d2
mkdir: cannot create directory 'd2': No space left on device
$ python3 -c "open('d/zzz','w')"
OSError: [Errno 28] No space left on device: '.../d/zzz'
```

`strace`로 보면 커널이 돌려준 값이 그대로 보인다. `ENOSPC`는 [errno(3)](https://man7.org/linux/man-pages/man3/errno.3.html)에 "No space left on device"로 정의된 코드이고, 위 파이썬의 `Errno 28`이 이것이다.

```console
$ strace -e trace=openat touch d/zz
openat(AT_FDCWD, ".../d/zz", O_WRONLY|O_CREAT|O_NOCTTY|O_NONBLOCK, 0666) = -1 ENOSPC (No space left on device)
```

## 판별법: 어느 쪽이 찼나

| `df -h` 사용률 | `df -i` 사용률 | 뜻 |
|---|---|---|
| 100% | 낮음 | 블록 부족. 큰 파일을 찾아 지운다 |
| 낮음 | **100%** | **inode 부족.** 작은 파일이 너무 많다 |
| 둘 다 100% | | 둘 다 부족 |

반대쪽도 확인했다. 블록만 가득 채운 새 파일 시스템에서는 inode가 거의 비어 있어서, 빈 파일은 만들어진다.

```console
$ dd if=/dev/zero of=big bs=1M      # 디스크를 끝까지 채움
$ df -h . | tail -1
/dev/loop0       11M   11M     0 100% .../mnt
$ df -i . | tail -1
/dev/loop0       4096    12  4084    1% .../mnt
$ touch emptyfile; echo "touch exit=$?"
touch exit=0
```

같은 에러 문구라도 원인이 반대일 수 있으니, 메시지만 보고 큰 파일부터 찾지 않는다.

## 어디를 지우나

inode를 먹은 건 크기가 아니라 **파일 개수**다. 디렉터리별 항목 수를 세면 범인이 나온다.

```console
$ for d in $(find . -type d); do echo "$(find $d -maxdepth 1 | wc -l) $d"; done | sort -rn | head -3
245 ./d
3 .
1 ./lost+found
```

파일 20개를 지우자 inode가 돌아왔고 새 파일이 만들어졌다.

```console
$ rm d/f1{0..9} d/f2{0..9}
$ df -i mnt | tail -1 | awk '{print $2,$3,$4,$5}'
256 236 20 93%
$ echo hi > d/new && echo created-ok
created-ok
```

현실에서 이 증상은 세션 파일·캐시 조각·메일 큐·로그 조각처럼 **작은 파일이 끝없이 쌓이는 디렉터리**에서 나온다.

## inode 개수는 언제 정해지나

ext4는 inode 개수를 **파일 시스템을 만들 때** 정한다. 비율은 `mke2fs.conf`의 `inode_ratio`(몇 바이트마다 inode 하나)이고, [mke2fs.conf(5)](https://man7.org/linux/man-pages/man5/mke2fs.conf.5.html)에 설명이 있다. 이 샌드박스의 `/etc/mke2fs.conf`는 기본이 16384, `small`은 4096, `big`은 32768이었다. 1GB 이미지를 기본값으로 만들어 계산하면 이렇다.

```console
$ mke2fs -q -t ext4 img2 && dumpe2fs -h img2 | grep -E 'Inode count|Block size'
Inode count:              65536
Block size:               4096
$ python3 -c "print(1073741824/65536)"
16384.0
```

1GB에 inode 65536개, 즉 파일 하나당 평균 16KB를 가정한 설계다. 1KB짜리 파일을 10만 개 넣으면 용량은 100MB뿐인데 inode가 먼저 바닥난다. 이 수는 만든 뒤에 늘릴 수 없고(여기서는 시도하지 않았다), 작은 파일이 많을 걸 알면 `mke2fs -N`이나 `-i`로 만들 때 정해야 한다. inode 구조 자체는 [커널 ext4 문서](https://docs.kernel.org/filesystems/ext4/inodes.html)에 나온다.

> 이 글의 수치는 ext4에서 잰 것이다. XFS나 Btrfs는 inode를 필요할 때 동적으로 할당하는 방식이 달라서 같은 모양으로 막히지 않는다. 직접 돌려 보지 않아 여기서는 일반화하지 않는다.
{: .prompt-info }

관련 글: 지웠는데 공간이 안 돌아오는 반대 증상은 [파일을 지웠는데 df 용량이 그대로인 이유](/posts/deleted-file-space-not-freed-open-fd/)에 있다.
