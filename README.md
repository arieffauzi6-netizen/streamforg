# streamforg

# Streamforg

**Streamforg** adalah aplikasi desktop lokal (*local-first*) untuk streamer **YouTube Live** dan **TikTok Live** yang memudahkan pengelolaan **Chat Overlay**, **Pin/Semat Chat**, **Sound Notif & TTS**, serta **Media Overlay** (Vertikal 9:16, Horizontal 16:9, Starting Soon, BRB, dan Ending) secara langsung di **OBS Studio** maupun **TikTok LIVE Studio**.

Seluruh server overlay berjalan 100% lokal di komputer Anda (`http://127.0.0.1:8787`) — cepat, ringan, tanpa server cloud pihak ketiga, dan menjaga privasi sesi live Anda.

---

## Fitur Utama

- **Integrasi YouTube Live & TikTok Live Sekaligus**
  Gabungkan pesan chat, gift, SuperChat/donasi, follow/subscribe, membership, share, like, dan penonton masuk dalam satu **Live Feed** real-time.
- **Desain Saya (Galeri Visual)**
  Kelola koleksi overlay dalam tampilan galeri 3 kolom lengkap dengan preview otomatis, pagination, serta dukungan import file `.zip`, `.html` (termasuk format Social Stream Ninja, Firehose, dan `.dc.html`), maupun **Starter Pack** bawaan.
- **Chat & Pin (3 Sub-Tab Terpadu)**
  - **Chat Overlay:** Atur batas jumlah pesan, durasi tampil, arah pesan (**Rata Bawah / Newest at bottom** atau Rata Atas), skala tampilan, serta tombol simulasi/test event.
  - **Pin Chat / Semat Pesan:** Sematkan chat penonton atau tulis pengumuman Host secara manual, dengan dukungan sinkronisasi otomatis dari pesan tersemat YouTube/TikTok dan opsi lepas semat otomatis (*auto-unpin*).
  - **OBS Chat Dock:** Panel chat gabungan YouTube + TikTok yang bisa ditempel langsung ke dalam OBS Studio lengkap dengan tombol semat cepat.
- **Sound Notif & Text-to-Speech (TTS)**
  Notifikasi suara untuk 6 kategori event terpadu YouTube & TikTok (**Gift & SuperChat**, **Follow & Subscribe**, **Membership Baru**, **Share Live**, **Like**, dan **Penonton Masuk**). Mendukung suara bawaan, upload audio kustom (`.mp3`, `.wav`, `.ogg`, `.m4a`, `.webm`), pembacaan pesan (TTS), dan mode anti-gema otomatis antara Desktop dan OBS.
- **Media Overlay (Vertikal 9:16 & Horizontal 16:9)**
  Kelola frame dan layar scene live dalam 5 kategori:
  1. **Overlay Vertikal (9:16 — 1080×1920)** untuk TikTok Live & YouTube Shorts
  2. **Overlay Horizontal (16:9 — 1920×1080)** untuk YouTube Live & OBS landscape
  3. **Cooldown (Starting Soon)** lengkap dengan timer hitung mundur
  4. **Be Right Back (BRB)**
  5. **Stream Ending**
  Mendukung format gambar (`.png`, `.jpg`, `.webp`, `.gif`, `.svg`), video (`.webm`, `.mp4`), dan template `.html` / `.zip` (dengan penyesuaian skala kanvas otomatis & kontrol timer bawaan).

---

## Cara Install (Pengguna Windows)

1. Unduh file installer **`Streamforg-Setup-0.1.0.exe`**.
2. Jalankan file installer tersebut.
   > **Catatan Windows SmartScreen:** Karena aplikasi ini belum menggunakan sertifikat *Code Signing* berbayar, Windows mungkin menampilkan pop-up *"Windows protected your PC"*. Klik **More info** → **Run anyway** untuk melanjutkan instalasi.
3. Ikuti panduan instalasi (*wizard*): pilih folder tujuan sesuai keinginan. Instalasi tidak memerlukan hak Administrator (*per-user*).
4. Setelah selesai, buka **Streamforg** melalui shortcut **Desktop** atau **Start Menu**.

