---
title: "curl 응답이 깨진 글자로 나올 때: Content-Encoding: gzip과 --compressed"
description: "curl로 받은 본문이 ^_ 같은 깨진 바이트로 보이거나 'Binary output can mess up your terminal'이 뜰 때, 서버가 gzip으로 압축해 보낸 것인지 헤더와 매직 넘버 1f 8b로 가려내는 법."
date: 2026-12-17 20:00:00 +0900
categories: [전산학, 네트워크]
tags: [curl, content-encoding, gzip]
---

`curl`로 받은 본문이 깨진 글자로 나오면 대개 서버가 본문을 **gzip으로 압축해서 보낸 것**이다. 응답 헤더에 `Content-Encoding: gzip`이 있고 본문이 `1f 8b`로 시작하면 맞다. `curl --compressed`를 붙이면 curl이 요청에 `Accept-Encoding`을 실어 보내고, 받은 본문을 풀어서 보여 준다.

> 아래는 로컬에서 직접 돌린 결과다. 환경: Linux 6.x 샌드박스, curl 8.5.0, Python 3.13. 서버는 `Accept-Encoding`에 `gzip`이 있을 때만 압축하도록 Python 표준 라이브러리로 만들었다. 실제 사이트의 설정은 사이트마다 다르다.
{: .prompt-info }

## 재현

서버는 같은 본문(`hello 한글 gzip test\n` × 200줄, 4600바이트)을 요청 헤더에 따라 압축하거나 그대로 준다.

```python
import gzip, http.server
BODY = ("hello 한글 gzip test\n" * 200).encode()
class H(http.server.BaseHTTPRequestHandler):
    def do_GET(self):
        gz = "gzip" in self.headers.get("Accept-Encoding", "")
        data = gzip.compress(BODY) if gz else BODY
        self.send_response(200)
        self.send_header("Content-Type", "text/plain; charset=utf-8")
        if gz: self.send_header("Content-Encoding", "gzip")
        self.send_header("Vary", "Accept-Encoding")
        self.send_header("Content-Length", str(len(data)))
        self.end_headers(); self.wfile.write(data)
http.server.HTTPServer(("127.0.0.1", 8765), H).serve_forever()
```

### 1. 압축을 요청하지 않으면 평문

```console
$ curl -s -D - -o p.bin http://127.0.0.1:8765/
HTTP/1.0 200 OK
Content-Type: text/plain; charset=utf-8
Vary: Accept-Encoding
Content-Length: 4600

$ wc -c p.bin
4600 p.bin
```

### 2. `Accept-Encoding: gzip`을 직접 보내면 압축된 바이트가 온다

```console
$ curl -s -D - -o g.bin -H 'Accept-Encoding: gzip' http://127.0.0.1:8765/
HTTP/1.0 200 OK
Content-Type: text/plain; charset=utf-8
Content-Encoding: gzip
Vary: Accept-Encoding
Content-Length: 79

$ wc -c g.bin
79 g.bin
$ head -c 4 g.bin | od -An -tx1
 1f 8b 08 00
$ file g.bin
g.bin: gzip compressed data, last modified: Thu Dec 17 11:03:30 2026, max compression, original size modulo 2^32 4600
```

`-o`로 파일에 받지 않고 터미널로 그대로 받으면 curl이 `Warning: Binary output can mess up your terminal`을 띄우거나 `^_` 같은 제어 문자가 섞인 글자가 나온다. 원인은 서버가 아니라 **내가 압축 응답을 요청해 놓고 풀지 않은 것**이다.

### 3. `--compressed`는 요청 헤더를 붙이고 응답을 풀어 준다

```console
$ curl -sv --compressed -o /dev/null http://127.0.0.1:8765/ 2>&1 | grep -iE '^> accept-enc|^< content-(enc|len)'
> Accept-Encoding: deflate, gzip, br, zstd
< Content-Encoding: gzip
< Content-Length: 79

$ curl -s --compressed -o c.bin http://127.0.0.1:8765/; wc -c c.bin
4600 c.bin
```

`Content-Length: 79`는 **압축된 크기**다. 풀린 본문은 4600바이트이고, 전송된 양은 약 1.7%다. 이미 받아 둔 `g.bin`은 `gzip -dc g.bin | cmp - p.bin`으로 평문과 같은지 확인했고 같았다.

## 판별법

"본문이 깨져 보인다"는 증상에는 원인이 둘 있다. 헤더와 첫 바이트로 가린다.

| 보이는 것 | 의미 |
|---|---|
| `Content-Encoding: gzip`이 있고 본문이 `1f 8b`로 시작 | 압축 응답을 풀지 않았다. `--compressed` 또는 `gzip -dc` |
| `Content-Encoding`이 없는데 깨져 보임 | 압축이 아니다. `Content-Type`의 `charset`과 터미널 인코딩이 안 맞는 경우를 의심한다 |

curl이 `Accept-Encoding`을 안 보냈는데도 `Content-Encoding: gzip`이 오는 서버는 이 재현에서는 다루지 않았다. 헤더 `Content-Encoding`의 정의는 [RFC 9110 §8.4](https://www.rfc-editor.org/rfc/rfc9110#section-8.4)에, `Accept-Encoding`은 [§12.5.3](https://www.rfc-editor.org/rfc/rfc9110#section-12.5.3)에, curl 옵션은 [`curl --compressed` 문서](https://curl.se/docs/manpage.html#--compressed)에 있다. gzip 형식의 매직 넘버 `1f 8b`는 [RFC 1952 §2.3.1](https://www.rfc-editor.org/rfc/rfc1952#page-5)이 정한다.

## 알아 둘 것

- 서버가 압축 여부를 요청 헤더로 정하므로 응답에 `Vary: Accept-Encoding`이 붙는다. 캐시가 압축본과 평문을 섞어 내주지 않게 하는 헤더다.
- `Content-Length`를 "받을 파일 크기"로 읽으면 압축 응답에서 틀린다. 위에서 79와 4600이 다른 이유다.
