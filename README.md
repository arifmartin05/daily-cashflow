# Daily Cashflow

Pencatatan keuangan harian yang simpel dan modern.

## Setup Supabase

1. Buka [supabase.com](https://supabase.com) → Create Project
2. Buka **SQL Editor** → jalankan query berikut:

```sql
create table transactions (
  id uuid primary key default gen_random_uuid(),
  date date not null,
  type text not null check (type in ('income', 'expense')),
  category text not null,
  amount numeric not null check (amount > 0),
  note text,
  created_at timestamp with time zone default now()
);

-- Enable Row Level Security (opsional, allow all for now)
alter table transactions enable row level security;
create policy "Allow all" on transactions for all using (true) with check (true);
```

3. Buka **Settings → API** → copy:
   - `Project URL` → `VITE_SUPABASE_URL`
   - `anon public` key → `VITE_SUPABASE_ANON_KEY`

## Deploy ke Vercel

### Opsi 1: Drag & Drop (Paling Cepat)
1. Buka [vercel.com/new](https://vercel.com/new)
2. Drag folder `daily-cashflow-SOT-main` ke browser
3. Tambahkan Environment Variables:
   - `VITE_SUPABASE_URL` = url Supabase
   - `VITE_SUPABASE_ANON_KEY` = anon key Supabase
4. Klik **Deploy**

### Opsi 2: GitHub + Vercel
1. Buat repo GitHub baru
2. Push file ke repo
3. Buka [vercel.com/new](https://vercel.com/new) → Import GitHub repo
4. Tambahkan Environment Variables di Vercel Dashboard → Settings → Environment Variables
5. Deploy!

## Tech Stack
- HTML5 + TailwindCSS + Vanilla JS
- Supabase (PostgreSQL)
- Vercel (Hosting)
