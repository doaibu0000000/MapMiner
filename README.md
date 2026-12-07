<div align="center">
  <img src="docs/logo.png" alt="Logo MapMiner KlienFlow" width="84" height="84" />

  <h1>MapMiner - KlienFlow</h1>
  <p><strong>Aplikasi Pencarian Prospek Bisnis Google Maps, Cek WhatsApp &amp; Penawaran Massal</strong></p>

  <p>
    Alat bantu tim pemasaran dan UMKM untuk mengumpulkan data calon pelanggan bisnis lokal dari Google Maps
    di seluruh Indonesia, menyaring nomor WhatsApp yang aktif, mengekspor ke Excel atau peta interaktif,
    hingga mengirim penawaran terjadwal.
  </p>

  <p>
    <img src="https://img.shields.io/badge/Next.js-Bun%20%2B%20Playwright-0F172A?style=flat-square" alt="Next.js Bun Playwright" />
    <img src="https://img.shields.io/badge/Ekspor-Excel%20%7C%20CSV%20%7C%20Peta%20HTML-059669?style=flat-square" alt="Ekspor Data" />
    <img src="https://img.shields.io/badge/Tampilan-Dark%20%26%20Light%20Mode-1E293B?style=flat-square" alt="Dark & Light Mode" />
  </p>

  <p>
    <a href="#tentang-proyek">Tentang</a> &bull;
    <a href="#tampilan-aplikasi">Tampilan</a> &bull;
    <a href="#fitur-utama">Fitur</a> &bull;
    <a href="#teknologi--keamanan">Teknologi</a>
  </p>
</div>

<p align="center">
  <img src="docs/screenshots/01-cari-prospek-dark.webp" alt="Dashboard Cari Prospek MapMiner" width="100%" />
  <br />
  <sub><em>Layar utama pencarian prospek bisnis di 514 kabupaten/kota Indonesia dengan filter ulasan dan status WhatsApp.</em></sub>
</p>

---

## Tentang Proyek

**MapMiner (KlienFlow)** menyatukan proses riset calon klien yang biasanya memakan waktu berjam-jam menjadi alur kerja cepat dalam satu aplikasi desktop web. Cukup masukkan jenis usaha dan kota target, data bisnis langsung terkumpul rapi dan siap dipakai oleh tim sales.

---

## Tampilan Aplikasi

<table>
  <tr>
    <th width="66%">Tampilan Desktop (Mode Terang)</th>
    <th width="34%">Tampilan Mobile</th>
  </tr>
  <tr>
    <td valign="top">
      <img src="docs/screenshots/08-cari-prospek-light.webp" alt="Tampilan Desktop Light Mode" width="100%" />
    </td>
    <td valign="top">
      <img src="docs/screenshots/09-mobile-cari-prospek.webp" alt="Tampilan Mobile MapMiner" width="100%" />
    </td>
  </tr>
</table>

<table>
  <tr>
    <th width="50%">Saran Sinonim Kata Kunci</th>
    <th width="50%">Verifikasi Nomor WhatsApp</th>
  </tr>
  <tr>
    <td valign="top">
      <img src="docs/screenshots/02-sinonim-intelijen.webp" alt="Saran Sinonim Kata Kunci" width="100%" />
    </td>
    <td valign="top">
      <img src="docs/screenshots/06-verifikasi-whatsapp.webp" alt="Verifikasi WhatsApp" width="100%" />
    </td>
  </tr>
</table>

<table>
  <tr>
    <th width="50%">Penawaran WhatsApp Massal</th>
    <th width="50%">Editor Spreadsheet Bawaan</th>
  </tr>
  <tr>
    <td valign="top">
      <img src="docs/screenshots/03-penawaran-massal.webp" alt="Penawaran Massal WhatsApp" width="100%" />
    </td>
    <td valign="top">
      <img src="docs/screenshots/04-editor-spreadsheet.webp" alt="Editor Spreadsheet" width="100%" />
    </td>
  </tr>
</table>

<table>
  <tr>
    <th width="50%">Unduh Media Lokasi (ZIP)</th>
    <th width="50%">Peta HTML Interaktif</th>
  </tr>
  <tr>
    <td valign="top">
      <img src="docs/screenshots/05-unduh-media.webp" alt="Unduh Media Google Maps" width="100%" />
    </td>
    <td valign="top">
      <img src="docs/screenshots/07-peta-html-interaktif.webp" alt="Peta HTML Interaktif" width="100%" />
    </td>
  </tr>
</table>

---

## Fitur Utama

- **Pencarian Prospek Multi-Kata Kunci** - Mendukung pencarian banyak istilah usaha sekaligus di 514 kabupaten/kota Indonesia, dilengkapi saran sinonim kata kunci, filter jumlah ulasan, dan pembersihan data duplikat otomatis.
- **Filter &amp; Cek WhatsApp Aktif** - Memisahkan nomor telepon kantor dari nomor seluler lalu memeriksa apakah nomor tersebut terdaftar aktif di WhatsApp.
- **Penawaran Massal &amp; Editor Tabel** - Sunting hasil prospek langsung seperti spreadsheet sebelum dikirim, gunakan pesan dinamis sesuai nama usaha, atur jeda acak pengiriman, dan pantau status terkirim.
- **Ekspor Multi-Format** - Unduh hasil pencarian ke **Excel (.xlsx)**, **CSV**, **JSON**, atau **Peta HTML Interaktif** lengkap dengan tombol chat WhatsApp langsung di tiap lokasi.
- **Unduh Foto &amp; Video Lokasi** - Tempel tautan Google Maps untuk mengunduh dokumentasi foto dan video tempat usaha menjadi satu arsip ZIP.

---

## Teknologi &amp; Keamanan

Dibangun menggunakan **Next.js**, **React**, **TypeScript**, **Bun**, dan **Playwright**, dirancang agar mudah dijalankan di Windows melalui `start.bat`.

> **Catatan Privasi:** Sesi penautan WhatsApp dan riwayat data prospek disimpan secara lokal di perangkat pengguna dan tidak diunggah ke repositori publik.

---

<p align="center">
  <sub>MapMiner (KlienFlow) &middot; Pencarian Prospek Bisnis Lokal &amp; Penawaran WhatsApp</sub>
</p>
