# StokRapi - Sistem Manajemen Inventaris Barang

Aplikasi web sederhana untuk mencatat barang, kategori, serta stok masuk/keluar.
Dibuat untuk tugas proyek mata kuliah **Pemrograman Web Dasar** memakai HTML5, CSS3 native, PHP native (PDO), dan MySQL.

## Fitur
- Register, login, logout (`$_SESSION`, `password_hash()` / `password_verify()`)
- CRUD **kategori** dan **barang** (dua tabel berelasi) serta pencatatan **stok masuk/keluar**
- Pencarian (`LIKE`) dan filter berdasarkan kategori, status ketersediaan otomatis (Tersedia / Menipis / Habis)
- Upload foto barang (validasi ekstensi, ukuran maks. 2 MB, dan isi file)
- Keamanan dasar: prepared statements, `htmlspecialchars()`, token CSRF, proteksi halaman dengan session
- Tampilan responsif (Grid, Flexbox, Media Queries) tanpa framework CSS

## Cara instalasi (XAMPP / Laragon)
1. Salin folder proyek ini ke `htdocs` (XAMPP) atau `www` (Laragon), misalnya `htdocs/project-web`.
2. Nyalakan **Apache** dan **MySQL**.
3. Buka phpMyAdmin, pilih tab **Import**, lalu impor file `database.sql`. Database `db_inventaris` akan dibuat otomatis.
4. Jika user/password MySQL Anda bukan `root` tanpa password, ubah di `config/koneksi.php`.
5. Pastikan folder `assets/uploads/` dapat ditulis (di Windows biasanya sudah bisa).
6. Buka alamat proyek yang sesuai dengan lokasi folder:
   - Jika folder berada langsung di `htdocs/project-web`, gunakan `http://localhost:8080/project-web/`.
   - Jika masih di folder proyek saat ini, gunakan `http://localhost:8080/2511102441008_Fawwaz RR_ProyekWeb/project-web/`.
   - Port Apache bisa berbeda jika `httpd.conf` memakai port lain.

## Akun demo
| Username | Password   | Peran |
|----------|------------|-------|
| admin    | admin123   | admin |

Anda juga bisa membuat akun baru lewat halaman Daftar.

## Struktur folder
```
project-web/
├── assets/css/style.css
├── assets/uploads/        # foto barang yang diunggah
├── config/koneksi.php     # koneksi PDO + session
├── includes/              # header, footer, form barang, fungsi bantu
├── auth/                  # login, register, logout
├── pages/                 # dashboard, tambah, edit, hapus, kategori, stok
├── database.sql
└── index.php
```
