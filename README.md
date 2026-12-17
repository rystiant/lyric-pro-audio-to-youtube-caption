# 🎵 SRT LYRIC PRO — Audio to YouTube Caption (.SRT)
**Powered by WSA STUDIO PRO / WSA STUDIOS**

Aplikasi web satu file (*Single-File Architecture*) untuk mengubah file audio lagu (`.wav`, `.mp3`, `.flac`, `.m4a`, `.ogg`) menjadi lirik berwaktu (*timestamped*) berstandar SubRip (`.srt`) siap unggah ke YouTube Studio.

---

## ✨ Fitur Utama
- **100% Client-Side & Privasi Aman:** File audio dibaca langsung di memori lokal browser menggunakan *Web Audio API* — tidak pernah diunggah atau disimpan ke server pribadi mana pun.
- **Dukungan File WAV Tanpa Batas Ukuran:** Otomatis mengompresi audio di RAM menjadi **8kHz 8-Bit Mono WAV** ultra-ringan (~480 KB/menit) serta memotong lagu berdurasi panjang (> 3.5 menit) secara paralel agar proses cepat dan anti-*timeout*.
- **Multi-Bahasa Akurat:** Mendukung deteksi otomatis semua bahasa (Indonesia, Inggris, Jawa/Sunda/Daerah, Jepang, Korea, Arab, Mandarin, hingga campuran).
- **Pilihan Tata Letak Baris:** Mode **2 Baris per Blok** (bait berpasangan), **1 Baris per Blok**, atau **Bilingual** (lirik asli + terjemahan).
- **Live Caption Preview & Kalibrasi Offset:** Uji ketepatan waktu langsung saat audio diputar dengan tombol geser waktu **±0.1 detik**.
- **Export Standar YouTube:** Mengunduh file `.srt` dengan encoding **UTF-8 + BOM** agar seluruh karakter internasional terbaca rapi di YouTube Studio.

---

## 📁 Struktur File untuk GitHub
Cukup unggah file berikut ke repositori GitHub Anda:
```text
srt-lyric-pro/
├── index.html      # Ganti nama file srt_lyric_studio_pro.html menjadi index.html
└── README.md       # Panduan ini
```

---

## 🚀 Cara Upload & Mengaktifkan GitHub Pages (Bisa Dibuka Online)
1. **Buat Repositori Baru** di [github.com/new](https://github.com/new) (beri nama misalnya `srt-lyric-pro`, pilih *Public* atau *Private*).
2. **Ubah Nama File:** Simpan file aplikasi `srt_lyric_studio_pro.html` menjadi **`index.html`**.
3. **Upload File:** Klik **Add file > Upload files**, lalu seret `index.html` dan `README.md`, kemudian klik **Commit changes**.
4. **Aktifkan GitHub Pages:**
   - Buka menu **Settings** di repositori Anda.
   - Pilih menu **Pages** di sebelah kiri.
   - Pada bagian **Build and deployment > Branch**, pilih **`main`** dan folder **`/ (root)`**, lalu klik **Save**.
   - Tunggu 1–2 menit, tautan aplikasi Anda akan aktif di `https://<username-anda>.github.io/srt-lyric-pro/`.

---

## 🔒 Keamanan API Key (PENTING)
Aplikasi ini **tidak menyimpan API Key di dalam kode sumber (`index.html`)**, sehingga aman untuk dipublikasikan di GitHub:
- Saat dibuka melalui GitHub Pages, pengguna cukup mengklik tombol **API Key** pada status bar aplikasi dan menempelkan **Gemini API Key** masing-masing (diperoleh gratis dari [Google AI Studio](https://aistudio.google.com/apikey)).
- Kunci API disimpan secara lokal di browser perangkat pengguna (`localStorage`) dan **tidak pernah dikirim ke server pihak ketiga**.
- **Tips Keamanan Tambahan:** Di Google AI Studio / Google Cloud Console, Anda dapat membatasi (*restrict*) API Key tersebut dengan **HTTP Referrer** ke domain `https://<username-anda>.github.io/*` agar tidak bisa disalahgunakan di situs lain.

---

## 📄 Lisensi
© WSA STUDIOS — Bebas digunakan dan dikembangkan untuk kebutuhan produksi kreator.