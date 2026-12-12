---
title: "파일을 고쳤는데 서버가 304 Not Modified를 줄 때: Last-Modified는 초 단위라서 같은 초의 수정이 가려진다"
description: "If-Modified-Since로 조건부 요청을 보내면 본문 없이 304가 온다. 그런데 Last-Modified를 받은 같은 초 안에 파일을 고치면 변경됐는데도 304가 온다. 로컬 서버와 curl로 재현하고, ETag가 왜 필요한지 확인했다."
date: 2026-12-12 20:00:00 +0900
categories: [전산학, 네트워크]
tags: [http-캐시, last-modified, curl]
---

**결론부터.** `If-Modified-Since`는 `Last-Modified`와 **초 단위로** 비교한다. 서버가 `Last-Modified`를 내려준 그 초 안에 파일을 다시 고치면 시각이 같아서, 내용이 바뀌었는데도 `304 Not Modified`가 온다. 다음 초로 넘어가는 순간 `200`으로 돌아온다. 아래는 로컬에서 직접 재현한 결과다.

> 환경: Linux 6.18, 4코어 샌드박스, Python 3.13.18 `http.server`, curl 8.5.0. 2026-12 기준. 서버 구현마다 `Last-Modified` 처리가 다를 수 있어 다른 서버의 결과로 일반화하지 않는다.
{: .prompt-info }

## 정상 동작: 조건부 요청과 304

첫 요청에서 서버는 본문과 함께 `Last-Modified`를 준다.

```console
$ curl -sv http://127.0.0.1:8765/a.txt
< HTTP/1.0 200 OK
< Server: SimpleHTTP/0.6 Python/3.13.18
< Date: Sat, 12 Dec 2026 11:13:34 GMT
< Content-type: text/plain
< Content-Length: 9
< Last-Modified: Sat, 12 Dec 2026 11:13:33 GMT
hello v1
```

그 값을 `If-Modified-Since`에 실어 다시 보내면 본문 없이 304가 온다.

```console
$ curl -sv -H "If-Modified-Since: Sat, 12 Dec 2026 11:13:33 GMT" http://127.0.0.1:8765/a.txt
< HTTP/1.0 304 Not Modified
< Server: SimpleHTTP/0.6 Python/3.13.18
< Date: Sat, 12 Dec 2026 11:13:34 GMT
```

`Content-Length`도 본문도 없다. 브라우저는 "그대로 쓰라"는 뜻으로 받아들여 저장해 둔 사본을 쓴다. `curl -z "<날짜>"`는 같은 헤더를 보내는 단축 옵션이고, 같은 요청에서 `304`가 나왔다.

파일을 고친 뒤(2초 뒤) 같은 `If-Modified-Since`로 물으면 `200`과 새 본문(16바이트)이 온다. 여기까지는 기대대로다.

## 막히는 지점: 같은 초 안의 수정

HTTP 날짜(`Sat, 12 Dec 2026 11:13:48 GMT`)에는 초 아래 단위가 없다. 파일 시스템의 수정 시각은 나노초까지 있지만 헤더로 나갈 때 초로 잘린다. 그래서 이렇게 된다.

```console
$ echo "v2 content" > a.txt            # 서버가 읽은 시점
$ curl -sI http://127.0.0.1:8765/a.txt | grep -i '^last-modified'
Last-Modified: Sat, 12 Dec 2026 11:13:48 GMT
$ echo "changed!" > a.txt              # 같은 초 안에 다시 수정
$ stat -c 'mtime %y' a.txt
mtime 2026-12-12 11:13:48.029167056 +0000
$ curl -s -w '[%{http_code} %{size_download}]\n' -H "If-Modified-Since: Sat, 12 Dec 2026 11:13:48 GMT" http://127.0.0.1:8765/a.txt
[304 0]
```

내용은 `v2 content`에서 `changed!`로 바뀌었는데 `304`, 본문 0바이트다. 1.1초 뒤 `touch`로 mtime을 `11:13:49`로 넘기자 같은 요청이 `[200 9]`로 바뀌고 새 본문이 왔다.

## 판별법

| 확인 | 결과 | 뜻 |
|---|---|---|
| 응답이 `304`이고 `Content-Length`가 없다 | 정상 | 조건부 요청이 성립했다 |
| `stat`의 mtime 초와 `Last-Modified`가 **같다** | 같은 초 수정일 수 있음 | 1초 뒤 다시 요청해 `200`이 되는지 본다 |
| 1초 이상 지났는데도 `304` | 다른 원인 | 서버·프록시·CDN의 캐시를 의심한다 |

빠른 확인은 `curl -H "If-Modified-Since:"`로 헤더를 비우거나 그냥 `curl`로 조건 없이 받아 보는 것이다. 조건 헤더가 없으면 서버는 항상 `200`을 준다.

## 왜 ETag가 따로 있나

이 문제는 날짜 비교의 한계라서 날짜를 쓰는 한 피할 수 없다. 내용에서 계산한 `ETag`를 `If-None-Match`로 보내면 초 단위 제약이 없다. HTTP 명세도 `Last-Modified`를 약한 검증자로 다루고 `ETag`를 우선하게 한다. 서버가 둘 다 주면 클라이언트는 `If-None-Match`를 쓰고, 서버는 `If-None-Match`가 있을 때 `If-Modified-Since`를 무시한다. 근거는 [RFC 9110 §13.1](https://www.rfc-editor.org/rfc/rfc9110#section-13.1)이다. 이 글의 `http.server`는 `ETag`를 주지 않아서 직접 확인한 것은 `If-Modified-Since` 쪽뿐이다.

배포 스크립트가 파일을 쓰고 곧바로 다시 쓰는 구조라면 이 현상을 만날 수 있다. 정적 파일 서버가 `ETag`를 내려주는지 `curl -I`로 먼저 본다.
