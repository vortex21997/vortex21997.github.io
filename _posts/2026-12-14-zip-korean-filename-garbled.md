---
title: "ZIP을 풀었더니 한글 파일 이름이 ╟╤▒█로 깨지는 이유: 이름에 어떤 문자표를 썼는지 적혀 있지 않다"
description: "ZIP 안의 파일 이름은 '일반 목적 비트 11'이 켜져 있어야만 UTF-8로 읽힌다. 꺼져 있으면 옛 DOS 문자표(cp437)로 읽히고, 한글이 ╟╤▒█처럼 보인다. 바이트로 확인하고 복구하는 법."
date: 2026-12-14 13:00:00 +0900
categories: [컴퓨터 기초, 파일·운영체제]
tags: [zip, 파일이름, 인코딩]
---

받은 ZIP을 풀었더니 `한글.txt`가 `╟╤▒█.txt` 같은 이상한 기호로 바뀌어 있을 때가 있다. 파일 내용이 깨진 게 아니라 **ZIP 안에 적힌 이름 바이트를 읽는 쪽이 엉뚱한 문자표로 해석한 것**이다. ZIP 파일 이름 칸에는 "이 이름은 어떤 문자표로 썼다"는 표시가 비트 하나뿐이고, 그 비트가 꺼져 있으면 읽는 프로그램은 옛 DOS 문자표를 쓰도록 되어 있다.

> 2026-12 기준. Python 3.13.18, Info-ZIP UnZip 6.00(Debian)에서 실행했다. PKWARE의 ZIP 명세는 6.3.11(2026-11-06 개정판)을 읽었다.
{: .prompt-info }

## 명세는 뭐라고 하나

