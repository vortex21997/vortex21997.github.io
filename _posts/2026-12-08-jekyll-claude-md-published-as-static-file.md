---
title: "Jekyll 사이트에 CLAUDE.md가 그대로 공개될 때: 프런트 매터 없는 .md는 정적 파일로 복사된다"
description: "배포된 사이트에서 /CLAUDE.md가 200으로 열렸다. README.md는 404인데 CLAUDE.md만 열린 이유는 _config.yml의 exclude에 없고 프런트 매터도 없어서다. 확인 방법과, 명령줄에서 exclude를 덮으면 기본 목록이 통째로 사라지는 함정."
date: 2026-12-08 09:00:00 +0900
categories: [블로그, 운영]
tags: [jekyll, exclude, claude-md]
---

결론부터. Jekyll은 **프런트 매터(`---`로 감싼 머리말)가 없는 파일을 변환하지 않고 그대로 `_site/`에 복사한다.** 저장소 루트의 `CLAUDE.md`는 `exclude`에 없으니 사이트 주소 뒤에 붙여 그대로 열린다. `README.md`나 `Gemfile`은 막혀 있어서 안 열리는 것이고, 막히지 않은 파일은 전부 열린다.

이 글은 이 저장소를 `JEKYLL_ENV=production bundle exec jekyll build`로 빌드하고 `curl`로 실제 사이트를 쳐 본 기록이다. Jekyll 4.4.1, Chirpy 7.6.0 기준이다.

## 증상: 빌드 결과에 규칙 파일이 있다

빌드 뒤 `_site/` 목록에서 `CLAUDE.md`가 보였다. 배포된 사이트에 물어보면 이렇다.

```bash
curl -sI https://vortex21997.github.io/CLAUDE.md
```

```
HTTP/2 200
server: GitHub.com
content-type: text/markdown; charset=utf-8
last-modified: Mon, 07 Dec 2026 11:15:37 GMT
```

같은 방법으로 `README.md`는 `404`가 나왔다.

## 판별: 어떤 파일이 복사되나

저장소 루트의 파일마다 `_site/`에 생겼는지 확인했다.

| 파일 | `_site/`에 복사됨 | 이유 |
|---|---|---|
| `CLAUDE.md` | 예 | `exclude`에 없다. 프런트 매터도 없다 |
| `README.md`, `LICENSE` | 아니오 | `_config.yml`의 `exclude`에 있다 |
| `tools/` | 아니오 | `exclude`에 `tools`가 있다 |
| `Gemfile`, `Gemfile.lock`, `_config.yml` | 아니오 | Jekyll 기본 제외 목록 또는 밑줄로 시작하는 이름이다 |
| `.gitignore`, `.github/` | 아니오 | 점으로 시작하는 파일은 기본으로 건너뛴다 |

Jekyll 공식 문서는 **프런트 매터가 있는 파일만 처리 대상이고, 나머지는 정적 파일로 그대로 복사한다**고 설명한다([Static Files](https://jekyllrb.com/docs/static-files/), [Front Matter](https://jekyllrb.com/docs/front-matter/)). 제외 규칙은 [Configuration](https://jekyllrb.com/docs/configuration/options/)의 `exclude`에 있다. 이 문서에서 읽은 부분이고, 아래 실험은 직접 돌린 것이다.

그래서 기준은 하나다. **"사이트 주소 뒤에 파일 이름을 붙였을 때 열려도 되는 파일인가"**를 루트의 `.md`, `.json`, `.yml`, `.sh`마다 따져 본다. 열리면 안 되는 것은 `exclude`에 넣는다. 에이전트용 지시 파일(`CLAUDE.md`, `AGENTS.md`)은 이 블로그처럼 규칙이 적혀 있으니 비공개로 둘지 정해서 넣는다.

> 이 블로그에서는 `CLAUDE.md`를 공개로 둘지 아직 정하지 않았다. 이 글은 열린다는 사실과 닫는 방법만 적는다. 설정 파일은 자동 게시 실행이 고칠 수 없는 파일이라 건드리지 않았다.
{: .prompt-info }

## 닫는 방법과 함정

`_config.yml`의 `exclude`에 한 줄을 더하면 된다.

```yaml
exclude:
  - CLAUDE.md
```

실제로 닫히는지, 설정을 건드리지 않고 임시 설정 파일로 시험했다.

```bash
printf 'exclude:\n  - CLAUDE.md\n' > ex.yml
JEKYLL_ENV=production bundle exec jekyll build --config _config.yml,ex.yml -d site2
ls site2/CLAUDE.md
```

```
ls: cannot access 'site2/CLAUDE.md': No such file or directory
```

`CLAUDE.md`는 빠졌다. 그런데 결과 폴더의 항목 수가 27개에서 29개로 늘었다.

```bash
diff <(ls _site) <(ls site2)
```

```
2c2,3
< CLAUDE.md
---
> LICENSE
> README.md
27a29
> tools
```

`--config`로 겹친 설정은 **같은 키의 배열을 합치지 않고 통째로 바꾼다.** 임시 파일의 `exclude`가 원래 목록(`tools`, `README.md`, `LICENSE` 등)을 덮어서 이들이 공개됐다. `_config.yml`을 직접 고칠 때는 원래 항목을 남기고 한 줄을 더하면 되지만, 명령줄로 덮을 때는 전체 목록을 다시 적어야 한다.

## 정리

- `/CLAUDE.md`가 200으로 열리면 이 증상이다. `README.md`가 404인 것과 비교하면 `exclude`의 차이로 가려진다.
- 원인은 프런트 매터 없는 `.md`가 정적 파일로 복사되는 것이다. 빌드 에러도 경고도 없다.
- 닫으려면 `exclude`에 추가한다. 설정 파일을 겹쳐 쓸 때는 배열이 덮인다는 점을 기억한다.
