---
title: "curl (18) transfer closed with 900 bytes remaining to read: 응답이 중간에 끊겼을 때"
description: "헤더는 200 OK인데 curl이 (18)로 끝나는 이유를 Content-Length 불일치와 chunked 미종료로 재현하고, (18)·(52)·정상 종료를 가르는 기준을 정리한다."
date: 2026-12-01 20:00:00 +0900
categories: [전산학, 네트워크]
tags: [curl, content-length, chunked]
---

`curl`이 `HTTP/1.1 200 OK`까지 받고도 `curl: (18) transfer closed with 900 bytes remaining to read`로 끝나는 건, **응답 헤더가 약속한 본문 길이를 다 채우기 전에 서버가 연결을 닫았기 때문**이다. 상태 코드가 200이어도 응답은 미완성이다. 판별 기준은 "본문 끝을 알리는 표지가 왔는가"다. 로컬 서버로 네 가지 끝나는 방식을 직접 만들어 비교했다.

> 환경: Linux 6.18, curl 8.5.0, Python 3.11.18, 루프백(127.0.0.1) 접속. 서버는 Python 소켓으로 응답 바이트를 직접 써서 보냈다.
{: .prompt-info }

## 서버가 보낸 것 → curl이 낸 것

각 포트가 응답 바이트를 그대로 쓰고 연결을 닫는다. 본문은 100바이트(`x`)다.

| 서버가 보낸 것 | `curl -sS` 결과 | 종료 코드 |
|---|---|---|
| `Content-Length: 1000` + 본문 100바이트 후 종료 | `curl: (18) transfer closed with 900 bytes remaining to read` | 18 |
| `Transfer-Encoding: chunked` + 100바이트 청크 후 종료 (끝 청크 `0` 없음) | `curl: (18) transfer closed with outstanding read data remaining` | 18 |
| chunked + 100바이트 청크 + `0\r\n\r\n` | (오류 없음, 100바이트) | 0 |
| 길이 헤더 없음, `Connection: close` + 100바이트 후 종료 | (오류 없음, 100바이트) | 0 |
| 아무것도 보내지 않고 종료 | `curl: (52) Empty reply from server` | 52 |

네 번째 줄이 중요하다. 길이 정보가 없는 응답은 **연결이 닫히는 것 자체가 본문의 끝**이라서, 같은 100바이트에서 끊겨도 정상이다. 반대로 첫 줄은 "1000바이트"라고 먼저 말했기 때문에 100바이트에서 끊기면 실패가 된다.

## `-v`로 보면

```
< HTTP/1.1 200 OK
< Content-Length: 1000
< Content-Type: text/plain
<
* transfer closed with 900 bytes remaining to read
* Closing connection
```

chunked 쪽은 이렇게 나온다.

```
< HTTP/1.1 200 OK
< Transfer-Encoding: chunked
<
* transfer closed with outstanding read data remaining
* Closing connection
```

두 메시지의 차이는 하나다. `Content-Length`가 있으면 "몇 바이트 남았는지" 셀 수 있고, chunked는 총 길이를 모르므로 "남은 데이터가 있다"고만 말한다. 원인은 같다.

`-w '%{size_download} %{http_code}'`를 붙이면 실패한 요청도 `size=100 http=200`이 찍힌다. 받은 만큼은 받았다는 뜻이고, **코드 200만 보고 성공으로 판단하면 잘린 파일을 정상으로 처리하게 된다.** 종료 코드를 같이 봐야 한다.

## 판별법

증상(`curl`이 실패)은 같고 원인이 갈리는 지점은 이렇다.

1. **`-v`에서 `HTTP/1.1 200` 헤더가 보인다 → (18)**. 서버가 응답을 시작했고 중간에 끊긴 것이다. 프록시·로드밸런서의 타임아웃, 서버 프로세스 크래시, 업스트림이 본문 생성 중 죽은 경우를 의심한다.
2. **헤더조차 없다 → (52) `Empty reply from server`**. 연결은 됐는데 응답 바이트가 0이었다.
3. **연결 자체가 안 된다 → (7) 또는 (28)**. 이쪽은 [Connection refused와 타임아웃을 가르는 글](/posts/connection-refused-vs-timed-out/)을 본다.

그리고 (18)이 나오면 `Content-Length`가 있는지 `-v`로 확인한다. 있으면 "선언한 값 − 받은 값"이 메시지의 숫자와 같다. 선언한 값이 실제 파일 크기와 다르면 서버 쪽 버그(길이를 먼저 계산해 놓고 다른 내용을 보냄)이고, 파일 크기와 같다면 전송 도중 끊긴 것이다.

## 프로그램 코드에서는

같은 서버를 파이썬 표준 라이브러리로 읽어 봤다.

```python
import urllib.request
for p in (8101, 8102, 8104):
    try:
        r = urllib.request.urlopen(f"http://127.0.0.1:{p}/"); print(p, len(r.read()))
    except Exception as e: print(p, type(e).__name__, repr(e)[:90])
```

```
8101 IncompleteRead IncompleteRead(100 bytes read, 900 more expected)
8102 IncompleteRead IncompleteRead(100 bytes read)
8104 100
```

curl과 판정이 같다. 길이 선언이 있는 두 경우는 `IncompleteRead`로 예외가 나고, 길이 선언이 없는 경우는 100바이트를 정상으로 돌려준다. 예외가 `urlopen()`이 아니라 `read()`에서 나는 점에 주의한다. 헤더까지는 성공하기 때문이다.

## 근거

- HTTP/1.1 메시지 규칙인 [RFC 9112 §6.3](https://www.rfc-editor.org/rfc/rfc9112#section-6.3)은 `Content-Length`나 chunked로 본문 길이가 정해지는 방식을, [§8](https://www.rfc-editor.org/rfc/rfc9112#section-8)은 불완전한 메시지를 다루는 방식을 정의한다. 위 표의 판정은 직접 돌린 결과이고, 규칙의 상세 문구는 이 문서를 확인한다.
- curl 종료 코드 18(`CURLE_PARTIAL_FILE`)과 52(`CURLE_GOT_NOTHING`)의 정의는 [libcurl 에러 코드 문서](https://curl.se/libcurl/c/libcurl-errors.html)에 있다.
- 실제 서비스에서 끊기는 원인(프록시 타임아웃 등)은 여기서 재현하지 않았다. 위 판별법의 1번 목록은 가능성이지 확인한 사실이 아니다.
