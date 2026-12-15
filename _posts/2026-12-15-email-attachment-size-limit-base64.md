---
title: "첨부파일이 25MB 한도보다 작은데도 메일이 안 가는 이유: 파일은 base64로 약 35% 부푼다"
description: "19MB 파일을 메일에 붙이면 실제 메일은 약 26.9MB가 된다. 첨부파일이 글자로 바뀌며 커지는 과정을 파이썬으로 직접 만들어 재 본 기록."
date: 2026-12-15 13:00:00 +0900
categories: [컴퓨터 기초, 인터넷·보안]
tags: [이메일, base64, mime]
---

**메일에 붙인 파일은 원래 크기 그대로 전송되지 않고, 글자로 바꿔 담기느라 약 1.35배로 커진다.** 그래서 한도가 25MB인 메일 서비스에 19MB 파일을 붙이면 실제 메일은 26.9MB쯤 되어 한도를 넘을 수 있다. 파일 크기만 보고 "25MB 안쪽이니 되겠지" 하면 어긋나는 이유다.

> 2026-12 기준. Gmail 개인 계정의 한도는 [Gmail 첨부파일 크기 제한 안내](https://support.google.com/mail/answer/6584)에 "For personal Gmail accounts, the limit is 25 MB."라고 적혀 있고, 25MB를 넘으면 첨부가 Google Drive 링크로 바뀐다고 한다. 이 글에서 직접 확인한 것은 한도가 아니라 **메일이 얼마나 커지느냐**다. 그 한도를 인코딩 전·후 중 어느 크기에 적용하는지는 위 문서에 적혀 있지 않으므로 단정하지 않는다.
{: .prompt-info }

## 왜 커지나: 메일은 글자만 실어 나른다

초기 이메일은 영문 글자(텍스트)만 보내도록 설계됐다. 사진이나 PDF 같은 파일은 0과 1의 덩어리(바이트)라 그대로 끼워 넣을 수 없어서, **글자 64개만 써서 표현하는 방식**으로 바꿔 담는다. 이 방식이 base64다. 메일 형식 표준 [RFC 2045 6.8절](https://www.rfc-editor.org/rfc/rfc2045#section-6.8)이 정한다.

- 파일을 3바이트(24비트)씩 끊어서, 6비트씩 4조각으로 나눈다.
- 6비트 조각마다 글자 하나(`A-Z a-z 0-9 + /`)를 붙인다.
- 즉 **3바이트가 4글자(4바이트)가 된다.** 4/3 = 약 1.33배.
- 한 줄은 76글자 이하여야 해서 줄바꿈이 계속 끼어든다. 이 분량이 더해져 1.35배 안팎이 된다.

표준 문서도 인코딩된 데이터가 원본보다 약 33% 크다고 적는다.

## 직접 재 보기

파이썬 표준 라이브러리의 `email`로 첨부파일 있는 메일을 만들고, 완성된 메일의 바이트 수를 쟀다. 첨부는 무작위 바이트라 압축 효과가 없는 파일(이미 압축된 사진·동영상과 비슷한 경우)을 흉내 낸다.

```python
import os
from email.message import EmailMessage
for mb in (1, 10, 18, 19):
    data = os.urandom(mb * 1024 * 1024)
    m = EmailMessage()
    m['From'] = 'a@example.com'; m['To'] = 'b@example.com'; m['Subject'] = 't'
    m.set_content('hi')
    m.add_attachment(data, maintype='application', subtype='octet-stream', filename='f.bin')
    raw = m.as_bytes()
    print(mb, len(data), len(raw), round(len(raw) / len(data), 4))
```

```
1 1048576 1416989 1.3513
10 10485760 14165465 1.3509
18 18874368 25497442 1.3509
19 19922944 26913942 1.3509
```

(Python 3.13, Linux x86_64 샌드박스. 크기 단위는 바이트, MB는 2^20 기준.)

18MB 파일이 이미 약 25.5MB짜리 메일이 되고, 19MB는 약 26.9MB다. 파일 크기와 상관없이 비율은 1.351로 일정하다.

## 부푼 모습을 눈으로 보기

100바이트짜리 파일 하나를 붙인 메일의 첨부 부분이다.

```
Content-Type: application/octet-stream
Content-Transfer-Encoding: base64
Content-Disposition: attachment; filename="f.bin"

eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4
eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eA==
```

`Content-Transfer-Encoding: base64`가 "이 부분은 글자로 바꿨다"는 표시다. 원래 내용은 `x`가 100개였는데 알아볼 수 없는 문자열이 됐고, 한 줄이 76글자에서 끊긴다. 끝의 `=`는 3의 배수로 딱 떨어지지 않을 때 채우는 표시다.

```python
import base64
print(base64.b64encode(b'Man').decode(),   # TWFu  (3바이트 → 4글자)
      base64.b64encode(b'Ma').decode(),    # TWE=
      base64.b64encode(b'M').decode())     # TQ==
```

```
TWFu TWE= TQ==
```

## 그래서 어떻게 보나

- **한도의 약 3/4가 실제로 붙일 수 있는 크기의 대략적인 상한이다.** 한도가 25MB라면 파일 18~18.5MB 부근에서 이미 아슬아슬하다. 본문과 서명, 다른 첨부도 같이 센다.
- 이미 압축된 파일(JPG, MP4, ZIP)을 다시 ZIP으로 묶어도 크기는 거의 줄지 않는다. 줄어들지 않는 이유는 [압축했는데 용량이 안 줄어드는 이유](/posts/zip-size-not-shrinking/) 글에서 직접 비교했다.
- 한도를 넘는 파일은 Gmail처럼 클라우드 저장소 링크로 바뀌는 경우가 많다. 이때 받는 사람은 파일이 아니라 링크를 받는다.

## 확인하지 않은 것

- 각 서비스가 한도를 **인코딩 후 크기 기준으로 세는지** 직접 확인하지 않았다. 위 문서에도 없다. 그래서 이 글의 결론은 "메일 자체가 1.35배가 된다"까지다.
- 실제 전송 구간에서는 줄바꿈이 CR+LF 두 글자라, 위 측정(LF 한 글자)보다 아주 조금 더 커질 수 있다. 이 값은 재 보지 않았다.
