# PANDUAN SETUP - Sistem Top Up Diamond via Patreon

## SUPABASE - Buat 2 Tabel Ini

### Tabel 1: `codes`
Jalankan SQL ini di Supabase SQL Editor:

```sql
CREATE TABLE codes (
  id uuid DEFAULT gen_random_uuid() PRIMARY KEY,
  code text UNIQUE NOT NULL,
  diamond_amount integer NOT NULL,
  status text DEFAULT 'available',
  used_by_game_id text,
  used_at timestamp with time zone,
  created_at timestamp with time zone DEFAULT now()
);

-- Izinkan akses dari web (tanpa login)
ALTER TABLE codes ENABLE ROW LEVEL SECURITY;
CREATE POLICY "allow_read" ON codes FOR SELECT USING (true);
CREATE POLICY "allow_update" ON codes FOR UPDATE USING (true);
```

### Tabel 2: `players`
```sql
CREATE TABLE players (
  game_id text PRIMARY KEY,
  diamond integer DEFAULT 0,
  last_topup timestamp with time zone,
  created_at timestamp with time zone DEFAULT now()
);

-- Izinkan akses dari web dan Unity
ALTER TABLE players ENABLE ROW LEVEL SECURITY;
CREATE POLICY "allow_all" ON players FOR ALL USING (true);
```

---

## CARA ISI KODE (Setiap Ada Yang Beli di Patreon)

Di Supabase Table Editor, tambah baris baru di tabel `codes`:
```
code: "PAT-XXXX-YYYY"   ← kode yang kamu buat sendiri
diamond_amount: 500
status: "available"
```

---

## PATREON - Setup Redirect URL

Di setiap produk Patreon Shop kamu:
1. Buka Edit Produk
2. Di bagian "Thank you page URL" atau "Redirect URL", isi:
```
https://web-kamu.vercel.app/redeem?code=KODE-KAMU&diamond=500
```

Contoh untuk 500 diamond dengan kode PAT-5X9K-2024:
```
https://web-kamu.vercel.app/redeem?code=PAT-5X9K-2024&diamond=500
```

---

## UNITY - Polling Supabase

Ganti `firebaseURL` di TopUpManager.cs dengan Supabase REST API:
```
URL: https://xlktmakvaqarudittavy.supabase.co/rest/v1/players?game_id=eq.{gameID}
Headers:
  apikey: VITE_SUPABASE_PUBLISHABLE_KEY
  Authorization: Bearer VITE_SUPABASE_PUBLISHABLE_KEY
```

---

## ALUR FINAL

```
1. Player klik "Beli 500 💎" di game Unity
2. Game buka web-kamu.vercel.app/shop (atau langsung ke Patreon)
3. Player bayar di Patreon
4. Patreon redirect ke: web-kamu.vercel.app/redeem?code=PAT-5X9K&diamond=500
5. Player masukkan Game ID (dari game Unity)
6. Web update tabel `players` di Supabase: diamond += 500
7. Unity polling Supabase tiap 5 detik → diamond masuk otomatis!
```
