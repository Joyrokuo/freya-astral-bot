# FREYA BOT v4.6 (Termux Edition)

Bot WhatsApp ringan berbasis Baileys dengan avatar otomatis saat dipanggil (`freya`, `halo freya`, `.freya`, `.menu`, dan `welcome` grup).

---

## Isi Paket File ZIP
- `index.js` — Kode utama bot Freya v4.6 (bersih tanpa tebak kata, truth, & dare)
- `config.js` — Pengaturan nama bot, nomor bot, nomor owner, prefix, watermark stiker, & avatar
- `soundsticker.js` — Modul stiker bersuara (`.ssuara`) dan konversi stiker ke video/audio
- `merge.js` — Modul penggabung audio dengan foto/video (`.gabung`)
- `start.js`, `safeexec.js`, `health.js` — Supervisor anti-crash, penjalan program luar yang aman, dan server kesehatan opsional
- `libsignal-6.0.1.tgz` + `package-lock.json` — Paket lokal & versi terkunci untuk hosting tanpa git
- `ai.js` — Modul AI untuk obrolan biasa (Gemini / OpenAI / Claude)
- `pluginloader.js` + folder `plugins/` — Fitur tambahan berbentuk plugin (stiker kreatif, grup, tools, cek, download). Tambah file `.js` baru di sana untuk menambah fitur.
- `package.json` — Daftar dependensi Node.js
- `assets/freya.jpg` — Gambar avatar Freya yang sudah langsung terpasang
- `CARA_PASANG.txt` — Panduan pemasangan lengkap versi teks polos
- `README.md` — Dokumentasi ini

---

## Tata Cara Pemasangan di Termux

### 1. Siapkan Termux & Paket Pendukung
Unduh **Termux** versi terbaru dari **F-Droid** atau **GitHub** (jangan dari Play Store karena sudah usang). Buka Termux lalu jalankan:

```bash
termux-setup-storage
pkg update && pkg upgrade -y
pkg install nodejs ffmpeg yt-dlp unzip nano -y
```
*(Tekan **Izinkan / Allow** jika muncul permintaan izin akses penyimpanan).*

### 2. Ekstrak File ZIP ke Home Termux
Pastikan file `freya-bot-v4.6.zip` sudah ada di folder `Download` HP kamu, lalu ekstrak:

```bash
cd ~
unzip /sdcard/Download/freya-bot-v4.6.zip -d ~/
cd ~/freya-bot
```

### 3. Edit Nomor Bot & Owner di `config.js`
Buka file `config.js` untuk mengisi nomor bot dan nomor owner:

```bash
nano config.js
```
Ubah baris `botNumber` dan `ownerNumber`:
```js
botNumber: '62812xxxxxxxx', // Nomor WA yang dijadikan bot (awali 62, tanpa + atau 0)
ownerNumber: '6281234567890', // Ganti dengan nomor WA kamu (awali 62, tanpa + atau 0)
```
Cara simpan di `nano`: tekan `CTRL + O` -> `Enter` -> lalu `CTRL + X` untuk keluar.

### 4. Install Dependensi Bot
```bash
npm install
```
Tunggu hingga proses instalasi selesai tanpa error.

### 5. Jalankan Bot & Login WhatsApp
```bash
npm start
```
- Karena `usePairingCode: true`, bot memakai nomor dari `botNumber` di `config.js` (harus nomor WA yang terpasang di HP tempat kode dimasukkan).
- Setelah 3 detik, akan muncul **Kode Pairing 8 digit** (misalnya `ABCD-1234`).
- Buka aplikasi **WhatsApp** di HP > klik titik tiga kanan atas > **Perangkat Tertaut** > **Tautkan Perangkat** > pilih **Tautkan dengan nomor telepon saja** > masukkan kode 8 digit tersebut.
- Jika berhasil, terminal akan menampilkan: `✨ [FREYA v4.6] Berhasil terhubung ke WhatsApp!`

*(Opsional: jika ingin login pakai scan QR Code, ubah `usePairingCode: false` di `config.js`).*

---

## Cara Uji Coba Avatar & Fitur
Kirim pesan berikut ke nomor bot atau grup tempat bot berada:
- `freya` atau `halo freya` — Bot menyapa dengan gambar avatar `assets/freya.jpg`
- `.freya` — Sapaan singkat dengan avatar
- `.menu` — Menampilkan seluruh daftar perintah bersama avatar

## Daftar Perintah Utama
- **Stiker:** `.s` / `.stiker`, `.wm <pack>|<author>`, `.ssuara` (balas video ber-suara jadi stiker bersuara, maks 8 detik), `.toimg`
- **Edit Foto & Media:** `.hitamkan [1/2/3]`, `.hd` / `.tajamkan`, `.rvo`, `.toaudio` / `.tomp3` (dari video, PTV, atau stiker bersuara), `.tovideo` / `.tomp4` (dari stiker animasi), `.gabung [mix]` (audio + foto/video)
- **Koleksi PTV:** `.addptv <nama>`, `.listptv`, `.delptv <nama>`, `.<nama>`
- **Grup & Utilitas:** `.welcome on/off`, `.tagall [teks]`, `.hidetag <teks>`, `.suit <batu/gunting/kertas>`, `.tts <teks>`, `.qr <teks>`, `.hitung <rumus>`, `.ping`, `.owner`, `.quotes`

