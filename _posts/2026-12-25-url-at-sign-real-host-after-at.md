---
title: "주소에 google.com이 보이는데 엉뚱한 사이트로 갈 때: URL의 @ 앞은 주소가 아니다"
description: "https://google.com@example.org/ 는 google.com이 아니라 example.org로 접속한다. @ 앞은 사용자 이름이고 진짜 주소는 @ 뒤라는 것을 urllib와 curl 요청 헤더로 확인했다."
date: 2026-12-25 13:00:00 +0900
categories: [컴퓨터 기초, 인터넷·보안]
tags: [url, 피싱, rfc3986]
---

**결론부터: 주소에서 진짜 접속 대상은 `@` 바로 뒤, 첫 `/` 앞까지다.** `https://google.com@example.org/login`은 구글이 아니라 `example.org`로 접속한다. `@` 앞의 `google.com`은 "사용자 이름"으로 취급될 뿐이다. 피싱 주소가 앞부분에 유명 사이트 이름을 넣어 눈을 속이는 흔한 방식이다.

> 용어: **URL**은 주소창에 치는 `https://...` 형태의 전체 주소, **호스트**는 그 안에서 실제로 접속할 서버 이름(도메인)이다.
{: .prompt-info }

## 주소의 구조

URL 표준(RFC 3986, [3.2절 Authority](https://www.rfc-editor.org/rfc/rfc3986#section-3.2))은 접속 대상 부분을 `[ 사용자정보 "@" ] 호스트 [ ":" 포트 ]`로 정의한다. `@`가 있으면 그 앞이 사용자 정보, 뒤가 호스트다. 같은 문서는 사용자 정보에 비밀번호를 넣는 형식(`user:password`)은 더 이상 권장하지 않는다고도 적는다.

## 파이썬으로 쪼개 보기

Python 3.13에서 `urllib.parse.urlsplit`으로 나눈 결과다.

```python
from urllib.parse import urlsplit
for u in ["https://google.com@example.org/login",
          "https://accounts.google.com.example.org/",
          "https://www.paypa1.com/"]:
    s = urlsplit(u); print(u, "->", repr(s.username), repr(s.hostname), s.path)
```

```text
https://google.com@example.org/login -> 'google.com' 'example.org' /login
https://accounts.google.com.example.org/ -> None 'accounts.google.com.example.org' /
https://www.paypa1.com/ -> None 'www.paypa1.com' /
```

- 첫 줄: `google.com`은 `username`, 호스트는 `example.org`.
- 둘째 줄: `@`가 없어도 속일 수 있다. 호스트는 **맨 오른쪽부터** 읽어 `example.org`가 주인이고 `accounts.google.com`은 그 아래 이름표일 뿐이다.
- 셋째 줄: 글자만 닮은 다른 도메인(`l`과 `1`)이다. 이건 `@`와 무관한 별개 수법이다.

## 실제로 무엇이 전송되나

내 컴퓨터(`localhost`)에서 서버를 하나 띄우고, 받은 요청 헤더를 찍게 한 뒤 curl 8.5.0으로 접속했다.

```bash
curl -v "http://google.com@localhost:8099/login"
```

```text
* Connected to localhost (127.0.0.1) port 8099
* Server auth using Basic with user 'google.com'
> GET /login HTTP/1.1
> Host: localhost:8099
> Authorization: Basic Z29vZ2xlLmNvbTo=
```

접속한 곳은 `localhost`이고, `Host` 헤더에도 `localhost:8099`가 들어갔다. `google.com`은 주소 대신 `Authorization` 헤더로 갔고, 이 값은 `base64`를 풀면 `google.com:`(사용자 이름 `google.com`, 빈 비밀번호)이다. 서버가 인증을 요구하지 않으면 그냥 무시된다.

## 구분하는 법

1. 주소를 `/`가 처음 나오는 곳까지만 본다. 그 안에 `@`가 있으면 **`@` 뒤**가 진짜 호스트다.
2. `@`가 없으면 `/` 앞부분의 **맨 오른쪽 두세 덩이**(`example.org`)가 주인이다.
3. 확신이 없으면 링크를 누르지 말고 주소를 직접 입력하거나 북마크로 들어간다.

> 이 글은 `@`가 호스트를 가린다는 사실만 확인했다. 브라우저가 `@` 포함 주소를 열 때 경고를 띄우는지는 브라우저와 버전마다 다르고, 직접 확인하지 않았다.
{: .prompt-warning }

주소창 자물쇠가 "안전한 사이트"를 뜻하지 않는다는 점은 [주소창 자물쇠가 있으면 안전한 사이트일까](/posts/https-lock-does-not-mean-safe-site/)에서 따로 다뤘다.
