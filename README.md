<div align="center">
  <img src="img/logo-baru1.png" alt="Logo Website Informasi Sekolah" width="180"/>

  # 🎓 Website Informasi Sekolah
  **Sistem Informasi Sekolah Berbasis Web — Profil Sekolah, Berita, Galeri, Prestasi, & PPDB Online dengan Seleksi Metode SAW**

  [![PHP](https://img.shields.io/badge/PHP-8.x%20Native-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://php.net)
  [![MySQL](https://img.shields.io/badge/Database-MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com)
  [![Bootstrap](https://img.shields.io/badge/Frontend-Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)](https://getbootstrap.com)
  [![jQuery](https://img.shields.io/badge/jQuery-0769AD?style=for-the-badge&logo=jquery&logoColor=white)](https://jquery.com)
  [![PPDB](https://img.shields.io/badge/PPDB-Online%20%2B%20SAW-success?style=for-the-badge)](#)
</div>

<br/>

*Website Informasi Sekolah* adalah platform web lengkap untuk sekolah tingkat SMA yang menggabungkan dua fungsi dalam satu sistem: **website profil publik** (identitas sekolah, berita, pengumuman, galeri, guru & staf, serta prestasi siswa) dan **sistem PPDB online menyeluruh** — mulai dari pendaftaran per gelombang dan jalur, input nilai tes masuk, seleksi otomatis dengan **metode SAW (Simple Additive Weighting)**, pengumuman kelulusan dengan notifikasi email, hingga daftar ulang dan cetak surat keterangan lulus. Identitas sekolah bersifat dinamis dan diatur dari panel admin, sehingga sistem ini dapat dipakai ulang oleh sekolah mana pun.

---

## ✨ Fitur Unggulan

### 🌐 Untuk Publik (Pengunjung)
- **🏫 Profil & Identitas Sekolah:** Sambutan, visi-misi, dan identitas sekolah yang dikelola dinamis dari panel admin.
- **📰 Berita & Pengumuman:** Artikel berita dan pengumuman resmi sekolah dengan halaman detail dan fitur pencarian.
- **🖼️ Galeri Kegiatan:** Dokumentasi foto kegiatan sekolah per album.
- **👩‍🏫 Guru & Staf:** Direktori guru dan staf beserta detail profilnya.
- **🏆 Prestasi Siswa:** Pameran prestasi siswa yang tercatat resmi di sistem.
- **✉️ Kontak & Statistik:** Formulir kontak terhubung email dan pencatatan statistik pengunjung.

### 📝 PPDB Online (Penerimaan Peserta Didik Baru)
- **🌊 Gelombang & Jalur Berkuota:** Pendaftaran dibuka per gelombang dengan kuota dan bobot penilaian yang dapat diatur **per jalur** (zonasi, prestasi, afirmasi, dan lainnya).
- **🧮 Seleksi Metode SAW:** Perankingan calon siswa otomatis berdasarkan kriteria dan bobot per jalur — hasil seleksi tersimpan sebagai histori resmi yang dapat diaudit ulang.
- **✏️ Input Nilai Tes Masuk:** Nilai tes setiap pendaftar menjadi salah satu dasar perhitungan seleksi.
- **📧 Notifikasi Email Kelulusan:** Pengumuman hasil seleksi dikirim otomatis ke email pendaftar dan tercatat di log notifikasi.
- **🔁 Daftar Ulang Online:** Siswa yang dinyatakan lulus melanjutkan ke tahap daftar ulang di dalam sistem yang sama.
- **🖨️ Cetak Surat Lulus:** Surat keterangan lulus resmi diterbitkan langsung dari panel admin.

### 🛠️ Untuk Admin (Panel Pengelola)
- **📊 Laporan Lengkap & Cetak:** Laporan penerimaan, rekap PPDB, tren pendaftar per tahun, hingga ekspor **Excel** — semua siap cetak.
- **🗂️ Kelola Konten Penuh:** Berita, galeri, guru, pengumuman, prestasi, poster, dan identitas sekolah.
- **⚖️ Pengaturan Seleksi:** Atur kriteria SAW, bobot per jalur, kuota jalur, dan gelombang PPDB tanpa menyentuh kode.
- **🔐 Manajemen Akun:** Login admin terproteksi dengan fitur reset password.

---

## 🛠️ Teknologi yang Digunakan

| Komponen | Spesifikasi & Library |
| :--- | :--- |
| **Backend Engine** | PHP 8.x Native (pola MVC: `models/` · `views/` · `controllers/` · `process/`) |
| **Database** | MySQL / MariaDB (20 tabel, relasional) |
| **Frontend UI** | HTML5, CSS3, JavaScript, Bootstrap, jQuery, Font Awesome |
| **Tipografi** | Google Fonts — Lato & Montserrat |
| **Metode Seleksi** | SAW (Simple Additive Weighting) dengan bobot per jalur |
| **Notifikasi** | Email (SMTP) untuk pengumuman kelulusan PPDB |

---

## 🗄️ Skema Database Utama (`db_website_sma.sql`)

- **Konten & Identitas:** `identitas_sekolah`, `berita_artikel`, `pengumuman`, `galeri_fotos`, `galeri_media`, `guru_staf`, `prestasi_siswa`, `posters`, `statistik_pengunjung`, `users`.
- **PPDB & Seleksi SAW:** `pendaftar_ppdb`, `gelombang_ppdb`, `info_ppdb`, `setting_ppdb`, `kuota_jalur`, `bobot_jalur`, `kriteria_saw`, `nilai_tesmasuk`, `histori_seleksi_saw`.
- **Kelulusan:** `log_notifikasi_email` (riwayat pengiriman email kelulusan).
- Pembaruan skema berikutnya dikelola lewat folder `migrations/` (bobot per jalur, notifikasi email kelulusan, daftar ulang, histori SAW, gelombang–kuota–jalur, prestasi siswa).

---

## 🚀 Panduan Instalasi (Development)

### Persyaratan Sistem
- Web Server Lokal (**Laragon** disarankan, atau **XAMPP** dengan PHP ≥ 7.4 / 8.x)
- MySQL / MariaDB Server

### Langkah-langkah
1. **Clone Repositori** ke folder root web server Anda:
   ```bash
   # Laragon
   cd C:/laragon/www/
   git clone https://github.com/eternalsugarzy/WebInformasiSekolah.git

   # XAMPP
   cd C:/xampp/htdocs/
   git clone https://github.com/eternalsugarzy/WebInformasiSekolah.git
   ```

2. **Buat & Import Database:**
   - Buat database baru bernama `db_website_sma` di **phpMyAdmin** / **HeidiSQL**.
   - Import file `db_website_sma.sql` dari root repositori.
   - Jalankan file-file di folder `migrations/` secara berurutan bila ingin skema terbaru.

3. **Konfigurasi Koneksi Database** di `Koneksi Database/koneksi.php`:
   ```php
   $db_name = 'db_website_sma'; // sesuaikan host, user, dan password MySQL Anda
   ```

4. **Konfigurasi Email (opsional, untuk notifikasi kelulusan):**
   - Salin `Koneksi Database/mail_config.example.php` menjadi `mail_config.php` dan isi kredensial SMTP-nya.

5. **Akses Aplikasi:**
   - Portal Publik: `http://localhost/WebInformasiSekolah/`
   - Panel Admin: `http://localhost/WebInformasiSekolah/admin/`

---

## 📁 Struktur Proyek

```
index.php, profil.php, berita.php,   Halaman publik utama
pengumuman.php, galeri.php, guru.php,
prestasi.php, ppdb.php, pencarian.php
admin/                                Panel admin: konten, PPDB, seleksi SAW,
                                      laporan & cetak, pengaturan sekolah
models/                               Model data (Berita, PPDB, Guru, SAW, Email, ...)
views/                                Tampilan halaman publik & PPDB
controllers/, process/                Pengolah form dan proses bisnis
Koneksi Database/                     koneksi.php & konfigurasi email
db_website_sma.sql, migrations/       Skema database awal & migrasi lanjutan
css/, js/, fonts/, img/, libs/        Aset frontend
```

---

## 📜 Lisensi & Atribusi

Proyek ini dikembangkan untuk kebutuhan digitalisasi layanan informasi dan penerimaan siswa baru di sekolah. Seluruh kode dilindungi hak cipta pemilik repositori; aset pihak ketiga mengikuti lisensi masing-masing (jQuery, Bootstrap, Font Awesome, Google Fonts; gambar ilustrasi dari Pexels, Pixabay, dan Unsplash).

<div align="center">
  Dibuat dengan ❤️ oleh Irwan Firmanto (<a href="https://github.com/eternalsugarzy">@eternalsugarzy</a>)
</div>
