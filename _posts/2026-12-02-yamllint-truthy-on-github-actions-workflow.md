---
title: "yamllint가 워크플로의 on:에 'truthy value should be one of [false, true]'를 띄울 때"
description: "Actions 워크플로를 yamllint에 돌리면 on: 줄에 truthy 경고가 뜬다. 파일이 틀린 게 아니라 YAML 1.1 파서가 on을 true로 읽기 때문이다. PyYAML·Ruby로 직접 확인하고, 경고를 끄는 설정과 진짜 오류를 가리는 기준을 정리했다."
date: 2026-12-02 09:00:00 +0900
categories: [자동화, 워크플로]
tags: [yamllint, truthy, github-actions]
---

워크플로 파일을 `yamllint`에 돌리면 `on:` 줄에 이런 경고가 뜬다. **파일이 틀린 게 아니다.** YAML 1.1 규칙을 따르는 파서가 `on`을 문자열이 아니라 불리언 `true`로 읽기 때문에 린터가 "혼동할 수 있다"고 알려 주는 것이다. 이 블로그의 배포 워크플로(`pages-deploy.yml`)는 이 경고가 떠도 정상 배포된다.

> 2026-12 기준. 환경: yamllint 1.38.0, PyYAML 6.0.1, Ruby Psych 5.1.2.
{: .prompt-info }

## 증상: 원문

```console
$ yamllint -d '{extends: default}' .github/workflows/pages-deploy.yml
.github/workflows/pages-deploy.yml
  1:1       warning  missing document start "---"  (document-start)
  2:1       warning  truthy value should be one of [false, true]  (truthy)
  35:81     error    line too long (84 > 80 characters)  (line-length)
  57:81     error    line too long (93 > 80 characters)  (line-length)
```

같은 줄에서 `warning`(truthy)과 `error`(line-length)가 섞여 나온다. 종료 코드를 실패로 만드는 건 `error`이고, truthy는 `warning`이라 기본 설정에서는 종료 코드에 영향이 없다.

## 왜 `on`이 불리언인가

파서가 키를 어떻게 읽는지 직접 찍어 봤다.

```console
$ python3 -c "
import yaml;d=yaml.safe_load(open('.github/workflows/pages-deploy.yml'));print(list(d.keys()))"
['name', True, 'permissions', 'concurrency', 'jobs']

$ ruby -ryaml -e 'p YAML.load_file(".github/workflows/pages-deploy.yml").keys'
["name", true, "permissions", "concurrency", "jobs"]
```

`on`이 `True`/`true` 키로 바뀌어 있다. yamllint 문서는 이렇게 설명한다([truthy 규칙](https://yamllint.readthedocs.io/en/stable/rules.html)). YAML 1.2에서는 `true`/`false`만 불리언이지만, YAML 1.1에서는 `yes`·`no`·`on`·`off`도 불리언이다. 버전 지시자가 없는 문서는 이 린터가 1.1로 보고 경고한다.

같은 규칙이 다른 값에도 걸린다.

```console
$ python3 -c "
import yaml
print(yaml.safe_load('on: 1\noff: 2\nyes: 3\nno: 4\ny: 5\n\"on\": 6\n'))
print(yaml.safe_load('node: [18, 20]\nv: 3.10\nn: no'))"
{True: 3, False: 4, 'y': 5, 'on': 6}
{'node': [18, 20], 'v': 3.1, 'n': False}
```

- `on: 1`과 `yes: 3`은 둘 다 `True` 키라 **뒤의 값이 앞을 덮어썼다**(`True: 3`). `off`/`no`도 같다.
- 따옴표를 친 `"on"`은 문자열 `'on'`으로 남는다.
- 부수 효과로, 따옴표 없는 `3.10`은 숫자 `3.1`이 된다. 버전 행렬(`python-version: [3.9, 3.10]`)에 쓰면 문자열 `"3.10"`이 아니라 `3.1`이 되니 따옴표를 쳐야 한다.

Ruby(Psych)도 `n: no`를 `false`로 읽는다.

## 판별: 경고인가, 진짜 오류인가

| 보이는 것 | 의미 |
|---|---|
| `2:1 warning ... (truthy)`가 `on:` 줄 하나 | 이 글의 경우. 무시하거나 설정으로 끈다 |
| truthy가 `on:`이 아닌 **값**(`fail-fast: no`, `enabled: yes`)에 뜸 | 파서마다 해석이 갈리는 값. `true`/`false`로 고친다 |
| `error ... (syntax)` | 들여쓰기·따옴표 오류. 워크플로도 실행 전에 거부된다 |
| `error ... (line-length)` | 스타일 문제. 동작과 무관 |

GitHub 쪽 증거: 이 워크플로의 최신 실행은 `event=push`, `conclusion=success`다. `on:`을 그대로 쓴 채로 push 트리거가 정상 작동하고 있다. GitHub가 `on` 키를 올바르게 인식한다는 뜻이다. 워크플로 문법은 [공식 문서](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)에서 `on:`으로 안내한다.

## 끄는 방법

키 검사만 끈다. 값(`yes`/`no`)에 대한 검사는 남는다.

```console
$ yamllint -d '{extends: default, rules: {truthy: {check-keys: false}}}' .github/workflows/pages-deploy.yml | grep -c truthy
0
```

`.yamllint` 파일로 두면 이렇다.

```yaml
extends: default
rules:
  truthy:
    check-keys: false
  document-start: disable
  line-length: {max: 120}
```

따옴표를 쳐서 `"on":`으로 쓰는 방법도 경고를 없앤다. 다만 아래처럼 확인했듯 `"on": push`는 린터에서 경고가 나지 않는다.

```console
$ yamllint ... a.yml   # on: push
  2:1  warning  truthy value should be one of [false, true]  (truthy)
$ yamllint ... b.yml   # "on": push
(출력 없음, 종료 코드 0)
```

하지만 GitHub의 공식 예시와 모양이 달라져서 다른 사람이 읽기 불편하다. 키 검사를 끄는 쪽을 권한다.

> 이 블로그에서는 `.yamllint`를 따로 두지 않았다. 위 설정은 직접 돌려 본 결과이고, 저장소에 추가하지는 않았다.
{: .prompt-tip }
