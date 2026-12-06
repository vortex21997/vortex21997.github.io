---
title: "curl -C -가 'HTTP server doesn't seem to support byte ranges'로 실패할 때: Range와 206"
description: "이어받기가 curl (33)으로 막히는 건 서버가 Range 요청에 206이 아니라 200으로 답했기 때문이다. 로컬 서버 두 개로 200·206·416 응답과 헤더를 직접 비교했다."
date: 2026-12-06 20:00:00 +0900
categories: [전산학, 네트워크]
tags: [curl, http-range, "206-partial-content"]
---

`curl -C -`로 이어받기를 했더니 이렇게 멈췄다.

```
curl: (33) HTTP server doesn't seem to support byte ranges. Cannot resume.
```

원인은 **curl이 "400000바이트부터 주세요"(`Range`)라고 물었는데 서버가 `206 Partial Content`가 아니라 `200 OK`로 파일 전체를 주겠다고 답했기 때문**이다. 200이면 서버가 Range를 무시했다는 뜻이라, 이어 붙이면 파일이 깨진다. curl은 그래서 스스로 멈춘다. 판별 기준은 응답의 상태 줄과 `Content-Range` 헤더다.

> 환경: 샌드박스 Linux, curl 8.5.0, Python 3.13.18. 서버는 모두 `127.0.0.1`의 로컬 서버다. 다른 서버·CDN의 동작으로 일반화하지 않는다.
{: .prompt-info }

## 서버 1: Range를 무시하는 서버

파이썬 표준 라이브러리의 `http.server`(`SimpleHTTPRequestHandler`)로 1,000,000바이트 파일을 내줬다. 먼저 헤더만 본다.

```
$ curl -sI http://127.0.0.1:8099/big.bin
HTTP/1.0 200 OK
Content-type: application/octet-stream
Content-Length: 1000000
Last-Modified: Sun, 06 Dec 2026 11:13:42 GMT
```

`Accept-Ranges` 헤더가 없다. 앞 100바이트만 달라고 해 봤다(`-r 0-99`).

```
$ curl -s -D - -o part.bin -r 0-99 http://127.0.0.1:8099/big.bin
HTTP/1.0 200 OK
Content-Length: 1000000
$ ls -l part.bin
-rw-r--r-- 1 root root 1000000 ...
```

서버 로그에는 `Range: bytes=0-99`가 찍혔다. **요청은 갔지만 서버가 무시**하고 1,000,000바이트를 다 보냈다. 400000바이트까지 받은 파일로 이어받기를 해 보면 처음의 에러가 난다.

```
$ head -c 400000 big.bin > dl.bin
$ curl -sS -C - -o dl.bin http://127.0.0.1:8099/big.bin
curl: (33) HTTP server doesn't seem to support byte ranges. Cannot resume.
$ echo $?
33
$ ls -l dl.bin
-rw-r--r-- 1 root root 400000 ...
```

`dl.bin`은 400000바이트 그대로다. 내용을 건드리지 않고 멈춘 것이다.

## 서버 2: Range를 처리하는 서버

같은 파일을 `Range`를 해석하는 40줄짜리 핸들러로 내줬다(`206`/`416` 처리를 직접 짠 것이라 "실제 서버가 이렇게 한다"의 증거가 아니라 **프로토콜이 이렇게 생겼다**는 관찰용이다).

```
$ curl -s -D - -o part.bin -r 0-99 http://127.0.0.1:8098/big.bin
HTTP/1.0 206 Partial Content
Content-Range: bytes 0-99/1000000
Content-Length: 100
$ ls -l part.bin
-rw-r--r-- 1 root root 100 ...
```

이어받기도 된다.

```
$ head -c 400000 big.bin > dl.bin
$ curl -sv -C - -o dl.bin http://127.0.0.1:8098/big.bin 2>&1 | grep -E '^(> (GET|Range)|< HTTP|< Content-(Range|Length))'
> GET /big.bin HTTP/1.1
> Range: bytes=400000-
< HTTP/1.0 206 Partial Content
< Content-Range: bytes 400000-999999/1000000
< Content-Length: 600000
$ sha256sum dl.bin big.bin | cut -c1-16
a0a052d604c7a4fa
a0a052d604c7a4fa
```

`-C -`의 `-`는 "이미 있는 파일 크기에서 알아서 시작하라"는 뜻이다. curl이 400000을 계산해 `Range: bytes=400000-`을 보냈고, 서버는 나머지 600000바이트를 `206`으로 줬다. 이어 붙인 결과의 해시가 원본과 같다.

## 판별법

| 응답 | 의미 | curl -C - 결과 |
|---|---|---|
| `206 Partial Content` + `Content-Range: bytes 400000-999999/1000000` | 요청한 구간만 준다 | 이어받기 성공 |
| `200 OK` + `Content-Length`가 전체 크기 | Range를 무시했다 | `curl: (33)`로 중단 |
| `416 Range Not Satisfiable` + `Content-Range: bytes */1000000` | 범위가 파일 밖이다 | 아래 참고 |

`Content-Range`의 `/` 뒤 숫자가 전체 크기고, 앞이 이번에 보내는 구간이다. 구간 길이(`999999 - 400000 + 1 = 600000`)가 `Content-Length`와 맞는지로 응답이 자연스러운지 확인할 수 있다.

범위가 파일 크기를 넘으면 이렇게 온다(`-r 2000000-2000010`).

```
HTTP/1.0 416 Range Not Satisfiable
Content-Range: bytes */1000000
Content-Length: 0
```

이미 전부 받은 파일에 `-C -`를 다시 걸면 요청 범위가 파일 끝을 넘으므로 같은 종류의 응답을 볼 수 있다. 다만 이 경우 curl의 동작은 직접 재현하지 않았다.

`Accept-Ranges: bytes`는 서버가 "범위 요청을 받는다"고 미리 알리는 헤더다. 서버 2는 GET 응답에 이 헤더를 달았지만 서버 1은 아예 없었다. 이 헤더가 없다고 해서 반드시 Range를 거절하는 것은 아니라고 명세는 말하므로, **결정적인 건 실제 요청에 대한 응답이 206인지**다.

## 정리

- `curl (33)`은 네트워크 오류가 아니라 "이어붙이면 안 되는 응답을 받았다"는 안전장치다.
- 이어받기 가능 여부는 서버에 달렸다. 정적 파일 서버나 CDN은 보통 지원하지만, 위 서버 1처럼 지원하지 않는 서버도 있다.
- 지원하지 않으면 `-C -`를 빼고 처음부터 다시 받는 수밖에 없다.

근거: Range·206·416·`Content-Range`·`Accept-Ranges`는 [RFC 9110(HTTP Semantics)](https://www.rfc-editor.org/rfc/rfc9110.html)의 범위 요청 절에 정의되어 있다. `-C`는 [curl 매뉴얼](https://curl.se/docs/manpage.html)에 있다.

같은 curl이라도 "요청이 아예 연결되지 않는" 경우는 [Connection refused와 Timeout의 기준](/posts/connection-refused-vs-timed-out/), "응답이 중간에 끊기는" 경우는 [curl (18) transfer closed](/posts/curl-18-transfer-closed-remaining-to-read/)를 본다.
