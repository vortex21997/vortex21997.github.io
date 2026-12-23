---
title: "Actions의 if가 조건과 상관없이 항상 실행될 때: ${{ }} 바깥에 글자가 붙어 있는지 보기"
description: "if: ${{ env.MODE }} == 'dev' 처럼 ${{ }} 뒤에 글자를 붙이면 조건이 문자열이 되어 늘 참이 된다. actionlint의 if-cond 경고로 가려내고 고치는 법."
date: 2026-12-23 09:00:00 +0900
categories: [자동화, 워크플로]
tags: [github-actions, actionlint, if-cond]
---

`if:`를 걸어 둔 스텝이 조건이 거짓인데도 실행된다면, 먼저 `${{ }}` **바깥에 글자가 붙어 있는지** 본다. `if: ${{ env.MODE }} == 'dev'`는 비교가 아니라 문자열이라서 항상 참이다. 조건 전체를 `${{ }}` 안에 넣거나, `${{ }}` 없이 식만 쓰면 된다.

> 2026-12 기준. actionlint 1.7.12로 확인했다. **Actions 러너에서 실제로 돌려 본 것은 아니다.** 아래 동작은 actionlint의 판정과 공식 문서에 근거한다.
{: .prompt-info }

## 증상

`MODE`는 `prod`인데 `dev`일 때만 돌아야 할 스텝이 실행된다. 워크플로는 문법 오류 없이 저장되고 Actions 화면에도 에러가 없다.

```yaml
env:
  MODE: prod
jobs:
  j:
    runs-on: ubuntu-latest
    steps:
      - name: wrong
        if: ${{ env.MODE }} == 'dev'
        run: echo wrong-ran
      - name: right
        if: env.MODE == 'dev'
        run: echo right-ran
```

## 판별: actionlint가 알려 준다

[actionlint](https://github.com/rhysd/actionlint)로 위 파일을 검사하면 첫 스텝에만 경고가 뜬다.

```text
.github/workflows/a.yml:10:13: if: condition "${{ env.MODE }} == 'dev'" is always evaluated to true because extra characters are around ${{ }} [if-cond]
   |
10 |         if: ${{ env.MODE }} == 'dev'
   |             ^~~
```

종료 코드는 1이다. 이 메시지(`always evaluated to true because extra characters are around ${{ }}`)가 그대로 검색어가 된다. 경고가 없고 종료 코드 0이면 이 원인이 아니다.

수동으로 가려내는 기준은 하나다. **`if:` 값이 `${{`로 시작하고 `}}`로 끝나지 않으면** 의심한다.

## 왜 그런가

[공식 문서](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)는 `if`에서 `${{ }}`를 생략할 수 있다고 한다. `if` 값을 자동으로 식으로 평가하기 때문이다. 다만 `${{ }}`를 쓰는 순간 그 바깥에 다른 글자가 있으면 값은 식이 아닌 문자열 조각의 연결로 취급된다. 조건에서 거짓으로 취급되는 값은 [식 문서](https://docs.github.com/en/actions/reference/workflows-and-actions/expressions)에 `false`, `0`, `-0`, `""`, `''`, `null`로 나열돼 있고 그 밖은 참이다. `prod == 'dev'` 같은 비어 있지 않은 문자열은 참이 된다. (이 연결 과정은 문서에 문장으로 적혀 있지 않고, actionlint의 판정과 위 목록에서 추론한 것이다.)

## 고치는 법

두 형태 모두 actionlint 검사를 통과했다(종료 코드 0).

```yaml
if: env.MODE == 'dev'           # ${{ }} 생략
if: ${{ env.MODE == 'dev' }}    # 전체를 안에
```

## 곁가지: 부정(`!`)으로 시작할 때

문서는 식이 `!`로 시작하면 YAML 예약 표기라 `${{ }}`를 쓰거나 따옴표·괄호로 감싸라고 한다. 공백을 두고 `if: ! startsWith(...)`로 쓰면 어떻게 될까? actionlint는 이것도 통과시켰다(종료 코드 0). 그런데 PyYAML 6.0.3으로 읽으면 이렇게 나온다.

```text
"startsWith(github.ref, 'refs/tags/')"
```

`!`가 사라지고 조건이 반대가 된 값이다. `!` 뒤에 공백이 없으면(`!contains(a, b)`) 대신 `ConstructorError: could not determine a constructor for the tag '!contains(a,'`가 난다. GitHub의 파서가 이 입력을 어떻게 읽는지는 확인하지 못했으므로, 부정 조건은 문서 예시대로 `if: ${{ ! startsWith(github.ref, 'refs/tags/') }}`로 쓰는 게 안전하다.

## 예방

워크플로를 푸시하기 전에 `actionlint`를 돌린다. 이 규칙(`if-cond`)은 기본으로 켜져 있다.
