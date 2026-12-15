---
title: "스크립트에서 export한 변수가 내 터미널에 안 남는 이유: 자식 프로세스는 환경의 사본만 받는다"
description: "setenv.sh로 export와 cd를 했는데 실행이 끝나면 원래대로인 이유를 PID로 확인했다. bash로 실행하면 자식 프로세스에서 돌아 사본만 바뀌고, source로 읽으면 현재 셸이 직접 실행해 남는다."
date: 2026-12-15 20:00:00 +0900
categories: [전산학, 운영체제]
tags: [export, source, 환경변수]
---

> **결론.** `bash setenv.sh`나 `./setenv.sh`는 **새 프로세스**를 만들어 그 안에서 스크립트를 실행한다. 자식 프로세스는 부모 환경 변수의 *사본*을 받으므로, 안에서 `export`하거나 `cd`해도 부모 셸에는 아무 영향이 없다. 현재 셸에 남기려면 `source setenv.sh`(또는 `. setenv.sh`)로 현재 셸이 직접 읽어 실행하게 한다.
{: .prompt-info }

환경: Linux 6.18.44, GNU bash 5.2.21, `2026-12 기준`. 아래 출력은 모두 이 샌드박스에서 직접 돌린 결과다.

## 실험: 같은 스크립트를 두 방식으로 실행

`setenv.sh`는 변수를 export하고 디렉터리를 옮긴 뒤 자기 PID를 찍는다.

```bash
export MYVAR=hello
cd /tmp
echo "script: pid=$$ ppid=$PPID MYVAR=$MYVAR pwd=$PWD"
```

```text
shell pid=624
--- bash setenv.sh
script: pid=625 ppid=624 MYVAR=hello pwd=/tmp
after: MYVAR=[unset] pwd=/tmp/w
--- source setenv.sh
script: pid=624 ppid=620 MYVAR=hello pwd=/tmp
after: MYVAR=[hello] pwd=/tmp
```

PID가 판별 기준이다.

| 실행 방식 | 스크립트의 PID | 실행 후 `MYVAR` / `pwd` |
|---|---|---|
| `bash setenv.sh` | 625 (부모 624의 자식) | 없음 / 원래 디렉터리 |
| `source setenv.sh` | 624 (셸 자신) | 남음 / `/tmp`로 이동 |

스크립트 안에서는 두 경우 모두 `MYVAR=hello`로 멀쩡히 보인다. 그래서 "export가 안 먹은 건가" 싶지만, 스크립트가 *어느 프로세스에서* 돌았느냐가 다를 뿐이다. `bash setenv.sh`는 `ppid=624`, 즉 부모 셸의 자식이라 끝나면 그 프로세스와 함께 변경이 사라진다.

## 사본이라는 증거

자식이 부모와 같은 변수를 바꿔 보면, 부모 쪽 값은 그대로다.

```bash
export A=parent
bash -c 'A=child; echo child A=$A'
echo "parent A=$A"
```

```text
child A=child
parent A=parent
```

`export`는 "자식 프로세스에 넘겨질 환경에 이 변수를 포함시킨다"는 표시일 뿐, 부모와 자식이 변수를 공유하게 만들지 않는다. 방향도 부모→자식 한 방향이다. `export`는 [bash 매뉴얼](https://www.gnu.org/software/bash/manual/html_node/Environment.html)에서 자식에게 전달되는 환경을 만드는 것으로 설명된다.

## 같은 원리가 나타나는 다른 모습

파이프 뒤의 `while`은 (bash 기본 설정에서) 서브셸에서 돌아, 안에서 올린 카운터가 밖에 안 남는다.

```bash
n=0; printf 'a\nb\n' | while read x; do n=$((n+1)); done; echo "n=$n"
```

```text
n=0
```

두 줄을 읽었지만 `n`은 0이다. 증가는 서브셸의 사본에서만 일어났다. 같은 구조라서 같은 판별법(`$$`와 `$BASHPID` 비교)이 통한다. 이 현상의 자세한 조건은 bash의 `lastpipe` 옵션과 관련이 있으나 여기서는 확인하지 않았다.

## 판별법

- 스크립트 안에 `echo "pid=$$ ppid=$PPID"`를 넣고 터미널에서 `echo $$`와 비교한다. 같으면 현재 셸에서 돈 것(`source`), 다르면 자식이다.
- 환경 설정용 파일(`.env`를 읽어 export하는 스크립트, 가상환경 `activate` 등)은 처음부터 `source`로 쓰게 만들어져 있다. `bash activate`로 실행하면 활성화가 안 되는 이유가 이것이다.
- 반대로 부작용이 남으면 안 되는 일은 `bash`로 실행하는 편이 안전하다. 끝나면 변경이 자동으로 사라진다.
