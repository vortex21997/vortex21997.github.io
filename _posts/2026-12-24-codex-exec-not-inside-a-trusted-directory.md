---
title: "codex exec가 'Not inside a trusted directory and --skip-git-repo-check was not specified.'로 멈출 때"
description: "git 저장소가 아닌 폴더에서 codex exec를 돌리면 로그인이나 모델 호출 전에 이 메시지로 끝난다. 이름과 달리 '신뢰' 설정이 아니라 .git이 있는지만 보는 검사였고, 플래그로 넘기는 방법과 그 비용을 정리했다."
date: 2026-12-24 09:00:00 +0900
categories: [AI 에이전트, 다른 도구]
tags: [codex, codex-exec, skip-git-repo-check]
---

`codex exec`를 git 저장소가 아닌 폴더에서 실행하면 이렇게 끝난다.

```console
$ codex exec "hi"
Reading additional input from stdin. Close stdin to start the turn.
Not inside a trusted directory and --skip-git-repo-check was not specified.
$ echo $?
1
```

**원인은 현재 폴더(와 그 상위)에 git 저장소가 없다는 것이다.** 해결은 `git init`을 하거나 `codex exec --skip-git-repo-check "..."`로 검사를 끄는 것이다. 메시지의 "trusted directory"는 설정 파일에 폴더를 신뢰 등록하라는 뜻이 아니다.

> 2026-12 기준, codex-cli 0.180.0, Linux 6.18. 동작은 아래 실행 결과로 확인했고, 설계 이유는 공식 문서를 인용했다.
{: .prompt-info }

## 판별: 이 메시지인가, 로그인 문제인가

같은 `codex exec "hi"`를 세 곳에서 돌려 봤다. 이 샌드박스에는 로그인 정보가 없어서, **git 검사를 통과하면 그다음 단계인 로그인 오류가 나온다.** 이 차이로 검사를 통과했는지 알 수 있다.

| 실행 위치 | 옵션 | 마지막 줄 |
|---|---|---|
| `.git` 없는 폴더 | 없음 | `Not inside a trusted directory and --skip-git-repo-check was not specified.` |
| `.git` 없는 폴더 | `--skip-git-repo-check` | `Error: Not logged in. Run `codex login` or set CODEX_API_KEY.` |
| `git init`한 폴더 | 없음 | `Error: Not logged in. Run `codex login` or set CODEX_API_KEY.` |
| `git init`한 폴더의 하위 폴더 `a/b` | 없음 | `Error: Not logged in. Run `codex login` or set CODEX_API_KEY.` |

- 첫 줄 메시지가 보이면 **인증이나 모델 문제가 아니다.** 그 단계까지 가지도 못했다.
- 하위 폴더에서도 통과하므로 저장소 루트에서 실행할 필요는 없다. 상위에 `.git`이 있으면 된다.
- 이미 로그인한 환경이라면 마지막 두 줄 자리에 정상 응답이 나온다. 로그인 오류는 이 샌드박스에만 해당한다.

`Reading additional input from stdin. Close stdin to start the turn.`는 별개의 안내다. 프롬프트 인자와 함께 stdin이 열려 있으면 추가 입력을 기다린다는 뜻이다. 위 실행은 `</dev/null`로 stdin을 닫았다.

## 왜 막나

공식 [비대화형 모드 문서](https://learn.chatgpt.com/docs/non-interactive-mode)(`developers.openai.com/codex/noninteractive`에서 넘어온다)의 "Git repository required" 항목이 이유를 적는다.

> Codex requires commands to run inside a Git repository to prevent destructive changes.

그리고 끄는 방법은 이렇다.

> Override this check with `codex exec --skip-git-repo-check` if you're sure the environment is safe.

`codex exec --help`에도 같은 옵션이 있다.

```text
      --skip-git-repo-check
          Allow running Codex outside a Git repository
```

git이 있으면 에이전트가 파일을 망가뜨려도 `git diff`와 `git checkout`으로 되돌릴 수 있다. 이 검사는 그 안전망이 있는지를 본다. 폴더에 대한 별도 신뢰 등록을 읽는 것은 아니다(내가 확인한 범위는 위 표의 네 경우다).

## 어느 쪽을 고를까

- **작업 폴더가 원래 저장소가 아니다** (임시 폴더, CI 러너의 빈 작업 공간): `--skip-git-repo-check`. 되돌릴 안전망이 없다는 점은 감수한다.
- **파일을 고치게 할 폴더다**: `git init && git add -A && git commit -m init`을 먼저 하는 편이 낫다. 에이전트가 한 일을 `git diff`로 볼 수 있다.
- 읽기만 시킬 폴더라면 플래그로 넘겨도 위험이 작다. 다만 이 글에서는 샌드박스 옵션별 동작까지는 돌려보지 않았다.

관련 글: 옵션 이름이 바뀌어 `invalid value`로 막히는 경우는 [Codex에서 '--ask-for-approval untrusted'와 '--full-auto'가 invalid value로 막힐 때](/posts/codex-untrusted-full-auto-removed/), 설정 파일이 안 먹는 경우는 [Codex config.toml에 적은 설정이 안 먹을 때](/posts/codex-config-toml-typo-key-ignored/)를 본다.
