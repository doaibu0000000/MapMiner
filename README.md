<div align="center">
  <img src="docs/logo.png" alt="Logo MapMiner KlienFlow" width="88" />
  <h1>MapMiner &mdash; KlienFlow</h1>
  <p><strong>Platform Intelijen Bisnis Lokal, Google Maps Scraper &amp; Penawaran WhatsApp Massal</strong></p>
  <p>
    Aplikasi otomasi ekstraksi prospek bisnis dari <strong>Google Maps</strong> (Nama Bisnis, Ulasan, Website,
    Instagram, Telepon, Status WhatsApp, hingga Link Maps) berbasis <strong>Next.js 16 + Bun + Playwright + Baileys</strong>,
    lengkap dengan verifikasi nomor WhatsApp berlapis, panen media ke arsip ZIP WebP, ekspor
    <strong>Excel / CSV / JSON / Peta HTML Interaktif</strong>, serta pengiriman <strong>Penawaran Massal</strong>.
  </p>

  <p>
    <img src="https://img.shields.io/badge/Next.js-16%20%2B%20React%2019-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js 16" />
    <img src="https://img.shields.io/badge/Runtime-Bun%20%2B%20Node.js-14151A?style=flat-square&logo=bun&logoColor=white" alt="Bun + Node.js" />
    <img src="https://img.shields.io/badge/Scraper-Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white" alt="Playwright" />
    <img src="https://img.shields.io/badge/WhatsApp-Baileys%20Protocol-05916B?style=flat-square&logo=whatsapp&logoColor=white" alt="Baileys Protocol" />
    <img src="https://img.shields.io/badge/Antarmuka-Desktop%20%26%20Mobile-1e2a23?style=flat-square" alt="Desktop & Mobile" />
  </p>

  <p>
    <a href="#ringkasan-sistem">Ringkasan</a> &bull;
    <a href="#tampilan-aplikasi">Tampilan Aplikasi</a> &bull;
    <a href="#fitur-utama">Fitur Utama</a> &bull;
    <a href="#arsitektur--layanan">Arsitektur</a> &bull;
    <a href="#ekspor--format-data">Format Ekspor</a> &bull;
    <a href="#instalasi--menjalankan-aplikasi">Instalasi</a>
  </p>
</div>

<br />

<div align="center">
  <img src="docs/screenshots/01-cari-prospek-dark.webp" alt="Dashboard Cari Prospek - MapMiner KlienFlow" width="100%" />
  <br />
  <sub><em>Dashboard utama <b>Cari Prospek</b> (Dark Mode) dengan pencarian batch multi-kata kunci, pemilih 514 kabupaten/kota se-Indonesia, filter ulasan &amp; WhatsApp, serta riwayat pencarian dengan ekspor Excel instan.</em></sub>
</div>

---

## Ringkasan Sistem

**MapMiner (KlienFlow)** dirancang untuk memadukan seluruh alur kerja *lead generation* bisnis lokal dalam satu platform yang cepat, terstruktur, dan siap dijalankan di Windows tanpa konfigurasi rumit melalui satu klik `start.bat`.

### Nilai Tambah Utama
- **Ekstraksi Google Maps Cerdas &amp; Anti-Duplikat:** Menggunakan intersepsi RPC `tbm=map` dan pemecahan area *quadrant splitting* otomatis untuk menembus batas 120 hasil per kueri, dilengkapi pengayaan detail cepat (`/maps/preview/place`), *cache* pencarian 72 jam &amp; detail 7 hari, serta deduplikasi `cid` maupun nomor telepon ganda.
- **Intelijen Bisnis Lokal (Batch &amp; Sinonim):** Mendukung pencarian banyak kata kunci sekaligus (*batch*) dengan kamus kurasi ratusan klaster sinonim bisnis Indonesia (`src/data/synonym-clusters.ts`) dan saran *Google Suggest* (`/api/ai/synonyms`) agar cakupan prospek maksimal.
- **Filter Nomor Ponsel &amp; Verifikasi WhatsApp Berlapis:** Secara otomatis menyaring dan membuang telepon darat (`021`, `022`, dsb.) serta kode layanan pendek, lalu memeriksa keaktifan nomor WhatsApp melalui halaman web maupun protokol resmi **Baileys** di layanan terisolasi (port `3004`).
- **Penawaran Massal &amp; Editor Spreadsheet Terintegrasi:** Unggah file `.xlsx`/`.csv` atau ketik nomor manual, sunting data langsung melalui editor ala Google Sheets (**Lihat &amp; Edit** lengkap dengan *Undo/Redo*), sisipkan `{placeholder}` dinamis per kolom, lalu kirim pesan berurutan dengan simulasi mengetik dan jeda acak aman.
- **Ekspor Multi-Format &amp; Panen Media Google Maps:** Ekspor sekali klik ke **Excel (`.xlsx`)**, **CSV**, **JSON**, dan **Peta HTML Interaktif** mandiri (*Leaflet + MarkerCluster*), serta modul **Unduh Media** untuk memanen foto dan video lokasi Maps menjadi arsip `.zip` berformat WebP ringan.

