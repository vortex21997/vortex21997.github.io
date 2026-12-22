---
title: "EXPLAIN QUERY PLAN에 USE TEMP B-TREE FOR ORDER BY가 뜰 때: 인덱스가 있어도 정렬을 따로 하는 경우"
description: "WHERE 컬럼에 인덱스가 있어도 ORDER BY 컬럼이 인덱스에 없으면 SQLite는 찾은 행을 모아 따로 정렬한다. (user_id, created) 복합 인덱스로 바꾸면 이 줄이 사라지고, 50만 행 테이블에서 LIMIT 10 조회가 0.43ms에서 0.04ms가 됐다."
date: 2026-12-22 20:00:00 +0900
categories: [전산학, 데이터베이스]
tags: [sqlite, explain-query-plan, order-by]
---

`EXPLAIN QUERY PLAN`에 `SEARCH ... USING INDEX`가 떴으니 인덱스는 잘 타는 줄 알았는데, 바로 아래에 `USE TEMP B-TREE FOR ORDER BY`가 한 줄 더 붙어 있을 때가 있다. 이 줄은 **인덱스로 행은 찾았지만 정렬은 인덱스로 못 하고, 찾은 행을 임시 구조에 모아 따로 정렬한다**는 뜻이다. `ORDER BY` 컬럼까지 이어지는 복합 인덱스를 만들면 사라진다.

실행 환경: Python 3 내장 `sqlite3`, SQLite 3.55.0, Linux 6.18, 4코어 샌드박스. 시간은 메모리 DB에서 한 번 잰 값이라 절대값보다 차이의 방향만 본다.

## 재현

50만 행 `posts` 테이블에 `user_id`(1~1000 무작위) 인덱스만 있다.

```python
c.execute("create table posts(id integer primary key,user_id int,created int,title text)")
# 50만 행 삽입 후
c.execute("create index i_user on posts(user_id)")
```

```text
select * from posts where user_id=7 order by created desc limit 10
  SEARCH posts USING INDEX i_user (user_id=?)
  USE TEMP B-TREE FOR ORDER BY
0.43 ms
```

`user_id=7`인 행(약 500개)을 인덱스로 찾은 뒤, 그 전부를 `created`로 정렬해서 10개를 돌려준다. `LIMIT 10`이어도 정렬은 후보 전체에 대해 한다.

## 판별: 이 줄이 문제인가

- **WHERE로 걸러진 행이 적다** → 정렬할 양이 적으니 이 줄이 떠도 대개 문제없다. 위 예도 0.43ms다.
- **걸러진 행이 많거나, WHERE 없이 `ORDER BY ... LIMIT`만 있다** → 전체를 정렬한다. 인덱스 없이 `select * from posts order by created desc limit 10`을 돌리면 `SCAN posts` + `USE TEMP B-TREE FOR ORDER BY`가 뜨고 13.60ms가 걸렸다.

판단 기준은 플랜의 줄 수가 아니라 **정렬 대상 행이 몇 개인가**다.

## 해법: 정렬 컬럼까지 인덱스에 넣기

```python
c.execute("create index i_user_created on posts(user_id,created)")
```

```text
select * from posts where user_id=7 order by created desc limit 10
  SEARCH posts USING INDEX i_user_created (user_id=?)
0.04 ms
```

`USE TEMP B-TREE` 줄이 사라졌다. `user_id`가 같은 항목들이 인덱스 안에서 `created` 순으로 놓여 있으니 끝에서 10개만 읽으면 된다. 공식 문서의 표현으로는 "If SQLite determines that output will naturally appear in the order specified, then no sorting is done."([쿼리 플래너 — Sorting](https://www.sqlite.org/queryplanner.html))이다. WHERE 없는 쿼리도 `created` 단일 인덱스를 만들면 `SCAN posts USING INDEX i_created`가 되고 13.60ms가 0.03ms로 줄었다.

## 컬럼 순서가 틀리면

`(created, user_id)` 순서로 만들면 `user_id=7`을 인덱스로 찾지 못한다. 이 인덱스만 있을 때 플랜은 이랬다.

```text
SCAN posts USING INDEX i_created_user
```

`created` 순으로 인덱스를 훑으며 `user_id`를 확인하는 방식이라 정렬은 피하지만 조건에 맞는 행을 찾는 효율은 보장되지 않는다. 같은 쿼리에서 등호 조건 컬럼을 앞에, 정렬 컬럼을 뒤에 둔 `(user_id, created)`가 있으면 `SEARCH ... (user_id=?)`로 바뀌었다. 문서의 예시도 `(fruit, state)` 인덱스에서 `fruit='Orange' ORDER BY state`가 정렬 없이 처리된다고 설명한다.

## 정리

| 플랜에 보이는 것 | 의미 |
|---|---|
| `SEARCH ... USING INDEX` + `USE TEMP B-TREE FOR ORDER BY` | 행은 인덱스로 찾고 정렬은 따로 한다 |
| `USE TEMP B-TREE` 없음 | 인덱스 순서가 곧 출력 순서다 |

[앞서 다룬 OFFSET 글](/posts/sqlite-limit-offset-slow-keyset-pagination/)의 keyset 페이지네이션도 같은 원리로 정렬 인덱스가 있어야 일정한 속도가 나온다. 복합 인덱스 컬럼 순서 문제는 복합 인덱스의 컬럼 순서 자체는 [별도 글](/posts/sqlite-composite-index-column-order/)에서 다뤘으니, 여기서는 정렬 단계만 봤다.
