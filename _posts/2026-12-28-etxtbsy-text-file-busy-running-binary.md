---
title: "cp: cannot create regular file: Text file busy: 실행 중인 파일은 덮어쓸 수 없고 교체만 된다"
description: "실행 중인 프로그램 파일에 cp나 > 로 쓰면 ETXTBSY(Text file busy)가 난다. 커널이 실행 중인 파일의 쓰기를 막기 때문이고, 임시 이름에 복사한 뒤 mv하면 실행 중인 프로세스를 두고 교체된다. strace와 /proc/PID/exe로 확인했다."
date: 2026-12-28 20:00:00 +0900
categories: [전산학, 운영체제]
tags: [etxtbsy, text-file-busy, strace]
---

```
cp: cannot create regular file 'app': Text file busy
```

실행 중인 프로그램 파일을 `cp`나 `>`로 덮어쓰려 하면 이 에러가 난다. 커널이 **실행 중인 실행 파일에 쓰기 모드로 여는 것(`open`)을 `ETXTBSY`로 거부**하기 때문이다. 파일 권한이나 디스크 문제가 아니다. 프로세스를 끄면 바로 써지고, 끄지 않고 교체하려면 **다른 이름으로 복사한 뒤 `mv`** 하면 된다. `mv`는 파일 내용을 쓰지 않고 이름만 바꿔 붙이기 때문이다.

> 측정 환경: Ubuntu 24.04, 커널 6.18.44, GNU coreutils 9.4, gcc 13.3. 아래 출력은 모두 이 샌드박스에서 직접 실행한 결과다.
{: .prompt-info }

## 재현

300초 잠드는 작은 C 프로그램을 만들어 실행한다.

```bash
cat > app.c <<'E'
#include <unistd.h>
int main(){sleep(300);return 0;}
E
gcc app.c -o app && ./app &
```

실행 중인 `app`에 다른 파일을 덮어써 본다.

```console
$ cp /bin/true app
cp: cannot create regular file 'app': Text file busy
$ echo x > app
/bin/bash: line 31: app: Text file busy
```

`cp`와 셸 리다이렉션 모두 같은 에러다. 에러 문구의 출처는 `cp`가 아니라 커널이 돌려준 errno다.

## 판별: 어느 시스템 콜이 실패했나

`strace`로 `cp`가 하는 일을 보면 실패 지점이 보인다.

```console
$ strace -f -e trace=openat,unlink cp /bin/true app 2>&1 | grep -E 'app|ETXT'
openat(AT_FDCWD, "app", O_RDONLY|O_PATH|O_DIRECTORY) = -1 ENOTDIR (Not a directory)
openat(AT_FDCWD, "app", O_WRONLY|O_TRUNC) = -1 ETXTBSY (Text file busy)
cp: cannot create regular file 'app': Text file busy
```

첫 줄의 `ENOTDIR`는 `cp`가 대상이 디렉터리인지 먼저 떠보는 것이라 무시해도 된다. 핵심은 `O_WRONLY|O_TRUNC`로 **기존 파일 내용을 비우며 여는** 호출이 `ETXTBSY`로 거부된 것이다.
[open(2) man 페이지](https://man7.org/linux/man-pages/man2/open.2.html)는 이 에러를 "path refers to an executable image which is currently being executed and write access was requested"라고 설명한다.

비슷하게 보이는 에러와 구분하는 기준은 errno 이름이다.

| 메시지 | errno | 뜻 |
|---|---|---|
| `Text file busy` | `ETXTBSY` | 실행 중인 파일(또는 스왑 파일 등)에 쓰기로 열었다 |
| `Permission denied` | `EACCES` | 파일·디렉터리 권한 문제 |
| `Device or resource busy` | `EBUSY` | 마운트 지점 등 다른 자원이 사용 중 |

## 끄지 않고 교체하기: 복사 후 mv

```console
$ cp /bin/true app.new && mv app.new app
$ echo $?
0
$ ls -l app
-rwxr-xr-x 1 root root 26936 Dec 28 11:03 app
```

원래 `app`은 15960바이트였고, 교체 뒤 26936바이트(`/bin/true`)가 됐다. 그런데 돌고 있던 프로세스는 어떻게 되었을까.

```console
$ ls -l /proc/<PID>/exe
lrwxrwxrwx 1 root root 0 Dec 28 11:03 /proc/<PID>/exe -> /tmp/t/app (deleted)
```

실행 중이던 프로세스는 **옛 파일(inode)을 계속 쥐고 있고**, 경로 `app`은 이제 새 파일을 가리킨다. `(deleted)`는 그 경로에 있던 원래 파일이 더 이상 이름을 갖지 않는다는 표시다. 이름이 떨어진 파일이 프로세스가 끝날 때까지 남는 원리는 [df 용량이 그대로인 이유](/posts/deleted-file-space-not-freed-open-fd/) 글이나 [하드 링크 글](/posts/hard-link-rm-file-still-exists-st-nlink/)과 같다. 쓰기를 막은 이유도 여기서 나온다. 실행 중에 내용을 바꾸면 프로세스가 읽는 코드가 중간에 달라지기 때문에, 커널은 내용을 제자리에서 고치는 길을 막고 이름을 바꿔 끼우는 길만 열어 둔다.

> 프로세스는 옛 버전으로 계속 돈다. 새 파일로 바꾸려면 프로세스를 다시 시작해야 한다. 배포 스크립트에서 이 에러를 만나면 `cp` 대신 임시 이름 복사 후 `mv`를 쓰고, 같은 파일 시스템 안에서 해야 `mv`가 이름 변경 하나로 끝난다.
{: .prompt-tip }

## 프로세스를 끈 뒤에는

```console
$ pkill -x app
$ cp /bin/true app
$ echo $?
0
```

프로세스가 끝나면 같은 `cp`가 그대로 성공한다. 같은 명령이 되다 안 되다 한다면 파일이 아니라 그 파일을 실행 중인 프로세스가 있는지를 먼저 본다.