---

## Tampilan Aplikasi

### 1. Pencarian Prospek, Intelijen Sinonim &amp; Desain Adaptif
Formulir pencarian mendukung input *batch* multi-kata kunci, pemilih wilayah **514 kabupaten/kota** di Indonesia, ambang batas *review* minimal, saklar wajib WhatsApp aktif, serta *popover* **Intelijen Bisnis Lokal** untuk mencentang variasi istilah usaha secara instan. Antarmuka mendukung **Dark Mode** (bawaan) dan **Light Mode**, serta responsif di layar desktop maupun ponsel.

<div align="center">
  <img src="docs/screenshots/02-sinonim-intelijen.webp" alt="Popover Intelijen Bisnis Lokal - Sinonim Kata Kunci" width="100%" />
  <br />
  <sub><b>Intelijen Bisnis Lokal (Sinonim)</b> — Ekspansi kata kunci otomatis beserta tombol <em>Centang Semua</em> untuk memperluas jangkauan pencarian dalam satu batch.</sub>
</div>

<br />

<table>
  <tr>
    <td width="66%" valign="top" align="center">
      <img src="docs/screenshots/08-cari-prospek-light.webp" alt="Tampilan Desktop Light Mode" width="100%" />
      <p align="center"><sub><b>Tampilan Desktop (Light Mode)</b> — Tema terang dengan kartu terangkat, badge status layanan aktif, dan tombol ekspor Excel langsung per riwayat.</sub></p>
    </td>
    <td width="34%" valign="top" align="center">
      <img src="docs/screenshots/09-mobile-cari-prospek.webp" alt="Tampilan Mobile Responsif" width="250" />
      <p align="center"><sub><b>Tampilan Mobile</b> — Tata letak responsif untuk pemantauan pencarian dan pengunduhan data dari layar kecil.</sub></p>
    </td>
  </tr>
</table>

---

### 2. Verifikasi WhatsApp Berlapis (Protokol Baileys)
Untuk hasil verifikasi yang definitif dan kemampuan mengirim penawaran langsung, pengguna dapat menautkan akun WhatsApp melalui kode *pairing* 8 digit pada layanan terisolasi (`wa-checker` di port `3004`). Sesi tersimpan lokal sehingga tidak perlu menautkan ulang setiap aplikasi dijalankan.

<div align="center">
  <img src="docs/screenshots/06-verifikasi-whatsapp.webp" alt="Dialog Verifikasi WhatsApp dengan Kode Pairing" width="100%" />
  <br />
  <sub><b>Verifikasi WhatsApp Berlapis</b> — Penautan perangkat menggunakan kode <em>pairing</em> 8 digit untuk pemeriksaan nomor aktif via protokol resmi WhatsApp.</sub>
</div>

---

### 3. Penawaran Massal &amp; Editor Spreadsheet Terintegrasi
Alur kerja pengiriman pesan WhatsApp disusun dalam **3 langkah terstruktur**: (1) muat file `.xlsx`/`.csv` atau ketik daftar nomor (otomatis normalisasi format `62…` dan buang duplikat), (2) tulis pesan penawaran beserta pesan lanjutan opsional memakai `{placeholder}` dinamis dari judul kolom Excel, dan (3) atur jeda acak pengiriman serta pantau estimasi waktu secara *real-time*.

