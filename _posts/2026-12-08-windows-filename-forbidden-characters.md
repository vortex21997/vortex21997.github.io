---
title: "파일 이름에 ? * : 가 안 들어가는 이유: 리눅스에서는 만들어지는데 윈도우에서는 막힌다"
description: "윈도우는 파일 이름에 \\ / : * ? \" < > | 를 못 쓰게 하지만 리눅스는 / 와 NUL만 막는다. 같은 이름을 리눅스에서 직접 만들어 보고, USB로 옮길 때 문제가 되는 이유와 CON·NUL 같은 예약 이름까지 정리했다."
date: 2026-12-08 13:00:00 +0900
categories: [컴퓨터 기초, 파일·운영체제]
tags: [파일이름, 예약문자]
---

파일 이름에 `? * : " < > | \ /` 가 안 들어가는 건 **윈도우가 정한 규칙** 때문이다. 이 문자들은 경로나 명령에서 특별한 뜻으로 쓰이기 때문에 이름으로는 막아 둔 것이다. 리눅스는 훨씬 느슨해서 `/`(폴더 구분)와 NUL(값이 0인 바이트)만 못 쓴다. 그래서 리눅스에서 만든 `what?.txt`를 윈도우로 옮기면 문제가 생길 수 있다.

> 2026-12 기준. 윈도우 규칙은 Microsoft 문서에서 읽은 것이고, 리눅스 쪽은 샌드박스(Linux 6.18, ext4, Python 3.13)에서 직접 돌린 결과다. 윈도우에서는 돌려 보지 못했다.
{: .prompt-info }

## 윈도우 문서가 막는 것

[Naming Files, Paths, and Namespaces](https://learn.microsoft.com/en-us/windows/win32/fileio/naming-a-file)(Microsoft Learn)는 이름에 쓸 수 없는 문자로 이렇게 나열한다.

- `<` `>` `:` `"` `/` `\` `|` `?` `*`
- 값이 0인 문자(NUL)와 1~31번 제어 문자

그 밖에 이런 규칙도 있다.

- **예약 이름**: `CON`, `PRN`, `AUX`, `NUL`, `COM1`~`COM9`, `LPT1`~`LPT9`. 문서는 `NUL.txt`처럼 확장자를 붙여도 `NUL`과 같다고 적는다. 옛 장치(콘솔·프린터·직렬 포트)의 이름이 지금까지 남은 것이다.
- **끝에 공백이나 마침표를 붙이지 않는다.** 문서는 파일 시스템이 허용하더라도 윈도우 셸과 UI가 다루지 못한다고 적는다. 반대로 `.temp`처럼 마침표로 *시작*하는 건 괜찮다.

## 리눅스에서 같은 이름을 만들어 보기

샌드박스에서 파이썬으로 하나씩 만들었다.

```python
for n in ['a:b.txt','what?.txt','a*b.txt','x<y>.txt','q"q.txt','pipe|x.txt',
          'back\\slash.txt','con.txt','NUL.txt','trail.','sp ','a/b','a\x00b']:
    try:
        open(n,'w').close(); print('OK  ',repr(n))
    except Exception as e: print('FAIL',repr(n),type(e).__name__,e)
```

```text
OK   'a:b.txt'
OK   'what?.txt'
OK   'a*b.txt'
OK   'x<y>.txt'
OK   'q"q.txt'
OK   'pipe|x.txt'
OK   'back\\slash.txt'
OK   'con.txt'
OK   'NUL.txt'
OK   'trail.'
OK   'sp '
FAIL 'a/b' FileNotFoundError [Errno 2] No such file or directory: 'a/b'
FAIL 'a\x00b' ValueError embedded null byte
```

윈도우에서 금지된 문자와 예약 이름, 끝의 마침표·공백이 **전부 만들어졌다.** 실패한 건 `/`와 NUL 둘뿐이다. `a/b`는 "이름이 `a/b`인 파일"이 아니라 "`a` 폴더 안의 `b`"로 읽히는데, `a` 폴더가 없어서 실패했다. 리눅스 man 페이지도 경로 구성요소를 `/`로 나뉜 조각이라고 정의한다([path_resolution(7)](https://man7.org/linux/man-pages/man7/path_resolution.7.html)). NUL은 파이썬이 만들기 전에 거부했다.

## 그래서 겪는 일

- 리눅스·맥에서 만든 `질문?.txt`나 `10:30 회의.docx`를 윈도우 PC로 옮기려 하면 이름을 바꾸라는 안내가 나오거나 복사가 중간에 멈출 수 있다. 위 문서 기준으로 이름이 윈도우 규칙에 어긋나기 때문이다. (직접 재현하지는 못했다.)
- 웹에서 받은 파일이나 사진 앱에서 내보낸 파일 이름에 `_`가 끼어 있다면, 만든 프로그램이 금지 문자를 다른 문자로 바꿨을 가능성이 있다.
- 날짜·시각을 이름에 넣을 때 `10:30`은 피하고 `10-30`이나 `1030`을 쓰면 어느 쪽에서도 안전하다.

> 이름이 **어디서 열릴지 모르는 파일**(공유, USB, 클라우드 동기화)이라면 가장 엄격한 쪽, 즉 윈도우 규칙에 맞춰 짓는 게 안전하다.
{: .prompt-tip }

관련 글: 대소문자 때문에 두 파일이 한 파일이 되는 경우는 [report.txt와 Report.txt가 리눅스에서는 두 파일인데 윈도우에서는 한 파일인 이유](/posts/windows-linux-filename-case-sensitive/), 이름 길이 한도는 [영어 파일 이름은 255자까지 되는데 한글은 85자에서 막히는 이유](/posts/korean-filename-85-chars-255-bytes/)에서 다뤘다.