---

## Panduan Penggunaan Langkah demi Langkah

### 1. Hubungkan Sumber Live (YouTube & TikTok)
1. Buka menu **Dashboard** di sidebar kiri.
2. Pada kartu **YouTube Live**, masukkan URL live, Video ID, atau `@handle` channel YouTube Anda lalu klik **Hubungkan**.
3. Pada kartu **TikTok Live**, masukkan `@username` atau URL live TikTok Anda lalu klik **Hubungkan**.
4. Jika TikTok/YouTube meminta login atau verifikasi captcha, klik tombol **Tampilkan Jendela** untuk menyelesaikannya secara manual di jendela sumber, lalu sembunyikan kembali.
5. Pastikan status **Local Bridge** di pojok kiri bawah berwarna hijau (`ws://127.0.0.1:8787`).

### 2. Import Desain Overlay
1. Buka menu **Desain Saya** atau klik tombol **+ Import Desain** di pojok kanan atas.
2. Untuk pemula, klik **Import Starter Pack** agar langsung mendapatkan contoh siap pakai (*Neon Glass Chat*, *Gift & SuperChat Alert*, dan *Studio Starting Soon*).
3. Untuk desain sendiri, pilih file `.zip` atau `.html`, atau tempel URL desain web yang kompatibel.
4. Preview visual tiap desain akan otomatis dibuat dan ditampilkan di galeri.

### 3. Pasang Chat Overlay, Pin Chat, & Chat Dock di OBS Studio
1. Buka menu **Chat & Pin** → tab **Chat Overlay**.
2. Pilih desain chat aktif, lalu sesuaikan **Maks Pesan**, **Durasi Hilang**, **Posisi Chat** (*Rata Bawah* / *Rata Atas*), dan **Skala Tampilan**, kemudian klik **Terapkan Setelan**.
3. Uji tampilan terlebih dahulu menggunakan tombol **Test Chat / Test Gift / Test Donasi** di panel **Live Preview Chat**.
4. Klik **Copy OBS Link**, lalu di **OBS Studio**:
   - Tambahkan **Sources → Browser**.
   - Tempel URL yang disalin ke kolom **URL**.
   - Atur ukuran sesuai rekomendasi desain (contoh: `Width: 450`, `Height: 600`).
5. **Pasang Widget Pin Chat (Opsional):**
   - Buka tab **Pin Chat**, klik **Copy URL Widget Pin**, lalu tambahkan sebagai **Browser Source** terpisah di OBS Studio (`Width: 520`, `Height: 160`).
   - Pesan bisa disematkan dari **Live Feed**, pengumuman Host manual, atau otomatis dari Pin YouTube/TikTok.
6. **Pasang OBS Chat Dock (Opsional):**
   - Buka tab **OBS Chat Dock** dan salin URL Dock.
   - Di OBS Studio, buka menu **Docks → Custom Browser Docks…**, masukkan nama `Streamforg Chat`, tempel URL, lalu klik **Apply**.

### 4. Atur Sound Notif (Suara Alert & TTS)
1. Buka menu **Sound Notif**.
2. Aktifkan saklar utama dan nyalakan event yang diinginkan (*Gift & SuperChat*, *Follow & Subscribe*, *Membership Baru*, *Share*, *Like*, *Penonton Masuk*).
3. Pilih efek suara bawaan atau klik **Upload Audio Kustom** untuk memakai file `.mp3` / `.wav` / `.ogg` / `.m4a` / `.webm` milik Anda sendiri, lalu atur volume dan tombol **Tes Suara**.
4. Aktifkan opsi **Baca Pesan (TTS)** jika ingin nama dan pesan donasi/gift dibacakan otomatis.
5. **Mode Pemutaran Audio:**
   - **Otomatis (Anti-Gema):** Suara diputar di aplikasi desktop, dan otomatis berpindah ke OBS bila Anda menambahkan URL **OBS Alert Sound** sebagai Browser Source di OBS (agar suara tidak dobel).
   - Untuk merekam suara notif langsung di mixer OBS, salin URL **OBS Alert Sound** dan tambahkan sebagai **Browser Source** di OBS (`Width: 320`, `Height: 120`, centang *Control audio via OBS* jika diperlukan).

