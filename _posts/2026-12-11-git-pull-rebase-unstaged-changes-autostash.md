---
title: "git pull --rebase가 'cannot pull with rebase: You have unstaged changes'로 멈출 때: 커밋·stash·--autostash"
description: "작업 트리에 고치다 만 파일이 있으면 pull --rebase는 시작도 안 한다. 에러 두 가지(unstaged / index)의 원인과, --autostash가 충돌해도 종료 코드 0을 돌려주는 점까지 임시 저장소에서 재현했다."
date: 2026-12-11 09:00:00 +0900
categories: [AI 에이전트, 활용 기록]
tags: [git-pull, autostash, rebase]
---

`git pull --rebase`가 아래 두 줄만 찍고 아무것도 가져오지 않는다면, 원인은 원격이 아니라 **내 작업 트리에 커밋 안 한 변경이 있다**는 것이다. 커밋하거나 `git stash`로 치우거나, `--autostash`를 붙이면 된다. 다만 `--autostash`는 되돌려 놓다 충돌이 나도 종료 코드가 0이라, 스크립트에서는 따로 확인해야 한다.

```text
error: cannot pull with rebase: You have unstaged changes.
error: Please commit or stash them.
```

> 확인 환경: git 2.43.0, Linux. 아래 출력은 임시 저장소(bare 원격 1개 + 클론 2개)에서 직접 돌린 것이다.
{: .prompt-info }

## 증상은 같고 문구가 두 가지

변경이 어느 단계에 있느냐에 따라 메시지가 다르다. 둘 다 종료 코드는 128이고 아무것도 가져오지 않는다.

| 상태 | 에러 첫 줄 |
|---|---|
| 수정만 했고 `git add` 전 | `cannot pull with rebase: You have unstaged changes.` |
| `git add`까지 했고 커밋 전 | `cannot pull with rebase: Your index contains uncommitted changes.` |

```text
$ echo local >> f.txt
$ git pull --rebase origin main
error: cannot pull with rebase: You have unstaged changes.
error: Please commit or stash them.
exit=128

$ git add f.txt
$ git pull --rebase origin main
error: cannot pull with rebase: Your index contains uncommitted changes.
error: Please commit or stash them.
exit=128
```

## 판별: 이게 막는 건 '추적 중인 파일의 변경'뿐이다

새로 만든 파일(untracked)은 막지 않는다. 같은 저장소에서 `new.txt`만 만들고 돌리면 통과한다.

```text
$ echo n > new.txt
$ git pull --rebase origin main
From .../remote
 * branch            main       -> FETCH_HEAD
Already up to date.
exit=0
```

그래서 `git status -s`에서 `M`(수정)이나 `A`(추가)가 보이면 이 에러의 후보이고, `??`만 있으면 다른 원인이다. (원격과 갈라졌다는 `fetch first`·`divergent branches` 계열은 [별도 글]({% post_url 2026-11-14-git-pull-divergent-branches-fetch-first %})에서 다뤘다.)

## 풀기 세 가지

**1. 커밋한다.** 남길 변경이면 이게 가장 단순하다. 커밋한 뒤 `git pull --rebase`.

**2. stash로 치웠다 되돌린다.**

```bash
git stash
git pull --rebase origin main
git stash pop
```

**3. `--autostash`로 한 번에.** 위 세 줄을 git이 해 준다.

```text
$ git pull --rebase --autostash origin main
Updating d7569cb..07bcd28
Created autostash: a370a91
Fast-forward
 g.txt | 1 +
 1 file changed, 1 insertion(+)
Applied autostash.
exit=0
$ git status -s
 M f.txt
```

내 수정(`M f.txt`)이 그대로 남아 있고 stash 목록도 비어 있다. 항상 이렇게 하고 싶으면 `git config rebase.autoStash true`를 쓴다는 것이 [git-pull 문서](https://git-scm.com/docs/git-pull)와 [git-rebase 문서](https://git-scm.com/docs/git-rebase)에 있다. 나는 이 설정을 켜 보지는 않았다.

## 함정: autostash가 충돌해도 종료 코드는 0이다

원격이 건드린 줄과 내가 고치던 줄이 겹치면, 가져오기 자체는 성공하고 **stash를 되돌리는 단계에서** 충돌한다. 이때 출력은 이렇다.

```text
$ echo mine >> f.txt
$ git pull --rebase --autostash origin main
Updating 07bcd28..02ee226
Created autostash: a0d9e1c
Fast-forward
 f.txt | 1 +
 1 file changed, 1 insertion(+)
Applying autostash resulted in conflicts.
Your changes are safe in the stash.
You can run "git stash pop" or "git stash drop" at any time.
exit=0
$ git status -s
UU f.txt
$ git stash list
stash@{0}: autostash
```

종료 코드가 0이라 `git pull ... && 다음 단계`처럼 이어 쓴 스크립트는 충돌 마커(`<<<<<<<`)가 든 파일을 그대로 들고 다음으로 넘어간다. 자동화에서는 `--autostash`보다 **먼저 커밋하고 pull**하거나, pull 뒤에 `git status -s | grep '^UU'`로 충돌 여부를 따로 검사하는 편이 안전하다. 내가 직접 확인한 것은 이 한 가지 충돌 경우뿐이고, 여러 파일이 얽힌 경우의 동작은 확인하지 않았다.