[PKWARE APPNOTE](https://pkware.cachefly.net/webdocs/casestudies/APPNOTE.TXT)의 부록 D는 이렇게 말한다.

- ZIP은 역사적으로 IBM 코드 페이지 437(cp437, 옛 MS-DOS 문자표)만 지원했다.
- 일반 목적 비트 11(Language encoding flag)이 **꺼져 있으면** 파일 이름과 주석은 원래의 ZIP 문자 인코딩(cp437)을 따라야 한다("SHOULD").
- 비트 11이 **켜져 있으면** 파일 이름은 UTF-8이어야 한다("MUST").

문제는 "꺼져 있다"의 경우다. 한국어 윈도우용 압축 프로그램이 오래전부터 한글 이름을 **cp949**(윈도우의 한글 문자표) 바이트로 넣으면서 비트 11을 켜지 않는 일이 있었다. 명세로는 cp437이어야 하지만 실제 내용은 cp949인 파일이 생긴 것이다. 이름 칸 어디에도 "이건 cp949"라는 표시는 없다.

## 바이트로 확인

같은 `한글.txt`를 두 방식으로 만들어 이름 칸 바이트와 비트 11을 봤다.

```python
import zipfile, struct

with zipfile.ZipFile("a.zip", "w") as z:
    z.writestr("한글.txt", "x")        # 파이썬 기본: UTF-8 + 비트 11

with zipfile.ZipFile("c.zip", "w") as z:
    z.writestr("AAAA.txt", "x")        # 같은 길이의 자리표시자
raw = open("c.zip", "rb").read().replace(b"AAAA", bytes.fromhex("c7d1b1db"))  # '한글'의 cp949 바이트
open("c.zip", "wb").write(raw)         # 비트 11 꺼진, 옛 방식 ZIP을 흉내

for f in ("a.zip", "c.zip"):
    i = zipfile.ZipFile(f).infolist()[0]
    print(f, "flag=%#06x" % i.flag_bits, i.filename)
```

```text
a.zip flag=0x0800 한글.txt
c.zip flag=0x0000 ╟╤▒█.txt
```

`0x0800`이 비트 11이다. `a.zip`은 켜져 있어 이름이 UTF-8(`ed 95 9c ea b8 80`)로 제대로 읽히고, `c.zip`은 꺼져 있어 `c7 d1 b1 db` 네 바이트가 cp437로 해석되면서 `╟╤▒█`가 됐다. 파이썬 표준 라이브러리도 명세대로 비트가 꺼진 이름은 cp437로 디코딩한다.

같은 바이트를 다른 문자표로 읽으면 어떻게 보이는지도 한 번에 돌려봤다.

```python
name = "한글.txt"
print(name.encode("utf-8").decode("cp437"))              # φò£Ω╕Ç.txt
print(name.encode("cp949").decode("cp437"))              # ╟╤▒█.txt
print(name.encode("cp949").decode("utf-8", "replace"))   # �ѱ�.txt
print(name.encode("utf-8").decode("cp949", "replace"))   # �븳湲�.txt
```

깨진 모양이 읽는 쪽과 쓴 쪽 문자표의 조합마다 다르다. 그래서 화면에 보이는 문자열이 곧 **원인의 힌트**다.

| 화면에 보이는 모양 | 쓴 쪽 → 읽은 쪽 |
|---|---|
| `╟╤▒█` 처럼 선 그리기 기호 | cp949 → cp437 |
| `φò£Ω╕Ç` 처럼 그리스 문자·기호 | UTF-8, 비트 11 없음 → cp437 |
| `�ѱ�` 처럼 � 와 한글 자모 일부 | cp949 → UTF-8 |
| `�븳湲�` 처럼 � 와 한자 | UTF-8 → cp949 |

## 판별법

- `╟╤▒█`류(선·블록 기호)가 보인다 → 이름은 cp949로 저장됐는데 비트 11이 꺼진 ZIP이다. **cp949로 다시 읽으면** 복구된다.
- `φò£Ω╕Ç`류(그리스 문자)가 보인다 → UTF-8로 저장됐는데 비트 11이 없는 ZIP이다**UTF-8로 다시 읽는다.**
- 압축 프로그램 쪽에서 이름이 멀쩡하면 → 이 문제가 아니다. 아래 "다른 원인"을 본다.

## 복구하기

이미 cp437로 잘못 읽힌 문자열은 정보를 잃지 않았으므로 되돌릴 수 있다. cp437로 다시 인코딩하면 원래 바이트가 나오고, 그걸 cp949로 읽으면 된다.

```python
import zipfile
i = zipfile.ZipFile("c.zip").infolist()[0]
print(i.filename.encode("cp437").decode("cp949"))   # 한글.txt
```

폴더째 풀려면 `i.filename`을 이렇게 바꿔 `z.extract`에 넘기거나, 압축 프로그램의 "파일 이름 인코딩" 옵션(7-Zip·Bandizip 등)이 있으면 cp949(또는 한국어)로 지정해 다시 푼다.

Info-ZIP의 `unzip`은 `-O CHARSET` 옵션이 도움말에 있지만(`unzip -h`에 "specify a character encoding for DOS, Windows and OS/2 archives"), 이 샌드박스의 UnZip 6.00에서 `-O cp949`로 위 `c.zip`을 나열했을 때는 이름이 `�ѱ�`로 나왔고 복구되지 않았다. 이 옵션이 동작하는지는 배포판 빌드마다 다를 수 있어 여기서는 확인하지 못했다.

## 보내는 쪽에서 막으려면

비트 11이 켜진 ZIP을 만들면 받는 쪽이 문자표를 추측할 필요가 없다. 파이썬 `zipfile`은 이름에 ASCII가 아닌 문자가 있으면 위 `a.zip`처럼 자동으로 UTF-8과 비트 11을 쓴다. 그 외 도구는 "UTF-8 파일 이름" 계열 옵션이 있는지 확인한다. 없으면 받는 사람에게 인코딩을 알려 주거나 이름을 영문으로 바꿔 보내는 수밖에 없다. 이름 칸이 규격상 "어떤 문자표인지"를 담지 못하기 때문이다.

## 다른 원인

이 글은 **압축 파일 안의 이름이 깨질 때**만 다룬다. 주소창에서 한글이 `%EC%95%88`로 바뀌는 건 전혀 다른 현상이다([주소를 복사했더니 한글이 %EC%95%88으로 바뀌는 이유](/posts/korean-url-percent-encoding/)). 한글이 UTF-8에서 몇 바이트인지는 [한글은 2글자인데 파일은 7바이트인 이유](/posts/utf8-hangul-3-bytes-len/)에서 다뤘다.