### 5. Pasang Media Overlay (Vertikal 9:16, Horizontal 16:9, Starting Soon, BRB, Ending)
1. Buka menu **Media Overlay** lalu klik **+ Tambah Media Overlay**.
2. Pilih salah satu dari 5 kategori yang sesuai:
   - **Overlay Vertikal (9:16)** — kanvas `1080×1920` (cocok untuk TikTok Live / Shorts)
   - **Overlay Horizontal (16:9)** — kanvas `1920×1080` (cocok untuk YouTube Live / OBS 16:9)
   - **Cooldown (Starting Soon)** — layar hitung mundur sebelum live dimulai
   - **Be Right Back (BRB)** — layar istirahat sementara
   - **Stream Ending** — layar penutup siaran
3. Pilih file gambar, video, `.html`, atau `.zip`.
4. Klik tombol **Atur** pada kartu overlay untuk menyesuaikan orientasi, transparansi/opasitas, judul, subjudul, durasi timer (menit), atau teks saat timer selesai.
5. Klik **Copy OBS Link** lalu tambahkan sebagai **Browser Source** di OBS Studio / TikTok LIVE Studio:
   - Untuk **Vertikal (9:16)**: atur ukuran `1080 × 1920`
   - Untuk **Horizontal (16:9) / Scene**: atur ukuran `1920 × 1080`

---

## Ringkasan Endpoint Lokal OBS

Selama aplikasi **Streamforg** terbuka, server lokal aktif di `127.0.0.1:8787`:

| Fungsi | URL Lokal |
| :--- | :--- |
| **WebSocket Bridge** | `ws://127.0.0.1:8787` |
| **Widget Pin Chat (OBS)** | `http://127.0.0.1:8787/widget/pinned-chat.html` |
| **OBS Chat Dock** | `http://127.0.0.1:8787/dock/chat.html` |
| **OBS Alert Sound** | `http://127.0.0.1:8787/audio/alert-sound.html` |
| **Health Check Server** | `http://127.0.0.1:8787/health` |

---

## Troubleshooting

- **Overlay tidak muncul di OBS Studio:** Pastikan aplikasi **Streamforg** sedang berjalan (tidak ditutup). Lalu klik kanan Browser Source di OBS → **Refresh cache of current page**.
- **Chat TikTok atau YouTube tidak masuk:** Klik tombol **Tampilkan Jendela** pada kartu platform di Dashboard untuk memastikan stream sudah berstatus LIVE dan tidak tertahan oleh halaman login atau captcha.
- **Suara notifikasi terdengar dobel:** Gunakan mode **Otomatis (Anti-Gema)** di menu **Sound Notif**, atau pastikan hanya satu sumber (Desktop saja atau OBS Alert Sound saja) yang aktif.
- **Aplikasi dibuka 2 kali tapi tidak muncul jendela baru:** Streamforg menggunakan *Single-Instance Lock* agar port `8787` tidak bentrok — jendela yang sudah aktif akan otomatis muncul ke depan.

---

## Panduan Developer (Build dari Source Code)

### Prasyarat
- **Windows 10/11 (x64)**
- **Node.js** LTS (`v20+`)

### Perintah Pengembangan & Build

```bash
# 1. Install dependensi
npm install

# 2. Build & jalankan aplikasi mode pengembangan
npm run dev

# 3. Kompilasi TypeScript & salin aset
npm run build

# 4. Jalankan seluruh unit test
npm test

# 5. Build installer Windows (.exe NSIS) ke folder release/
npm run dist:win

# 6. Build versi Portable (.exe tanpa install) ke folder release/
npm run dist:win:portable
```

Hasil build Windows akan tersimpan di folder `release/` (`Streamforg-Setup-0.1.0.exe`).
