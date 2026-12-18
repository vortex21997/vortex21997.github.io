---
title: "SQLite INTEGER 컬럼에 'abc'가 에러 없이 들어갈 때: 컬럼 타입은 '선호'일 뿐이다"
description: "id INTEGER 컬럼에 'abc'를 넣었는데 에러가 없다. SQLite의 타입 친화성(affinity)이 값을 변환하는 규칙과 typeof()로 확인하는 법, 엄격하게 막는 STRICT 테이블을 실행 결과로 본다."
date: 2026-12-18 20:00:00 +0900
categories: [전산학, 데이터베이스]
tags: [sqlite, typeof, strict]
---

`id INTEGER` 컬럼에 `'abc'`를 넣었는데 에러가 나지 않는다. SQLite에서 컬럼의 타입은 "이 타입으로 바꿀 수 있으면 바꿔 둔다"는 **선호(type affinity)**일 뿐, 값의 타입을 강제하지 않기 때문이다. 막으려면 테이블을 `STRICT`로 만든다. 아래는 SQLite 3.53.1, Python `sqlite3`로 직접 돌린 결과다.

## 들어가는 값 확인하기

```python
c.execute("create table t(id integer)")
c.execute("insert into t values('abc')")
print(c.execute("select id, typeof(id) from t").fetchall())
```

```
[('abc', 'text')]
```

`typeof()`는 값 하나하나가 실제로 어떤 타입으로 저장됐는지 알려 준다. 컬럼이 아니라 **값**이 타입을 갖는다.

## 변환되는 것과 안 되는 것

같은 컬럼에 문자열 네 개를 넣고 `typeof`를 봤다.

```
INSERT 'abc'     -> ('abc', 'text')
INSERT '12abc'   -> ('12abc', 'text')
INSERT ' 12 '    -> (12, 'integer')
INSERT '1.0'     -> (1, 'integer')
```

숫자로 온전히 읽히는 문자열(`' 12 '`, `'1.0'`)은 정수로 바뀌어 저장되고, 아니면 문자열 그대로 남는다. 에러는 어느 쪽에도 없다. 그래서 `ORDER BY id`는 숫자와 문자열이 섞여 나온다.

```
[(1,), (12,), ('12abc',), ('abc',)]
```

TEXT 컬럼 쪽도 같은 규칙이다. `name text`에 정수 `5`를 넣으면 `'5'`(text)로 저장됐다. 반대로 `REAL` 컬럼에 `1`을 넣으면 `1.0`(real)이 됐다.

## 판별법

| 증상 | 확인 | 뜻 |
|---|---|---|
| 숫자 컬럼에 엉뚱한 글자가 들어 있다 | `select typeof(id), count(*) from t group by 1` | `text`가 하나라도 있으면 변환 못 한 값이 들어온 것 |
| 정수로 넣었는데 비교가 안 맞는다 | `typeof(컬럼)`과 `typeof(비교값)` | 서로 다르게 저장된 값이 섞여 있다 |

## 막는 방법: STRICT

테이블 끝에 `strict`를 붙이면 타입이 맞지 않는 값은 거절된다.

```python
c.execute("create table s(id integer, v text) strict")
c.execute("insert into s values('abc','x')")
```

```
IntegrityError cannot store TEXT value in INTEGER column s.id
```

STRICT에서도 변환이 되는 값은 변환된다. `'12'`는 `(12, 'integer')`로 저장됐고, `v text`에 정수 `5`는 `'5'`(text)로 저장됐다. 바뀐 건 "변환할 수 없는 값은 에러"라는 점 하나다.

> 값을 꼭 검증해야 하는 테이블이라면 처음부터 `STRICT`로 만든다. 이미 만든 테이블에 나중에 붙일 수는 없다.
{: .prompt-tip }

## 근거와 환경

- 규칙 전체: [Datatypes In SQLite](https://www.sqlite.org/datatype3.html) (타입 친화성 절)
- STRICT 테이블: [STRICT Tables](https://www.sqlite.org/stricttables.html)
- 확인 환경: SQLite 3.53.1, Python 3 `sqlite3`, 메모리 DB. 위 출력은 모두 이 환경에서 실행한 결과다. 문서의 변환 규칙 중 직접 돌려 보지 않은 경우는 쓰지 않았다.
