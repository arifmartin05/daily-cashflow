# Daily Cashflow

Pencatatan keuangan harian yang simpel dan modern. Catat pemasukan dan pengeluaran harian dengan mudah.

## Tech Stack
- HTML5 + TailwindCSS + Vanilla JS
- Supabase (PostgreSQL)
- Vercel (Hosting)

## Setup Supabase

1. Buka [supabase.com](https://supabase.com) → Buat Project baru (atau gunakan project yang sudah ada)
2. Buka **SQL Editor** → jalankan query berikut:

```sql
create table if not exists transactions (
  id uuid primary key default gen_random_uuid(),
  date date not null,
  type text not null check (type in ('income', 'expense')),
  category text not null,
  amount numeric not null check (amount > 0),
  note text,
  created_at timestamp with time zone default now()
);

alter table transactions enable row level security;

create policy "Allow all" on transactions
  for all using (true) with check (true);
```

3. Buka **Settings → API** → salin:
   - **Project URL** → `VITE_SUPABASE_URL`
   - **anon public** key → `VITE_SUPABASE_ANON_KEY`

## Deploy ke Vercel

### Opsi 1: Drag & Drop (Paling Cepat)
1. Buka [vercel.com/new](https://vercel.com/new)
2. Drag folder project ke browser
3. Tambahkan Environment Variables:
   - `VITE_SUPABASE_URL` = `https://xkrigiusqwtwvomvmerc.supabase.co`
   - `VITE_SUPABASE_ANON_KEY` = (anon public key dari Supabase Settings → API)
4. Klik **Deploy**

### Opsi 2: GitHub (Rekomendasi)
1. Fork atau clone repo ini
2. Buka [vercel.com/new](https://vercel.com/new) → Import dari GitHub
3. Tambahkan Environment Variables di **Settings → Environment Variables**:
   - `VITE_SUPABASE_URL` = `https://xkrigiusqwtwvomvmerc.supabase.co`
   - `VITE_SUPABASE_ANON_KEY` = (anon public key dari Supabase)
4. Klik **Deploy**

## Kategori Default

**Pemasukan:** Gaji, Bonus, Penjualan, Lainnya

**Pengeluaran:** Makan, Transportasi, Belanja, Tagihan, Lainnya

## Fitur
- Dashboard saldo real-time
- Tambah / Edit / Hapus transaksi
- Filter berdasarkan tanggal dan bulan
- Dark mode otomatis
- Responsive (mobile + desktop)
- Notifikasi toast feedback
- Konfirmasi hapus dengan modal
- Loading skeleton states
