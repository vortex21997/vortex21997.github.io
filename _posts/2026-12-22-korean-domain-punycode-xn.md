---
title: "한글 도메인을 xn--bj0bj06e.com 같은 주소로 바꾸는 이유: 주소창엔 한글, 통신엔 영문자와 숫자만"
description: "한글.com을 curl로 열어 보면 서버에 가는 Host는 xn--bj0bj06e.com이다. 도메인 이름이 ASCII 글자로 바뀌어 전달되는 과정을 Python과 curl로 직접 확인했다."
date: 2026-12-22 13:00:00 +0900
categories: [컴퓨터 기초, 인터넷·보안]
tags: [punycode, idn, rfc-3492]
---

주소창에는 `한글.com`이라고 적혀 있어도, 실제로 인터넷에 나가는 이름은 **`xn--bj0bj06e.com`**이다. 한글 같은 비영어 글자를 영문자·숫자·하이픈만으로 다시 적는 약속(퓨니코드, Punycode)이 있고, 브라우저가 그 변환을 대신 해 주기 때문이다. 아래는 샌드박스(Linux, Python 3.13, curl 8.5.0)에서 직접 돌린 결과다.

## 변환해 보기

Python에는 이 변환이 내장되어 있다.

```python
for n in ["한글.com", "예제.한국", "bücher.de", "a.com"]:
    print(n, "->", n.encode("idna").decode())
```

```text
한글.com -> xn--bj0bj06e.com
예제.한국 -> xn--2j5b21b.xn--3e0b707e
bücher.de -> xn--bcher-kva.de
a.com -> a.com
```

- 점(`.`)으로 나뉜 **칸마다** 따로 바뀐다. `.한국`도 `xn--3e0b707e`가 된다.
- 영문자만 있는 칸(`a`, `com`)은 그대로다.
- `bücher`에서 보듯 ASCII 글자(`bcher`)는 앞에 남고, 나머지(ü의 위치와 값)가 `-kva`로 뒤에 붙는다.
- 칸이 변환된 것에는 `xn--` 표시가 붙는다. 이 표시가 있어야 받는 쪽이 "이건 변환된 이름이다"를 안다.

거꾸로도 된다.

```python
print("xn--bcher-kva.de".encode().decode("idna"))   # bücher.de
```

`xn--` 뒤의 `bj0bj06e` 자체는 한글 두 글자(U+D55C, U+AE00)를 [RFC 3492](https://www.rfc-editor.org/rfc/rfc3492)의 퓨니코드 방식으로 적은 것이다. 실제로 `"한글".encode("punycode")`는 `b'bj0bj06e'`를 돌려준다.

## 서버에는 무엇이 가나

`curl`로 한글 주소를 열고, 서버가 받은 `Host` 헤더를 본다. 로컬에 서버를 띄우고 `--resolve`로 변환된 이름을 127.0.0.1에 연결했다.

```bash
export LC_ALL=C.UTF-8
python3 -m http.server 8765 --bind 127.0.0.1 &
curl -v --resolve 'xn--bj0bj06e.com:8765:127.0.0.1' -o /dev/null http://한글.com:8765/
```

```text
* Connected to 한글.com (127.0.0.1) port 8765
> GET / HTTP/1.1
> Host: xn--bj0bj06e.com:8765
< HTTP/1.0 200 OK
```

내가 친 건 `한글.com`인데 `Host:`에는 `xn--bj0bj06e.com`이 실렸다. 영문 주소 `http://xn--bj0bj06e.com:8765/`로 열어도 같은 결과(`200`)다. 두 주소는 같은 이름이고, 한글 쪽은 표시용이다.

> 같은 명령을 `LC_ALL=C.UTF-8` 없이 돌렸을 때는 `curl: (3) URL using bad/illegal format or missing URL`이 나왔다. 이 샌드박스의 curl은 로케일이 UTF-8이 아니면 한글 주소를 변환하지 못했다. 브라우저에서는 보통 겪지 않는다.
{: .prompt-info }

## 왜 이렇게 했나

도메인 이름 체계(DNS)는 오래전부터 영문자·숫자·하이픈 중심으로 쓰였고, 이미 깔린 프로그램과 장비 대부분이 그 가정으로 만들어졌다. 한글을 그대로 보내면 이걸 못 알아듣는 곳이 생긴다. 그래서 기존 체계는 건드리지 않고, **이름만 영문자·숫자로 바꿔 적는** 방법이 표준이 되었다. 현재의 규칙은 [RFC 5891](https://www.rfc-editor.org/rfc/rfc5891)(국제화 도메인 이름, IDNA 2008)에 있다.

주소의 경로 부분(`/한글`)이 `%ED%95%9C%EA%B8%80`로 바뀌는 건 다른 규칙이다. 도메인은 퓨니코드, 경로는 퍼센트 인코딩이다. 후자는 [주소를 복사했더니 한글이 %EC%95%88%EB%85%95으로 바뀌는 이유]({% post_url 2026-12-06-korean-url-percent-encoding %})에서 다뤘다.

## 눈으로 구분할 수 없는 글자

다른 문자표의 글자가 영문자와 똑같이 생긴 경우가 있다. 키릴 문자 `а`(U+0430)는 영문 `a`와 거의 같게 보인다.

```python
n = "аpple.com"
print(n.encode("idna").decode())   # xn--pple-43d.com
print(n == "apple.com")            # False
```

화면에서는 같아 보여도 변환하면 `xn--pple-43d.com`이라는 전혀 다른 이름이다. 낯선 링크가 의심스러울 때 주소가 `xn--`로 시작하는지, 또는 위처럼 변환해 비교하는 것이 하나의 판별 기준이 된다. 다만 브라우저가 주소창에 어느 쪽 모양으로 보여 줄지는 브라우저마다 정책이 달라서, 여기서는 직접 확인하지 않았다.

## 정리

- 한글 도메인은 칸마다 `xn--`로 시작하는 ASCII 이름으로 바뀌어 DNS와 서버에 간다.
- `Host` 헤더에도 변환된 이름이 실린다(curl 8.5.0에서 확인).
- 화면에서 똑같이 보이는 글자도 변환하면 서로 다른 이름이다.