---

## Keamanan (penting kalau diunggah ke GitHub)
- Jangan pernah commit isi `config.js` yang sudah berisi API key atau nomor asli. Isi rahasia lewat variabel lingkungan (`BOT_NUMBER`, `OWNER_NUMBER`, `FREYA_AI_KEY`) atau ubah file di server saja.
- Folder `session/` berisi kredensial login WhatsApp: siapa pun yang memilikinya bisa mengendalikan akun. File `.gitignore` di proyek ini sudah mengecualikannya, juga `cookies.txt`, `logs/`, dan `bin/`.
- Kalau API key atau sesi pernah ikut terunggah, buat key baru dan keluarkan perangkat bot dari WhatsApp (Perangkat Tertaut).

## Hosting (Panel Bot Hosting) & Anti-Crash
**Syarat host:** Node.js 20 atau lebih baru. Perintah start: `npm start` (atau `node index.js`, sama saja). Folder proyek diasumsikan berada di `/home/container/freya-bot` (sesuai `overrides` libsignal di `package.json`). Kalau letak folder berbeda, ubah satu baris itu menjadi `"libsignal": "file:./libsignal-6.0.1.tgz"`.

**Setelah upload:** restart server dan tunggu `npm install` selesai (paket ffmpeg dari npm ikut terpasang). Lalu lihat baris `[ALAT]` di konsol: harus tertulis `ffmpeg: ada` dan `teks stiker: ya`.

**Pertama kali jalan:** lihat konsol host, kode pairing muncul otomatis (nomor dari `botNumber`). Masukkan di WhatsApp > Perangkat Tertaut > Tautkan dengan Nomor Telepon. Folder `session` harus disimpan permanen oleh host.

**Alat di host (tanpa paket sistem):** semua fitur dirancang jalan di host yang hanya punya Node.js.
- `ffmpeg`: dicari di sistem, lalu di paket npm (`@ffmpeg-installer/ffmpeg` / `ffmpeg-static`) yang ikut terpasang saat `npm install`. Pastikan `npm install` selesai tanpa error, lalu restart. Cek log baris `[ALAT]`.
- `yt-dlp`: kalau tidak ada di sistem, bot mengunduh biner resmi dari GitHub ke folder `bin/` saat perintah download pertama dipakai (dengan cek checksum SHA-256) dan memperbaruinya tiap 7 hari.
- Stiker animasi → video/gambar, dan teks pada stiker (`.brat`, `.ttp`, `.smeme`), diproses oleh bot sendiri; tidak butuh ImageMagick.
- Kalau host memakai `npm ci`, hapus `package-lock.json` supaya paket tambahan bisa terpasang.
- YouTube sering memblokir IP server hosting ("sign in to confirm you're not a bot"). Solusinya taruh file `cookies.txt` (ekspor dari browser, format Netscape) di folder bot. TikTok/Instagram/Facebook biasanya lebih lancar, tapi Instagram kadang butuh cookies juga.

**Variabel lingkungan (opsional, menimpa config.js):** `BOT_NUMBER`, `OWNER_NUMBER`, `FREYA_AI_KEY`, `FREYA_AI_PROVIDER`, `FREYA_AI_MODEL` (boleh beberapa model dipisah koma), `PORT` (aktifkan server kesehatan), `SESSION_DIR`, `FREYA_MAX_HEAP_MB` (bawaan menyesuaikan memori kontainer, maks 320), `FREYA_MEM_LIMIT_MB`, `FFMPEG_PATH` / `YTDLP_PATH` (kalau ingin menunjuk program sendiri).

**Perlindungan crash yang sudah aktif:**
- Supervisor (`start.js`): bot otomatis hidup lagi kalau mati, dengan jeda bertahap dan istirahat 5 menit kalau crash terlalu sering.
- Error tak terduga dicatat di `logs/crash.log` dan bot tetap jalan.
- Sambung ulang WhatsApp dengan jeda bertahap; kode 515 langsung sambung; sesi keluar (401) dihapus otomatis lalu kode pairing baru diminta; sesi dipakai tempat lain (440) membuat bot berhenti supaya tidak saling mengusir.
- Pesan diproses satu per satu dengan batas waktu 4 menit, satu perintah macet tidak menahan yang lain. Satu orang dibatasi 8 perintah per 10 detik.
- ffmpeg dibatasi 2 proses bersamaan (1 kalau memori kontainer ≤ 512 MB) dan dibunuh kalau lebih dari 3 menit. Media di atas 40 MB ditolak.
- Metadata grup di-cache 30 detik; file data ditulis atomik; bot restart bersih kalau memori hampir habis.
- Owner bisa mengetik `.restart` untuk menghidupkan ulang bot.
- `.rvo` memakai salinan pesan sekali-lihat yang disimpan saat pesan masuk, jadi bot harus menyala ketika pesan itu dikirim.

