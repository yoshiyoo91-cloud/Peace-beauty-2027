PEACE & BEAUTY 2027 — PRIVATE PWA STARTER

WHAT THIS PACKAGE DOES
- Installable web app shell (PWA manifest + service worker + app icons).
- Local browser save plus optional private cloud sync using Supabase Auth + Postgres.
- Export/import JSON backup.
- Supabase project URL/key and database table are configured. Cloud sync will become available after this folder is deployed over HTTPS and an account is created in the planner.

1) SUPABASE
- Create a project at https://supabase.com/
- In Project Settings > API, copy Project URL and anon/public key.
- The supplied config.js is already filled with the Project URL and publishable key provided by the owner. Do not replace it unless the project credentials change.
- Never use the service_role key in a browser app.

2) CREATE THE DATABASE TABLE
The database table and Row Level Security policies have already been created. Do not run the CREATE TABLE / CREATE POLICY SQL again unless you intentionally reset the database.

create table public.planner_data (
  user_id uuid primary key references auth.users(id) on delete cascade,
  data jsonb not null default '{}'::jsonb,
  updated_at timestamptz not null default now()
);

alter table public.planner_data enable row level security;

create policy "Users can read their own planner"
on public.planner_data for select
to authenticated
using (auth.uid() = user_id);

create policy "Users can insert their own planner"
on public.planner_data for insert
to authenticated
with check (auth.uid() = user_id);

create policy "Users can update their own planner"
on public.planner_data for update
to authenticated
using (auth.uid() = user_id)
with check (auth.uid() = user_id);

3) DEPLOY
- Upload the contents of this folder to a GitHub repository.
- Enable GitHub Pages in repository Settings > Pages, using the main branch and root folder.
- Make sure config.js is also uploaded. GitHub Pages serves the app over HTTPS.
- Open the published URL in Safari on iPhone/iPad.

4) INSTALL ON IPHONE / IPAD
- Open the published URL in Safari.
- Tap Share > Add to Home Screen > Add.
- Open it from the new home-screen icon.

5) ACCOUNT
- Create an account with your email and a password in the planner.
- Supabase may require email confirmation before first sign-in.
- Sign in on the second device with the same account.
- Cloud sync pulls the saved cloud record on sign-in and pushes edits after a short delay.

IMPORTANT
- Keep the Export backup file somewhere safe before major changes.
- This starter sync uses a single planner record per account. Do not share your login.
- The app's background photos need an internet connection unless their image files are cached.
- Test sync on both devices before relying on it as your only copy.
