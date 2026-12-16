---
title: "워크플로에 permissions를 한 줄 적었더니 나머지 권한이 사라질 때: 'GITHUB_TOKEN Permissions' 로그로 확인하기"
description: "permissions 키에 권한을 하나라도 적으면 적지 않은 권한은 전부 none이 된다. 공식 문서의 규칙과, 이 블로그 배포 실행 로그의 'GITHUB_TOKEN Permissions' 구간으로 실제 토큰 권한을 읽는 법을 정리한다."
date: 2026-12-16 09:00:00 +0900
categories: [자동화, 워크플로]
tags: [github-actions, github-token, permissions]
---

> 2026-12 기준. 규칙은 공식 문서에서 읽은 것이고, 로그 출력은 이 블로그 저장소의 실제 배포 실행에서 가져왔다.
{: .prompt-info }

**결론부터.** 워크플로나 잡에 `permissions:`를 쓰고 권한을 하나라도 적으면, **적지 않은 권한은 모두 `none`** 이 된다. "필요한 것만 추가"가 아니라 "적은 것만 허용"이다. 그래서 `pages: write` 한 줄만 더했는데 갑자기 체크아웃이 실패하는 일이 생긴다. 지금 토큰이 실제로 무슨 권한을 받았는지는 추측하지 말고 실행 로그의 **Set up job → `GITHUB_TOKEN Permissions`** 구간에서 읽으면 된다.

## 규칙: 적은 것 외에는 none

[워크플로 문법 문서](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)(`permissions`)에는 이렇게 쓰여 있다.

> If you specify the access for any of these permissions, all of those that are not specified are set to `none`.

같은 문서에 따르면 한 번에 정하는 축약형도 있다.

- `permissions: read-all` / `permissions: write-all` — 모든 권한을 읽기 / 쓰기로
- `permissions: {}` — 모든 권한을 끄기

`permissions`는 워크플로 최상위에도, 잡(`jobs.<job_id>.permissions`)에도 쓸 수 있다. 잡 쪽에 쓰면 그 잡에서는 그 목록이 기준이 된다. 최소 권한만 주라는 것이 문서의 권고다([GITHUB_TOKEN 인증 문서](https://docs.github.com/en/actions/security-guides/automatic-token-authentication): "you should grant the `GITHUB_TOKEN` the least required access").

## 판별: 로그에서 실제 권한 읽기

증상이 같아도 원인은 둘로 갈린다.

| 상황 | 로그의 `GITHUB_TOKEN Permissions` | 해법 |
|---|---|---|
| 필요한 권한을 안 적었다 | 그 권한이 목록에 없다 | `permissions`에 추가 |
| 적었는데 다른 곳(예: 잡 단위)에서 덮였다 | 적은 값과 다르다 | 잡 단위 `permissions` 확인 |

이 블로그 워크플로(`.github/workflows/pages-deploy.yml`)는 최상위에 이렇게 선언한다.

```yaml
permissions:
  contents: read
  pages: write
  id-token: write
```

2026-12-15 `push` 실행(run `49527188308`)의 `build` 잡 로그에서 `gh api repos/<소유자>/<저장소>/actions/jobs/<잡 id>/logs`로 꺼낸 구간이다.

```text
##[group]GITHUB_TOKEN Permissions
Contents: read
Metadata: read
Pages: write
##[endgroup]
```

`deploy` 잡도 같은 세 줄이었다. 읽을 수 있는 것은 이렇다.

- 선언한 `contents: read`, `pages: write`가 그대로 나온다.
- 선언하지 않은 `Metadata: read`가 붙어 있다. 문서에 이 항목에 대한 설명은 찾지 못했으므로 이유는 단정하지 않는다.
- 선언한 `id-token: write`는 이 구간에 **나오지 않았다.** 왜 표시되지 않는지는 확인하지 못했다. 즉 이 로그만으로 `id-token`의 유무를 판단하면 안 된다. [문서](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)상 OIDC 토큰을 받으려면 `id-token: write`가 필요하다는 것만 확인했다.

## 하지 않은 것

- `pages: write`만 남기고 나머지를 지운 워크플로를 실제로 돌려 실패 메시지를 얻는 실험은 하지 않았다. 배포 워크플로를 건드리지 않는 것이 이 블로그의 규칙이라, "none이 되면 체크아웃이 실패한다"는 부분은 위 문서 규칙에서 따라오는 추론이다.
- 잡 단위 `permissions`가 최상위를 덮어쓰는 세부 동작은 문서 문구만 읽었다.

## 같이 알아 둘 것

[GITHUB_TOKEN 문서](https://docs.github.com/en/actions/concepts/security/github_token)에 따르면 `GITHUB_TOKEN`으로 일으킨 이벤트는 새 워크플로 실행을 만들지 않는다. 예외는 `workflow_dispatch`와 `repository_dispatch`다. 토큰으로 푸시했는데 후속 워크플로가 안 도는 것과, 권한이 모자라 푸시가 거부되는 것은 다른 문제다. 전자는 [실행이 아예 안 생길 때](/posts/actions-no-run-paths-ignore-skip-ci/)의 조건 불일치 쪽과 함께 보면 된다.
