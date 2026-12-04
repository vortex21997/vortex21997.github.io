---
title: "description을 길게 썼는데 글 목록에서는 두 줄에서 잘릴 때: 글자 수가 아니라 폭이 정한다"
description: "Chirpy 목록은 description을 2줄로 자른다. 글 106편을 브라우저로 재 보니 잘리는 기준은 글자 수가 아니었고, 폰 폭(390px)에서는 105편이 잘렸다. 핵심은 앞쪽 50자에 넣는 것."
date: 2026-12-04 09:00:00 +0900
categories: [AI 에이전트, 활용 기록]
tags: [chirpy, description, line-clamp]
---

결론부터. Chirpy 7.6.0의 글 목록은 `description`을 **2줄까지만** 보여주고 나머지는 `…`로 자른다. 어디서 잘리는지는 글자 수가 아니라 **카드 폭과 글자 종류(한글은 넓고 영문·기호는 좁다)**가 정한다. 이 블로그 글 106편을 Chromium에서 실제로 렌더링해 세어 보니, 데스크톱 폭에서는 41편, 폰 폭에서는 105편이 잘렸다. 그래서 "몇 자 이내"보다 **증상과 해결이 앞쪽 50자 안에 들어가게** 쓰는 편이 안전하다.

이 글은 Claude Code로 이 저장소를 빌드하고 Playwright로 직접 재 본 기록이다. 확인한 것과 소스에서 읽은 것을 나눠 적는다.

> 확인 환경: Chirpy v7.6.0, Chromium(Playwright 1.63.0), 2026-12 기준.
{: .prompt-info }

## 소스에서 읽은 것: 어디서 자르나

목록 카드는 gem의 `_includes/post-summary.html`로 요약을 만든다. `description`이 있으면 그대로 쓰고, 없을 때만 본문을 200자로 `truncate`한다.

```text
{% raw %}{%- if post.description and include.full_text != true -%}
  {{- post.description -}}
{%- else -%}
  ... {%- assign max_length = include.max_length | default: 200 -%}{% endraw %}
```

(위 코드는 Liquid 원문을 보이려고 text 블록으로 옮겨 적은 것이다.) 즉 `description`이 있으면 **글자 수로는 자르지 않는다.** 대신 CSS가 자른다. `_sass/abstracts/_placeholders.scss`:

```css
%text-clip {
  display: -webkit-box;
  overflow: hidden;
  text-overflow: ellipsis;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
}
```

`_sass/pages/_home.scss`가 목록 카드의 요약 `p`에 이걸 `@extend`한다. 줄 수로 자르는 방식은 [MDN의 line-clamp 문서](https://developer.mozilla.org/en-US/docs/Web/CSS/line-clamp)에 설명돼 있다. 줄 수가 기준이니, 한 줄에 몇 글자가 들어가는지가 곧 한도다.

참고로 검색 결과(`_search.scss`)는 3줄, 글 상세의 관련 글 카드(`_post.scss`)는 2줄이다. 이 둘은 소스에서 `line-clamp` 값만 읽었고 렌더링은 재지 않았다.

## 직접 잰 것: 106편 중 몇 편이 잘리나

`JEKYLL_ENV=production bundle exec jekyll build`로 만든 `_site`를 `python3 -m http.server`로 띄우고, Playwright로 목록 11쪽을 돌며 요약 `p`가 잘렸는지(`scrollHeight > clientHeight`) 확인했다.

```js
const r = await p.$$eval('#post-list .card-text.content p',
  els => els.map(e => ({len: e.textContent.trim().length,
                        c: e.scrollHeight > e.clientHeight + 1})));
```

| 뷰포트 폭 | 전체 | 잘림 | 안 잘린 것 중 최장 | 잘린 것 중 최단 |
|---|---|---|---|---|
| 1280px | 106 | 41 | 125자 | 70자 |
| 390px | 106 | 105 | 53자 | 58자 |

(1280px에서 요약 문단의 `clientWidth`는 346px이었다. 사이드바·여백을 뺀 카드 안쪽 폭이라 화면 폭보다 훨씬 좁다. 폰 쪽 `clientWidth`는 재지 않았다.)

여기서 눈에 띄는 건 1280px 행이다. **125자짜리는 안 잘렸는데 70자짜리는 잘렸다.** 둘을 열어 보면 이유가 보인다.

- 안 잘린 125자: 한글 53자 + 영문·기호 72자 (`.env를 .gitignore에 적었는데도 …`)
- 잘린 70자: 한글 39자 + 영문·기호 31자 (`블로그 개설부터 테마 세팅, … AI 에이전트(Claude Code)에게 …`)

줄바꿈은 글꼴 폭과 단어 끊김(공백에서 줄이 바뀜)에도 좌우된다. 한글 비율 평균은 안 잘린 글 0.54, 잘린 글 0.47로, 이 표본에서는 한글이 많다고 더 잘리지도 않았다. 원인을 하나로 못 박을 수는 없고, **글자 수 기준은 쓸 수 없다**는 것만 확실하다.

## 어디까지 보이나: 첫 카드로 재 보기

첫 카드의 `description`(70자)을 글자 단위 `Range`로 훑어 2줄 안에 들어오는 글자를 세 봤다. 1280px에서 62자까지 보였다.

```text
블로그 개설부터 테마 세팅, 깃허브 프로필까지 전부 AI 에이전트(Claude Code)에게 맡겨 만든 과정과 
```

이 한 카드의 값이라 일반화하지는 않는다. 폰 폭의 최장 안 잘린 요약이 53자였다는 표의 값과 같이 보면, **앞쪽 50자 안팎이 어느 화면에서든 보이는 구간**이라는 정도만 말할 수 있다.

## 그래서 description을 이렇게 쓴다

- **무엇이 막혔는지(증상)를 맨 앞에 둔다.** 해결 방법과 부연은 뒤에 둔다. 잘려도 증상은 남는다.
- 에러 메시지 원문을 description에 넣을 때도 앞쪽에 둔다. 검색 결과의 스니펫과 목록 카드가 같은 문장이다.
- 길게 쓴다고 손해는 아니다. 메타 설명(`<meta name="description">`)에는 전체가 들어가고, 잘리는 건 목록 표시뿐이다. 다만 뒷부분은 목록에서 보이지 않는다고 가정한다.
- `description`을 아예 빼면 본문 앞 200자가 들어간다. 이건 [태그 점검 글](/posts/tag-count-grep-counts-code-block/)처럼 front matter를 점검할 때 같이 보면 좋은 항목이다.

## 이 글에서 확인하지 못한 것

- 구글·네이버 등 검색 결과가 `description`을 몇 자까지 보여주는지는 재지 않았다. 검색엔진이 쓰는 문장은 엔진이 정하고, 이 글의 수치는 **블로그 자체 목록 화면**에만 해당한다.
- 글꼴이 다른 환경(사용자 OS에 따라 폴백 글꼴이 달라질 수 있다)에서의 줄바꿈 위치는 재지 않았다. Chromium 한 대의 결과다.
