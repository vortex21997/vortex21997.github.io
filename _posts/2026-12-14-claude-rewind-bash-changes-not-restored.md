---
title: "/rewind로 코드를 되돌렸는데 파일이 그대로일 때: Claude Code 체크포인트가 못 되돌리는 네 가지"
description: "Claude Code /rewind의 'Restore code'가 Bash로만 바뀐 파일, 서브에이전트 편집, 심볼릭·하드 링크 파일을 되돌리지 못하는 조건을 공식 문서 기준으로 정리하고, 어느 경우인지 가려내는 기준과 git 대비책을 적었다."
date: 2026-12-14 09:00:00 +0900
categories: [AI 에이전트, Claude Code]
tags: [rewind, 체크포인트, restored-the-code-but-skipped-files]
---

`/rewind`로 **Restore code**를 골랐는데 일부 파일이 그대로라면, 버그가 아니라 문서에 적힌 한계에 걸렸을 가능성이 높다. 체크포인트는 Claude의 **파일 편집 도구**가 건드린 파일만 추적한다. 아래 네 경우가 대표적이고, 메시지나 증상으로 가를 수 있다.

> 2026-12 기준. Claude Code 2.1.346에서 `claude --version`으로 버전을 확인했고, 동작 설명은 공식 문서 [Checkpointing](https://code.claude.com/docs/en/checkpointing)과 [Errors](https://code.claude.com/docs/en/errors)를 읽고 정리한 것이다. `/rewind` 메뉴는 대화형 UI라 이 글을 쓴 비대화형 환경에서 직접 돌려 보지는 못했다. 즉 **아래 동작은 전부 문서에서 읽은 것**이다.
{: .prompt-info }

## 먼저: /rewind가 하는 일

문서 기준으로 `/rewind`(별칭 `/undo`, 입력창이 빈 상태에서 `Esc` 두 번)를 열면 프롬프트 목록이 나오고, 지점을 고른 뒤 동작을 고른다.

- Restore code and conversation — 코드와 대화를 모두 그 시점으로
- Restore conversation — 대화만 되돌리고 현재 코드는 유지
- Restore code — 파일만 되돌리고 대화는 유지
- Summarize from here / up to here — 되돌리는 게 아니라 컨텍스트 압축

체크포인트는 턴을 시작하는 프롬프트마다 하나씩 생기고, 파일 스냅샷은 세션당 최근 100개까지 유지된다. 스냅샷은 보존 정리(retention sweep)로 기본 약 30일 뒤 지워지며, 늘리려면 `cleanupPeriodDays`를 쓴다.

## 증상별 판별

| 증상 | 원인 | 어떻게 가르나 |
|---|---|---|
| 파일이 **전혀** 안 돌아옴, `No files were restored` | 백업이 없거나(보존 기간 경과 등) 파일을 쓸 수 없음 | 메시지 원문: `No files were restored: N files failed (backup missing, or the file could not be updated)` |
| 일부만 돌아오고 `Restored the code, but skipped N files` | 그 경로가 심볼릭 링크나 하드 링크 | `ls -l`로 링크 여부 확인. dotfile 관리자가 연결한 설정, pnpm이 하드 링크한 파일이 해당 |
| 되돌렸는데 **서브에이전트가 만든** 변경이 남음 | 서브에이전트 편집은 보통 체크포인트에 안 잡힘 | 그 파일을 Claude가 직접 편집한 적이 있는지 본다 |
| `sed -i`, `mv`, 빌드 산출물 등 **Bash로만** 바꾼 파일이 남음 | Bash 변경은 추적 대상이 아님 | 그 파일을 편집 도구로 고친 적이 없으면 추적 자체가 안 된다 |

### Bash로 바뀐 파일의 미묘한 점

문서의 표현은 이렇다. Claude가 어떤 파일을 편집 도구로 **한 번이라도** 고친 뒤에는, 이후 Bash가 그 파일에 한 변경도 `/rewind`가 되돌린다. 반대로 **Bash만 건드린 파일**은 추적되지 않고 그대로 남는다. 그래서 같은 세션에서 "어떤 파일은 Bash 변경까지 돌아오고 어떤 파일은 안 돌아오는" 것처럼 보일 수 있다. 기준은 명령이 아니라 **그 파일이 편집 도구를 거친 적이 있느냐**다.

### 서브에이전트

문서상 포그라운드로 도는 `context: fork` 스킬은 내 턴 안에서 작업 트리를 편집하므로 평소처럼 되돌려진다. 그 밖의 서브에이전트(백그라운드로 도는 fork 스킬, 백그라운드 `/code-review --fix` 포함)는 Claude가 이미 대화에서 편집한 파일만 복원되고, 서브에이전트가 따로 건드린 파일은 남는다.

### 심볼릭·하드 링크

`Restored the code, but skipped N files`가 뜨면 어떤 경로를 건너뛰었는지 `/debug`로 디버그 로그를 켠 뒤 복원하면 `~/.claude/debug/<session-id>.txt`에 경로가 적힌다(문서 설명). 건너뛴 파일은 Claude에게 편집을 되돌려 달라고 하거나 직접 고쳐야 한다.

## 반대쪽 함정: 내가 고친 것도 사라질 수 있다

문서는 Claude가 편집 도구로 만진 파일에 대해, 체크포인트 이후 **내가 또는 다른 세션이** 그 파일에 한 변경도 Restore code가 버릴 수 있다고 경고한다. 되돌리기 전에 커밋하거나 복사해 두라는 것이다.

## 대비: 되돌리기 전에 git부터

체크포인트는 세션 단위의 빠른 복구용이고, 문서도 영구 이력은 git 같은 버전 관리를 쓰라고 말한다. 습관으로 만들 수 있는 최소한은 이것이다.

```bash
git status --short          # 되돌리기 전 상태 기록
git stash push -u -m "before-rewind"   # 또는 임시 커밋
```

되돌린 뒤에도 남은 변경은 `git diff`로 확인하고 `git restore <파일>`로 정리한다. Bash나 서브에이전트가 만든 새 파일은 `git clean -n`(미리보기)으로 먼저 본 뒤 지운다.
