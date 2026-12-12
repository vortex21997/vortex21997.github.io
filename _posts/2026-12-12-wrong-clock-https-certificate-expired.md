---
title: "컴퓨터 시계가 틀리면 https 사이트가 안 열리는 이유: 인증서에는 유효 기간이 있다"
description: "시계가 하루만 어긋나도 'NET::ERR_CERT_DATE_INVALID'로 사이트가 막힐 수 있다. 인증서의 시작·끝 날짜를 openssl로 열어 보고, 시계를 앞뒤로 옮기면 검증 결과가 어떻게 바뀌는지 확인했다."
date: 2026-12-12 13:00:00 +0900
categories: [컴퓨터 기초, 인터넷·보안]
tags: [인증서, openssl, 시스템 시계]
---

**https 인증서에는 "이 날짜부터 이 날짜까지만 유효"라는 기간이 적혀 있고, 브라우저는 *내 컴퓨터의 시계*로 그 기간 안인지 판단한다.** 사이트가 멀쩡해도 내 컴퓨터 시계가 기간 밖을 가리키면 "연결이 비공개로 설정되어 있지 않습니다"(`NET::ERR_CERT_DATE_INVALID`) 같은 경고가 뜬다. 시계가 틀린 쪽이 사이트가 아니라 내 컴퓨터일 수 있다는 뜻이다.

> 인증서: 사이트가 "내가 진짜 이 주소의 주인"임을 인증 기관의 서명으로 증명하는 파일. 이 글의 실험은 모두 내 컴퓨터 안에서 만든 인증서로 했다.
{: .prompt-info }

## 인증서 안의 날짜 보기

90일짜리 인증서를 하나 만들고 날짜를 열어 봤다. (OpenSSL 3.0.13, 리눅스 샌드박스)

```bash
openssl req -x509 -newkey rsa:2048 -nodes -keyout k.pem -out c.pem -days 90 \
  -subj "/CN=localhost" -addext "subjectAltName=DNS:localhost"
openssl x509 -in c.pem -noout -dates
```

```
notBefore=Dec 12 04:13:30 2026 GMT
notAfter=Mar 12 04:13:30 2027 GMT
```

`notBefore`(시작)와 `notAfter`(끝)가 인증서 안에 들어 있다. 이 필드는 [RFC 5280 4.1.2.5절](https://www.rfc-editor.org/rfc/rfc5280#section-4.1.2.5)이 정의한다. 시각이 `GMT`(세계 표준시)로 적혀 있어 한국 시각과는 9시간 차이가 난다.

## 시계를 옮기면 검증 결과가 바뀐다

`openssl verify`에는 "검증할 때 현재 시각을 이걸로 쳐라"는 `-attime` 옵션이 있다([man 페이지](https://docs.openssl.org/3.0/man1/openssl-verify/)). 컴퓨터 시계를 직접 바꾸지 않고도 시계가 틀린 상황을 흉내 낼 수 있다.

```bash
for t in 2026-12-11 2026-12-12 2027-03-13; do
  s=$(date -u -d "$t 12:00:00" +%s); echo "== $t"
  openssl verify -CAfile c.pem -attime $s c.pem 2>&1 | tail -2
done
```

```
== 2026-12-11
error 9 at 0 depth lookup: certificate is not yet valid
== 2026-12-12
c.pem: OK
== 2027-03-13
error 10 at 0 depth lookup: certificate has expired
```

같은 인증서인데 시계만 달라졌다.

- 시계가 시작일보다 **이르면** `certificate is not yet valid`(오류 9). 배터리가 나간 PC가 과거 날짜로 돌아간 경우가 이쪽이다.
- 시계가 끝나는 날보다 **늦으면** `certificate has expired`(오류 10). 사이트 인증서가 진짜 만료됐을 때도, 내 시계가 미래로 가 있을 때도 같은 메시지가 나온다.

## 실제 접속에서도 같다

`openssl s_server`로 이 인증서를 쓰는 서버를 띄우고, 클라이언트 시계만 바꿔 접속했다.

```bash
openssl s_server -accept 8443 -cert c.pem -key k.pem -www &
echo | openssl s_client -connect localhost:8443 -CAfile c.pem \
  -verify_hostname localhost -attime <시각>
```

```
== client clock 2026-12-12 13:00:00 UTC
Verify return code: 0 (ok)
== client clock 2027-03-13 00:00:00 UTC
verify error:num=10:certificate has expired
Verify return code: 10 (certificate has expired)
```

서버는 한 글자도 바꾸지 않았다. 클라이언트의 시각만 달라졌는데 결과가 갈린다.

## 내 시계 문제인지 사이트 문제인지 가리기

| 확인 | 내 시계가 틀린 경우 | 사이트 인증서가 만료된 경우 |
|---|---|---|
| 다른 https 사이트 | 대부분 같은 경고가 뜬다 | 그 사이트만 뜬다 |
| 다른 기기(폰 등)에서 같은 사이트 | 열린다 | 똑같이 경고가 뜬다 |
| 시계 확인 | 날짜가 며칠·몇 달 어긋나 있다 | 시계는 정확하다 |

핵심은 **한 사이트만 문제인가, 여러 사이트가 한꺼번에 문제인가**다. 여러 사이트가 동시에 날짜 오류를 내면 시계부터 의심한다. 시계를 자동 동기화로 맞추면 대개 풀린다.

## 직접 확인하지 못한 것

브라우저가 띄우는 경고 화면의 문구와 오류 코드 이름은 이 샌드박스에서 브라우저로 재현하지 않았다. 위 실험은 OpenSSL의 검증 결과이고, 브라우저는 같은 검사를 하되 문구를 자기 방식으로 바꿔 보여 준다.
