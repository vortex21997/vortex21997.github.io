---
title: "git push가 'error: src refspec main does not match any'로 실패할 때: 로컬에 main이라는 브랜치가 없다"
description: "git push origin main이 src refspec does not match any로 거절될 때. 원인은 원격이 아니라 로컬 브랜치 이름(master)이나 커밋 0개다. git branch로 판별하고 branch -m 또는 push origin HEAD로 푼다."
date: 2027-01-02 09:00:00 +0900
categories: [개발 환경, Git·GitHub]
tags: [git, git-push, refspec]
---

`git push origin main`이 이 에러로 멈추면, **원격에 문제가 있는 게 아니라 내 저장소에 `main`이라는 브랜치가 없어서**다. 푸시할 "원본(src)"을 로컬에서 못 찾았다는 뜻이다. 아래는 git 2.43.0, 임시 저장소(빈 bare 저장소를 `origin`으로 둠)에서 직접 돌린 결과다.

```text
$ git push origin main
error: src refspec main does not match any
error: failed to push some refs to 'file:///…/remote.git'
```

## 원인은 둘, 증상은 같다

`git push origin main`의 `main`은 refspec(`<원본>:<대상>`)에서 원본만 적은 꼴이다. git은 이 이름을 **로컬 ref에서** 찾는다. 못 찾으면 위 에러다. 못 찾는 이유가 두 가지다.

| | 무엇이 없나 | 판별 |
|---|---|---|
| ① 브랜치 이름이 다르다 | `main`이 아니라 `master`(또는 다른 이름) | `git branch`에 `main`이 없다 |
| ② 커밋이 하나도 없다 | 브랜치는 이름뿐, 가리킬 커밋이 없다 | `git log`가 `does not have any commits yet` |

### ① 이름이 다를 때

처음 `git init`한 저장소의 기본 브랜치는 `init.defaultBranch` 설정이 없으면 `master`다. 이 샌드박스에서도 설정이 비어 있어서 `master`로 만들어졌다.

```text
$ git branch
* master
$ git push origin main
error: src refspec main does not match any
```

푸는 법은 둘이다.

```bash
git branch -m main        # 로컬 브랜치를 main으로 바꾼 뒤
git push -u origin main
```

```text
To file:///…/remote.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
```

이름을 바꾸기 싫으면 **현재 브랜치를 그대로** 올린다. 이 경우 원격에는 `master`가 생긴다.

```text
$ git push -u origin HEAD
To file:///…/remote.git
 * [new branch]      HEAD -> master
branch 'master' set up to track 'origin/master'.
```

> 위 `HEAD -> master` 실행에서 `fatal: expected 'acknowledgments', received 'packfile'` / `warning: push negotiation failed; proceeding anyway with push`도 같이 찍혔다. 이 샌드박스에서 로컬 경로(`file://`) 원격에 처음 푸시할 때 나온 경고이고, 푸시 자체는 성공했다(종료 코드 0). 이 글의 에러와는 별개다.
{: .prompt-info }

두 번을 다 해 본 뒤 `git ls-remote origin`을 보면 원격에 `refs/heads/main`과 `refs/heads/master`가 **둘 다** 생긴다. 이름을 헷갈린 채 두 번 푸시하면 같은 커밋을 가리키는 브랜치가 두 개 남는다.

### ② 커밋이 없을 때

`git init` 직후에는 브랜치 이름은 정해졌어도 ref 자체가 아직 없다. 커밋 전에 푸시하면 이름이 맞아도 같은 에러가 난다.

```text
$ git init empty && cd empty
$ git remote add origin ../remote.git
$ git push origin master
error: src refspec master does not match any
error: failed to push some refs to '../remote.git'
```

첫 커밋을 만들면 풀린다. `git add`만 하고 `git commit`을 빼먹은 경우도 여기에 든다.

## 같은 계열: 'has no upstream branch'

새 브랜치에서 그냥 `git push`를 치면 다른 메시지가 나온다. 원인이 다르니 헷갈리지 않게 같이 적는다. 이쪽은 로컬 브랜치가 **있는데** 원격 쪽 짝이 지정되지 않은 경우다.

```text
$ git switch -c feat
$ git push
fatal: The current branch feat has no upstream branch.
To push the current branch and set the remote as upstream, use

    git push --set-upstream origin feat

To have this happen automatically for branches without a tracking
upstream, see 'push.autoSetupRemote' in 'git help config'.
```

메시지가 알려 주는 대로 `--set-upstream`(`-u`)을 한 번 주면 된다. 매번 치기 싫으면 `git config --global push.autoSetupRemote true`가 있다. 이 설정은 이 글에서 돌려 보지 않았고, 위 출력의 안내 문구와 [git-config 문서](https://git-scm.com/docs/git-config)에 근거한다.

## 정리

- `src refspec … does not match any` → 먼저 `git branch`로 **로컬 브랜치 이름**을, 없으면 `git log`로 **커밋 유무**를 본다.
- 원격에 무엇이 있는지는 `git ls-remote origin`으로 확인한다.
- refspec 문법은 [git-push 문서](https://git-scm.com/docs/git-push)의 `<refspec>` 항목에 있다.

`2027-01 기준`, git 2.43.0에서 확인했다. 같은 계열로 분리된 HEAD 때문에 `git pull`이 막히는 경우는 [이 글](/posts/git-pull-not-currently-on-a-branch/)에 있다.
