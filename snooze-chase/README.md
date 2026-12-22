# Snooze Chase
Deploy: run `npx vercel --prod` in this folder.

## Live leaderboard
1. Create a project at supabase.com.
2. In SQL Editor, run:

```sql
create table scores (
  id bigint generated always as identity primary key,
  n text not null check (char_length(n) between 1 and 12),
  s int not null check (s between 1 and 100000),
  t int not null check (t between 0 and 3600)
);
alter table scores enable row level security;
create policy "read" on scores for select to anon using (true); 
create policy "add" on scores for insert to anon with check (true);
grant select, insert on scores to anon;
```

3. In index.html, find `const DB_URL='',DB_KEY='';` and paste the project URL and publishable key between the quotes. Never use the secret key.
4. Deploy again. 
