---
title: "CLAUDE.md에 @파일을 적었는데 내용이 안 들어올 때: 백틱 안과 공백 경로는 import되지 않는다"
description: "CLAUDE.md의 @경로가 조용히 무시되는 두 경우를 claude -p로 직접 확인했다. 백틱·코드블록 안의 @는 import가 아니고, 공백이 든 경로는 역슬래시로 이스케이프해야 한다."
date: 2026-12-21 09:00:00 +0900
categories: [AI 에이전트, Claude Code]
tags: [claude-md, import]
---

`CLAUDE.md`에 `@docs/rules.md`라고 적었는데 Claude가 그 파일 내용을 모를 때, 원인은 대부분 둘 중 하나다. **@ 표기가 백틱이나 코드블록 안에 있거나, 경로에 공백이 있는데 이스케이프하지 않았거나.** 둘 다 오류 메시지 없이 그냥 로드되지 않는다.

> 2026-12 기준, Claude Code 2.1.353에서 확인했다. 동작은 [공식 문서의 Import additional files](https://code.claude.com/docs/en/memory)를 근거로 하고, 아래 출력은 직접 돌린 결과다.
{: .prompt-info }

## 문서가 말하는 규칙

[메모리 문서](https://code.claude.com/docs/en/memory)에서 읽은 내용이다.

- `@path/to/import` 문법으로 다른 파일을 가져온다. 상대 경로는 작업 디렉터리가 아니라 **import를 적은 파일 기준**이다.
- "Import parsing skips Markdown code spans and fenced code blocks." — 백틱과 코드블록 안은 건너뛴다.
- 공백이 든 경로는 공백마다 역슬래시를 붙인다. 따옴표로 감싼 경로는 "isn't imported at all"이다.

## 직접 돌려 본 것

빈 git 저장소에 파일 네 개를 만들고, 각 파일에 고유 문자열을 넣었다. `CLAUDE.md`에서 서로 다른 방식으로 가리킨 뒤, 어떤 값이 컨텍스트에 들어왔는지 물었다.

```bash
echo "코드명: ALPHA-1111" > a.md
echo "코드명: BETA-2222"  > b.md
echo "코드명: GAMMA-3333" > "my notes.md"
```

```markdown
- 백틱 밖: @a.md
- 백틱 안: `@b.md`
- 공백 경로: @my notes.md
```

```bash
claude -p "시스템 컨텍스트에 있는 모든 '코드명:' 값을 한 줄씩 그대로 나열해. 없으면 '없음'. 도구는 쓰지 마." --allowedTools "" < /dev/null
```

출력:

```
코드명: ALPHA-1111
```

`a.md`만 들어왔다. 백틱 안의 `b.md`와 공백이 든 `my notes.md`는 없다. 오류도 경고도 없었다.

이어서 이스케이프, 따옴표, 코드블록 세 가지를 같은 방식으로 시험했다.

````markdown
- 이스케이프: @d\ e.md
- 따옴표: @"q r.md"
- 코드블록:
```
@b.md
```
````

출력:

```
코드명: DELTA-4444
```

| 표기 | 로드됨 |
|---|---|
| `@a.md` | O |
| `` `@b.md` `` | X |
| `@my notes.md` | X |
| `@d\ e.md` | O |
| `@"q r.md"` | X |
| 코드블록 안 `@b.md` | X |

## 판별법

"안 들어왔다"가 위 두 원인 중 무엇인지 가르는 기준이다.

1. 그 줄을 백틱이나 ```` ``` ```` 안에 적었나 → 일부러 적은 게 아니라면 백틱을 뺀다. 반대로 경로를 **글자 그대로** 언급만 하고 싶다면 백틱으로 감싸는 게 공식 방법이다.
2. 경로에 공백이 있나 → `@my\ notes.md`로 적거나, 파일 이름에서 공백을 없앤다.
3. 둘 다 아니면 경로를 의심한다. 상대 경로는 `CLAUDE.md`가 있는 폴더 기준이다.

> 확인 방법을 하나 두면 편하다. import한 파일에 고유 문자열을 넣고 `claude -p`로 물어보면, 로드 여부가 바로 보인다. 문서에서 읽기만 한 것(재귀 깊이 4단계 제한, 작업 디렉터리 밖 파일의 최초 승인 대화상자)은 이번에 돌려 보지 않았다.
{: .prompt-tip }
