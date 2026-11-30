---
title: "영어 파일 이름은 255자까지 되는데 한글은 85자에서 막히는 이유: 'File name too long'"
description: "리눅스 ext4에서 '가'를 85번 쓴 파일은 만들어지고 86번째에서 'File name too long'(errno 36)이 난다. 한도가 글자 수가 아니라 255바이트이고 한글은 글자당 3바이트이기 때문이며, 윈도우 문서는 다른 기준(문자 255, 전체 경로 260)을 쓴다."
date: 2026-11-30 13:00:00 +0900
categories: [컴퓨터 기초, 파일·운영체제]
tags: [파일이름, utf-8, ENAMETOOLONG]
---

**파일 이름의 길이 한도는 "글자 수"가 아니라 "바이트 수"일 수 있습니다.** 리눅스의 일반적인 파일시스템(ext4)은 이름 하나를 255바이트까지 허용합니다. 영문 `a`는 1바이트라 255자까지 되지만, 한글 한 글자는 3바이트라 85자(255바이트)에서 멈춥니다. 86자째에서 아래 메시지가 나옵니다.

```
touch: cannot touch '가가가…': File name too long
```

> 바이트(byte)는 컴퓨터가 글자를 저장하는 최소 단위입니다. 영문자는 1바이트, 한글은 UTF-8이라는 저장 방식에서 3바이트를 씁니다. 이 차이는 [한글 2글자가 파일에서 7바이트인 이유](/posts/utf8-hangul-3-bytes-len/)에서 따로 봤습니다.
{: .prompt-info }

## 직접 돌려본 결과

환경: Linux 6.18, 파일시스템 ext4, Python 3.11. 이름 하나만 바꿔 가며 파일을 만들어 봤습니다.

```python
import os
for n in (85, 86, 255, 256):
    for ch in ('가', 'a'):
        name = ch * n
        try:
            open(name, 'w').close(); r = 'OK'; os.remove(name)
        except OSError as e:
            r = f'{e.errno} {e.strerror}'
        print(ch, n, len(name.encode()), r)
```

실제 출력(가운데 숫자가 UTF-8 바이트 수):

```
가 85 255 OK
a 85 85 OK
가 86 258 36 File name too long
a 86 86 OK
가 255 765 36 File name too long
a 255 255 OK
가 256 768 36 File name too long
a 256 256 36 File name too long
```

- `가` 85개 = 255바이트 → 성공, 86개 = 258바이트 → 실패
- `a`는 255개(255바이트)까지 성공, 256개에서 실패

즉 판단 기준은 글자 수와 무관하게 **바이트 합계가 255 이하인가**입니다. `36`은 리눅스 오류 번호 `ENAMETOOLONG`이고 문구가 `File name too long`입니다.

한도 값은 시스템에 물어볼 수 있습니다.

```
$ python3 -c "import os;print(os.pathconf('.','PC_NAME_MAX'),os.pathconf('.','PC_PATH_MAX'))"
255 4096
```

[`pathconf(3)` 매뉴얼](https://man7.org/linux/man-pages/man3/pathconf.3.html)은 `_PC_NAME_MAX`를 "해당 디렉터리에서 만들 수 있는 파일 이름의 최대 길이"로 설명하며, 값이 파일시스템마다 다를 수 있다고 합니다. 매뉴얼에는 단위(바이트/글자)가 적혀 있지 않습니다. 위 표에서 본 것은 이 샌드박스(ext4)에서 바이트로 세어졌다는 사실까지입니다. 다른 파일시스템에서는 같다고 장담하지 않습니다.

## 파일 이름 vs 전체 경로

위 255는 `폴더/폴더/파일` 중 **이름 하나**의 한도입니다. 이 환경에서 경로 전체의 한도는 4096(`PC_PATH_MAX`)로 따로 나옵니다. 이름 하나가 긴지 경로 전체가 긴지는 이름 하나의 바이트 수를 세어 보면 가려집니다. 255바이트를 넘으면 이름 문제이고, 넘지 않는데 실패하면 경로 전체를 의심하세요(경로 쪽 실패는 이번에 직접 재현하지 않았습니다).

## 윈도우는 기준이 다르다

[Microsoft 문서(Maximum Path Length Limitation)](https://learn.microsoft.com/en-us/windows/win32/fileio/maximum-file-path-limitation)에 따르면 Windows API의 경로 길이는 `MAX_PATH`, 즉 **260글자**입니다(드라이브 문자·콜론·역슬래시·끝의 널 문자 포함). 이름 하나의 한도는 `GetVolumeInformation`이 돌려주는 값이며 "보통 255글자"라고 쓰여 있습니다. 즉 윈도우 쪽은 바이트가 아니라 글자 단위로 설명하므로, 한글이 3바이트라는 이유로 85자에서 막히는 일은 문서상으로는 나오지 않습니다. 다만 이 환경은 리눅스라 윈도우에서는 돌려보지 못했습니다. 문서에서 읽은 것만 적은 부분입니다.

윈도우에서 한글 폴더 이름이 길게 겹쳐 260을 넘기면, 같은 문서의 "Enable long paths" 절에 따라 `LongPathsEnabled` 레지스트리 값을 `1`로 두고 프로그램도 `longPathAware`를 선언해야 한도가 풀립니다. 레지스트리만 바꿔서는 안 풀리고, 해당 프로그램이 지원해야 한다고 문서가 적고 있습니다.

## 정리: 어떻게 가려내나

| 상황 | 확인 | 풀이 |
|---|---|---|
| 리눅스에서 이름 하나가 길다 | 이름의 UTF-8 바이트 수가 255 초과 (`printf %s "이름" \| wc -c`) | 이름을 줄인다 (한글 85자 이내) |
| 이름은 짧은데 안 된다 | 폴더 경로까지 합친 전체 길이 확인 | 폴더 깊이·이름을 줄인다 |
| 윈도우에서 경로 260 넘음 | 경로 글자 수 확인 | 이름을 줄이거나 긴 경로 설정 + 지원하는 프로그램 사용 |
