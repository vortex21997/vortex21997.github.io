---
title: "글자 한 개만 쓴 워드 파일이 왜 5KB~36KB나 될까: .docx는 압축 파일 묶음"
description: "'가' 한 글자짜리 .docx가 5KB에서 36KB였습니다. .docx를 zip으로 풀어 보니 본문 외에 스타일·글꼴·테마 파일이 들어 있었고, 글자를 3000개로 늘려도 파일 크기는 거의 그대로였습니다."
date: 2026-12-19 13:00:00 +0900
categories: [컴퓨터 기초, 파일·운영체제]
tags: [docx, zip, 파일-크기]
---

**글자 한 개만 써도 워드 파일이 수 KB 이상인 것은, `.docx`가 문서 한 장이 아니라 여러 개의 XML 파일을 zip으로 묶은 꾸러미이기 때문입니다.** 본문은 그중 파일 하나일 뿐이고, 나머지(스타일·글꼴·테마·문서 정보)는 글자 수와 상관없이 항상 들어갑니다.

> 아래 수치는 이 샌드박스에서 만든 파일의 값입니다 (Linux 6.18, Python 3.13 + python-docx 1.2.0, LibreOffice 24.2.7.2). 워드(Microsoft Word)로 저장한 파일은 직접 만들어 보지 못해 값이 다를 수 있습니다.
{: .prompt-info }

## 직접 확인

`'가'` 한 글자만 쓴 문서를 두 도구로 만들어 크기를 쟀습니다.

```bash
python3 -c "import docx; d=docx.Document(); d.add_paragraph('가'); d.save('one.docx')"
printf '가\n' > lo.txt && soffice --headless --convert-to docx lo.txt
ls -l one.docx lo.docx
```

```
-rw-r--r-- 1 root root 36586 one.docx
-rw-r--r-- 1 root root  4971 lo.docx
```

같은 한 글자인데 만든 도구에 따라 5KB와 36KB로 나뉩니다. 안을 보면 이유가 보입니다. 파일 맨 앞 4바이트는 `PK\x03\x04`로, zip 파일의 시작 표시입니다. 확장자를 `.zip`으로 바꾸지 않아도 파이썬의 `zipfile`로 바로 열립니다.

```python
import zipfile
for i in zipfile.ZipFile("one.docx").infolist():
    print(f"{i.filename:35} {i.file_size:7} -> {i.compress_size:6}")
```

```
word/document.xml                   1584 ->    526
word/styles.xml                   349458 ->  12147
word/stylesWithEffects.xml        438131 ->  13625
word/theme/theme1.xml              10939 ->   1734
docProps/thumbnail.jpeg             8324 ->   1469
...(그 밖에 설정·글꼴 표 등 12개)
```

(`파일 크기 -> 압축 후 크기`, 바이트 단위.) 글자가 들어 있는 곳은 `word/document.xml` 하나이고, 압축 후 526바이트입니다. 36KB 가운데 대부분은 `styles.xml`(문단 모양 정의) 계열 두 개가 차지합니다. LibreOffice가 만든 파일은 스타일 정의가 2.7KB로 훨씬 작아서 전체가 5KB입니다.

## 글자를 늘리면 크기가 어떻게 되나

같은 방식으로 `'가'`를 3000개 쓴 문서를 만들었습니다.

```
one.docx   36586 바이트   (document.xml 1584 -> 압축 526)
many.docx  36635 바이트   (document.xml 10581 -> 압축 575)
```

글자가 3000배가 됐는데 파일은 49바이트 늘었습니다. 같은 글자의 반복이라 zip 압축이 거의 다 줄여 버렸기 때문입니다. 실제 글처럼 내용이 다양하면 더 늘겠지만, 짧은 문서에서는 **파일 크기의 대부분이 내용이 아니라 고정 비용**이라는 점은 같습니다.

## 정리

- `.docx`는 zip 안에 XML 파일을 모아 둔 형식이라 압축 프로그램으로 열어 볼 수 있습니다. 규격은 [ECMA-376(Office Open XML)](https://ecma-international.org/publications-and-standards/standards/ecma-376/)에 정의돼 있습니다. 이 글에서 규격 본문을 따로 읽어 확인하지는 않았고, 위의 실제 파일 구조로만 확인했습니다.
- 크기가 큰 문서의 원인은 대개 글자가 아니라 **이미지**입니다. 이미지는 `word/media/` 아래에 원본이 그대로 들어갑니다. 이 글에서는 이미지를 넣어 재 보지 않았습니다.
- 확장자와 내용의 관계는 [확장자를 바꾸면 파일이 바뀌나]({% post_url 2026-10-31-rename-extension-changes-file %})에, 압축해도 크기가 안 줄어드는 경우는 [zip 크기가 안 줄어드는 이유]({% post_url 2026-11-03-zip-size-not-shrinking %})에 있습니다.
