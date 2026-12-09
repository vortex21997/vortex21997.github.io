---
title: "Actions에서 deploy 잡이 회색 'skipped'로 뜰 때: needs로 이어진 앞 잡의 실패 찾기"
description: "build → deploy로 이어진 워크플로에서 deploy가 skipped로 보이면 deploy가 아니라 needs에 걸린 build를 봐야 한다. 공식 문서 근거와 gh api로 잡별 conclusion을 확인하는 법."
date: 2026-12-09 09:00:00 +0900
categories: [자동화, 워크플로]
tags: [needs, github-actions, skipped]
---

2026-12 기준, 공식 문서를 읽고 정리한 글이다. 아래 `skipped` 상황은 이 저장소에서 재현하지 않았고, 이 저장소의 실제 실행 기록으로 확인한 건 "잡별 conclusion을 읽는 방법"까지다.

## 결론

`deploy` 잡이 건너뛰어졌다면 `deploy`를 고칠 일이 아니다. `needs`로 걸린 **앞 잡(`build`)이 실패했거나 건너뛰어진 것**이다. GitHub 문서의 문장이 그대로 이렇다.

> If a job fails or is skipped, all jobs that need it are skipped unless the jobs use a conditional expression that causes the job to continue.
> — [Using jobs in a workflow](https://docs.github.com/en/actions/using-jobs/using-jobs-in-a-workflow)

이 블로그의 배포 워크플로(`.github/workflows/pages-deploy.yml`)가 정확히 이 구조다.

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    # ... Checkout, Build site, Test site, Upload site artifact
  deploy:
    runs-on: ubuntu-latest
    needs: build
    steps:
      - name: Deploy to GitHub Pages
        uses: actions/deploy-pages@v5
```

`Test site` 단계(html-proofer)가 실패하면 `build`가 실패로 끝나고, `deploy`는 한 줄도 실행되지 않은 채 skipped가 된다. 화면에서는 빨간 건 `build` 하나인데 사람 눈은 회색 `deploy`로 먼저 간다.

## 판별: 어느 잡의 conclusion을 보나

증상은 "배포가 안 됐다"로 같아도 원인은 갈린다.

| deploy | build | 의미 |
|---|---|---|
| skipped | failure | build 단계 중 하나가 실패. 실패한 step을 연다 |
| cancelled | cancelled | 새 푸시가 이전 실행을 취소(concurrency). 실패가 아니다 → [cancelled 글]({% post_url 2026-11-04-actions-run-cancelled-concurrency %}) |
| failure | success | build는 통과, deploy 자체가 실패 (Pages 권한·설정) |

표의 앞 두 줄 중 첫째가 이 글의 경우다. 화면 대신 API로 잡별 상태를 한 번에 볼 수 있다.

```bash
gh api repos/<소유자>/<저장소>/actions/runs/<run_id>/jobs \
  --jq '.jobs[]|[.name,.status,.conclusion]|@tsv'
```

이 저장소에서 실제로 `cancelled`였던 실행(2026-11-02)에 돌린 출력이다.

```text
build	completed	cancelled
deploy	completed	cancelled
```

skipped라면 `deploy`의 conclusion 자리에 `skipped`가 찍히고, `build` 줄이 `failure`일 것이다(문서 기준이며 이 저장소에서 직접 본 출력은 아니다). 실패한 step은 같은 응답의 `.jobs[0].steps[]`에서 `conclusion`이 `failure`인 항목이다.

```bash
gh api repos/<소유자>/<저장소>/actions/runs/<run_id>/jobs \
  --jq '.jobs[0].steps[]|select(.conclusion=="failure")|.name'
```

## 일부러 건너뛰지 않게 하려면

앞 잡이 실패해도 뒤 잡을 돌려야 한다면(알림·정리 잡) 문서가 말하는 대로 조건식을 단다.

```yaml
  notify:
    needs: build
    if: ${{ always() }}
```

단 [expressions 문서](https://docs.github.com/en/actions/reference/workflows-and-actions/expressions)는 `always()`가 취소된 경우에도 `true`이므로, 실패·성공에 상관없이 돌리고 취소는 빼려면 `!cancelled()`를 쓰라고 권한다. 같은 문서에 따르면 `if`에 상태 함수가 없으면 기본값은 `success()`이고, 이것이 위 skipped의 원인이다. 배포 잡에는 이 조건을 달면 안 된다. build가 실패했는데 배포가 돌아선 곤란하다.

## 참고

- [Using jobs in a workflow](https://docs.github.com/en/actions/using-jobs/using-jobs-in-a-workflow) — `needs`와 skipped 전파
- [Expressions](https://docs.github.com/en/actions/reference/workflows-and-actions/expressions) — `success()`, `always()`, `failure()`, `cancelled()`
