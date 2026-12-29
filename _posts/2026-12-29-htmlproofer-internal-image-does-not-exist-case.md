---
title: "html-proofer에 'internal image ... does not exist'가 뜰 때: Jekyll 빌드는 조용히 성공한다"
description: "이미지 파일명을 대소문자만 틀리게 적어도, 파일이 아예 없어도 jekyll build는 경고 없이 끝나고 깨진 이미지 태그가 배포 직전 html-proofer에서야 잡힌다. 두 경우를 가려내는 방법과 media_subpath 확인법."
date: 2026-12-29 09:00:00 +0900
categories: [블로그, 운영]
tags: [html-proofer, jekyll, media_subpath]
---

글에 넣은 이미지가 `internal image ... does not exist`로 검사에서 떨어질 때, 원인은 둘 중 하나다. **파일이 없거나, 파일명의 대소문자가 다르거나.** `jekyll build`는 어느 쪽이든 경고 없이 성공하므로 이 메시지가 처음 보는 신호다. 환경은 Jekyll 4.4.1, Chirpy 7.6.0, html-proofer 5.2.3이고, 아래는 샌드박스(Linux)에서 직접 돌린 결과다.

## 재현

`media_subpath`를 쓰는 글에 이미지 세 개를 넣었다. 실제 파일은 `ok.png` 하나뿐이다.

```markdown
---
media_subpath: /assets/img/posts/tmp-img-test/
---
![ok](ok.png)

![wrong](Ok.png)

![missing](nofile.webp)
```

`JEKYLL_ENV=production bundle exec jekyll build`는 오류도 경고도 없이 끝났다. 생성된 HTML을 보면 세 이미지 모두 `<img>`가 만들어져 있다.

```html
<img src="/assets/img/posts/tmp-img-test/ok.png" alt="ok" loading="lazy">
<img src="/assets/img/posts/tmp-img-test/Ok.png" alt="wrong" loading="lazy">
```

Jekyll은 마크다운을 HTML로 바꿀 뿐 `src`가 가리키는 파일이 있는지는 보지 않는다. 그래서 확인은 배포 워크플로의 `Test site` 단계(`htmlproofer _site --disable-external`)에서 일어난다.

```
Checking 1292 internal links
...
For the Images check, the following failures were found:

* At _site/posts/tmp-img-test/index.html:1:

  internal image /assets/img/posts/tmp-img-test/Ok.png does not exist

* At _site/posts/tmp-img-test/index.html:1:

  internal image /assets/img/posts/tmp-img-test/nofile.webp does not exist

For the Links > Internal check, the following failures were found:

* At _site/posts/tmp-img-test/index.html:1:

  internally linking to /assets/img/posts/tmp-img-test/Ok.png, which does not exist
...
HTML-Proofer found 4 failures!
```

종료 코드는 `1`이어서 `deploy` 잡까지 가지 못하고 배포가 멈춘다. 이미지 하나당 `Images`와 `Links > Internal` 두 건이 같이 나오므로, 이미지 두 개가 틀리면 실패 4건이다.

## 판별법: 대소문자인가, 없는 파일인가

메시지의 경로(`/assets/img/posts/tmp-img-test/Ok.png`)를 그대로 `ls`에 넣고, 대소문자를 무시하고 한 번 더 찾는다.

```bash
ls assets/img/posts/tmp-img-test/
# ok.png
ls assets/img/posts/tmp-img-test/ | grep -i '^ok.png$'
# ok.png
```

- 무시하고 찾았더니 **나온다** → 파일은 있고 글에 적은 철자의 대소문자가 다르다. 글을 고친다.
- 무시해도 **안 나온다** → 파일이 없다. 변환 단계(`tools/optimize-image.py`)를 빼먹었거나 슬러그 폴더 이름이 다르다.

대소문자 쪽은 로컬이 대소문자를 구분하지 않는 파일 시스템(Windows, 기본 설정의 macOS)이면 미리보기에서는 이미지가 멀쩡히 뜨고 CI의 Linux에서만 실패한다. 이 블로그의 "로컬에서는 되는데 배포에서 안 된다"는 증상은 이 경우를 먼저 의심한다. (Windows·macOS에서의 동작은 이 실행에서 확인하지 못했다. 위 재현은 Linux 한 환경의 결과다.)

## 예방

푸시 전에 같은 검사를 로컬에서 돌린다. 로케일을 UTF-8로 두지 않으면 검사 수가 0으로 나와 거짓 성공이 되므로 먼저 `export LC_ALL=C.UTF-8`을 한다([관련 글]({% post_url 2026-10-28-htmlproofer-zero-links-locale %})).

```bash
export LC_ALL=C.UTF-8
JEKYLL_ENV=production bundle exec jekyll build
bundle exec htmlproofer _site --disable-external
echo $?   # 0이어야 통과, 그리고 위 출력의 "Checking N internal links"가 0이 아니어야 한다
```

> 이 글의 근거는 위 재현 실행의 출력이다. 임시 글과 이미지는 검증 뒤 지웠다.
{: .prompt-info }
