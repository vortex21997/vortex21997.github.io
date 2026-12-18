---
title: "grep이 아무것도 못 찾았을 뿐인데 스크립트가 멈출 때: 종료 코드 1은 오류가 아니다"
description: "set -e 스크립트가 grep 한 줄에서 조용히 끝났다. 종료 코드 1(일치 없음)과 2(진짜 오류)를 가르는 기준, grep -c와 || echo 0이 만드는 \"0\\n0\" 함정, 안전한 처리법을 직접 돌려 정리했다."
date: 2026-12-18 09:00:00 +0900
categories: [AI 에이전트, 활용 기록]
tags: [grep, exit-code, pipefail]
---

자동 게시 루틴의 첫 명령 끝에 "오늘 날짜 글이 이미 있나" 확인용 `grep -l`을 붙였다. 오늘 글이 없으니 출력은 비어 있었고, 도구는 이 명령을 **종료 코드 1**로 보고했다. 아무 오류도 없는데 실패처럼 보이는 이 상황을 샌드박스에서 다시 돌려 정리한다.

결론부터: **grep의 종료 코드 1은 "오류"가 아니라 "일치하는 줄이 없음"이다.** 진짜 오류는 2다. `set -e`를 켠 스크립트는 둘을 구분하지 않고 둘 다 멈춘다.

> 2026-12 기준, GNU grep 3.11 / GNU bash 5.2.21 (샌드박스 Linux)에서 직접 실행한 출력이다.
{: .prompt-info }

## 종료 코드 세 가지

[GNU grep 매뉴얼 2.3 Exit Status](https://www.gnu.org/software/grep/manual/grep.html)는 이렇게 적는다.

> Normally the exit status is 0 if a line is selected, 1 if no lines were selected, and 2 if an error occurred.

두 줄짜리 `f.txt`(`a`, `b`)로 확인했다.

```console
$ grep zzz f.txt; echo "plain: $?"
plain: 1
$ grep -c zzz f.txt; echo "count: $?"
0
count: 1
$ grep -l zzz f.txt; echo "list: $?"
list: 1
$ grep zzz nofile.txt; echo "missing file: $?"
grep: nofile.txt: No such file or directory
missing file: 2
```

- `-c`는 `0`을 **출력하고도** 종료 코드가 1이다. 출력이 있다고 성공이 아니다.
- `-l`은 못 찾으면 출력이 없고 종료 코드만 1이다. 이번에 만난 경우다.
- 없는 파일은 메시지가 나오고 2다.

**판별법:** 종료 코드만으로는 "없다(1)"와 "고장(2)"이 갈린다. 비어 있는 출력에 종료 코드 1이면 일치 없음, stderr에 메시지가 있고 2면 경로·권한·정규식 오류를 본다.

## set -e에서는 조용히 끝난다

```console
$ bash -c 'set -e; echo before; grep zzz f.txt; echo after; echo "reached"'; echo "script exit: $?"
before
script exit: 1
```

`after`가 찍히지 않는다. 오류 메시지도 없다. 스크립트가 왜 끝났는지 단서가 `before` 다음에서 끊긴 출력뿐이다.

## 파이프로 감싸면 숨고, pipefail이면 다시 나온다

```console
$ bash -c 'set -e; n=$(grep zzz f.txt | wc -l); echo "n=$n"'; echo "exit: $?"
n=0
exit: 0
$ bash -c 'set -eo pipefail; n=$(grep zzz f.txt | wc -l); echo "n=$n"'; echo "exit: $?"
exit: 1
```

파이프라인의 종료 코드는 기본적으로 마지막 명령(`wc`)의 것이라 grep의 1이 묻힌다. `pipefail`을 켜면 그대로 드러나서, 어제까지 멀쩡하던 스크립트가 옵션 하나로 멈춘다.

## `|| echo 0`은 값을 망가뜨린다

못 찾아도 계속하려고 `|| echo 0`을 붙이면 `-c`와 만나 이렇게 된다.

```console
$ bash -c 'n=$(grep -c zzz f.txt || echo 0); printf "[%s]\n" "$n"; [ "$n" -eq 0 ] && echo eq0'
[0
0]
bash: line 1: [: 0
0: integer expression expected
```

`grep -c`가 `0`을 이미 출력한 뒤 `echo 0`이 한 번 더 찍어 값이 `"0\n0"`이 된다. 숫자 비교가 깨진다.

## 안전한 쓰기

종료 코드만 무시하고 출력은 그대로 두려면 `|| true`다.

```console
$ bash -c 'set -e; grep zzz f.txt || true; echo "or true ok"'
or true ok
$ bash -c 'set -e; n=$(grep -c zzz f.txt || true); printf "[%s]\n" "$n"'
[0]
```

다만 `|| true`는 종료 코드 2(진짜 오류)도 삼킨다. 오류까지 걸러야 하면 코드를 직접 보고 가른다.

```bash
grep -q "$pattern" "$file" && rc=0 || rc=$?
[ "$rc" -eq 2 ] && { echo "grep 오류" >&2; exit 2; }
[ "$rc" -eq 0 ] && echo "있음" || echo "없음"
```

`grep ...; rc=$?`처럼 쓰면 `set -e`에서 grep이 1을 돌려주는 순간 스크립트가 끝난다. 실제로 돌려 보니 `rc=`를 찍지 못하고 종료 코드 1로 끝났고, 위처럼 `&& rc=0 || rc=$?`로 받으면 `rc=1`을 찍고 종료 코드 0으로 계속 간다.

관련해서, 파이프 뒤에 `head`를 붙였을 때 나오는 141은 [SIGPIPE](/posts/sigpipe-exit-141-pipe-head/), 훅이 `exit 1`을 해도 도구가 막히지 않는 경우는 [훅 종료 코드](/posts/claude-hook-exit-1-does-not-block/) 글에서 다뤘다.
