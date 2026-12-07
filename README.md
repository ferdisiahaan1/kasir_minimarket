# Sistem Kasir Minimarket

Aplikasi kasir minimarket sederhana berbasis PHP dan MySQL. Aplikasi dapat digunakan untuk melihat dan menambahkan barang, mencatat transaksi penjualan, menghitung total dan kembalian, serta mengurangi stok secara otomatis.

## Fitur

- Menampilkan daftar barang, harga, dan stok.
- Menambahkan barang baru.
- Membuat transaksi dengan beberapa barang.
- Memvalidasi pembayaran dan ketersediaan stok.
- Menyimpan transaksi dan detailnya dalam satu transaksi database.
- Mencetak ringkasan transaksi setelah transaksi berhasil.

## Persyaratan

- PHP 7.4 atau lebih baru dengan ekstensi PDO MySQL aktif.
- MySQL atau MariaDB.
- XAMPP (opsional, untuk menjalankan di lingkungan lokal Windows).

## Persiapan database

Buat database bernama `db_minimarket`, lalu jalankan SQL berikut:

```sql
CREATE DATABASE IF NOT EXISTS db_minimarket
    CHARACTER SET utf8mb4
    COLLATE utf8mb4_unicode_ci;

USE db_minimarket;

CREATE TABLE barang (
    id_barang INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    kode_barang VARCHAR(50) NOT NULL UNIQUE,
    nama_barang VARCHAR(150) NOT NULL,
    harga INT UNSIGNED NOT NULL,
    stok INT UNSIGNED NOT NULL DEFAULT 0
) ENGINE=InnoDB;

CREATE TABLE penjualan (
    id_penjualan INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    total BIGINT UNSIGNED NOT NULL,
    bayar BIGINT UNSIGNED NOT NULL,
    kembalian BIGINT UNSIGNED NOT NULL,
    dibuat_pada TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB;

CREATE TABLE detail_penjualan (
    id_detail INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    id_penjualan INT UNSIGNED NOT NULL,
    id_barang INT UNSIGNED NOT NULL,
    jumlah INT UNSIGNED NOT NULL,
    harga INT UNSIGNED NOT NULL,
    subtotal BIGINT UNSIGNED NOT NULL,
    CONSTRAINT fk_detail_penjualan_penjualan
        FOREIGN KEY (id_penjualan) REFERENCES penjualan (id_penjualan),
    CONSTRAINT fk_detail_penjualan_barang
        FOREIGN KEY (id_barang) REFERENCES barang (id_barang)
) ENGINE=InnoDB;
```

Koneksi database dikonfigurasi di `koneksi.php`. Nilai bawaan aplikasi menggunakan host `localhost`, user `root`, tanpa password, dan database `db_minimarket`. Sesuaikan pengaturan tersebut jika konfigurasi MySQL lokal Anda berbeda.

## Menjalankan aplikasi dengan XAMPP

1. Letakkan folder proyek di `C:\xampp\htdocs\kasir_minimarket`.
2. Jalankan Apache dan MySQL dari XAMPP Control Panel.
3. Buat database dan tabel menggunakan SQL di atas, misalnya melalui phpMyAdmin.
4. Buka [http://localhost/kasir_minimarket/](http://localhost/kasir_minimarket/) di browser.
5. Tambahkan barang melalui menu **Tambah Barang**, lalu mulai transaksi melalui menu **Transaksi Kasir**.

## Berkas utama

- `index.php` — daftar barang dan navigasi aplikasi.
- `tambah_barang.php` — formulir untuk menyimpan barang.
- `transaksi.php` — keranjang dan proses transaksi penjualan.
- `koneksi.php` — konfigurasi dan koneksi PDO ke MySQL.
