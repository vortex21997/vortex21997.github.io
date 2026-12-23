---
title: "휴지통에 넣은 파일은 어디에 있나: 지운 게 아니라 다른 폴더로 옮긴 것"
description: "휴지통에 넣어도 디스크 여유 공간이 그대로인 이유를 gio trash로 직접 확인했다. 파일은 같은 inode로 휴지통 폴더에 옮겨지고, 원래 위치는 .trashinfo 파일에 적힌다."
date: 2026-12-23 13:00:00 +0900
categories: [컴퓨터 기초, 파일·운영체제]
tags: [휴지통, 파일 시스템, trashinfo]
---

**휴지통에 넣은 파일은 지워진 게 아니라 휴지통이라는 폴더로 옮겨진 것이다.** 내용은 그대로 디스크에 있고, 그래서 휴지통을 비우기 전에는 여유 공간이 늘지 않는다. 옮기면서 "원래 어디에 있었는지"와 "언제 넣었는지"를 적은 쪽지가 하나 따라붙는다. 이 쪽지 덕분에 '되돌리기'가 된다.

아래는 리눅스 샌드박스에서 `gio trash`(GNOME의 휴지통 명령)로 직접 확인한 결과다. 윈도우·맥은 폴더 위치와 쪽지 형식이 다르지만 "옮긴다"는 원리는 같다고 알려져 있다. 다만 이 글에서 직접 돌려 본 것은 리눅스뿐이다.

> 확인 환경: Linux 6.18, GLib `gio` 2.80.0. 휴지통 규격은 [freedesktop.org Trash 사양 1.0](https://specifications.freedesktop.org/trash/1.0/)(2014-01-02)을 근거로 했다.
{: .prompt-info }

## 파일을 휴지통에 넣고 inode 비교하기

용어 하나: **inode**는 디스크 위의 파일 본체에 붙은 번호다. 파일 이름은 "이 번호의 파일을 이 폴더에서는 이렇게 부른다"는 표시에 가깝다. 번호가 같으면 같은 본체다.

```console
$ echo "hello trash" > memo.txt
$ stat -c 'inode %i %n' memo.txt
inode 713580 memo.txt
$ gio trash memo.txt
$ ls -la .
total 8
drwxr-xr-x 2 root root 4096 Dec 23 04:03 .
drwxr-xr-x 4 root root 4096 Dec 23 04:03 ..
```

`memo.txt`는 원래 폴더에서 사라졌다. 이제 휴지통 폴더를 보자. 샌드박스의 홈 대신 임시 폴더를 `XDG_DATA_HOME`으로 지정했으므로 앞부분 경로는 줄였다.

```console
$ find $XDG_DATA_HOME/Trash | sort
.../Trash
.../Trash/files
.../Trash/files/memo.txt
.../Trash/info
.../Trash/info/memo.txt.trashinfo
$ stat -c 'inode %i %n' .../Trash/files/memo.txt
inode 713580 .../Trash/files/memo.txt
```

**inode가 713580으로 같다.** 내용을 복사해서 새 파일을 만든 게 아니라, 같은 파일 본체의 이름표(위치)만 옮긴 것이다. 복사가 없으니 큰 파일도 휴지통에 넣는 순간 끝난다. 같은 드라이브 안에서 옮기면 순식간인 이유는 [별도 글](/posts/move-same-drive-instant-vs-copy/)에 있다.

## '되돌리기'를 가능하게 하는 쪽지

`info/` 폴더에 파일 이름 뒤에 `.trashinfo`가 붙은 작은 텍스트가 생겼다.

```console
$ cat .../Trash/info/memo.txt.trashinfo
[Trash Info]
Path=/tmp/.../h1/work/memo.txt
DeletionDate=2026-12-23T04:03:41
```

두 줄이 전부다. `Path`는 원래 위치, `DeletionDate`는 넣은 시각이다. 휴지통에서 "원래 위치로 복원"을 누르면 프로그램이 이 `Path`를 읽어서 파일을 거기로 되돌려 놓는다. 사양도 휴지통 디렉터리는 `info`와 `files` 두 하위 폴더로 이루어지고, 항목마다 같은 이름에 `.trashinfo`를 붙인 정보 파일을 둔다고 적고 있다([사양 6절](https://specifications.freedesktop.org/trash/1.0/)).

## 같은 이름을 또 넣으면

같은 이름의 `memo.txt`를 두 번 더 만들어 휴지통에 넣었다.

```console
$ ls .../Trash/files .../Trash/info
.../Trash/files:
memo.2.txt  memo.3.txt  memo.txt

.../Trash/info:
memo.2.txt.trashinfo  memo.3.txt.trashinfo  memo.txt.trashinfo
```

이름이 겹치면 번호를 붙여 따로 보관한다. 같은 이름 파일을 여러 번 지워도 서로 덮어쓰지 않는다. 윈도우 휴지통이 `$R…` 같은 이상한 이름으로 파일을 두는 것도 비슷한 사정이겠지만, 윈도우 쪽은 이 글에서 확인하지 않았다.

## 휴지통을 비우면 그때서야 지워진다

이 샌드박스에서는 `gio trash --empty`가 동작하지 않아(`gio list trash://`가 `Operation not supported`) 비우는 과정은 재현하지 못했다. 위 구조상 "비운다"는 `files/`와 `info/` 안의 항목을 실제로 삭제하는 일이다. 이 부분은 사양의 구조에서 읽은 것이고 직접 돌려 본 출력은 없다. 또 삭제된 뒤에도 내용이 디스크에 남아 복구 프로그램이 되살릴 수 있는 이유는 [다른 글](/posts/deleted-file-still-recoverable/)에서 다뤘다.

## 다른 드라이브의 파일은 어디로 가나

사양에 따르면 홈 휴지통이 다른 파티션에 있으면 복사하지 않고, 파티션마다 최상위에 `.Trash-사용자번호` 같은 휴지통 폴더를 둘 수 있다. 어느 쪽도 안 되면 홈 휴지통을 쓰거나 거절하며, 확인 없이 파일을 지워서는 안 된다고 한다. 이 동작은 문서에서 읽은 것이며 샌드박스에는 파티션이 하나뿐이라 확인하지 못했다.

## 정리

- 휴지통에 넣기 = 지우기가 아니라 **이름표 옮기기**. inode가 그대로다.
- 원래 위치와 시각은 `.trashinfo`에 적힌다.
- 여유 공간은 휴지통을 **비워야** 늘어난다. (프로그램이 열고 있는 파일 때문에 지워도 공간이 안 느는 경우는 [이 글](/posts/deleted-file-space-not-freed-open-process/))
