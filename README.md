# Rumah Laundry — Aplikasi Manajemen Laundry (PHP + MySQL)

Aplikasi web sederhana untuk mengelola operasional laundry: kelola paket layanan, input order, proses pembayaran, dan riwayat transaksi. Dibangun dengan PHP (prosedural) dan MySQL, cocok untuk dijalankan di XAMPP/LAMPP/WAMP.

## Fitur Utama

- Autentikasi admin/karyawan (password hashed dengan `password_hash`).
- Dashboard ringkas: jumlah karyawan, total order, dan jumlah paket.
- Manajemen karyawan (tambah, edit, hapus).
- Manajemen paket:
  - Cuci Komplit (per kilogram)
  - Cuci Kering / Dry Clean (per kilogram)
  - Cuci Satuan (per pcs)
- Input dan daftar order untuk setiap jenis paket.
- Pembayaran/Transaksi: validasi nominal, hitung kembalian, simpan ke riwayat.
- Riwayat transaksi terpisah per jenis layanan + cetak info struk.
- UI ringan tanpa framework, asset statis di `_assets/`.

## Teknologi

- PHP 7.3+ (uji coba dump pada PHP 7.3.33)
- MySQL/MariaDB (uji coba dump pada MariaDB 10.4.22)
- XAMPP/WAMP/LAMPP (direkomendasikan XAMPP)

## Struktur Proyek (ringkas)

- `index.php` — Dashboard utama (proteksi login)
- `login.php` — Halaman login
- `_functions.php` — Koneksi DB, helper URL, dan semua fungsi CRUD/transaksi
- `_header.php` / `_footer.php` — Layout dan navigasi
- `paket/` — CRUD paket (CK/CS/DC)
- `order/` dan `daftar_order/` — Form dan daftar order
- `detail_order/` — Detail dan proses bayar per order
- `riwayat_transaksi/` — Ringkasan dan detail riwayat transaksi (+ cetak)
- `karyawan/` — Kelola data user/master
- `database/laundry_app.sql` — Skema + seed DB
- `_assets/` — CSS, JS, gambar