## Fitur Plugin (v4.6)
- **Stiker Kreatif:** `.brat`, `.bratgreen`, `.ttp`, `.smeme atas|bawah` (balas foto)
- **Manajemen Grup:** `.kick`, `.promote`, `.demote`, `.add`, `.linkgc`, `.revoke`, `.tutupgc`, `.bukagc`, `.setnamegc`, `.setdesc`, `.hapus`, `.listadmin`, `.infogc`, `.antilink on/off/kick`, `.afk` (bot harus jadi admin grup)
- **Tools:** `.cuaca`, `.kurs`, `.kalender`, `.umur`, `.bmi`, `.pw`, `.base64`, `.hash`, `.pilih`, `.tr` dan `.ringkas` (butuh AI)
- **Cek & Hiburan:** `.cek`, `.cekjodoh`, `.cekkhodam`, `.apakah`, `.kapankah`, `.siapa`, `.truth`, `.dare`
- **Download:** `.play`, `.ytmp3`, `.ytmp4`, `.tiktok`, `.ig`, `.fb`, `.dl` (memakai `yt-dlp`; maks 20 menit / 50 MB; gunakan hanya untuk keperluan pribadi dan hormati hak cipta serta aturan platform)

Catatan: `.cuaca` dan `.kurs` memakai layanan publik gratis tanpa API key (Open-Meteo dan open.er-api.com). Status AFK tersimpan di `afk.json`.

## Mengaktifkan AI (Obrolan Biasa)
Bot bisa menjawab chat tanpa titik di depan, seperti AI pada umumnya. Perlu API key dari layanan AI.

**Cara dapat API key Gemini:** buka `aistudio.google.com`, masuk dengan akun Google, pilih *Get API key*, lalu *Create API key* dan salin. Kuota gratis dan model yang boleh dipakai bisa berbeda; lihat di AI Studio.

**Pasang di `config.js`:**
```js
aiProvider: 'gemini', // atau 'openai' / 'anthropic'
aiApiKey: 'tempel_api_key_di_sini',
```
Simpan, lalu jalankan ulang bot. Owner bisa mengecek dengan `.aicek` (menampilkan model yang tersedia; isi `aiModel` kalau mau ganti).

**Cara kerja:**
- Chat pribadi: semua teks tanpa titik dijawab AI.
- Grup: dijawab kalau menyebut nama bot, mention bot, atau me-reply pesan bot. Admin bisa mematikan dengan `.autoai off`.
- `.ai <pertanyaan>` menjawab di mana saja, `.aireset` menghapus ingatan percakapan.
- Satu orang dibatasi 8 pesan per 5 menit (Owner bebas).

**Penting:** jangan bagikan zip/`config.js` yang sudah berisi API key. Isi chat dikirim ke penyedia AI, jadi jangan kirim data rahasia.

## Catatan Stiker Bersuara
- Bot menyimpan suara stiker bersuara saat stikernya masuk ke chat. Jadi **kirim stikernya ke bot (atau grup) saat bot menyala**, baru balas dengan `.toaudio` atau `.tovideo`.
- Kalau gagal, Owner bisa membalas stikernya dengan `.cekstiker` untuk melihat laporan diagnosa singkat.

## Cara Pakai `.gabung` (Audio + Foto / Video)
- **Cara 1:** Kirim foto atau video dengan caption `.gabung` sambil membalas (reply) sebuah audio atau voice note.
- **Cara 2:** Balas audio dengan `.gabung` (audio disimpan 10 menit), lalu kirim foto/video dengan caption `.gabung`, atau balas foto/video yang sudah ada dengan `.gabung`.
- Foto + audio jadi video sepanjang audio. Video + audio mengganti suara asli video; tambahkan `mix` (`.gabung mix`) untuk mencampur dengan suara asli. Hasil dipotong sesuai yang terpendek, maksimal 180 detik.

## Mengganti Gambar Avatar di Lain Waktu
Salin gambar baru ke `assets/freya.jpg`:
```bash
cp /sdcard/Download/nama_gambar_baru.jpg ~/freya-bot/assets/freya.jpg
```
Tidak perlu edit kode; bot langsung membaca file terbaru pada pemanggilan berikutnya.

## Troubleshooting Singkat
1. **Bot gagal login / sesi rusak:** Hapus folder sesi lalu login ulang:
   ```bash
   rm -rf ~/freya-bot/session
   npm start
   ```
2. **Error `ffmpeg: not found`:** Pastikan ffmpeg sudah terpasang dengan `pkg install ffmpeg -y`.
3. **Bot berhenti saat layar HP mati:** Buka notifikasi Termux di bilah status lalu tekan **Acquire wakelock**, dan matikan penghemat baterai khusus untuk aplikasi Termux di pengaturan Android.
