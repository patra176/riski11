# Bultang Store — Marketplace Alat-Alat Bulu Tangkis

Aplikasi web marketplace sederhana untuk toko alat bulu tangkis. Dibuat dengan **PHP Native**, **MySQLi**, dan **Bootstrap 5**.

- **Penjual/Admin** → mengelola produk, kategori, dan pesanan.
- **Pembeli** → melihat produk, menambah ke keranjang, dan melakukan pemesanan.

---

## Fitur

| Fitur | Keterangan |
|-------|------------|
| Menampilkan daftar produk | Grid produk + pencarian & filter kategori |
| Menampilkan detail produk | Gambar, harga, deskripsi, stok, produk terkait |
| CRUD produk | Tambah, lihat, ubah, hapus (admin), termasuk upload gambar |
| CRUD kategori | Kelola kategori produk (admin) |
| Keranjang belanja | Tambah item, ubah jumlah, hapus item |
| Transaksi pemesanan | Checkout → simpan `pesanan` + `detail_pesanan` (atomic transaction), kurangi stok, kosongkan keranjang |
| Riwayat pesanan | Pembeli melihat "Pesanan Saya"; admin mengubah status pesanan |
| Autentikasi | Register, login, logout; hak akses admin & pembeli |

---

## Struktur Folder

```
markeples/
├── index.php                 # Daftar produk (halaman utama)
├── produk_detail.php         # Detail produk
├── keranjang.php             # Keranjang belanja
├── keranjang_add.php         # Proses tambah ke keranjang
├── checkout.php              # Form & proses pemesanan
├── pesanan_saya.php          # Riwayat pesanan pembeli
├── pesanan_detail.php        # Detail pesanan + ubah status (admin)
├── config/
│   ├── database.php          # Koneksi MySQLi + BASE_URL
│   └── .htaccess
├── includes/
│   ├── functions.php         # Helper (rupiah, auth, flash, dll)
│   ├── header.php  footer.php
│   └── admin_nav.php
├── auth/
│   ├── login.php  register.php  logout.php
├── admin/
│   ├── index.php             # Dashboard
│   ├── produk.php  produk_form.php  produk_hapus.php
│   ├── kategori.php
│   └── pesanan.php  pesanan_status.php
├── assets/
│   ├── css/style.css
│   └── img/uploads/          # Gambar produk hasil upload
├── database.sql              # Skema + data awal (LOKAL)
├── deploy/
│   ├── database_hosting.sql  # Skema + data awal (HOSTING, tanpa CREATE DATABASE)
│   └── PANDUAN_DEPLOY.md     # Panduan upload ke InfinityFree
└── docs/
    ├── perancangan.md        # Dokumen analisis & perancangan (ERD, alur, mockup)
    └── mockups/              # Gambar mockup UI
```

---

## Menjalankan di Lokal (XAMPP)

1. **Copy folder** `markeples` ke `C:\xampp\htdocs\`.
2. Nyalakan **Apache** dan **MySQL** dari XAMPP Control Panel.
3. Buka **phpMyAdmin** → `http://localhost/phpmyadmin`.
4. Import database: menu **Import** → pilih file `database.sql` → **Go**.
   (File ini otomatis membuat database `db_marketplace_bultang`, tabel, dan data contoh.)
5. Cek `config/database.php`. Untuk XAMPP nilai default sudah benar:
   ```php
   define('DB_HOST', '127.0.0.1');
   define('DB_USER', 'root');
   define('DB_PASS', '');
   define('DB_NAME', 'db_marketplace_bultang');
   ```
6. Buka browser: `http://localhost/markeples/`.

### Akun Demo

| Peran | Email | Password |
|-------|--------------------|-------------|
| Admin | admin@bultang.com | admin123 |
| Pembeli | pembeli@bultang.com | pembeli123 |

> **Ganti password admin** sebelum publikasi ke hosting.

---

## Deployment ke Hosting Gratis InfinityFree

Ringkasan (detail lengkap ada di [deploy/PANDUAN_DEPLOY.md](deploy/PANDUAN_DEPLOY.md)):

1. Daftar akun di **https://infinityfree.com**.
2. Buat **Hosting Account** → pilih subdomain gratis (mis. `bultangstore.rf.gd`).
3. Masuk **Control Panel (VistaPanel)** → **MySQL Databases** → **Create Database**.
   Catat: **MySQL Host**, **Database Name**, **Username**, **Password**.
4. Buka **phpMyAdmin** → pilih database tadi → **Import** → pilih
   `deploy/database_hosting.sql` → **Go**.
5. Edit `config/database.php` sesuai kredensial hosting:
   ```php
   define('DB_HOST', 'sqlXXX.infinityfree.com');
   define('DB_USER', 'if0_XXXXXXXX');
   define('DB_PASS', 'password_akun_anda');
   define('DB_NAME', 'if0_XXXXXXXX_bultang');
   ```
6. Upload **semua file** ke folder `htdocs` melalui **Online File Manager**
   atau **FTP (FileZilla)**. Pastikan `index.php` berada langsung di dalam `htdocs`.
7. Pastikan folder `assets/img/uploads` ada dan dapat ditulis (permission `755`).
8. Akses `http://namasubdomain-anda.rf.gd` (tunggu propagasi DNS beberapa menit).

---

## Catatan Teknis

- **Keamanan SQL**: seluruh query yang melibatkan input pengguna menggunakan
  *prepared statement* (MySQLi) untuk mencegah SQL Injection.
- **Keamanan output**: semua data ditampilkan melalui `htmlspecialchars()` (helper `e()`).
- **Password**: disimpan sebagai hash `password_hash()` (bcrypt), diverifikasi `password_verify()`.
- **Transaksi**: proses checkout memakai `begin_transaction()` / `commit()` / `rollback()`
  agar penyimpanan pesanan, detail, dan pengurangan stok konsisten.
- **BASE_URL** dideteksi otomatis sehingga link tetap benar baik di lokal
  (`/markeples/`) maupun di hosting (root domain).
