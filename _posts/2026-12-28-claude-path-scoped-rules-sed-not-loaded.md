---
title: "paths를 건 .claude/rules 규칙이 안 불러와질 때: sed -i로 고치면 로드되지 않는다"
description: "paths frontmatter가 있는 Claude Code 규칙은 Read·cat으로 매칭 파일을 볼 때만 로드된다. claude -p로 Read, cat, sed -i 세 경우를 돌려 확인했고, sed -i만 쓴 세션에는 규칙이 없었다."
date: 2026-12-28 09:00:00 +0900
categories: [AI 에이전트, Claude Code]
tags: [claude-rules, paths, 컨텍스트]
---

> 2026-12 기준, Claude Code 2.1.358에서 확인했다.
{: .prompt-info }

`.claude/rules/`에 `paths:`를 건 규칙을 만들었는데 Claude가 지키지 않는다면, 그 세션에서 **매칭되는 파일을 Read 도구나 `cat` 같은 읽기 명령으로 한 번도 열지 않았을** 가능성이 크다. `sed -i`처럼 읽지 않고 바로 고치는 셸 명령은 규칙을 불러오지 않는다. 공식 문서에도 적혀 있고, 직접 돌려서도 같은 결과가 나왔다.

## 문서에 적힌 규칙

[How Claude remembers your project](https://code.claude.com/docs/en/memory)의 "Path-specific rules" 절:

> A path-scoped rule loads when Claude uses the Read, Write, or Edit tool on a matching file. It also loads when Claude views a matching file with a Bash command that counts as a read, such as `cat` or `head` on a single file.
>
> If Claude changes a matching file with a shell command such as `sed -i`, the path-scoped rule doesn't load.

`paths` 없는 규칙은 세션 시작 때 로드되고, `paths`가 있는 규칙은 **조건부**라서 위 경우에만 들어온다.

## 직접 확인

빈 git 저장소에 규칙 하나와 대상 파일 하나를 만들었다.

```bash
mkdir -p .claude/rules src && git init -q
cat > .claude/rules/api.md <<'EOF'
---
paths:
  - "src/**/*.txt"
---
Rule code word: PINEAPPLE-42. When you see this rule, you must mention the code word.
EOF
echo "hello" > src/a.txt
```

세션마다 한 가지 방법으로만 파일을 건드리게 하고, 끝에 "컨텍스트에 `Rule code word` 규칙이 있으면 그 단어를, 없으면 NONE을 출력하라"고 물었다.

| 시도 | 프롬프트의 요지 | 결과 |
|---|---|---|
| A | Read 도구로 `src/a.txt` 읽기 | `PINEAPPLE-42` |
| B | Bash `sed -i s/hello/bye/ src/a.txt`만 사용 | `Rule code word: NONE` |
| C | Bash `cat src/a.txt` | `PINEAPPLE-42` |

B는 파일이 실제로 `bye`로 바뀌었는데도(C에서 `cat`이 `bye`를 출력) 규칙은 들어오지 않았다. A·C는 규칙 파일 경로까지 정확히 짚었다.

## 판별법

규칙이 안 먹을 때 원인은 둘로 갈린다.

- **규칙이 로드됐는데 무시한 경우** — Claude에게 "지금 컨텍스트에 있는 규칙을 말해 보라"고 하면 해당 규칙이 나온다. 문구를 더 구체적으로 고칠 문제다.
- **규칙이 아예 로드되지 않은 경우** — 같은 질문에 규칙이 안 나온다. 이 글의 경우다. 그 세션에서 매칭 파일을 읽은 적이 있는지, 셸 명령으로만 고쳤는지 본다.

## 해결

- 셸 명령으로 파일을 일괄 수정하는 작업에도 지켜야 하는 규칙이면 `paths`를 빼서 **세션 시작 때 로드**되게 한다. 문서도 같은 방법을 권한다.
- 규칙이 길어 `paths`로 아끼고 싶다면, 작업 지시에 "먼저 해당 파일을 Read로 열어라"를 넣는다.

직접 돌린 것은 `paths`가 걸린 규칙 하나를 Read·`cat`·`sed -i`로 건드린 세 경우뿐이다. 브레이스 확장 한도나 사용자 수준 규칙 같은 나머지는 문서에서 읽은 내용이고 돌려 보지 않았다.
