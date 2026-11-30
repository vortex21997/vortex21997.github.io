---
title: "claude mcp list에 'Pending approval'이 계속 뜰 때: enabledMcpjsonServers를 써도 안 되는 이유"
description: ".mcp.json 서버가 ⏸ Pending approval에서 안 풀릴 때, 승인 설정을 넣어도 워크스페이스를 신뢰하기 전에는 적용되지 않는다. 직접 재현한 상태 변화와 판별법."
date: 2026-11-30 09:00:00 +0900
categories: [AI 에이전트, Claude Code]
tags: [mcp, mcp-json, workspace-trust]
---

> 2026-11 기준, Claude Code 2.1.332에서 직접 돌려 확인했다. 문서 근거: [MCP](https://code.claude.com/docs/en/mcp) · [Settings reference](https://code.claude.com/docs/en/settings-reference)
{: .prompt-info }

프로젝트의 `.mcp.json`에 서버를 적고 `claude mcp list`를 돌렸더니 이렇게 나왔다.

```text
demo: echo hi - ⏸ Pending approval (run `claude` to approve)
```

`enabledMcpjsonServers`에 `demo`를 넣어도 같은 상태였다. **원인은 승인 설정이 틀린 게 아니라, 그 폴더를 아직 신뢰(workspace trust)하지 않았기 때문**이다. `claude`를 그 폴더에서 한 번 실행해 신뢰 대화상자를 수락하면 풀린다.

## 재현

빈 폴더에 `.mcp.json`만 두고(서버는 `echo hi`라는 가짜 명령이다), 홈 디렉터리는 빈 임시 디렉터리로 바꿔서 신뢰 기록이 없는 상태로 시작했다.

```json
{"mcpServers":{"demo":{"command":"echo","args":["hi"]}}}
```

`claude mcp get demo`의 `Status` 줄만 모았다. `Failed to connect`는 `echo`가 MCP 서버가 아니라서 나는 정상 결과다. 승인이 통과해 연결을 **시도했다**는 뜻이다.

| 조건 | 폴더 신뢰 전 | 폴더 신뢰 후 |
|---|---|---|
| 설정 없음 | `⏸ Pending approval (run `claude` to approve)` | 같음 |
| `.claude/settings.local.json`에 `enabledMcpjsonServers: ["demo"]` | `⏸ Pending approval` | `× Failed to connect` |
| `.claude/settings.local.json`에 `enableAllProjectMcpServers: true` | `⏸ Pending approval` | `× Failed to connect` |
| `.claude/settings.json`(커밋되는 파일)에 `enabledMcpjsonServers: ["demo"]` | `⏸ Pending approval` | `× Failed to connect` |
| `enabledMcpjsonServers: ["other"]` (이름 불일치) | — | `⏸ Pending approval` |
| `disabledMcpjsonServers: ["demo"]` | `× Rejected (see disabledMcpjsonServers in settings)` | — |
| 사용자 `~/.claude/settings.json`에 `enabledMcpjsonServers: ["demo"]` | `× Failed to connect` | — |

"신뢰 후"는 `~/.claude.json`의 해당 프로젝트 경로에 `hasTrustDialogAccepted: true`를 넣어 대화상자를 수락한 상태를 흉내 냈다. `—`는 돌려보지 않았다.

## 판별법

`Pending approval`인 채로 안 풀릴 때 원인은 둘이다. 증상은 같고 고치는 곳이 다르다.

1. **신뢰 전이라 승인이 무시되는 경우.** 표의 "신뢰 전" 열이 이 경우다. 승인 설정이 프로젝트의 `.claude/settings.json`이나 `settings.local.json`에 있으면 신뢰 전에는 적용되지 않는다. 해결은 설정 수정이 아니라 `claude`를 그 폴더에서 실행해 신뢰하는 것이다.
2. **이름이 안 맞는 경우.** 신뢰했는데도 `Pending approval`이면 `enabledMcpjsonServers`의 값이 `.mcp.json`의 서버 이름과 다르다(표의 `other`). 철자와 대소문자를 본다.

가르는 방법: 사용자 설정(`~/.claude/settings.json`)에 같은 승인을 넣어 본다. 신뢰와 무관하게 적용되므로, 이걸로 풀리면 1번이다.

`Rejected`는 별개다. `disabledMcpjsonServers`에 이름이 있으면 신뢰 여부와 상관없이 거부된다.

## 문서에는 이렇게 적혀 있다

[MCP 문서](https://code.claude.com/docs/en/mcp)의 "Project server approvals and workspace trust" 절 요지다(문서에서 읽은 내용이고, 아래 두 항목은 직접 돌려보지 않았다).

- 저장소에 커밋된 `.claude/settings.json`의 `enableAllProjectMcpServers`·`enabledMcpjsonServers`는 신뢰 전 폴더에서 무시된다. **복제한 저장소가 스스로 서버를 승인할 수 없게** 한 것이다.
- 사용자 `~/.claude/settings.json`, 관리형 설정, `--settings`로 넘긴 설정의 승인은 신뢰 전에도 적용된다.
- 추적되지 않는 `.claude/settings.local.json`은 2.1.207부터 신뢰 전에는 대기한다. 표의 local 행 결과와 맞는다.

## 같이 알아 둘 것

- 같은 이름의 서버가 여러 곳에 있으면 로컬 > 프로젝트 > 사용자 > 플러그인 > claude.ai 커넥터 순으로 가장 높은 쪽 정의 하나만 쓰고, 필드를 합치지 않는다([문서](https://code.claude.com/docs/en/mcp)).
- 승인 기록을 되돌리려면 `claude mcp reset-project-choices`. 실제로 돌리면 `Project-scoped (.mcp.json) server approvals and rejections stored for this project have been reset.`이라고 나온다.
- 이 신뢰 규칙은 CI의 `claude -p`에서 서버가 안 뜨는 이유를 찾을 때도 먼저 볼 만하지만, `-p`에서의 동작은 이번에 확인하지 않았다.
