---
title: "git pull이 'fatal: refusing to merge unrelated histories'로 거절될 때: 공통 조상이 없다는 뜻"
description: "GitHub에서 README만 있는 저장소를 만들고 로컬 프로젝트를 푸시하면 나는 'refusing to merge unrelated histories'. 공통 조상이 없는지 확인하는 판별법과 --allow-unrelated-histories, rebase 두 가지 결과를 직접 재현해 비교했다."
date: 2026-12-12 09:00:00 +0900
categories: [개발 환경, Git·GitHub]
tags: [git, unrelated-histories, git-pull]
---

```
fatal: refusing to merge unrelated histories
```

이 메시지는 **두 히스토리에 공통 조상 커밋이 하나도 없다**는 뜻이다. 보통 GitHub에서 "Add a README"를 체크해 저장소를 만든 뒤, 따로 `git init`한 로컬 프로젝트를 연결해 `pull`할 때 나온다. 원격의 첫 커밋과 로컬의 첫 커밋이 서로 무관한 뿌리라서 git이 합치기를 거부한다.

> 2026-12 기준, git 2.43.0에서 로컬 bare 저장소로 직접 재현했다. 아래 출력은 모두 실제 원문이다.
{: .prompt-info }

## 재현

원격에는 `README.md`만 있는 커밋 하나, 로컬에는 `git init`으로 따로 만든 커밋 하나를 둔다.

```console
$ git push origin main
 ! [rejected]        main -> main (fetch first)
error: failed to push some refs to '../remote.git'

$ git pull origin main
hint: You have divergent branches and need to specify how to reconcile them.
fatal: Need to specify how to reconcile divergent branches.

$ git pull --no-rebase origin main
From ../remote
 * branch            main       -> FETCH_HEAD
fatal: refusing to merge unrelated histories
```

순서가 중요하다. `push`는 `fetch first`, 첫 `pull`은 `divergent branches`로 막힌다. 이 둘은 [다른 글](/posts/git-pull-divergent-branches-fetch-first/)에서 다룬 일반적인 갈라짐과 **메시지가 같다.** 합치는 방식(merge)을 지정해야 비로소 `unrelated histories`가 나온다. 앞의 두 메시지만으로는 일반 갈라짐인지 무관한 히스토리인지 알 수 없다.

## 판별법: 공통 조상이 있나

`fetch`로 원격을 받아 두고 `merge-base`를 본다. 공통 조상이 있으면 그 커밋 해시를 출력하고, 없으면 아무것도 출력하지 않고 종료 코드 1을 낸다.

```console
$ git fetch origin
$ git merge-base main origin/main
$ echo "rc=$?"
rc=1

$ git rev-list --max-parents=0 origin/main main
86c2f39487b1d4d7837cd8f407b20f222440f99b
7681e37eb8c7b6ea66d2dcd4680d380b94774e83
```

`rev-list --max-parents=0`은 부모가 없는 커밋, 즉 루트 커밋을 찾는다. 한 브랜치 안에 루트가 하나여야 정상인데, 두 브랜치를 함께 넣었더니 서로 다른 루트가 둘 나왔다. 이게 "무관한 히스토리"의 실체다. 일반적인 갈라짐이라면 `merge-base`가 해시를 돌려준다.

## 푸는 방법 1: --allow-unrelated-histories (병합)

```console
$ git pull --allow-unrelated-histories --no-rebase --no-edit origin main
Merge made by the 'ort' strategy.
 README.md | 1 +
 1 file changed, 1 insertion(+)
 create mode 100644 README.md

$ git log --oneline --graph
*   4cc8a77 Merge branch 'main' of ../remote
|\
| * 7681e37 Initial commit
* 86c2f39 first
```

두 루트가 그대로 남고 병합 커밋이 둘을 묶는다. 푸시도 통과한다. 두 파일이 겹치지 않으면 충돌 없이 끝난다. 같은 이름의 파일(예: 양쪽의 `README.md`)이 있으면 그 파일에서 충돌이 난다.

## 푸는 방법 2: rebase

```console
$ git pull --rebase origin main
Rebasing (1/1)
Successfully rebased and updated refs/heads/main.

$ git log --oneline --graph
* e46cd34 first
* 277694d Initial commit

$ git rev-list --max-parents=0 HEAD | wc -l
1
```

`--rebase`는 이 오류를 내지 않았다. 내 커밋을 원격 커밋 위로 옮겨 붙이므로 병합 커밋이 필요 없고, 결과는 루트가 하나인 일직선 히스토리다. 로컬 커밋이 몇 개 안 되는 새 프로젝트라면 이쪽이 깔끔하다.

## 어느 쪽을 쓸까

- 원격에 README 정도만 있고 로컬이 본체: **rebase**. 히스토리가 한 줄로 남는다.
- 양쪽 모두 이미 공유된 별개 프로젝트를 합쳐야 함: `--allow-unrelated-histories`. 두 이력이 그대로 보존된다.
- 원격이 정말 불필요한 빈 껍데기: 저장소를 README 없이 새로 만드는 편이 애초에 가장 단순하다.

## 정리

- 에러 문자열 `refusing to merge unrelated histories` = 공통 조상 없음.
- 판별: `git merge-base main origin/main`이 아무것도 출력하지 않고 종료 코드 1이면 해당 상황.
- 해결: `git pull --rebase` 또는 `git pull --allow-unrelated-histories`.
- 근거: [git-merge 공식 문서의 `--allow-unrelated-histories`](https://git-scm.com/docs/git-merge#Documentation/git-merge.txt---allow-unrelated-histories), [git-merge-base](https://git-scm.com/docs/git-merge-base). 출력은 위 환경에서 직접 얻었고, 다른 git 버전에서 힌트 문구는 달라질 수 있다.
