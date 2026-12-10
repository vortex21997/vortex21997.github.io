---
title: "Gemini CLI에서 .geminiignore에 적은 파일을 셸 도구는 읽을 수 있나: 소스로 본 적용 범위"
description: ".geminiignore는 read_file·list_directory·glob·grep_search·read_many_files에 걸리지만, run_shell_command 구현에는 이 필터가 없다. Gemini CLI 0.73.0 번들을 직접 읽어 확인했다."
date: 2026-12-10 09:00:00 +0900
categories: [AI 에이전트, 다른 도구]
tags: [gemini-cli, geminiignore, settings-json]
---

`.geminiignore`에 `apikeys.txt`를 적어 두면 Gemini CLI가 그 파일을 못 읽을까? **파일을 다루는 전용 도구(`read_file` 등)에는 걸리지만, 셸 도구(`run_shell_command`) 구현에는 이 필터가 보이지 않는다.** 즉 비밀 파일을 가리는 장치로 이 파일만 믿으면 안 된다. 아래는 2026-12 기준 공식 문서와 `@google/gemini-cli` 0.73.0 번들 소스를 읽은 결과다.

> **확인 방법을 구분한다.** 이 글의 동작은 **문서와 소스 코드를 읽어서** 얻은 것이다. 모델에 실제로 시켜 보지는 않았다(API 키 없이 설치만 했다). 셸 도구가 필터를 안 거친다는 것은 "그 클래스 구간에 관련 호출이 없다"는 소스 검색 결과다.
{: .prompt-warning }

## 문서가 말하는 것

[공식 문서(gemini-ignore.md)](https://github.com/google-gemini/gemini-cli/blob/main/docs/cli/gemini-ignore.md)의 요지:

- 프로젝트 루트에 `.geminiignore`를 만들고 `.gitignore`와 비슷한 문법(`*`, `?`, `[]`, 끝의 `/`, 앞의 `/`, `!`)으로 적는다.
- 제외된 경로는 **이 기능을 지원하는 도구에서만** 숨겨진다. 다른 서비스(Git 등)에는 그대로 보인다.
- 지원하는 도구로 문서가 드는 예는 `@` 명령(파일 첨부) 하나뿐이다.
- 바꾼 뒤에는 세션을 다시 시작해야 한다.

"지원하는 도구"가 어디까지인지는 문서에 목록이 없다. 그래서 소스를 봤다.

## 소스에서 본 것 (0.73.0)

```bash
npm i @google/gemini-cli
./node_modules/.bin/gemini --version
# 0.73.0
grep -n "respectGeminiIgnore" node_modules/@google/gemini-cli/bundle/*.js
```

`respectGeminiIgnore`를 읽어 필터를 거는 도구 클래스는 이랬다.

| 도구 이름 | 클래스 | 필터 |
|---|---|---|
| `list_directory` | `LSToolInvocation` | 있음 |
| `glob` | `GlobToolInvocation` | 있음 |
| `read_many_files` | `ReadManyFilesToolInvocation` | 있음 |
| `grep_search` | `GrepToolInvocation` | `filterFiles()` 호출 |
| `read_file` | `ReadFileTool` | 있음 (검증 단계에서 거부) |
| `run_shell_command` | `ShellToolInvocation` | **해당 구간에 호출 없음** |

`read_file`이 거부할 때 내는 메시지는 소스에 이렇게 박혀 있다.

```text
File path '<절대경로>' is ignored by configured ignore patterns.
```

이 문자열이 보이면 `.geminiignore`(또는 `.gitignore`)에 걸린 것이다.

## 셸은 어떻게 되나

`ShellToolInvocation` 정의부터 다음 클래스 전까지(약 6,400줄)에서 `geminiignore`, `FileService`, `shouldIgnore`를 검색했지만 나오는 게 없었다. 모델이 `cat apikeys.txt`를 셸 도구로 실행하면 이 필터는 개입하지 않는 구조로 읽힌다. 막는 것은 `.geminiignore`가 아니라 셸 명령 승인 절차와 샌드박스다.

예외가 하나 있다. `getSandboxForbiddenPaths()`가 `respectGeminiIgnore: true`로 무시 경로 목록을 뽑아 샌드박스의 접근 금지 경로로 쓴다. **샌드박스를 켰을 때**는 `.geminiignore` 항목이 셸에서도 막히는 쪽으로 이어질 수 있다는 뜻이다. 다만 이 경로가 실제로 어떻게 적용되는지는 돌려 보지 않았다.

## 설정으로 끄고 켜기

설정 스키마(`context.fileFiltering`)에는 이렇게 있다. 기본값은 둘 다 `true`, 바꾸면 재시작이 필요하다.

```json
{
  "context": {
    "fileFiltering": {
      "respectGitIgnore": true,
      "respectGeminiIgnore": true
    }
  }
}
```

## 정리

- 파일 읽기·검색·목록 도구에서 숨기는 용도로는 `.geminiignore`가 맞다.
- 비밀 파일을 **지키는** 용도로는 부족하다. 비밀은 작업 폴더 밖에 두거나, 셸 승인과 샌드박스를 함께 쓴다.
- 이 소스 분석은 0.73.0 기준이다. 버전이 오르면 표가 달라질 수 있으니 `grep`으로 다시 확인한다.

같은 도구의 컨텍스트 파일 이야기는 [Gemini CLI가 AGENTS.md를 안 읽을 때]({% post_url 2026-11-12-gemini-cli-agents-md-context-filename %})에 있다.
