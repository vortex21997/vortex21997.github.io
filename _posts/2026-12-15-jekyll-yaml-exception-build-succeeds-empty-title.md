---
title: "Jekyll 빌드가 성공(종료 코드 0)인데 글 제목이 비어 있을 때: 따옴표 없는 콜론의 YAML Exception"
description: "title: 에러: 테스트처럼 따옴표 없이 콜론을 넣으면 Jekyll은 YAML Exception을 로그에만 남기고 빌드를 성공시킨다. 글은 제목 없이, 빌드 시각 날짜로, 파일명 그대로의 URL로 배포된다. 로그에서 찾는 법과 고치는 법."
date: 2026-12-15 09:00:00 +0900
categories: [블로그, 운영]
tags: [jekyll, front-matter, yaml]
---

결론부터. front matter 값에 **따옴표 없이 `: `(콜론+공백)가 들어가면 YAML 파싱이 실패하는데, Jekyll 4.4.1은 이걸 빌드 실패로 치지 않는다.** 로그에 `Error: YAML Exception reading ...` 한 줄을 남기고 종료 코드 0으로 끝난다. 그 글은 front matter가 통째로 무시된 채 **제목 없이, 빌드한 시각의 날짜로, 날짜가 붙은 파일명 그대로의 주소**에 배포된다. 해결은 값을 큰따옴표로 감싸는 것이다.

이 저장소를 `JEKYLL_ENV=production bundle exec jekyll build`로 빌드한 기록이다. Jekyll 4.4.1, Chirpy 7.6.0, Ruby 3.3.6 기준이고, 저장소 복사본에 테스트 글 하나를 얹어 확인했다.

## 재현

```markdown
---
title: 에러: 테스트 글
description: "설명"
date: 2026-12-01 09:00:00 +0900
categories: [블로그, 운영]
tags: [yaml]
---
본문입니다.
```

`title` 값이 따옴표 없이 `에러: 테스트 글`이다. YAML은 `에러`를 키, `테스트 글`을 값으로 읽으려 하는데 이미 `title:`의 값 자리라서 문법 오류다.

## 빌드 로그와 종료 코드

```console
$ JEKYLL_ENV=production bundle exec jekyll build
             Error: YAML Exception reading .../_posts/2026-12-01-colon-test.md: (<unknown>): mapping values are not allowed in this context at line 2 column 10
                    done in 10.443 seconds.
$ echo $?
0
```

에러가 찍히는데도 `done`으로 끝나고 종료 코드는 0이다. 그래서 `build` 단계가 초록불인 채 배포된다. GitHub Actions 워크플로(`bundle exec jekyll b`)도 이 종료 코드만 보므로 같다.

## 사이트에 어떻게 나오나

결과물 `_site/`를 열어 봤다.

| 항목 | 정상 | 콜론 오류 |
|---|---|---|
| `<title>` | `에러: 테스트 글 \| AI · vortex21997` | ` \| AI · vortex21997` (글 제목 없음) |
| 글 주소 | `/posts/colon-test/` | `/posts/2026-12-01-colon-test/` (날짜 포함 파일명) |
| 게시 날짜 | front matter의 `date` | 빌드한 시각 (`2026-12-15T09:14:32+09:00`) |
| 본문 | 나옴 | 나옴 (`<p>본문입니다.</p>`) |
| `description`·`categories`·`tags` | 반영 | 전부 무시 |

홈, 아카이브, `feed.xml`, `sitemap.xml`에도 그대로 들어간다. 피드에는 이렇게 나간다.

```xml
<entry><title></title><link href="https://vortex21997.github.io/posts/2026-12-01-colon-test/" ... />
<published>2026-12-15T09:14:46+09:00</published>
```

글이 사라지는 게 아니라 **망가진 채 공개된다**는 점이 문제다. 제목이 빈 링크가 "최근 업데이트" 목록에 끼고, 날짜는 빌드할 때마다 바뀐다.

## 판별법

- 빌드 로그에서 `YAML Exception`을 찾는다. `JEKYLL_ENV=production bundle exec jekyll build 2>&1 | grep "YAML Exception"`에 한 줄이라도 나오면 front matter가 깨진 글이 있는 것이다. 로그에 파일 경로와 줄·열이 나온다.
- 이미 배포됐다면 `_site/posts/` 아래에 `YYYY-MM-DD-`로 시작하는 폴더가 있는지 본다. 이 블로그의 정상 글은 날짜 없는 슬러그 주소(`permalink: /posts/:title/`)라서 날짜가 붙은 폴더는 front matter가 읽히지 않았다는 신호다.
- 같은 증상인 `Skipping ... has a future date`와 구분된다. 그쪽은 글이 **아예 빠지고**, 이쪽은 **빠지지 않고 망가진다**. 미래 날짜 쪽은 [Jekyll 글이 빌드는 되는데 사이트에 없을 때](/posts/jekyll-future-date-skipped/)에 있다.

## 고치기

콜론, `#`, 앞쪽의 `[`·`{`·`*`·`&`가 든 값은 큰따옴표로 감싼다.

```yaml
title: "에러: 테스트 글"
```

고친 뒤 다시 빌드하면 `YAML` 로그가 0줄이고 `<title>`이 `에러: 테스트 글 | AI · vortex21997`로 나왔으며 주소도 `/posts/colon-test/`로 돌아왔다. 값 안에 큰따옴표가 있으면 `\"`로 이스케이프하거나 바깥을 작은따옴표로 감싼다.

## 근거

- Jekyll front matter: <https://jekyllrb.com/docs/front-matter/>
- YAML 1.2 스펙(블록 매핑과 `: ` 구분): <https://yaml.org/spec/1.2.2/>
- 위의 로그·종료 코드·`_site` 결과는 모두 이 저장소에서 직접 실행한 출력이다. 오류 시 front matter 필드를 어떻게 다루는지에 대한 공식 문서 설명은 찾지 못해, 동작은 4.4.1에서 관찰한 것만 적었다.
