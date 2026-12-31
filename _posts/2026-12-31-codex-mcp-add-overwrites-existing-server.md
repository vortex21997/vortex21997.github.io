---
title: "codex mcp add를 같은 이름으로 다시 하면 에러 없이 덮어쓴다: startup_timeout_sec와 enabled_tools가 사라진 이유"
description: "codex mcp add는 이미 있는 서버 이름이어도 'Added global MCP server'만 출력하고 [mcp_servers.이름] 표를 통째로 교체한다. 손으로 적은 옵션이 사라지는 것을 확인하고, 판별과 피하는 방법을 적었다."
date: 2026-12-31 09:00:00 +0900
categories: [AI 에이전트, 다른 도구]
tags: [codex, mcp, config-toml]
---

**결론:** `codex mcp add <이름> ...`은 그 이름의 서버가 이미 있어도 "이미 있다"는 에러를 내지 않는다. 같은 `Added global MCP server '<이름>'.`을 출력하고 `[mcp_servers.<이름>]` 표를 새 값으로 **통째로 바꾼다.** 표 안에 손으로 적어 둔 `startup_timeout_sec`, `enabled_tools` 같은 키는 함께 사라진다.

> 2026-12 기준, `codex-cli 0.180.0`에서 직접 실행한 결과다. 동작은 버전에 따라 달라질 수 있다.
{: .prompt-info }

## 재현

`config.toml`에 옵션을 손으로 붙여 둔 서버를 만든다.

```toml
# my notes
model = "gpt-x"

[mcp_servers.srv]
command = "node"
args = ["a.js"]
startup_timeout_sec = 30
enabled_tools = ["read"]
```

같은 이름으로 `add`를 한 번 더 실행한다.

```console
$ codex mcp add srv -- node b.js
Added global MCP server 'srv'.
```

결과 파일이다.

```toml
# my notes
model = "gpt-x"

[mcp_servers.srv]
command = "node"
args = ["b.js"]
```

- 맨 위 주석과 다른 최상위 키(`model`)는 그대로다.
- `srv` 표만 교체됐다. `startup_timeout_sec = 30`과 `enabled_tools = ["read"]`는 사라졌다.
- 출력은 처음 추가할 때와 똑같다. 덮어썼다는 표시가 없다.

## 같은 방식으로 일어나는 것들

| 이전 | 다시 실행 | 결과 |
|---|---|---|
| `--env TOKEN=abc --env MODE=x -- node server.js` | `-- node server.js --port 80` | `[mcp_servers.srv.env]`가 사라진다. 토큰이 빠진 서버가 된다 |
| stdio (`command`, `args`) | `--url http://localhost:9/mcp` | `command`·`args`가 없어지고 `url`만 남는다 |

`--env`를 한 번 준 서버를 인자만 바꾸려고 다시 `add`하면 환경 변수도 같이 날아간다. 서버가 인증 실패로 뜨는데 `args`는 맞아 보이는 경우, `config.toml`에서 `env` 표가 있는지 먼저 본다.

## 어떻게 판별하나

- 내가 `add`를 다시 쳤는지 기억이 안 나면 `codex mcp get <이름>`으로 현재 값을 본다. 이 명령은 `enabled`, `transport`, `command`, `args`, `cwd`, `env`만 보여 준다.
- 손으로 적은 옵션이 남아 있는지는 `get`에 안 나올 수 있으니 `config.toml`을 직접 열어 확인한다.
- 이름 규칙은 별개다. 공백이 들어간 이름은 `Error: invalid server name 'my server' (use letters, numbers, '-', '_', ':', '@', '/', '.')`로 거절된다. 덮어쓰기는 에러가 아니라 정상 경로로 처리된다.

## 피하는 법

- 손으로 옵션을 붙인 서버는 `add`로 바꾸지 말고 `config.toml`을 직접 고친다. 공식 문서도 세부 설정은 `config.toml`을 편집하라고 안내하며, 기존 서버를 교체하는 명령이나 절차는 설명하지 않는다.
- 꼭 `add`를 써야 하면 먼저 `config.toml`을 복사해 두고, 실행 뒤 diff로 사라진 키를 확인한다.
- 서버를 끄기만 하려면 `enabled = false`를 쓴다.

## 근거

- 직접 실행: 위 출력과 파일은 `CODEX_HOME`을 임시 디렉터리로 지정해 실제로 돌린 결과다. (`/tmp` 아래를 `CODEX_HOME`으로 쓰면 PATH 별칭을 못 만든다는 경고가 나오지만 `mcp` 명령은 정상 동작했다.)
- 문서에서 읽은 것: [Codex MCP 문서](https://learn.chatgpt.com/docs/extend/mcp?surface=cli) — `[mcp_servers.<server-name>]` 표 구조, `command`/`url` 필수, `args`·`env`·`cwd`·`enabled_tools`·`disabled_tools` 선택, `enabled`로 끄기.
- 문서에 "덮어쓴다"는 문장은 없었다. 덮어쓰기는 위 실행으로 확인한 동작이다.

같은 `config.toml`에서 키 오타가 조용히 무시되는 문제는 [Codex config.toml에 적은 설정이 안 먹을 때]({% post_url 2026-12-17-codex-config-toml-typo-key-ignored %})에 따로 적었다.
