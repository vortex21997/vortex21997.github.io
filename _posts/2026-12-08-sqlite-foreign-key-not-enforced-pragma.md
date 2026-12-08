---
title: "SQLite에 FOREIGN KEY를 걸었는데 없는 부모 행이 그냥 들어갈 때: PRAGMA foreign_keys는 연결마다 켠다"
description: "REFERENCES를 적어도 SQLite는 기본값(foreign_keys=0)에서 검사하지 않는다. 직접 돌려 본 결과와, 트랜잭션 안에서 PRAGMA가 조용히 무시되는 함정, 켜진 걸 판별하는 법."
date: 2026-12-08 20:00:00 +0900
categories: [전산학, 데이터베이스]
tags: [sqlite, foreign-key, pragma]
---

`REFERENCES users(id)`를 적었는데 없는 `user_id`가 들어가고, 부모를 지워도 `ON DELETE CASCADE`가 일어나지 않는다면 제약이 틀린 게 아니라 **꺼져 있는 것**이다. SQLite는 하위 호환 때문에 외래 키 검사를 기본으로 끄고, 연결(connection)마다 `PRAGMA foreign_keys = ON`을 해야 켠다. 게다가 이 PRAGMA는 트랜잭션 안에서 에러 없이 무시된다.

> 환경: Python 3.13.18, SQLite 3.53.1, Linux 6.18. `2026-12 기준`. 아래 출력은 모두 이 환경에서 실제로 돌린 결과다.
{: .prompt-info }

## 꺼진 상태에서 일어나는 일

```python
import sqlite3
db = sqlite3.connect(":memory:")
print(db.execute("PRAGMA foreign_keys").fetchone())
db.executescript("""
CREATE TABLE users(id INTEGER PRIMARY KEY, name TEXT);
CREATE TABLE orders(id INTEGER PRIMARY KEY,
                    user_id INTEGER REFERENCES users(id) ON DELETE CASCADE);
INSERT INTO users VALUES(1,'a');
""")
db.execute("INSERT INTO orders VALUES(1, 999)")   # users에 999는 없다
db.execute("INSERT INTO orders VALUES(2, 1)")
db.execute("DELETE FROM users WHERE id=1")
print(db.execute("SELECT * FROM orders").fetchall())
print(db.execute("PRAGMA foreign_key_check").fetchall())
```

```
(0,)
[(1, 999), (2, 1)]
[('orders', 1, 'users', 0), ('orders', 2, 'users', 0)]
```

- 기본값은 `0`이다.
- 없는 부모 999를 가진 행이 에러 없이 들어갔다.
- 부모를 지웠는데 `CASCADE`가 동작하지 않아 자식이 그대로 남았다.
- `PRAGMA foreign_key_check`는 켜져 있지 않아도 **이미 깨진 행**을 찾아 준다. 결과는 (자식 테이블, rowid, 부모 테이블, 제약 번호)다.

공식 문서의 문장:
> Foreign key constraints are disabled by default (for backwards compatibility), so must be enabled separately for each database connection.

([SQLite Foreign Key Support](https://www.sqlite.org/foreignkeys.html))

## PRAGMA를 했는데도 0일 때

위 코드 뒤에 바로 `PRAGMA foreign_keys=ON`을 하면 켜지지 않았다.

```python
db.execute("INSERT INTO orders VALUES(1, 1)")
print("in_transaction:", db.in_transaction)
db.execute("PRAGMA foreign_keys=ON")
print(db.execute("PRAGMA foreign_keys").fetchone())
db.commit()
db.execute("PRAGMA foreign_keys=ON")
print(db.execute("PRAGMA foreign_keys").fetchone())
```

```
in_transaction: True
(0,)
(1,)
```

파이썬 `sqlite3`는 기본 설정에서 INSERT 같은 변경문을 만나면 트랜잭션을 암묵적으로 연다. 그 안에서 한 PRAGMA는 에러도 경고도 없이 아무 효과가 없다. 문서도 같은 내용이다.

> Attempting to do so does not return an error; it simply has no effect.

그래서 **연결을 열자마자, 다른 SQL보다 먼저** 켠다.

```python
db = sqlite3.connect("app.db")
db.execute("PRAGMA foreign_keys = ON")
```

## 켜고 나면

```
IntegrityError FOREIGN KEY constraint failed        # 없는 부모 999 삽입
CASCADE 후: []                                       # 부모 삭제 시 자식도 삭제
IntegrityError FOREIGN KEY constraint failed        # CASCADE 없이 자식이 있는 부모 삭제
```

## 판별법

| 증상 | 원인 | 확인 |
|---|---|---|
| 에러 없이 깨진 행이 들어감 | 연결에서 꺼져 있음 | `PRAGMA foreign_keys` 값이 `0` |
| PRAGMA를 썼는데 값이 `0` | 트랜잭션 안에서 실행됨 | `db.in_transaction`이 `True` |
| 켰는데 `foreign key mismatch - "k" referencing "p"` | 부모 키가 PRIMARY KEY/UNIQUE가 아님 | 부모 컬럼에 UNIQUE 인덱스가 있는지 |

`mismatch`는 제약이 켜진 상태에서 부모 컬럼에 유일성이 없을 때 나온다(`p(a INTEGER, b TEXT)`를 `REFERENCES p(a)`로 참조해 확인했다). 문서는 부모 키가 기본 키가 아니면 UNIQUE 제약이나 UNIQUE 인덱스가 있어야 한다고 적는다.

설정은 DB 파일에 저장되지 않으므로, 한 번 켠 DB를 다른 도구(예: `sqlite3` CLI)로 열면 다시 꺼져 있다. 커넥션 풀을 쓴다면 새 연결마다 실행되는 지점에 넣어야 한다.