<div align="center">
  <img src="docs/screenshots/03-penawaran-massal.webp" alt="Halaman Penawaran Massal WhatsApp" width="100%" />
  <br />
  <sub><b>Panel Penawaran Massal</b> — Dilengkapi chip <code>{placeholder}</code> dinamis dari kolom spreadsheet, pesan lanjutan opsional, serta ringkasan antrian <em>Siap Kirim / Terkirim / Gagal</em>.</sub>
</div>

<br />

<div align="center">
  <img src="docs/screenshots/04-editor-spreadsheet.webp" alt="Editor Spreadsheet ala Google Sheets" width="100%" />
  <br />
  <sub><b>Editor Spreadsheet (Lihat &amp; Edit)</b> — Sunting judul kolom maupun isi sel langsung sebelum pengiriman, lengkap dengan tambah/hapus baris serta <em>Undo/Redo</em> (<code>Ctrl+Z</code> / <code>Ctrl+Y</code>).</sub>
</div>

---

### 4. Unduh Media Google Maps (Arsip ZIP WebP)
Cukup tempelkan satu atau banyak tautan Google Maps (`maps.app.goo.gl`, `/maps/place/...`, atau `place_id`), aplikasi akan mengumpulkan seluruh foto dan video dari tempat bisnis tersebut, mengompresinya ke format **WebP** (*Web Kencang* maks 1280px), dan mengemasnya menjadi satu file arsip `.zip` siap pakai.

<div align="center">
  <img src="docs/screenshots/05-unduh-media.webp" alt="Tab Unduh Media Google Maps" width="100%" />
  <br />
  <sub><b>Unduh Semua Media</b> — Pemrosesan banyak tautan Google Maps sekaligus hingga menghasilkan arsip <code>.zip</code> siap unduh.</sub>
</div>

---

### 5. Peta HTML Interaktif (Standalone Offline-Ready)
Selain spreadsheet, data hasil scraping dapat diekspor menjadi berkas **Peta HTML Interaktif** mandiri dengan pustaka *Leaflet* &amp; *MarkerCluster* tertanam penuh. Setiap titik menampilkan kode warna status prospek, pencarian langsung, dan *popup* berisi rating, tautan Instagram, tombol **Chat WA**, serta link Google Maps.

<div align="center">
  <img src="docs/screenshots/07-peta-html-interaktif.webp" alt="Ekspor Peta HTML Interaktif KlienFlow" width="100%" />
  <br />
  <sub><b>Peta HTML Interaktif</b> — Visualisasi sebaran bisnis dengan klaster marker, filter status prospek, pencarian live, dan tombol <em>Chat WA</em> langsung dari popup peta.</sub>
</div>

---

## Fitur Utama

1. **Cari Prospek &amp; Pengolahan Data Cerdas**
   - **Pencarian Batch &amp; Sinonim:** Jalankan banyak kata kunci dalam satu job dengan bantuan kamus sinonim lokal Indonesia dan *Google Suggest*.
   - **Coverage Maksimal (*Quadrant Splitting*):** Memecah wilayah peta secara otomatis saat hasil mendekati batas kuota Google Maps agar bisnis di seluruh kecamatan ikut terjaring.
   - **Filter Ketat &amp; Bersih:** Saring berdasarkan jumlah ulasan minimal, buang nomor telepon kantor/darat/kode pendek secara otomatis, serta simpan hanya nomor dengan WhatsApp aktif bila diaktifkan.
   - **Gabungkan Hasil (*Merge &amp; Dedup*):** Satukan 2–10 riwayat pencarian menjadi satu daftar master bebas duplikat dengan mempertahankan catatan dan status prospek.

