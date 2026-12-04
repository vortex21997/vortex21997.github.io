---
title: "EXPLAIN QUERY PLAN의 USING COVERING INDEX: 테이블을 아예 읽지 않는다는 뜻"
description: "SQLite 계획에서 USING INDEX와 USING COVERING INDEX는 둘 다 SEARCH지만 다르다. 같은 조건에서 select 컬럼만 바꿔 계획과 시간(0.043ms → 0.021ms)을 재고, 인덱스에 없는 컬럼을 고르면 COVERING이 사라지는 것을 확인했다."
date: 2026-12-04 20:00:00 +0900
categories: [전산학, 데이터베이스]
tags: [sqlite, covering-index, explain-query-plan]
---

`SEARCH posts USING INDEX ...`와 `SEARCH posts USING COVERING INDEX ...`는 둘 다 인덱스를 탄 것이지만 같지 않다. **COVERING이 붙으면 쿼리에 필요한 컬럼이 전부 인덱스 안에 있어서 테이블 본체를 읽지 않는다.** 붙지 않으면 인덱스로 위치를 찾은 뒤 행마다 테이블을 한 번 더 찾아간다. 이 글은 select하는 컬럼만 바꿔서 그 차이를 확인한 기록이다. 조건 컬럼 순서 문제는 [복합 인덱스 컬럼 순서](/posts/sqlite-composite-index-column-order/) 글에서 다뤘고, 여기서는 다루지 않는다.

## 준비

```python
c.execute("create table posts(id integer primary key, author_id int, created int, title text, body text)")
# 10만 행, author_id는 0~999 반복 (작성자당 100행), body는 2000바이트
c.execute("create index idx_a on posts(author_id)")
c.execute("create index idx_a_c on posts(author_id, created)")
```

환경: SQLite 3.53.1(Python `sqlite3`), Linux 6.18, 4코어 샌드박스. DB 파일은 198MiB, 페이지 캐시가 데워진 상태에서 같은 쿼리를 200번 돌린 평균이다.

## 세 쿼리의 계획과 시간

`INDEXED BY`로 어느 인덱스를 쓸지 고정하고 select 컬럼만 바꿨다.

```text
select created from posts indexed by idx_a   where author_id=7
  SEARCH posts USING INDEX idx_a (author_id=?)                 0.042 ms/query

select created from posts indexed by idx_a_c where author_id=7
  SEARCH posts USING COVERING INDEX idx_a_c (author_id=?)      0.021 ms/query

select title   from posts indexed by idx_a_c where author_id=7
  SEARCH posts USING INDEX idx_a_c (author_id=?)               0.043 ms/query
```

- `idx_a`는 `author_id`만 갖고 있어서 `created`를 꺼내려면 테이블을 읽어야 한다. 계획에 COVERING이 없다.
- `idx_a_c`는 `(author_id, created)`라 `created`가 인덱스 항목 안에 있다. 두 번째 쿼리만 COVERING이고 시간이 절반이었다.
- 같은 `idx_a_c`를 쓰는데 `title`을 고르면(세 번째) COVERING이 사라지고 시간도 다시 0.043ms로 돌아온다. **인덱스 자체가 아니라 select 목록이 결정한다.**

즉 `select *`는 거의 항상 COVERING이 될 수 없다. 인덱스 설계를 한 뒤에도 계획에 COVERING이 안 뜨면 select 목록에 인덱스에 없는 컬럼이 있는지부터 본다.

> 위 시간은 캐시가 데워진 상태의 값이다. 테이블 페이지가 캐시에 없으면 테이블을 안 읽는 쪽의 이득은 더 커질 수 있지만, 이번에는 재지 않았다.
{: .prompt-info }

## 왜 테이블을 읽지 않는 게 빠른가

테이블 행은 2000바이트짜리 `body` 때문에 큰데, 행마다 4KB 페이지를 따로 읽어야 한다. 인덱스 쪽은 훨씬 작다. `dbstat`으로 센 페이지 수다.

```text
idx_a     259 페이지
idx_a_c   383 페이지
posts   50124 페이지
```

작성자 한 명의 100행은 인덱스에서는 연속한 몇 페이지에 모여 있지만, 테이블에서는 `id` 순서로 흩어져 있다. 이 데이터에서는 100행이 각각 다른 페이지에 있다. COVERING은 그 흩어진 읽기를 통째로 건너뛴다. 공식 설명은 SQLite 문서의 [Query Planning](https://www.sqlite.org/queryplanner.html)에 "Covering Indices" 항목으로 있다.

## 판별법

| 계획 문구 | 의미 |
|---|---|
| `SCAN posts` | 인덱스 없이 테이블 전체 |
| `SEARCH ... USING INDEX` | 인덱스로 찾고, 행마다 테이블을 다시 읽음 |
| `SEARCH ... USING COVERING INDEX` | 인덱스만 읽음 |

느린 쿼리가 SEARCH인데도 느리면, 컬럼 하나를 인덱스 끝에 붙여 COVERING으로 만들 수 있는지 본다. 단 인덱스가 커지는 만큼 쓰기 비용과 파일 크기가 늘어난다. 위 실험에서 `(author_id, created)`는 `author_id`만 있는 인덱스보다 약 1.5배(259 → 383 페이지)였다.
