---
title: "SQLite에서 행을 지웠는데 .db 파일 크기가 그대로일 때: freelist와 VACUUM"
description: "DELETE로 행을 다 지워도 SQLite 파일은 줄지 않는다. 빈 페이지는 freelist에 남아 재사용될 뿐이고, 절반만 지우면 빈 페이지조차 생기지 않는다. PRAGMA freelist_count로 가려내고 VACUUM으로 줄이는 과정."
date: 2026-12-29 20:00:00 +0900
categories: [전산학, 데이터베이스]
tags: [sqlite, vacuum, freelist]
---

`DELETE`로 행을 지워도 SQLite의 `.db` 파일 크기는 줄지 않는다. 지운 자리는 파일 안의 빈 페이지(freelist)로 남아 다음 `INSERT`가 재사용하고, 파일을 실제로 줄이는 건 `VACUUM`이다. 다만 "빈 페이지가 생겼는데 안 줄어드는 것"과 "빈 페이지조차 안 생긴 것"은 원인이 다르다. `PRAGMA freelist_count`로 가려낸다.

환경: Linux 6.18, Python 3.13.18, SQLite 3.55.0, 페이지 크기 4096바이트 (2026-12 기준).

## 재현

행 하나가 약 1KB인 테이블에 2만 건을 넣고, 단계마다 파일 크기·전체 페이지 수·freelist 페이지 수를 찍었다.

```python
import sqlite3,os
c=sqlite3.connect('t.db',isolation_level=None)
def st(l):
    q=lambda p:c.execute('pragma '+p).fetchone()[0]
    print(f"{l:24} size={os.path.getsize('t.db'):>9} page_count={q('page_count'):>5} freelist_count={q('freelist_count'):>5}")
def fill(n,ch):
    c.execute("begin"); c.executemany("insert into t(body) values(?)",((ch*1000,) for _ in range(n))); c.execute("commit")
c.execute("create table t(id integer primary key, body text)")
fill(20000,"x"); st("1. insert 20000")
c.execute("delete from t where id%2=0"); st("2. delete even ids")
c.execute("delete from t"); st("3. delete all")
fill(10000,"y"); st("4. insert 10000 again")
c.execute("vacuum"); st("5. vacuum")
```

```text
1. insert 20000          size= 20533248 page_count= 5013 freelist_count=    0
2. delete even ids       size= 20533248 page_count= 5013 freelist_count=    0
3. delete all            size= 20533248 page_count= 5013 freelist_count= 5011
4. insert 10000 again    size= 20533248 page_count= 5013 freelist_count= 2505
5. vacuum                size= 10272768 page_count=  2508 freelist_count=    0
```

`size`는 `page_count × 4096`과 정확히 맞는다(5013 × 4096 = 20533248).

## 단계별로 보면

- **2단계, 절반을 지웠는데 freelist가 0.** 페이지 하나에 행이 약 4개 들어 있고, 짝수 id만 지우면 모든 페이지에 행이 남는다. 페이지 안에 빈 자리는 생겼지만 **페이지 통째로는 비지 않았으므로** freelist에 들어가지 않는다. 이 빈 자리는 `freelist_count`에 잡히지 않는다.
- **3단계, 전부 지우면 freelist가 5011.** 비워진 페이지가 freelist로 간다. 그래도 파일 크기는 그대로다.
- **4단계, 다시 넣으면 파일이 안 커진다.** 새 행 1만 건(약 2500페이지)이 freelist 페이지를 가져다 썼다(5011 → 2505). 그래서 "지웠는데 안 줄어든다"는 걱정은 대개 같은 DB에 계속 쓰는 한 문제가 아니다.
- **5단계, `VACUUM`으로 비로소 줄었다.** 남은 데이터만 새 파일로 다시 써서 5013페이지가 2508페이지가 됐다.

## 판별법

| `PRAGMA freelist_count` | 의미 | 할 일 |
|---|---|---|
| 큼 | 빈 페이지가 있다. 파일은 줄지 않았지만 다음 INSERT가 재사용한다 | 파일 크기가 문제일 때만 `VACUUM` |
| 0 인데 지운 양이 많음 | 페이지 안에 빈 자리가 흩어져 있다 | `VACUUM`이 페이지를 다시 채운다 |

## VACUUM 쓸 때 알아둘 것

[SQLite 문서](https://www.sqlite.org/lang_vacuum.html)에 따르면 `VACUUM`은 DB 내용을 임시 파일에 다시 쓴 뒤 원본에 덮어쓰는 방식이고, 그래서 **원본 크기의 최대 2배까지 여유 디스크 공간이 필요하다.** `auto_vacuum=FULL`이 아니면 대량 삭제 뒤에 파일이 줄지 않는다는 설명도 같은 문서에 있다. `freelist_count`는 [PRAGMA 문서](https://www.sqlite.org/pragma.html)에 있다.

> 위 출력은 이 샌드박스에서 직접 돌린 값이다. 2배 공간 요구와 `auto_vacuum` 동작은 문서를 읽은 것이고 직접 재지 않았다.
{: .prompt-info }
