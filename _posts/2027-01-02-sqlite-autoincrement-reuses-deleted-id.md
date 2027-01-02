---
title: "SQLite에서 지운 행의 id가 새 행에 다시 붙을 때: INTEGER PRIMARY KEY와 AUTOINCREMENT의 차이"
description: "INTEGER PRIMARY KEY만 쓰면 맨 끝 행을 지운 뒤 그 id가 재사용된다. AUTOINCREMENT는 sqlite_sequence에 최댓값을 따로 기억해 막는다. 두 경우를 직접 돌려 비교했다."
date: 2027-01-02 20:00:00 +0900
categories: [전산학, 데이터베이스]
tags: [sqlite, autoincrement, rowid]
---

**결론부터.** `id INTEGER PRIMARY KEY`만 쓰면 SQLite는 새 행에 "지금 테이블의 최댓값 + 1"을 준다. 그래서 가장 큰 id의 행을 지우면 그 번호가 다음 행에 그대로 다시 붙는다. 한 번 쓴 번호를 다시 쓰지 않으려면 `AUTOINCREMENT`를 붙여야 하고, 이 경우 SQLite는 `sqlite_sequence` 테이블에 "지금까지 나온 최댓값"을 따로 적어 둔다.

환경: Python 3.13.18, SQLite 3.55.0, Linux 6.18. 기준 문서: [SQLite AUTOINCREMENT](https://www.sqlite.org/autoinc.html) (2027-01 확인).

## 같은 순서로 넣고 지워 보기

`AUTOINCREMENT`가 있는 테이블 `b`와 없는 테이블 `a`에 같은 일을 했다. 세 행을 넣고, id 3을 지우고, 새 행을 넣는다.

```python
import sqlite3
c=sqlite3.connect(":memory:",isolation_level=None)
c.execute("create table a(id integer primary key, v text)")
c.execute("create table b(id integer primary key autoincrement, v text)")
for t in "ab":
    for v in "xyz": c.execute(f"insert into {t}(v) values(?)",(v,))
    c.execute(f"delete from {t} where id=3")
    c.execute(f"insert into {t}(v) values('new')")
    print(t,"삭제 후 새 행 id:",c.execute(f"select max(id) from {t}").fetchone()[0])
print("sqlite_sequence:",c.execute("select * from sqlite_sequence").fetchall())
```

```
a 삭제 후 새 행 id: 3
b 삭제 후 새 행 id: 4
sqlite_sequence: [('b', 4)]
```

`a`는 3을 다시 썼고, `b`는 4를 줬다. 다른 테이블이 아닌 `b`만 `sqlite_sequence`에 행이 생겼다.

## 전부 지운 뒤에는

```
전부 지운 뒤 a: [(1,)]  b: [(5,)]
```

`a`는 비어 있으면 1부터 다시 시작한다. `b`는 5다. 문서의 표현대로 AUTOINCREMENT는 "지금까지 존재한 최댓값보다 큰" 번호를 보장한다.

> 이 차이가 실제로 문제가 되는 곳: 주문 번호나 게시글 번호를 URL에 쓰는데, 마지막 글을 지우고 새 글을 쓰면 옛 URL이 새 글로 연결된다. 외부에 공개한 id는 재사용되지 않게 `AUTOINCREMENT`를 고려한다.
{: .prompt-warning }

## 최댓값에 닿으면: 한쪽은 무작위, 한쪽은 실패

id로 `9223372036854775807`(64비트 정수 최댓값)을 넣은 뒤 id를 생략하고 넣어 봤다.

```
a max 뒤 자동 id: [(5,), (1743694071050097964,), (9223372036854775807,)]
b OperationalError database or disk is full
```

`a`는 문서 설명대로 임의의 빈 번호를 찾아 넣었다. `b`는 `database or disk is full`(SQLITE_FULL)로 실패했다. 디스크가 찬 게 아니라 **더 줄 번호가 없다**는 뜻이다. 이 메시지를 붙여넣고 검색해 오는 경우 용량이 아니라 id 최댓값부터 본다. 문서에 따르면 `AUTOINCREMENT` 없이도 빈 번호를 "합리적인 횟수" 안에 못 찾으면 같은 오류가 난다.

> 실험 중 확인: 이 오류가 난 트랜잭션 안에 다른 작업이 있으면 함께 롤백됐다. 처음 스크립트에서 `isolation_level`을 기본값으로 뒀더니 오류 뒤 앞선 삭제·삽입이 모두 사라져 있었다. 위 결과는 자동 커밋 모드로 다시 돌린 것이다.
{: .prompt-info }

## 판별법

- 지운 id가 다시 나타난다 → 테이블 정의에 `AUTOINCREMENT`가 없는 것이다. `select sql from sqlite_master where name='테이블'`로 확인한다.
- `sqlite_sequence`에 그 테이블 행이 있다 → `AUTOINCREMENT` 테이블이다.
- `AUTOINCREMENT`는 단조 증가만 보장하고 연속은 보장하지 않는다(롤백 안 된 삭제·실패한 삽입으로 빈 번호가 생긴다).

문서는 `sqlite_sequence`를 직접 고칠 수 있지만 번호 생성이 어긋날 수 있다고 경고한다.