2. **Verifikasi &amp; Penawaran Massal WhatsApp**
   - **Verifikasi Berlapis:** Menggabungkan filter format ponsel, pemeriksaan halaman web WhatsApp, dan protokol resmi **Baileys** (`onWhatsApp`).
   - **Kirim Terjadwal dengan Jeda Acak:** Mendukung jeda acak antar-penerima, simulasi status *mengetik…* yang natural, pesan lanjutan otomatis (5–15 detik setelah pesan pertama), fitur **Jeda / Lanjutkan / Lewati Jeda / Hentikan**, serta pengingat riwayat nomor yang sudah terkirim.
   - **Editor Spreadsheet Bawaan:** Edit data `.xlsx`/`.csv` langsung di dalam aplikasi sebelum mulai mengirim.

3. **Panen Media &amp; Ekspor Multi-Format**
   - **Ekspor Instan:** Unduh data ke **Excel (`.xlsx`)**, **CSV**, **JSON**, atau **Peta HTML Interaktif** langsung dari hasil maupun riwayat pencarian.
   - **Unduh Media ZIP:** Panen foto &amp; video lokasi Google Maps ke berkas WebP terkompresi dalam satu arsip `.zip`.

---

## Arsitektur &amp; Layanan

Aplikasi terdiri atas tiga layanan yang berjalan terkoordinasi dan dipantau otomatis dari satu jendela `start.bat`:

| Port | Layanan | Teknologi &amp; Lokasi | Peran Utama |
|:---:|---|---|---|
| `3000` | **Web Dashboard &amp; API Proxy** | Next.js 16, React 19, Tailwind CSS v4 (`src/`) | Antarmuka pengguna (3 tab utama), proxy API ke mini-service, dan editor spreadsheet |
| `3003` | **Scraper &amp; Media Engine** | Bun, Playwright Core, pure-TS XLSX (`mini-services/gmaps-scraper/`) | Mesin scraping Google Maps (`v13.4.2`), parser RPC, *cache*, ekspor multi-format, dan panen media |
| `3004` | **WhatsApp Service (Terisolasi)** | Bun, `@whiskeysockets/baileys` (`mini-services/wa-checker/`) | Sesi pairing kode 8-digit, cek nomor resmi (`onWhatsApp`), dan pengiriman pesan terisolasi |

---

## Ekspor &amp; Format Data

Setiap file **Excel (`.xlsx`)** dan **CSV** yang diekspor disusun konsisten mengikuti jumlah tempat pada UI tanpa pembuangan data diam-diam:

| Kolom | Keterangan |
|---|---|
| **Bisnis** | Nama tempat usaha sesuai listing Google Maps |
| **Review** | Jumlah ulasan tempat usaha (atau tanda `❌` bila tidak tersedia) |
| **Website** | Alamat situs web resmi bisnis (URL Instagram otomatis dipisahkan ke kolom Instagram) |
| **Instagram** | *Username* Instagram bersih tanpa `@` (hasil ekstraksi dari Maps maupun website bisnis) |
| **Telepon** | Nomor ponsel terformat (`08…` / `62…`) yang telah lolos penyaringan non-seluler |
| **WhatsApp** | Status verifikasi (`✓ WA` aktif terkonfirmasi, `✕ Tidak` tidak terdaftar, atau `? Belum pasti`) |
| **Link Google Maps** | Tautan langsung menuju lokasi bisnis di Google Maps (berupa *hyperlink* aktif pada Excel) |

Selain `.xlsx` dan `.csv`, tersedia ekspor **JSON** (untuk integrasi lanjutan) dan **Peta HTML Interaktif** mandiri dengan *Leaflet + MarkerCluster*.

---

## Struktur Proyek

