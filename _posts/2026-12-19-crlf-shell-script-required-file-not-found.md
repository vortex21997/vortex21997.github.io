---
title: "스크립트가 있는데 'required file not found'로 안 돌 때: 셔뱅 끝의 CRLF(\\r)"
description: "chmod +x 한 .sh가 'cannot execute: required file not found'나 'bash\\r: No such file or directory'로 실행되지 않으면, 파일 없음이 아니라 줄 끝의 \\r이 원인일 수 있다. 증상 네 가지와 판별법, sed·.gitattributes 해결을 직접 돌린 출력으로 정리했다."
date: 2026-12-19 09:00:00 +0900
categories: [개발 환경, Windows]
tags: [crlf, shebang, gitattributes]
---

윈도우에서 만든(또는 윈도우에서 체크아웃한) `.sh`를 리눅스·WSL·컨테이너에서 실행했는데 파일이 분명히 있는데도 "없다"고 하면, 첫 줄 `#!/bin/bash` 뒤에 붙은 **`\r`(CR)** 때문이다. 셸이 `bash\r`이라는 이름의 프로그램을 찾고 있는 것이다. 확인은 `file 스크립트.sh`에 `with CRLF line terminators`가 나오는지 보면 끝난다. 고치는 건 `sed -i 's/\r$//' 스크립트.sh`.

> 환경: Ubuntu 24.04 샌드박스, GNU bash 5.2.21, git 2.43.0. 아래 출력은 모두 이 환경에서 직접 돌린 결과다. 에러 문구는 셸·배포판 버전마다 조금씩 다르다.
{: .prompt-info }

## 같은 원인, 증상 네 가지

`\r\n` 줄바꿈으로 저장한 스크립트를 만들어 돌렸다.

```bash
printf '#!/bin/bash\r\necho hi\r\n' > e.sh; chmod +x e.sh
```

**① 직접 실행 (bash에서)**

```
$ ./e.sh
/bin/bash: line 19: ./e.sh: cannot execute: required file not found
exit=127
```

**② sh에서 실행**

```
$ sh -c './e.sh'
sh: 1: ./e.sh: not found
sh exit=127
```

**③ `#!/usr/bin/env bash`로 쓴 경우**

```
/usr/bin/env: 'bash\r': No such file or directory
/usr/bin/env: use -[v]S to pass options in shebang lines
exit=127
```

③에서야 원인이 글자 그대로 나온다. `'bash\r'`. 검색으로 많이 오는 `bad interpreter: No such file or directory` 문구도 같은 상황에서 나오는 셸이 있다.

**④ `strace`로 보면 커널이 거절한 것**

```
execve("./e.sh", ["./e.sh"], ...) = -1 ENOENT (No such file or directory)
```

`./e.sh` 자체는 있다. 커널은 셔뱅이 가리키는 인터프리터(`/bin/bash\r`)를 못 찾아서 ENOENT를 돌려주고, 셸이 이걸 "파일 없음"으로 번역한다. 파이썬에서 `subprocess.run(['./e.sh'])`을 해도 `FileNotFoundError(2, 'No such file or directory')`가 똑같이 나온다. 스크립트 경로를 의심하게 만드는 점이 이 문제의 함정이다.

## 판별법: 파일이 없는 건가, \r인가

| 확인 | 명령 | 이 문제라면 |
|---|---|---|
| 줄 끝 종류 | `file e.sh` | `with CRLF line terminators` |
| 첫 줄 바이트 | `head -1 e.sh \| od -c` | `b a s h \r \n` |
| 진짜 없는 파일인가 | `ls -l ./e.sh` | **파일이 보인다** |
| 인터프리터를 직접 지정 | `bash e.sh` | 실행은 되는데 아래 ⑤처럼 이상하게 동작 |

실제 출력:

```
$ file a.sh
a.sh: Bourne-Again shell script, ASCII text executable, with CRLF line terminators
$ head -1 a.sh | od -c
0000000   #   !   /   b   i   n   /   b   a   s   h  \r  \n
```

