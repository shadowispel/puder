# Online-topplista för PUDER (gratis med Supabase)

GitHub Pages kan bara visa filer, så poängen behöver sparas i en liten databas.

1. Skapa ett gratis konto och ett nytt projekt på https://supabase.com
2. Öppna **SQL Editor** i projektet, klistra in det här och tryck **Run**:

```sql
create table scores (
  id bigint generated always as identity primary key,
  run text not null check (char_length(run) < 24),
  name text not null check (char_length(name) between 1 and 20),
  score int not null check (score between 0 and 10000000),
  equip text default 'ski',
  created_at timestamptz default now()
);
alter table scores enable row level security;
create policy "alla kan läsa" on scores for select using (true);
create policy "alla kan lägga till" on scores for insert with check (true);
```

3. Gå till **Project Settings → API** och kopiera **Project URL** och **anon public**-nyckeln.
4. Antingen: i spelet, **Inställningar → Online**, klistra in båda (då gäller det bara din dator).
   Eller (för att det ska funka för alla som spelar): öppna `src/62_social.js`, fyll i
   `const ONLINE_DEFAULT = { url: '...', key: '...' };`, kör `python3 build.py` och ladda upp `index.html` igen.

Obs: anon-nyckeln är gjord för att vara publik, men vem som helst kan i teorin skicka in falska poäng.
