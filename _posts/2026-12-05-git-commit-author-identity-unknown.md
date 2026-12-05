---
title: "git commit이 'Author identity unknown'으로 멈출 때: user.name만 넣어서는 안 된다"
description: "'fatal: unable to auto-detect email address'가 뜨면 user.email이 비어 있다는 뜻이다. name만 넣어도 같은 에러가 나는 것, --global과 저장소별 설정의 차이, 작성자와 커미터가 따로 찍히는 경우를 직접 재현해 정리했다."
date: 2026-12-05 09:00:00 +0900
categories: [개발 환경, Git·GitHub]
tags: [git, user.email, git-config]
---

새 컨테이너나 CI 러너, 막 설치한 PC에서 `git commit`을 하면 이렇게 멈춘다.

```text
Author identity unknown

*** Please tell me who you are.

Run

  git config --global user.email "you@example.com"
  git config --global user.name "Your Name"

to set your account's default identity.
Omit --global to set the identity only in this repository.

fatal: unable to auto-detect email address (got 'root@vm.(none)')
```

**결론: git이 커밋에 박을 이름과 이메일을 어디서도 못 찾았다.** `user.name`과 `user.email` 둘 다 있어야 하고, 하나만 넣으면 같은 에러가 그대로 난다.

> 2026-12 기준, git 2.43.0 / Linux 6.18 샌드박스에서 직접 돌린 결과다. 설정 변수는 [git-config 문서](https://git-scm.com/docs/git-config)에 있다.
{: .prompt-info }

## 1. 판별: 설정이 비어 있는가

```bash
git config --list --show-origin | grep 'user\.'
```

빈 환경에서는 아무것도 출력되지 않았다. 출력이 없으면 name·email 둘 다 미설정이다. 한 줄만 나오면 나머지 하나가 빠진 것이다.

에러 마지막 줄의 `(got 'root@vm.(none)')`는 git이 `사용자@호스트명.(none)`으로 이메일을 **추측해 봤다**는 뜻이다. 도메인이 `(none)`이라 쓸 수 없는 값으로 판단해 멈춘 것이다.

## 2. name만 넣으면 그대로 실패한다

```text
$ git config user.name "Tester"
$ git commit -m first
Author identity unknown
...
fatal: unable to auto-detect email address (got 'root@vm.(none)')
exit=128
```

이름을 넣었는데도 같은 메시지가 나와서 "설정이 안 먹나?" 하고 헷갈리기 쉽다. 에러의 핵심은 `email`이다. 반대로 name을 빈 문자열로 넣은 경우는 메시지가 다르다.

```text
$ git config user.name ""
$ git commit -m x
fatal: empty ident name (for <t@example.com>) not allowed
```

검색해서 들어왔다면 메시지 끝이 `email address`인지 `empty ident name`인지부터 본다.

## 3. 해결: 둘 다 넣는다

```bash
git config user.name "Tester"            # 이 저장소에만
git config user.email "t@example.com"
git commit -m first
```

```text
[master (root-commit) b0b64c5] first
 1 file changed, 1 insertion(+)
```

`--global`을 붙이면 `~/.gitconfig`에 들어가 그 사용자의 모든 저장소에 적용되고, 안 붙이면 그 저장소의 `.git/config`에만 들어간다. 어디서 읽혔는지는 이렇게 본다.

```text
$ git config --show-origin --get user.email
file:.git/config	t@example.com
```

공용 서버나 CI처럼 `--global`을 쓰기 꺼려지는 곳에서는 저장소별 설정이 낫다. 다만 GitHub 계정에 연결된 이메일이어야 커밋이 내 계정으로 묶여 보인다는 점은 이번에 확인하지 않았다.

## 4. 작성자와 커미터는 따로 찍힌다

환경변수로 작성자만 바꿔 커밋하면 이렇게 나온다.

```text
$ GIT_AUTHOR_NAME=Other GIT_AUTHOR_EMAIL=o@example.com git commit -qm second
$ git log -1 --format='author=%an <%ae> committer=%cn <%ce>'
author=Other <o@example.com> committer=Tester <t@example.com>
```

author(글쓴이)는 환경변수 쪽, committer(커밋을 만든 사람)는 `user.*` 설정 쪽 값이다. 자동화에서 "커밋은 됐는데 다른 사람 이름으로 찍혔다"면 환경변수가 설정을 덮었는지 본다.

## 5. 다시 이 에러가 나게 만들기: user.useConfigOnly

`user.useConfigOnly`를 켜면 git은 호스트명으로 이메일을 추측하지 않는다. 설정에 없으면 곧바로 같은 `Author identity unknown`이 난다. 저장소마다 이메일을 명시하게 강제하고 싶을 때 쓴다. 이 값이 켜져 있는 환경이라면 "내 컴퓨터에선 됐는데"가 저장소 단위로 갈린다.

```bash
git config user.useConfigOnly true
```
