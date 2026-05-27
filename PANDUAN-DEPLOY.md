# 🌸 MPASI Tracker — Panduan Deploy (Untuk Pemula)

Halo Bunda! Folder ini adalah aplikasi MPASI Tracker versi PWA yang siap di-online-kan.
Setelah online, Bunda dapat **link** yang bisa dibagikan ke siapa saja, dan di HP bisa
dipasang seperti aplikasi (Add to Home Screen). **Tanpa perlu login Claude.**

Ada 2 cara deploy. Pilih salah satu. **Cara A paling mudah** (tanpa install apa pun di komputer).

---

## ✅ CARA A — Lewat Vercel + GitHub (Paling Mudah, Gratis)

### Langkah 1 — Siapkan akun (sekali saja, gratis)
1. Buat akun di **https://github.com** (untuk menyimpan kode)
2. Buat akun di **https://vercel.com** → pilih **"Continue with GitHub"**

### Langkah 2 — Upload kode ke GitHub
1. Di GitHub, klik tombol **+** (kanan atas) → **New repository**
2. Beri nama, misal: `mpasi-tracker` → klik **Create repository**
3. Di halaman repo baru, klik link **"uploading an existing file"**
4. **Seret SEMUA isi folder ini** (kecuali folder `node_modules` & `dist` kalau ada) ke jendela upload
5. Klik **Commit changes**

### Langkah 3 — Hubungkan ke Vercel
1. Buka **https://vercel.com** → klik **Add New → Project**
2. Pilih repo `mpasi-tracker` tadi → klik **Import**
3. Vercel otomatis mendeteksi ini proyek **Vite**. Biarkan semua pengaturan default.
4. Klik **Deploy** → tunggu ~1 menit ☕

### Selesai! 🎉
Vercel akan memberi link, contoh: `https://mpasi-tracker.vercel.app`
Itu link yang Bunda sebarkan. Setiap kali Bunda update kode di GitHub, situs otomatis ikut update.

---

## 💻 CARA B — Dari Komputer Sendiri (kalau mau coba dulu / lebih teknis)

Butuh **Node.js** terpasang dulu (download di https://nodejs.org — pilih versi LTS).

Buka Terminal / Command Prompt, masuk ke folder ini, lalu jalankan:

```bash
npm install        # pasang semua kebutuhan (sekali saja)
npm run dev        # coba di komputer → buka http://localhost:5173
npm run build      # buat versi final (hasilnya di folder "dist")
```

Lalu untuk online-kan:
- **Netlify Drop** (paling cepat): buka https://app.netlify.com/drop → seret folder **`dist`** ke sana → langsung dapat link.
- Atau pakai Vercel/Netlify yang terhubung GitHub seperti Cara A.

---

## 📱 Cara User Memasang di HP (seperti aplikasi)

Setelah punya link, beri tahu user Bunda:

**Android (Chrome):**
1. Buka link di Chrome
2. Tap menu **⋮** (kanan atas) → **Add to Home screen / Tambahkan ke layar utama**
3. Ikon MPASI Tracker muncul di HP seperti aplikasi biasa

**iPhone (Safari):**
1. Buka link di Safari
2. Tap tombol **Share** (kotak dengan panah ke atas)
3. Pilih **Add to Home Screen / Tambah ke Layar Utama**

---

## ❓ Pertanyaan Umum

**Apakah aman diakses banyak orang?**
Sangat aman. Aplikasi berjalan di HP masing-masing user dan disajikan lewat CDN global,
jadi sanggup menampung trafik besar tanpa lemot. Free tier Vercel/Netlify sudah cukup.

**Di mana data catatan ibu tersimpan?**
Di HP/browser masing-masing (localStorage). Data **tidak dikirim ke server** dan tidak saling
terlihat antar pengguna — jadi privasinya aman.

**Apa kekurangannya?**
Karena data tersimpan lokal, kalau user menghapus data browser atau ganti HP, catatannya hilang.
Belum ada sinkronisasi antar-perangkat (itu butuh sistem login + database, bisa ditambah nanti).

**Apakah butuh login Claude?**
Tidak sama sekali. Setelah online, aplikasi ini 100% mandiri.

---

Selamat mencoba, Bunda! 🌷
