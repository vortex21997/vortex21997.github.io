---
title: "rm으로 지웠는데 파일 내용이 그대로 남아 있을 때: 하드 링크와 링크 개수(st_nlink)"
description: "a.txt를 rm으로 지웠는데 b.txt로 내용이 그대로 읽힌다. 파일 이름은 inode를 가리키는 링크일 뿐이고, 링크 개수가 0이 되어야 데이터가 지워진다. 심볼릭 링크와의 판별법을 stat·ls -li 출력으로 확인했다."
date: 2026-12-24 20:00:00 +0900
categories: [전산학, 운영체제]
tags: [hard-link, inode, ln]
---

`rm a.txt`로 지웠는데 같은 내용이 다른 이름으로 읽힌다면, 그 파일에는 이름이 둘 이상 붙어 있던 것이다(하드 링크). 파일 시스템에서 이름은 데이터가 아니라 **inode(파일의 메타데이터와 데이터 위치를 담은 항목)를 가리키는 링크**고, `rm`은 이름 하나를 떼어 낼 뿐이다. inode에 붙은 링크 개수(`st_nlink`)가 0이 되어야 데이터가 해제된다. 반대로 심볼릭 링크는 이름으로 가리키기 때문에, 원본 이름이 사라지면 깨진다. 이 둘을 구분하는 기준은 `ls -li`의 첫 열(inode 번호)과 링크 개수다.

> 측정 환경: Ubuntu 24.04, 커널 6.18.44, GNU coreutils 9.4, Python 3.13. 아래 출력은 모두 이 샌드박스에서 직접 실행한 결과다.
{: .prompt-info }

## 이름 둘, inode 하나

```bash
echo hello > a.txt
ln a.txt b.txt        # 하드 링크
ln -s a.txt s.txt     # 심볼릭 링크
stat -c '%n inode=%i links=%h size=%s type=%F' a.txt b.txt s.txt
```

```text
a.txt inode=712741 links=2 size=6 type=regular file
b.txt inode=712741 links=2 size=6 type=regular file
s.txt inode=712742 links=1 size=5 type=symbolic link
```

- `a.txt`와 `b.txt`는 **inode 번호가 같다**(712741). 같은 파일에 이름이 두 개 붙은 것이고, 어느 쪽이 원본인지는 없다. 링크 개수가 2다.
- `s.txt`는 inode가 다르다(712742). 타입이 `symbolic link`고, 크기 5는 가리키는 경로 `a.txt`의 글자 수다. 내용을 담은 게 아니라 **경로 문자열**을 담은 별도의 파일이다.

## a.txt를 지우면

```bash
rm a.txt
cat b.txt     # hello
cat s.txt     # cat: s.txt: No such file or directory
ls -li
```

```text
712741 -rw-r--r-- 1 root root 6 Dec 24 11:03 b.txt
712742 lrwxrwxrwx 1 root root 5 Dec 24 11:03 s.txt -> a.txt
```

- `b.txt`는 멀쩡하다. 링크 개수가 2에서 **1로 줄었을 뿐** 데이터는 그대로다.
- `s.txt`는 `a.txt`라는 *이름*을 따라가므로 대상이 없어져 `No such file or directory`가 난다. 파일이 있는데도 이 메시지가 나오는 이유다.

파이썬으로 같은 걸 보면, `os.unlink`가 이름 하나를 떼는 호출이다.

```python
import os
open('f','w').write('x'); os.link('f','g'); print(os.stat('f').st_nlink)
os.unlink('f'); print(os.stat('g').st_nlink, open('g').read())
```

```text
2
1 x
```

[unlink(2) man 페이지](https://man7.org/linux/man-pages/man2/unlink.2.html)는 이름이 파일에 대한 마지막 링크였고 **어떤 프로세스도 그 파일을 열고 있지 않을 때** 파일이 삭제되고 공간이 재사용 가능해진다고 설명한다. 열려 있는 경우는 [이 블로그의 다른 글](/posts/deleted-file-space-not-freed-open-fd/)에서 다뤘다. 링크 개수와 열린 핸들, 둘 다 0이어야 공간이 돌아온다.

## 하드 링크가 안 만들어지는 경우

```text
$ ln d dlink
ln: d: hard link not allowed for directory
$ ln /dev/shm/q ./cross
ln: failed to create hard link './cross' => '/dev/shm/q': Invalid cross-device link
```

- **디렉터리**는 하드 링크를 만들 수 없다(위 `ln` 메시지, 위 예에서 `d`는 디렉터리).
- **다른 파일 시스템**과는 만들 수 없다. inode 번호는 파일 시스템 안에서만 유일하기 때문이다. `Invalid cross-device link`는 [link(2)](https://man7.org/linux/man-pages/man2/link.2.html)의 `EXDEV`다. 이럴 땐 심볼릭 링크를 쓴다.

## 판별법

| 확인할 것 | 하드 링크 | 심볼릭 링크 |
|---|---|---|
| `ls -li` 첫 열(inode) | 원본과 **같다** | 다르다 |
| `ls -l` 세 번째 열(링크 수) | 2 이상 | 보통 1 |
| 원본 이름을 `rm`하면 | 그대로 읽힌다 | `No such file or directory` |
| 표시 | 없음 (그냥 일반 파일) | `->` 로 대상 표시 |

`rm`했는데 파일이 남아 있다면 `stat -c %h <파일>`로 링크 수를 보고, 2 이상이면 `find <디렉터리> -samefile <파일>`로 다른 이름을 찾을 수 있다(`-inum`으로 inode 번호로 찾아도 된다).