`ls`로 보이는데 실행이 "없다"고 하면 거의 이 경우다. 반대로 `file`에 CRLF가 안 나오면 이 글의 원인이 아니라 인터프리터 경로(`/bin/bash`가 없는 알파인 등)를 봐야 한다.

## ⑤ `bash e.sh`로 돌리면 더 조용히 틀린다

셔뱅을 안 거치고 `bash a.sh`로 돌리면 에러 없이 끝난다. 그래서 더 늦게 발견된다.

```
$ bash a.sh | od -c
0000000   h   e   l   l   o  \r  \n   h   i       w   o   r   l   d  \r
```

출력 끝에 `\r`이 묻어 있다(`echo`의 인자가 `hello\r`). 변수 값에도 들어간다.

```
$ printf 'x=abc\r\necho "[$x]"\n' > d.sh; bash d.sh | od -c
0000000   [   a   b   c  \r   ]  \n
```

`x`가 `abc`가 아니라 `abc\r`이라 `[ "$x" = abc ]` 같은 비교가 조용히 거짓이 된다. 명령 인자에 들어가면 이렇게 터진다.

```
$ printf 'cd /tmp\r\n' > c.sh; bash c.sh
c.sh: line 1: cd: $'/tmp\r': No such file or directory
```

`if ...; then`처럼 `\r`이 키워드 뒤에 붙는 구문은 문법 오류로 나온다.

```
b.sh: line 5: syntax error: unexpected end of file
```

## 고치기

이미 만들어진 파일은 줄 끝의 `\r`만 지운다.

```bash
sed -i 's/\r$//' a.sh
```

고친 뒤 `./a.sh`는 `hello` / `hi world`로 정상 동작한다(`dos2unix`가 있으면 그걸 써도 되지만 이 샌드박스에는 없었다).

다시 생기지 않게 하려면 저장소에 `.gitattributes`를 둔다. `.sh`는 체크아웃할 때도 LF로 고정하는 설정이다.

```
*.sh text eol=lf
```

임의의 CRLF 파일을 커밋 대상에 올린 뒤 `git ls-files --eol`로 확인했다.

```
# 설정 전: 인덱스에도 CRLF
i/crlf  w/crlf  attr/                 	e.sh
# 설정 후 git add --renormalize
i/lf    w/crlf  attr/text eol=lf      	e.sh
```

`i/`는 인덱스(커밋될 내용), `w/`는 작업 트리다. 인덱스가 `lf`가 됐고, 작업 트리 파일을 지우고 `git checkout -- e.sh`로 되살리면 `./e.sh`가 `hi`를 출력하며 정상 실행됐다. 속성의 정확한 의미는 [gitattributes 문서](https://git-scm.com/docs/gitattributes)의 `eol` 항목에 있다.

> `core.autocrlf=true`만 믿으면 안 된다. 그 설정은 각자 컴퓨터의 git 설정이라, 윈도우 클라이언트가 체크아웃한 스크립트를 Docker 볼륨이나 WSL에 마운트하면 CRLF 그대로 들어간다. 저장소 안의 `.gitattributes`가 모든 클론에 적용된다.
{: .prompt-tip }

`git add` 때 뜨는 `LF will be replaced by CRLF` 경고 쪽은 [이 글](/posts/git-lf-replaced-by-crlf-warning/)에서 다뤘다. 그 경고는 윈도우에서 CRLF로 바뀐다는 알림이고, 이 글은 그 결과물이 리눅스에서 안 도는 쪽이다.

## 참고

- [gitattributes — `text`, `eol` 속성](https://git-scm.com/docs/gitattributes)
- [execve(2) — ENOENT 항목](https://man7.org/linux/man-pages/man2/execve.2.html): 스크립트의 인터프리터가 없을 때도 ENOENT를 돌려준다.
