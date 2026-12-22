---
title: "Jekyll 글이 빌드 경고 없이 사이트에서 빠질 때: _posts 파일명이 YYYY-MM-DD-제목 형식이 아니라서"
description: "_posts에 넣은 글이 에러도 경고도 없이 목록에서 사라질 때, 날짜 뒤 구분자를 밑줄로 쓰거나 제목을 빼먹은 파일명이 원인인지 site.posts로 가려내는 법을 Jekyll 4.4.1 실험으로 정리한다."
date: 2026-12-22 09:00:00 +0900
categories: [블로그, 운영]
tags: [jekyll, 파일이름]
---

`_posts`에 글을 넣었는데 사이트에 안 보이고, 빌드 로그에도 에러나 경고가 없다면 **파일명이 `YYYY-MM-DD-제목.확장자` 형식이 아닌지** 먼저 본다. 형식이 틀린 파일은 Jekyll이 글로 인식하지 않고 조용히 넘어간다. 아래는 Jekyll 4.4.1(Ruby 3.3.6)에서 파일명만 바꿔 가며 직접 빌드한 결과다.

공식 문서의 규칙은 이렇다. 출처: [Jekyll — Posts](https://jekyllrb.com/docs/posts/)

> Where `YEAR` is a four-digit number, `MONTH` and `DAY` are both two-digit numbers, and `MARKUP` is the file extension representing the format used in the file.

## 실험: 파일명 9개를 한 번에 빌드

내용은 모두 같은 최소 글(`title`만 있는 front matter)이고 파일명만 다르다. 사이트에는 글 목록을 찍는 페이지를 하나 두었다.

{% raw %}
```liquid
---
---
{% for p in site.posts %}{{ p.date | date: "%Y-%m-%d" }} | {{ p.name }} | {{ p.url }}
{% endfor %}count={{ site.posts | size }}
```
{% endraw %}

`jekyll build --verbose`로 빌드했을 때 이 파일들에 대한 경고·에러 출력은 **없었고**(`warn` 포함 줄 0개, 종료 코드 0), 결과는 이랬다.

| 파일명 | `site.posts`에 들어감? | 비고 |
|---|---|---|
| `2026-12-22-ok.md` | O | 기준 |
| `2026-12-22-mark.markdown` | O | 확장자 `.markdown`도 됨 |
| `2026-12-22-상한글.md` | O | URL은 `/2026/12/22/%EC%83%81%ED%95%9C%EA%B8%80.html` |
| `2026-12-2-short-day.md` | O | 날짜는 2026-12-02, URL은 `/2026/12/02/short-day.html` |
| `26-12-22-two-digit-year.md` | O | 날짜가 2026-12-22로 읽힘. 문서 규칙(네 자리 연도)과 다른데 통과함 |
| `2026-12-22-ext.txt` | O | `.txt`인데 글로 잡히고 `/2026/12/22/ext.txt`로 그대로 나감 |
| `2026-12-22_underscore.md` | **X** | 날짜 뒤가 `-`가 아니라 `_` |
| `20261222-nodash.md` | **X** | 날짜에 하이픈이 없음 |
| `2026-12-22.md` | **X** | 제목 부분이 없음 |

글로 잡힌 6개의 `count=6`을 확인했고, 빠진 3개는 `_site`에도 어떤 형태로도 나오지 않았다. 목록에서 사라지는 증상은 그 3개다.

## 왜 헷갈리나: 빠진 쪽만 조용하고, 통과한 쪽은 너그럽다

- 날짜 형식이 아예 틀린 파일(밑줄·하이픈 없음·제목 없음)은 **글이 아닌 파일로 취급되어 그냥 무시**된다. 에러도 경고도 없다.
- 반대로 규칙을 어겼는데도 통과하는 파일이 있다. 위 표처럼 두 자리 연도와 한 자리 일은 받아주고, `.txt`도 `_posts` 안이라 글이 된다. "이 정도는 되니 괜찮겠지" 하고 넘어가다 `_` 같은 것에서 걸린다.

## 판별법

같은 "글이 안 보임"이라도 원인이 다르다. 빌드를 돌려 이렇게 가른다.

1. **날짜가 아예 유효하지 않으면 빌드가 실패한다.** `2026-13-45-badmonth.md`를 넣고 빌드하면 종료 코드가 0이 아니고 이 문구가 나온다.

   ```
   Error: could not read file .../_posts/2026-13-45-badmonth.md: Invalid date '2026-13-45': Document '_posts/2026-13-45-badmonth.md' does not have a valid date in the filename.
   ```

   이 경우는 원인이 로그에 그대로 적히므로 어렵지 않다.
2. **로그가 조용한데 글이 없다** → 위 세 가지 파일명 오류이거나, 미래 날짜일 수 있다. 미래 날짜는 [Jekyll 글이 빌드는 되는데 사이트에 없을 때: Skipping ... has a future date]({% post_url 2026-10-30-jekyll-future-date-skipped %})처럼 `Skipping` 줄이 남는다. **그런 줄이 없으면 파일명**이다.
3. 확인은 `ls _posts | grep -v -E '^[0-9]{4}-[0-9]{2}-[0-9]{2}-.+\.'` 한 줄이면 된다. 아무것도 안 나오면 형식은 맞다. 이 블로그 `_posts` 전체(160개)에 돌리면 출력이 비어야 한다.

> 엄격한 검사가 필요하면 위 정규식을 `-E`의 `{4}`·`{2}`까지 지키도록 쓰는 쪽이 안전하다. Jekyll이 받아주는 범위(두 자리 연도, 한 자리 일, `.txt`)는 문서에 보장된 동작이 아니라 이번 버전에서 관찰한 결과일 뿐이다.
{: .prompt-info }

## 정리

- 글이 사라졌는데 로그가 조용하면 `Skipping` 유무로 미래 날짜와 파일명 오류를 가른다.
- 파일명은 `YYYY-MM-DD-제목.확장자`. 날짜 뒤는 하이픈, 제목은 필수.
- 실험 환경: Jekyll 4.4.1, Ruby 3.3.6, Linux. 다른 버전에서는 달라질 수 있다.