```text
MapMiner/
├── src/
│   ├── app/
│   │   ├── api/
│   │   │   ├── ai/synonyms/        # Saran kata kunci (Google Suggest & AI fallback)
│   │   │   └── scraper/            # Proxy Next.js ke port 3003 & 3004 (jobs, master, media, wa)
│   │   ├── globals.css             # Tema Light & Dark (emerald/zinc tokens) & animasi
│   │   ├── layout.tsx              # Root layout, ThemeProvider (default dark) & metadata
│   │   └── page.tsx                # Dashboard utama Cari Prospek, Riwayat & Dialog WA
│   ├── components/
│   │   ├── penawaran-massal.tsx    # Modul Penawaran Massal WhatsApp 3 langkah
│   │   ├── sheet-editor-dialog.tsx # Editor spreadsheet ala Google Sheets + Undo/Redo
│   │   ├── unduh-media.tsx         # Modul panen foto & video Maps ke ZIP WebP
│   │   └── ui/                     # Komponen UI shadcn / Radix
│   ├── data/
│   │   └── synonym-clusters.ts     # Kamus klaster sinonim bisnis lokal Indonesia
│   └── lib/
│       ├── scraper-keeper.ts       # Auto-recovery layanan scraper dari proses Next.js
│       └── spreadsheet.ts          # Parser .xlsx/.csv, normalisasi 62… & placeholder dinamis
├── mini-services/
│   ├── gmaps-scraper/              # Engine scraping Playwright, parser, exporter XLSX/CSV/HTML & media
│   └── wa-checker/                 # Layanan Baileys terisolasi (port 3004)
├── prisma/
│   └── schema.prisma               # Skema SQLite Prisma
├── public/
│   └── logo.svg                    # Ikon vektor aplikasi KlienFlow
├── docs/
│   ├── logo.png                    # Logo untuk dokumentasi repositori
│   └── screenshots/                # Tangkapan layar antarmuka aplikasi (format WebP)
├── scripts/
│   └── install-node.ps1            # Installer cadangan Node.js LTS otomatis
├── start.bat                       # Bootstrap otomatis & peluncur ketiga layanan
└── stop.bat                        # Penghenti bersih layanan di port 3000, 3003 & 3004
```

---

## Instalasi &amp; Menjalankan Aplikasi

### 1. Menjalankan di Komputer Baru (Otomatis Penuh)
Tidak perlu memasang runtime atau dependensi secara manual (membutuhkan **Windows 10/11 64-bit** dan koneksi internet pada pemakaian pertama sekitar ±5–10 menit):

1. **Clone** repositori ini (atau unduh ZIP lalu ekstrak).
2. **Klik dua kali `start.bat`** — selesai.

Saat pertama kali dijalankan, `start.bat` memasang seluruh kebutuhan secara otomatis:

| Yang Dipasang Otomatis | Keterangan |
|---|---|
| **Bun** | Runtime utama seluruh layanan (via `bun.sh/install.ps1`) |
| **Node.js LTS** | Dibutuhkan Next.js di port `3000` — dipasang via `winget` atau skrip MSI resmi |
| **Dependensi Aplikasi** | `bun install` di direktori utama (`node_modules`) |
| **Dependensi Mini-Service** | `bun install` di `mini-services/gmaps-scraper` &amp; `mini-services/wa-checker` |
| **Browser Chromium** | Browser untuk scraper — **dilewati** otomatis bila Chrome atau Edge sudah terpasang |
| **File `.env`** | Dibuat otomatis (`DATABASE_URL="file:./dev.db"`) bila belum ada |

Pada pemakaian kedua dan seterusnya, seluruh layanan langsung menyala tanpa mengunduh ulang.

### 2. Mengakses &amp; Menghentikan Layanan
- **Buka Aplikasi Web:** Kunjungi **[http://localhost:3000](http://localhost:3000)** di browser.
- **Mematikan Layanan:** Tutup jendela `start.bat` (klik **X**) agar seluruh layanan ikut berhenti, atau jalankan `stop.bat`.

### 3. Catatan Penting
- Saat pertama kali dijalankan, Windows dapat menampilkan permintaan izin administrator (**UAC**) untuk memasang Node.js — pilih **Yes**.
- Bila **Windows SmartScreen** menampilkan peringatan saat membuka `start.bat`, pilih **More info &rarr; Run anyway**.
- Data hasil scraping tersimpan lokal di `mini-services/gmaps-scraper/data/` dan ikut terhapus permanen saat *job* dihapus dari aplikasi.
- Gunakan seluruh data hasil ekstraksi secara bertanggung jawab sesuai ketentuan layanan Google dan **UU Perlindungan Data Pribadi (UU PDP)**.

---

<div align="center">
  <sub>Catatan pengembangan &amp; riwayat teknis tersedia di <a href="worklog.md">worklog.md</a> &bull; Dikembangkan untuk <b>MapMiner / KlienFlow</b></sub>
</div>
