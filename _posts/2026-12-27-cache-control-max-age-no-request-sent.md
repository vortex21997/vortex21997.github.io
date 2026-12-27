---
title: "서버 파일을 고쳤는데 브라우저가 옛날 파일을 쓸 때: Cache-Control max-age 안에서는 요청이 서버까지 가지 않는다"
description: "Cache-Control: max-age=60이 붙은 응답은 60초 동안 브라우저가 서버에 묻지도 않는다. Chromium으로 같은 주소를 세 번 불러 서버가 받은 요청 수를 세어, max-age만 1번이고 나머지는 3번이었음을 확인했다."
date: 2026-12-27 20:00:00 +0900
categories: [전산학, 네트워크]
tags: [http-캐시, cache-control, max-age]
---

**결론부터.** 응답에 `Cache-Control: max-age=60`이 있으면 브라우저는 그 응답을 받은 뒤 60초 동안 **서버에 요청을 보내지 않고** 저장해 둔 사본을 쓴다. 그래서 서버의 파일을 고쳐도 그 시간 안에는 바뀐 내용이 오지 않는다. 서버 로그에 요청이 찍히지 않으면 서버 문제가 아니라 이 상황이다. 아래는 로컬 서버가 받은 요청 수를 직접 센 결과다.

> 환경: Linux 6.18, 4코어 샌드박스, Python 3.13.18 `http.server`, Playwright가 띄운 headless Chromium. 2026-12 기준. 브라우저 버전과 실행 방식(Playwright의 기본 설정 포함)에 따라 캐시 동작이 다를 수 있어 일반화하지 않는다.
{: .prompt-info }

## 실험

서버는 `/maxage`(`Cache-Control: max-age=60`), `/nostore`(`Cache-Control: no-store`), `/none`(헤더 없음)을 내려주고, 경로마다 받은 요청 수를 센다. 페이지에서 `fetch()`로 각 주소를 연달아 세 번 부른 뒤, 서버의 카운터를 읽었다.

```text
/maxage  fetch 상태 200,200,200   서버가 받은 수 {'/maxage': 1}
/nostore fetch 상태 200,200,200   서버가 받은 수 {'/maxage': 1, '/nostore': 3}
```

세 번 모두 JS에서는 `200`으로 보이지만, 서버는 `/maxage` 요청을 **한 번**만 받았다. 나머지 두 번은 브라우저가 자기 캐시에서 답했다. `no-store`는 세 번 모두 서버까지 갔다. 헤더 없는 `/none`을 페이지 이동(`goto`)으로 두 번 연 것도 서버에 두 번 찍혔다(휴리스틱 캐시에 쓸 `Last-Modified`가 없는 응답이다).

## 판별법

"고쳤는데 안 바뀐다"의 원인은 둘로 갈린다.

| 확인 | 서버 로그에 요청이 | 원인 |
|---|---|---|
| 개발자도구 Network의 Size 열이 `(memory cache)`/`(disk cache)` | 안 찍힘 | `max-age`가 아직 남아 있다. 브라우저가 서버에 묻지 않았다 |
| Status가 `304`, Size가 몇십 바이트 | 찍힘 | 서버에 물어봤고 "안 바뀌었다"는 답을 받았다([If-Modified-Since 글](/posts/http-304-if-modified-since-same-second/)) |

첫 줄이면 서버나 배포를 의심할 필요가 없다. 응답 헤더의 `Cache-Control: max-age=`를 확인하고, 급하면 파일 이름이나 쿼리(`app.css?v=2`)를 바꿔 다른 주소로 만든다. 같은 주소는 `max-age`가 끝나야 다시 묻는다.

## 관찰하지 못한 것

`Cache-Control: no-cache`는 "저장하지 말라"가 아니라 "쓰기 전에 서버에 확인하라"는 뜻이다([RFC 9111 5.2.2.4](https://www.rfc-editor.org/rfc/rfc9111#section-5.2.2.4)). 이번 환경에서는 `/nocache`도 세 번 서버에 갔지만 요청에 `If-None-Match`가 실리는 것은 **확인하지 못했다**(Playwright의 실행 방식 영향인지 가리지 못했다). 그래서 `no-cache`가 304로 이어지는 과정은 위 표의 근거로 쓰지 않았다.

## 근거

- `max-age`: [RFC 9111 5.2.2.1](https://www.rfc-editor.org/rfc/rfc9111#section-5.2.2.1) — 응답이 만들어진 뒤 이 초 동안은 신선(fresh)한 것으로 본다.
- `no-store`: [RFC 9111 5.2.2.5](https://www.rfc-editor.org/rfc/rfc9111#section-5.2.2.5)
- 요청 수 측정: 위 서버와 Playwright `fetch()` 3회, 직접 실행한 출력.
