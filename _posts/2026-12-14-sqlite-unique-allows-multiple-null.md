---
title: "UNIQUE 컬럼인데 NULL이 여러 개 들어갈 때: SQLite는 NULL끼리 서로 다른 값으로 본다"
description: "email TEXT UNIQUE에 NULL을 두 번 넣어도 에러가 없다. NULL은 UNIQUE 검사에서 서로 다른 값이라서이며, NULL까지 막으려면 ifnull을 건 표현식 인덱스를 쓴다. SQLite 3.53.1에서 확인."
date: 2026-12-14 20:00:00 +0900
categories: [전산학, 데이터베이스]
tags: [sqlite, unique, null]
---

`email TEXT UNIQUE`로 만들었는데 email이 비어 있는 행(`NULL`)이 몇 개든 들어간다. 버그가 아니라 규칙이다. SQLite는 UNIQUE 검사에서 **NULL을 다른 NULL과 같지 않은 값**으로 취급한다. NULL도 한 번만 허용하려면 `ifnull`을 건 표현식 UNIQUE 인덱스를 따로 만들어야 한다.

> 실행 환경: Python `sqlite3`, SQLite 3.53.1 (샌드박스). 2026-12 기준.
{: .prompt-info }

## 직접 확인

```python
import sqlite3
c = sqlite3.connect(':memory:')
c.execute("create table u(id integer primary key, email text unique)")
for v in ['a@x', None, None]:
    c.execute("insert into u(email) values(?)", (v,))
print(c.execute("select * from u").fetchall())
```

```
[(1, 'a@x'), (2, None), (3, None)]
```

NULL이 두 번 들어갔다. 같은 `'a@x'`를 다시 넣으면 막힌다.

```
IntegrityError UNIQUE constraint failed: u.email
```

## 왜 그런가

SQL에서 `NULL = NULL`은 참이 아니라 "알 수 없음"이다. 그래서 두 NULL은 "같은 값"이 아니고, UNIQUE는 같은 값이 두 번 있을 때만 막는다. SQLite 문서도 이렇게 적는다. ([CREATE TABLE](https://www.sqlite.org/lang_createtable.html), [NULL Handling in SQLite](https://www.sqlite.org/nulls.html))

> For the purposes of UNIQUE constraints, NULL values are considered distinct from all other values, including other NULLs.

비교 연산으로도 같은 결과가 나온다.

```python
c.execute("select null=null, null is null, "
          "(select count(*) from u where email=null), "
          "(select count(*) from u where email is null)")
```

```
[(None, 1, 0, 2)]
```

`null=null`은 `NULL`(파이썬에선 `None`)이고, `email = NULL`로는 0행이 잡힌다. NULL 행은 `IS NULL`로만 찾아진다. 개수도 다르게 센다.

```
select count(*), count(distinct email) from u  →  (3, 1)
```

행은 3개지만 `count(distinct email)`은 NULL을 빼고 세므로 1이다.

## 복합 UNIQUE도 마찬가지

```python
c.execute("create table v(a,b,unique(a,b))")
c.execute("insert into v values(1,null)")
c.execute("insert into v values(1,null)")   # 에러 없음
```

```
[(1, None), (1, None)]
```

`(1, NULL)`이 두 번 들어간다. 컬럼 하나라도 NULL이면 그 조합은 다른 행과 같다고 보지 않는다.

## NULL도 하나만 허용하려면

NULL을 빈 문자열 같은 값으로 바꿔서 인덱스를 거는 방법이다.

```python
c.execute("create table w(email text)")
c.execute("create unique index w_e on w(ifnull(email,''))")
c.execute("insert into w values(null)")
c.execute("insert into w values(null)")
```

```
IntegrityError UNIQUE constraint failed: index 'w_e'
```

NULL이 두 번째에 막힌다. 다만 `''`도 같은 값으로 취급돼서 `insert into w values('')`도 같은 에러로 막힌다. 빈 문자열과 NULL을 구분해야 하는 컬럼에는 맞지 않는다.

## 판별법

| 증상 | 원인 |
|---|---|
| UNIQUE 컬럼에 같은 값이 두 번 들어감 | 그 값이 NULL이다 → `select count(*) from t where col is null` |
| `where col = NULL`이 항상 0행 | 비교가 아니라 `IS NULL`을 써야 한다 |
| 중복 에러가 나야 하는데 안 남 | 복합 UNIQUE의 컬럼 중 하나가 NULL이다 |

이 동작은 DB마다 다를 수 있다. 이 글에서는 SQLite 3.53.1에서만 돌려 봤고, 다른 DB는 각 공식 문서를 확인해야 한다. 이전에 [`NOT IN`과 NULL](/posts/sql-not-in-subquery-null-returns-no-rows/) 글에서 본 것도 같은 뿌리, 즉 NULL은 어떤 값과도 같다고 할 수 없다는 규칙이다.
