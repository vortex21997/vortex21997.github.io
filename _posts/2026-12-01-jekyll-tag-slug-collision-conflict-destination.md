---
title: "Jekyll 빌드에 'The following destination is shared by multiple files'가 뜰 때: 공백과 하이픈만 다른 태그"
description: "tags/파일-디스크립터/index.html이 두 파일로 만들어진다는 Conflict 경고의 원인은 '파일 디스크립터'와 '파일-디스크립터' 두 태그가 같은 슬러그가 되는 것이었다. 어느 글이 태그 페이지에서 사라지는지와 충돌 태그를 한 번에 찾는 명령을 정리했다."
date: 2026-12-01 09:00:00 +0900
categories: [블로그, 운영]
tags: [jekyll-archives, 태그 슬러그, 빌드 경고]
---

**경고의 원인은 표기만 다른 두 태그가 같은 URL 슬러그가 되는 것이다.** 이 블로그에서 `파일 디스크립터`(공백)와 `파일-디스크립터`(하이픈)를 따로 쓴 탓에 태그 페이지 파일이 두 번 만들어졌고, 한 글이 태그 페이지에서 빠졌다. 빌드는 실패하지 않고 종료 코드도 0이라 로그를 안 보면 모른다.

> 2026-12 기준. Jekyll 4.4.1, jekyll-archives 2.3.0, jekyll-theme-chirpy 7.6.0에서 직접 빌드한 결과다.
{: .prompt-info }

## 증상

`JEKYLL_ENV=production bundle exec jekyll build` 출력에 다음이 섞여 있었다. 원문 그대로다.

```text
          Conflict: The following destination is shared by multiple files.
                    The written file may end up with unexpected contents.
                    /home/user/vortex21997.github.io/_site/tags/파일-디스크립터/index.html
                     - tags/파일-디스크립터/index.html
                     - tags/파일-디스크립터/index.html
```

같은 경로가 두 줄 나오는 게 단서다. 파일이 둘인데 목적지가 하나라는 뜻이다. 글 파일 두 개가 같은 `permalink`를 갖는 경우에도 같은 문구가 나오므로, 경로가 `/tags/…`로 시작하는지 먼저 본다.

## 원인: 슬러그가 같다

태그 페이지는 jekyll-archives가 태그마다 하나씩 만든다. 주소에는 태그 이름이 슬러그로 바뀌어 들어간다. Jekyll의 `slugify`로 두 표기를 돌려 봤다.

```console
$ bundle exec ruby -rjekyll -e 'p Jekyll::Utils.slugify("파일 디스크립터"), Jekyll::Utils.slugify("파일-디스크립터")'
"파일-디스크립터"
"파일-디스크립터"
```

공백이 하이픈으로 바뀌니 두 표기는 같은 주소가 된다. 이 블로그에서는 이 두 글이 각각 다른 표기를 쓰고 있었다.

```console
$ grep -n -E '^tags:.*디스크립터' _posts/*.md
_posts/2026-11-11-deleted-file-space-not-freed-open-fd.md:6:tags: [unlink, lsof, proc, 파일-디스크립터]
_posts/2026-11-21-emfile-too-many-open-files-soft-hard-limit.md:6:tags: [emfile, ulimit, rlimit, 파일 디스크립터]
```

## 결과: 한 글이 태그 페이지에서 빠진다

경고 문구대로 "나중에 쓴 파일이 이긴다". 빌드된 `_site/tags/파일-디스크립터/index.html`의 제목은 이렇고,

```text
파일 디스크립터 1
```

그 페이지의 글 목록에는 `emfile-too-many-open-files-soft-hard-limit` 한 편뿐이었다. `deleted-file-space-not-freed-open-fd`는 목록에 없다. 태그 목록 페이지(`/tags/`)는 두 표기를 따로 세어 각각 `1`로 보여 주는데, 두 링크는 같은 주소로 간다.

반대로 글 쪽의 태그 링크는 둘 다 같은 주소를 가리켰다.

```text
/tags/%ED%8C%8C%EC%9D%BC-%EB%94%94%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%84%B0/
```

그래서 `open-fd` 글의 `파일-디스크립터` 태그를 눌러 가면 자기 글이 없는 페이지가 나온다. 독자 눈에는 잘 안 보이는 고장이다.

## 판별법: 이 경고가 맞나

| 확인 | 태그 슬러그 충돌 | 같은 permalink 충돌 |
|---|---|---|
| 경고의 경로 | `/tags/…` (또는 `/categories/…`) | `/posts/…` |
| 원인이 있는 곳 | 글 front matter의 `tags` | 슬러그가 같은 파일명 |
| 확인 명령 | 아래 스크립트 | `ls _posts \| sed 's/^[0-9-]*//' \| sort \| uniq -d` |

## 충돌 태그를 한 번에 찾기

Jekyll의 `slugify`를 그대로 써서 슬러그별로 묶고, 표기가 둘 이상인 것만 출력한다.

```bash
grep -h '^tags:' _posts/*.md | tr -d '[]' | cut -c7- | tr ',' '\n' | sed 's/^ *//' \
 | bundle exec ruby -rjekyll -e '
   h = Hash.new { |a, k| a[k] = [] }
   STDIN.each_line { |l| t = l.chomp; next if t.empty?; h[Jekyll::Utils.slugify(t)] |= [t] }
   h.each { |k, v| puts "#{k}\t#{v.inspect}" if v.size > 1 }'
```

이 저장소에서의 실제 출력은 한 줄이었다.

```text
파일-디스크립터	["파일-디스크립터", "파일 디스크립터"]
```

같은 방식으로 `slugify`를 돌려 보면 `C++`와 `c#`도 둘 다 `"c"`가 된다. 기호만 다른 태그를 쓸 때도 같은 충돌이 난다. (두 값만 확인했고, 다른 기호는 돌려 보지 않았다.)

## 해결

태그 표기를 하나로 통일하면 된다. 이 블로그의 규칙은 "공백이 들어간 태그는 공백으로 쓴다"(`파일 크기`, `파일 디스크립터`)로 가는 편이 기존 태그 대부분과 맞다. 새 글을 쓰기 전에 기존 태그를 확인하라는 점검 명령도 이 충돌을 못 거른다. 철자가 달라도 같은 슬러그인지는 눈으로 보이지 않기 때문이다. 위 스크립트를 발행 전 점검에 넣는 쪽이 낫다.

이 글은 원인과 판별법만 다룬다. 이미 발행된 두 글의 태그 표기는 이 글에서 고치지 않았다.

관련 글: 배포 때 빌드 로그를 같이 보는 습관은 [하루 3편을 올리는데 feed.xml에는 5편만 있을 때](/posts/chirpy-feed-xml-only-5-entries/)와 비슷한 맥락이다. 빌드가 "성공"이어도 결과물이 어긋나 있는 경우다.
