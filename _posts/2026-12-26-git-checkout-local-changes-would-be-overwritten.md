---
title: "git checkout이 'Your local changes would be overwritten by checkout'로 막힐 때: 어떤 파일은 되고 어떤 파일은 안 되는 이유"
description: "브랜치를 바꾸려는데 로컬 변경 때문에 중단될 때. 수정한 파일이 두 브랜치에서 같으면 변경이 따라가고, 다르면 막힌다. 판별은 git diff --stat A B, 해결은 commit·stash·checkout -m."
date: 2026-12-26 09:00:00 +0900
categories: [개발 환경, Git·GitHub]
tags: [git, git-stash, git-checkout]
---

브랜치를 바꾸다 이 메시지가 나오면, **내가 고친 파일이 가려는 브랜치에서도 다른 내용이라서** git이 덮어쓰기를 거부한 것이다. 같은 변경이 있어도 다른 파일은 그냥 따라가므로 "어떤 때는 되고 어떤 때는 안 된다"로 보인다. 아래는 git 2.43.0, 임시 저장소에서 직접 돌린 결과다.

```text
error: Your local changes to the following files would be overwritten by checkout:
	a.txt
Please commit your changes or stash them before you switch branches.
Aborting
```

## 되는 경우와 막히는 경우

`main`과 `feat`에서 `a.txt`는 내용이 다르고 `b.txt`는 같다고 하자. `main`에서 `b.txt`만 고치고 이동하면 된다.

```console
$ echo local > b.txt
$ git checkout feat
Switched to branch 'feat'
M	b.txt
```

수정이 `feat`로 그대로 따라왔다(`M b.txt`). 반대로 `a.txt`를 고친 채로 이동하면 위의 `error:`로 중단되고 아무것도 바뀌지 않는다.

## 판별법

가려는 브랜치와 **지금 브랜치 사이에서 달라지는 파일**을 본다. 내가 고친 파일이 여기에 있으면 막힌다.

```console
$ git diff --stat main feat
 a.txt | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
```

에러 메시지의 파일 목록(`a.txt`)과 이 목록이 겹친다.

## 해결 세 가지

1. **커밋**: 변경을 남길 것이면 `git commit`하고 이동한다.
2. **stash**: 잠시 치워 둘 것이면 `git stash` → 이동 → `git stash pop`.
3. **`git checkout -m feat`**: 변경을 새 브랜치에 3-way 병합하며 가져간다.

주의할 점은 2번과 3번 모두 같은 파일이 양쪽에서 다르면 **충돌**이 난다는 것이다. 실제로 `stash pop`은 이렇게 끝났다.

```console
$ git stash -q; git checkout feat; git stash pop
Auto-merging a.txt
CONFLICT (content): Merge conflict in a.txt
The stash entry is kept in case you need it again.
```

충돌이 나면 stash 항목은 지워지지 않고 남는다(`The stash entry is kept`). 파일에는 `<<<<<<< Updated upstream` / `>>>>>>> Stashed changes` 표시가 들어가니, 해결한 뒤 `git stash drop`으로 직접 지운다. `checkout -m`도 같은 파일을 `<<<<<<< feat` / `>>>>>>> local`로 표시하며 `UU`로 남겼다.

> 변경을 버려도 되는 경우에만 `git checkout -f feat`나 `git restore .`를 쓴다. 되돌릴 수 없다.
{: .prompt-warning }

## 근거

메시지와 `-m`, `-f` 동작은 [git-checkout 문서](https://git-scm.com/docs/git-checkout)와 [git-stash 문서](https://git-scm.com/docs/git-stash)에 있다. 위 출력은 모두 이번에 직접 실행한 것이다.
