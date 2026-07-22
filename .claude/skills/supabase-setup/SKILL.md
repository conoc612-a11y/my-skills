---
name: supabase-setup
description: 새 Supabase 테이블을 만들 때 사용. 표 생성 + RLS 켜기 + 접근 정책까지 항상 한 세트로 만들어 "RLS 빠져서 데이터가 안 나오는" 실수를 막는다.
---
# Supabase 테이블 + RLS 세팅

새 테이블을 요청받으면 아래를 **항상 한 세트로** 만든다. RLS와 정책을 빼먹지 않는 게 핵심.

## 순서
1. 요청받은 컬럼으로 `create table` 작성 (길이·필수 제약은 `check`, `not null`로).
2. `alter table <이름> enable row level security;` 로 **RLS를 반드시 켠다**.
3. 접근 정책을 **명시적으로** 추가한다 (필요한 동작만 select/insert/update/delete).
   - 로그인 없는 공개 데이터 → `to anon`
   - 로그인 사용자 "본인 것만" → `using (auth.uid() = user_id)`
4. 그래도 `42501` 오류가 나면 `grant ... to anon;` 안내를 덧붙인다
   (2026년부터 새 프로젝트는 public 스키마 자동 노출이 꺼져 있을 수 있음).

## 기본 템플릿 — 공개 CRUD (로그인 없음)
```sql
create table if not exists <table> (
  id         bigint generated always as identity primary key,
  -- 여기에 요청받은 컬럼 (예: content text not null check (char_length(content) <= 500))
  created_at timestamptz not null default now()
);

alter table <table> enable row level security;

create policy "anon read"   on <table> for select to anon using (true);
create policy "anon insert" on <table> for insert to anon with check (true);
create policy "anon update" on <table> for update to anon using (true) with check (true);
create policy "anon delete" on <table> for delete to anon using (true);
```

## 변형 — 로그인 사용자 본인 데이터만
```sql
alter table <table> enable row level security;
create policy "owner all" on <table>
  for all to authenticated
  using (auth.uid() = user_id)
  with check (auth.uid() = user_id);
```

## 하지 말 것
- RLS를 끈 채로 두지 말 것 (공개 키로 누구나 접근 가능해짐).
- `service_role`(secret) 키를 프론트/깃에 넣지 말 것. 브라우저에는 publishable(anon) 키만.
