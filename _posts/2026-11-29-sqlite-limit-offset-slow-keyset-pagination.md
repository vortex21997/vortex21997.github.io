---
title: "LIMIT 20 OFFSET 900000이 뒤 페이지로 갈수록 느린 이유: 건너뛴 행도 읽는다"
description: "OFFSET 0은 0.02ms인데 OFFSET 900000은 7ms가 걸렸다. SQLite는 건너뛸 행을 실제로 읽고 버린다. WHERE id > 마지막 id(keyset)로 바꾸면 위치와 무관하게 일정하고, 새 글이 끼어도 중복이 안 생긴다."
date: 2026-11-29 20:00:00 +0900
categories: [전산학, 데이터베이스]
tags: [sqlite, offset, 페이지네이션, explain-query-plan]
---

`LIMIT 20 OFFSET 900000`은 "900000행을 건너뛰고 20행"이지만, 건너뛰는 일이 공짜가 아니다. DB는 앞의 900000행을 **차례로 읽고 버린 뒤** 20행을 돌려준다. 그래서 뒤 페이지일수록 느리다. `WHERE id > 직전 페이지의 마지막 id`로 바꾸면(keyset 방식) 인덱스로 바로 그 자리에 들어가 위치와 무관하게 일정하다.

> 측정 환경: Linux 6.18 x86_64, 4코어 샌드박스, Python 3.11.18 / SQLite 3.45.1, 메모리 DB. 시간은 5회 평균이고 환경에 따라 달라진다. 비율만 참고하자.
{: .prompt-info }

## 100만 행으로 재 보기

```python
c.execute('create table posts(id integer primary key, created text, title text)')
# 1,000,000행 삽입 후
select id,title from posts order by id limit 20 offset ?        -- OFFSET 방식
select id,title from posts where id>? order by id limit 20      -- keyset 방식
```

실제 출력:

```text
OFFSET 0 0.171ms first id 1
OFFSET 1000 0.021ms first id 1001
OFFSET 100000 0.813ms first id 100001
OFFSET 900000 7.094ms first id 900001
keyset after 0 0.022ms first id 1
keyset after 1000 0.007ms first id 1001
keyset after 100000 0.008ms first id 100001
keyset after 900000 0.007ms first id 900001
```

OFFSET은 0.021ms → 0.813ms → 7.094ms로 건너뛴 행 수에 거의 비례해 늘었다. (맨 윗줄 0.171ms는 첫 실행의 준비 비용이 섞인 값이다.) keyset은 어느 위치에서도 0.007~0.008ms다. 같은 결과(첫 id가 같다)를 돌려주는 두 쿼리다.

`EXPLAIN QUERY PLAN`에도 차이가 보인다.

```text
select ... order by id limit 20 offset 900000
  SCAN posts
select ... where id>900000 order by id limit 20
  SEARCH posts USING INTEGER PRIMARY KEY (rowid>?)
```

`SCAN`은 처음부터 훑는다는 뜻이고, `SEARCH ... (rowid>?)`는 인덱스로 시작 위치를 찾아 들어간다는 뜻이다. SQLite 문서도 OFFSET을 "출력 앞쪽 행을 건너뛴다"고만 정의할 뿐 건너뛰는 비용을 줄여 준다고 하지 않는다([LIMIT 절](https://www.sqlite.org/lang_select.html#limitoffset)).

## 속도보다 더 골치 아픈 것: 보는 사이 데이터가 바뀌면

OFFSET은 "몇 번째부터"라서, 1페이지를 본 사이에 새 글이 들어오면 2페이지의 기준이 밀린다. 최신순(`order by id desc`) 3개씩 보는 상황을 돌려 봤다.

```text
OFFSET 1페이지 [10, 9, 8] 2페이지 [8, 7, 6]
keyset 1페이지 [11, 10, 9] 2페이지 [8, 7, 6]
```

OFFSET 쪽은 새 글(id 11)이 앞에 끼면서 **8이 두 페이지에 다 나온다.** 반대로 글이 지워지면 한 행이 어느 페이지에도 안 나온다. keyset은 "직전 페이지 마지막(9)보다 작은 것"이라고 기준을 값으로 잡아서, 새 글이 끼어도 2페이지가 흔들리지 않는다.

## keyset의 함정: 정렬 기준이 중복될 때

`created`(날짜)로 정렬하는데 같은 날짜가 여러 행이면 `where created > 마지막 created`는 같은 날짜의 나머지를 통째로 버린다. 같은 값 6행에서 3개씩 보면:

```text
created만 키: [(1,), (2,), (3,)] 다음 [] | (created,id): [(4,), (5,), (6,)]
```

`created`만 기준이면 다음 페이지가 **빈 결과**다. 기준에 유일한 `id`를 덧붙여 `(created, id)` 쌍으로 비교하면 4, 5, 6이 나온다. SQLite는 이런 비교를 row value로 지원한다([Row Values](https://www.sqlite.org/rowvalue.html)).

```sql
select id from e
where (created, id) > (?, ?)   -- 직전 페이지 마지막 행의 값
order by created, id limit 20;
```

정렬 기준이 인덱스에 있어야 시작 위치를 빨리 찾는다. `(created, id)` 복합 인덱스의 컬럼 순서 문제는 [복합 인덱스 글]({% post_url 2026-11-19-sqlite-composite-index-column-order %})에서 다뤘다.

## 판별법

- 뒤 페이지만 느리고 앞 페이지는 빠르다 → OFFSET이 건너뛴 행을 읽고 있다. `EXPLAIN QUERY PLAN`이 `SCAN`이면 확실하다.
- 페이지를 넘길 때 같은 행이 두 번 나오거나 빠진다 → 속도가 아니라 기준 문제다. 데이터가 바뀌는 목록에 OFFSET을 쓰고 있다.
- keyset으로 바꿨는데 다음 페이지가 비거나 행이 빠진다 → 정렬 기준에 중복이 있다. 유일한 컬럼을 덧붙인다.

keyset은 "3페이지로 바로 이동"이 안 된다. 직전 페이지의 마지막 값이 있어야 하므로 "이전/다음"만 있는 목록에 맞는다. 번호 점프가 꼭 필요한 화면이면 OFFSET의 비용을 알고 쓰는 수밖에 없다.
