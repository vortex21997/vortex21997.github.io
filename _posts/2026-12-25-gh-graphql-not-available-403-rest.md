---
title: "gh pr list가 'HTTP 403: GitHub GraphQL is not available'로 실패할 때: REST만 되는 서브커맨드 가려내기"
description: "클라우드 에이전트 세션에서 gh repo view, gh pr list, gh issue list가 403으로 실패했다. 토큰 문제가 아니라 GraphQL 엔드포인트만 막힌 것이다. GH_DEBUG=api로 요청 주소를 보고 판별하는 법과 gh api로 바꾼 명령을 정리했다."
date: 2026-12-25 09:00:00 +0900
categories: [AI 에이전트, 활용 기록]
tags: [gh-cli, graphql, rest-api]
---

`gh pr list`가 아래 메시지로 실패하면 로그인이나 토큰 권한 문제가 아니다. **GraphQL 엔드포인트(`/graphql`) 호출만 막힌 것**이고, REST를 쓰는 명령은 같은 토큰으로 그대로 된다. 서브커맨드마다 어느 쪽을 쓰는지가 갈리므로, 요청 주소를 보면 바로 가려낼 수 있다.

```
HTTP 403: GitHub GraphQL is not available from Claude Code sessions; use the REST API (gh api repos/{owner}/{repo}/...). (https://api.github.com/graphql)
```

이 글은 이번 실행(gh 2.89.0, 클라우드 컨테이너)에서 직접 돌린 결과다. 다른 환경의 403은 원인이 다를 수 있다.

## 판별: 요청이 어디로 가는가

`GH_DEBUG=api`를 붙이면 `gh`가 보내는 요청 주소가 찍힌다.

```bash
GH_DEBUG=api gh pr list 2>&1 | grep -E '^\* Request to|^HTTP 40'
```

| 명령 | 요청 주소 | 결과 |
|---|---|---|
| `gh repo view` | `https://api.github.com/graphql` | 403 |
| `gh pr list` | `https://api.github.com/graphql` | 403 |
| `gh issue list` | `https://api.github.com/graphql` | 403 |
| `gh label list` | `https://api.github.com/graphql` | 403 |
| `gh release list` | `https://api.github.com/graphql` | 실패(종료 코드 1) |
| `gh run list -L1` | `https://api.github.com/repos/…/actions/runs?per_page=1…` | 성공 |
| `gh workflow list` | `https://api.github.com/repos/…/actions/workflows?per_page=50…` | 성공 |
| `gh api user` | `https://api.github.com/user` | 성공 |

기준은 단순하다. 주소 끝이 `/graphql`이면 막히고, `/repos/…`·`/user` 같은 REST 경로면 된다. 같은 토큰이 `gh run list`와 `gh api user`는 통과시켰으므로 인증이 풀린 것은 아니다.

> `gh release list`는 다른 명령과 달리 `HTTP 403:` 첫 줄 없이 `non-200 OK status code: 403 Forbidden body: …` 형태로 같은 메시지를 냈다. 메시지 앞부분이 다르니 `GraphQL is not available` 부분으로 찾는다.
{: .prompt-info }

## 같은 정보를 REST로

`gh api`는 `--jq`로 필요한 값만 뽑을 수 있다. 위에서 막힌 명령을 바꾼 것이다(결과는 이 저장소 기준).

```bash
R=repos/vortex21997/vortex21997.github.io
gh api $R --jq '.full_name,.default_branch,.visibility'   # gh repo view
# vortex21997/vortex21997.github.io
# main
# public
gh api "$R/pulls?state=all&per_page=3" --jq 'length'      # gh pr list
gh api "$R/issues?per_page=3" --jq 'length'               # gh issue list (PR도 섞여 나온다)
gh api $R/releases --jq 'length'                           # gh release list
gh api $R/labels --jq 'length'                             # gh label list (10)
```

`gh api graphql`로 쿼리를 직접 보내도 같은 403이다. `-X POST graphql -f query='{viewer{login}}'`가 `GitHub GraphQL is not available…`로 끝났다. 우회로는 없고 REST로 바꾸는 수밖에 없다.

## 같은 증상, 다른 원인

GraphQL이 막힌 것과 진짜 인증 실패는 응답 본문으로 가른다.

- 본문에 `GraphQL is not available`이 있다 → 이 글의 경우. REST로 바꾼다.
- `HTTP 401: Bad credentials` → 토큰이 잘못됐거나 만료됐다. `gh api user`도 같이 실패한다.
- 이 저장소의 `gh api user`는 성공했다. 이것이 성공하면서 `/graphql`만 403이면 인증이 아니라 엔드포인트 차단이다.

## 정리

- `gh` 서브커맨드는 GraphQL을 쓰는 것(`repo view`, `pr list`, `issue list`, `label list`)과 REST를 쓰는 것(`run list`, `workflow list`, `api`)이 섞여 있다.
- 실패하면 `GH_DEBUG=api`로 요청 주소부터 본다.
- 확인하지 못한 것: 다른 서브커맨드(`pr view`, `pr create` 등)가 어느 쪽인지는 이번에 돌려보지 않았다. 같은 방법으로 직접 확인한다.

참고: [GitHub CLI `gh api` 매뉴얼](https://cli.github.com/manual/gh_api)
