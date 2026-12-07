---
title: "서브에이전트의 max_turns·disallowed_tools가 안 먹을 때: frontmatter는 camelCase만 인식한다"
description: "Claude Code 서브에이전트 파일에 max_turns, disallowed_tools라고 쓰면 에러 없이 무시된다. claude --debug 로그의 'does not recognize or apply' 경고로 잡는 법과, description이 빠졌을 때의 다른 로그까지 직접 돌려 확인했다."
date: 2026-12-07 09:00:00 +0900
categories: [AI 에이전트, Claude Code]
tags: [서브에이전트, frontmatter, claude-debug]
---

> **2026-12 기준, Claude Code 2.1.337에서 직접 실행.** 필드 설명은 [서브에이전트 공식 문서](https://code.claude.com/docs/en/sub-agents)를 근거로 했다.
{: .prompt-info }

`.claude/agents/`의 서브에이전트에 `max_turns: 3`, `disallowed_tools: Bash`를 적었는데 제한이 걸리지 않는다면, 필드 이름이 틀린 것이다. 이 필드들은 `maxTurns`, `disallowedTools`처럼 **camelCase로만** 인식되고, 틀리면 에러 없이 무시된다. 문서도 이렇게 적는다.

> Claude Code ignores a field it doesn't recognize without reporting an error.

화면에는 아무것도 안 뜨지만, 디버그 로그에는 경고가 남는다.

## 재현

```markdown
---
name: rev
description: test agent
max_turns: 3
disallowed_tools: Bash
---
hi
```

이 파일을 `.claude/agents/rev.md`로 두고 실행한다.

```bash
claude --debug-file dbg.log -p "say ok" </dev/null
grep -i 'does not recognize' dbg.log
```

출력(원문):

```text
[WARN] Agent file /tmp/claude-0/t/.claude/agents/rev.md has frontmatter keys Claude Code does not recognize or apply: "max_turns" (did you mean "maxTurns"?), "disallowed_tools" (did you mean "disallowedTools"?)
```

`-p`의 응답은 평소처럼 `ok`였다. 즉 **실행 결과만 봐서는 틀린 줄 모른다.**

## 판별법: 원인이 둘이다

서브에이전트가 기대대로 동작하지 않을 때, 로그에 남는 문장으로 갈린다.

| 상황 | 로그 | 에이전트 목록 |
|---|---|---|
| 필드 이름 오타 | `[WARN] ... frontmatter keys Claude Code does not recognize or apply: "max_turns" (did you mean "maxTurns"?)` | 로드됨, 해당 필드만 무시 |
| `description` 누락 | `[ERROR] Agent file ...: Missing required "description" field in frontmatter` | 로드 안 됨 |

두 번째는 같은 디렉터리에 `description`이 없는 파일(`name`만 있음)을 같이 두고 확인했다.

```text
[ERROR] Agent file .../nodesc.md: Missing required "description" field in frontmatter
[DEBUG] Failed to parse agent from .../nodesc.md: Missing required "description" field in frontmatter
```

camelCase로 고친 `good.md`(`maxTurns: 3`, `disallowedTools: Bash`)에는 경고가 없었다. 같은 실행에서 `does not recognize` 줄은 `rev.md` 하나뿐이었다.

> 문서에는 `name`이 없거나 YAML이 깨졌거나 `name`에 `:`가 들어가거나 `-`로 시작하는 파일도 건너뛴다고 나와 있다. 이 셋은 직접 돌려보지 않았다.
{: .prompt-warning }

## 정리

- `claude --debug-file <경로>`로 로그를 남기고 `grep -i 'does not recognize'`.
- 필드 이름은 문서 표와 글자 하나까지 같아야 한다. 경고의 `did you mean`이 맞는 이름을 알려 준다.
- 서브에이전트가 무엇인지, 스킬과 뭐가 다른지는 [스킬·서브에이전트·플러그인, 뭐가 다른가]({% post_url 2026-10-26-skill-subagent-plugin %})에서 다뤘다.
