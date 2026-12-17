---
title: "Codex config.toml에 적은 설정이 안 먹을 때: 값 오타는 에러, 키 오타는 조용히 무시된다"
description: "sandbox_mode = \"workspace-writ\"는 에러로 멈추지만 sandbox_modee나 network_acess처럼 키 이름이 틀리면 로드는 성공하고 설정만 무시된다. codex doctor로 무시된 키를 찾는 법과 직접 확인한 출력."
date: 2026-12-17 09:00:00 +0900
categories: [AI 에이전트, 다른 도구]
tags: [codex, config-toml, codex-doctor]
---

`~/.codex/config.toml`에 적은 설정이 반영되지 않는다면 **키 이름 오타**를 먼저 의심한다. 값이 틀리면 Codex가 에러로 멈추지만, 키가 틀리면 파일은 정상 로드되고 그 줄만 무시된다. 무시된 키는 `codex doctor --json`의 `startup warning`에서 이름까지 알려 준다.

> 2026-12 기준, `codex-cli 0.178.0`(npm `@openai/codex`)을 샌드박스(Ubuntu 24.04, 로그인 없음)에서 직접 돌린 결과다. 설정 파일 위치와 우선순위는 [공식 문서](https://learn.chatgpt.com/docs/config-file/config-basic)를 읽고 썼다. 문서에는 이 동작(알 수 없는 키 처리)이 나오지 않아, 아래는 모두 실행 결과 기준이다.
{: .prompt-info }

## 값이 틀리면: 에러로 멈춘다

```toml
sandbox_mode = "workspace-writ"
```

```console
$ codex exec hi
Error loading config.toml: unknown variant `workspace-writ`, expected one of `read-only`, `workspace-write`, `danger-full-access`
in `sandbox_mode`
```

`codex doctor`도 `✗ config  config could not be loaded`로 표시한다. 이 경우는 메시지가 답을 준다.

## 키가 틀리면: 에러 없이 무시된다

```toml
sandbox_modee = "read-only"
```

같은 `codex exec`가 설정 에러 없이 다음 단계로 넘어간다(내 환경에서는 로그인 단계에서 `Error: Not logged in.`으로 멈췄다). 설정이 안 먹는다는 단서가 `exec` 출력에는 없었다.

`codex doctor`에서는 config 행이 `✓`가 아니라 `⚠`로 바뀐다.

```console
$ codex doctor --no-color
Notes
   ⚠ config       config loaded
```

정상일 때(`sandbox_mode = "read-only"`)는 같은 행이 `✓ config  loaded`다. 문구도 `config loaded`와 `loaded`로 다르고 기호가 다르다는 것이 판별 기준이다.

## 어느 키인지 찾기: `--json`

사람용 출력에는 `startup warnings  1`처럼 개수만 나온다. 이름은 `--json`에 있다.

```console
$ codex doctor --json | grep '"startup warning"'
"startup warning": "Codex is ignoring 2 unrecognized configuration settings. Check for typos or deprecated settings.\n  user (/root/cxhome/config.toml): `approval_polcy` is ignored.\n  user (/root/cxhome/config.toml): `sandbox_modee` is ignored."
```

내가 시험한 세 가지 오타 모두 이 형태로 잡혔다.

| 적은 것 | 경고에 나온 이름 |
|---|---|
| `sandbox_modee = "read-only"` | `sandbox_modee` |
| `approval_polcy = "never"` | `approval_polcy` |
| `[sandbox_workspace_write]` 아래 `network_acess = true` | `sandbox_workspace_write.network_acess` |

표의 마지막처럼 **테이블 안의 키도 `테이블.키`로** 찍힌다. 바깥 테이블 이름이 맞아도 안쪽 오타는 따로 잡힌다.

## 정리: 설정이 안 먹을 때 순서

1. `codex doctor`에서 config 행의 기호를 본다. `✗`면 값 오류, `⚠`면 무시된 키가 있다는 뜻이다.
2. `⚠`면 `codex doctor --json`에서 `startup warning`을 찾아 키 이름을 맞춘다.
3. 둘 다 아니고 `✓`인데도 안 먹으면 오타가 아니라 **우선순위** 문제다. 프로젝트의 `.codex/config.toml`이 사용자 설정보다 높고, 신뢰하지 않은 프로젝트의 설정은 건너뛴다고 [문서](https://learn.chatgpt.com/docs/config-file/config-basic)에 적혀 있다. 이 부분은 문서에서 읽은 것이고 직접 확인하지 않았다.

> `CODEX_HOME`을 `/tmp` 아래로 두면 `Cannot create Codex helper binaries because CODEX_HOME resolves to ... under the system temporary directory` 경고가 매 실행마다 먼저 나온다. 실험할 때는 `/tmp` 밖(나는 `/root/cxhome`)에 두었다.
{: .prompt-tip }

이 글은 인터랙티브 TUI에서 같은 경고가 보이는지는 확인하지 못했다. 위 결과는 `exec`와 `doctor` 기준이다. 값 오류 쪽의 비슷한 사례는 [Codex에서 untrusted와 --full-auto가 invalid value로 막힐 때]({% post_url 2026-11-05-codex-untrusted-full-auto-removed %})에 있다.
