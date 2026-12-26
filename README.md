# Snooze Chase (5 More Minutes)

I made this for Larpathon. The brief was to build a game around a problem we face in daily life, and mine is waking up. My alarm goes off, mum starts calling, I've got profs waiting, and I still hit snooze.

So in this game they all chase you while you try to stay asleep.

Play it here: https://snooze-chase.vercel.app

<img width="1095" height="761" alt="image" src="https://github.com/user-attachments/assets/3f8440d3-4e58-4b4f-a079-436a66bff1f3" />


## How it works

<img width="1177" height="782" alt="image" src="https://github.com/user-attachments/assets/d04496fd-4ada-41fa-bca6-3f8adb6c109d" />


Move with WASD, the arrow keys, or by dragging on your phone. Space (or a second finger) dashes. P or Esc pauses.

Your sleep timer is always running down, so keep grabbing the Zs. Gold ones give you more time. There's also chai to speed you up, bombs for when the mob gets too close, and hearts if you're running low on lives. Lose all your hearts or run out of time and you wake up.

There's a worldwide leaderboard, and the share button makes a little pixel card with your score so you can send it to friends.

## Code

It's plain HTML, CSS and JavaScript in one file, with no frameworks or build step. Sprites are drawn in code, sounds come from the Web Audio API, scores are stored in Supabase and it's hosted on Vercel.

To run it, clone the repo and open `snooze-chase/index.html`.

If you want your own leaderboard, make a Supabase project, run the SQL below, then put your project URL and publishable key into `DB_URL` and `DB_KEY` in `index.html`.

<details>
<summary>SQL</summary>

```sql
create table public.scores (
  id         bigint generated always as identity primary key,
  n          text    not null check (char_length(btrim(n)) between 1 and 12),
  s          integer not null check (s > 0),
  t          integer not null check (t between 0 and 7200),
  created_at timestamptz not null default now(),
  constraint plausible check (s <= 10::bigint*(t+1)*(t+1) + 40*(t+1) + 100)
);

create index scores_top on public.scores (s desc);

alter table public.scores enable row level security;
create policy "read scores" on public.scores for select to anon using (true);
create policy "add scores"  on public.scores for insert to anon with check (true);

revoke all on public.scores from anon, authenticated;
grant select on public.scores to anon;
grant insert (n, s, t) on public.scores to anon;
```

</details>

The font is Press Start 2P (SIL Open Font License). I used Claude to help with the code.
