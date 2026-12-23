---
title: "1MB가 넘는 업로드만 정확히 1초 늦을 때: curl의 Expect: 100-continue"
description: "curl로 1MB를 넘는 본문을 보내면 서버가 느리지도 않은데 1초가 더해진다. 원인은 curl이 자동으로 붙이는 Expect: 100-continue를 서버가 무시하는 것이고, 로컬 서버로 재현해 -H 'Expect:'로 끄는 법까지 확인했다."
date: 2026-12-23 20:00:00 +0900
categories: [전산학, 네트워크]
tags: [curl, http, expect-100-continue]
---

**curl은 본문이 1MiB(1,048,576바이트)를 넘으면 `Expect: 100-continue` 헤더를 자동으로 붙이고, `100 Continue` 응답을 최대 1초 기다린다.** 서버(또는 프록시)가 이 헤더를 모르는 척하면 본문 전송이 정확히 1초 늦어진다. 작은 파일은 빠른데 큰 파일만 "딱 1초"씩 더 걸린다면 이 경우다.

> 2026-12 기준, curl 8.5.0 / Python 3.13 / Linux 샌드박스에서 직접 돌린 결과다. 헤더의 의미는 [RFC 9110 §10.1.1 Expect](https://www.rfc-editor.org/rfc/rfc9110.html#field.expect), 대기 시간은 [curl 매뉴얼의 `--expect100-timeout`](https://curl.se/docs/manpage.html)을 근거로 했다.
{: .prompt-info }

## 재현: 헤더만 받고 `100`을 안 주는 서버

원시 소켓으로 요청 헤더를 읽은 뒤, 모드에 따라 `100 Continue`를 보내거나 무시하는 서버를 만들었다. 본문이 도착하기까지의 시간을 잰다.

```python
c,_=s.accept(); t0=time.time(); buf=b''
while b'\r\n\r\n' not in buf: buf+=c.recv(4096)
head,_,rest=buf.partition(b'\r\n\r\n')
# Content-Length를 읽은 뒤
if mode=='reply100': c.sendall(b'HTTP/1.1 100 Continue\r\n\r\n')
while len(rest)<n: rest+=c.recv(65536)
print('body %d bytes arrived %.2fs after headers'%(len(rest),time.time()-t0))
```

2,000,000바이트를 `curl -X POST -T big.bin`으로 보낸 결과:

| 서버 동작 | 본문 도착 | curl 전체 시간 |
|---|---|---|
| `100 Continue`를 무시 | `1.02s` after headers | `real 0m1.040s` |
| `100 Continue`를 응답 | `0.02s` after headers | `real 0m0.025s` |
| 무시하지만 `-H 'Expect:'` | `0.02s` after headers | `real 0m0.031s` |

## 판별법: `-v`에서 `Expect`와 `Done waiting`을 본다

```
> POST /big.bin HTTP/1.1
> Content-Length: 2000000
> Expect: 100-continue
* Done waiting for 100-continue
< HTTP/1.1 200 OK
```

- `> Expect: 100-continue`가 요청에 있고 `* Done waiting for 100-continue`가 찍히면, curl이 1초를 기다리다 포기하고 본문을 보낸 것이다. 서버가 `100`을 주지 않았다는 뜻이다.
- 같은 지연이 있어도 `Expect` 헤더 줄이 없으면 이 글의 원인이 아니다. 연결 수립이나 서버 처리 시간을 먼저 본다.

## 임계값: 1MiB

500,000바이트에서는 `Expect` 헤더가 붙지 않았고 본문은 헤더 직후(`0.00s`)에 도착했다. 경계를 직접 재 보면 이렇다.

| 본문 크기 | `Expect: 100-continue` |
|---|---|
| 1,048,576바이트 | 안 붙음 (0건) |
| 1,048,577바이트 | 붙음 (1건) |

이 경계는 curl 8.5.0에서 확인한 값이다. 다른 버전이나 다른 클라이언트(라이브러리)는 기준이 다를 수 있으니 일반화하지 않는다.

## 왜 있는 헤더인가

`Expect: 100-continue`는 큰 본문을 보내기 전에 서버가 헤더만 보고 거절(인증 실패, 413 등)할 기회를 주는 장치다. 서버가 `100 Continue`를 주면 클라이언트가 본문을 보내고, 거절하면 본문을 아예 보내지 않아도 된다. RFC 9110은 클라이언트가 `100`이 안 와도 합리적인 시간 뒤에 본문을 보내야 한다고 하는데, curl의 그 "합리적인 시간"이 기본 1초다.

## 해결

- 헤더를 끈다: `curl -H 'Expect:' -T big.bin ...` (값 없이 `Expect:`만 주면 curl이 헤더를 빼 준다. 위 표의 세 번째 줄.)
- 기다리는 시간만 줄인다: `--expect100-timeout 0.1` (소수는 점(.)으로 쓴다.)
- 근본적으로는 중간의 프록시·서버가 `Expect`를 처리하게 고친다.
