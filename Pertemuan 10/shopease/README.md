# ShopEase
---

## 1. Identitas Proyek

| Item | Keterangan |
|---|---|
| Nama | **Haenu Narendra Ramadhani** |
| NRP | **5025231272** |
| Kelas | **PBKK D** |
| Framework | CodeIgniter 4.7.6 (PHP 8.4) |
| Database | MySQL |


---

## 2. Sekilas ShopEase

ShopEase adalah aplikasi toko online sederhana. Pembeli membuka katalog, mencari
produk, memasukkan barang ke keranjang, lalu checkout. Setelah pesanan dibuat,
pembeli mentransfer dan mengunggah bukti pembayaran. Admin memeriksa bukti
tersebut, operator menyiapkan barang dan mengisi nomor resi, dan pembeli memantau
status pesanan sampai selesai.

Ada tiga peran dengan hak akses berbeda:

| Peran | Yang dapat dilakukan |
|---|---|
| Customer | Registrasi, login, melihat katalog, mengelola keranjang, checkout, unggah bukti pembayaran, melihat riwayat pesanan |
| Admin | Mengelola kategori, produk, pesanan, verifikasi pembayaran, dan laporan penjualan |
| Operator | Melihat dan memproses pesanan, mengisi data pengiriman |

---



---

## 4. Penjelasan

| Layer | Berkas | Tugas |
|---|---|---|
| Routes | `app/Config/Routes.php` | Memetakan URL ke controller, menempelkan filter per peran, memberi nama route |
| Filter | `app/Filters/AuthFilter.php`, `app/Config/Filters.php` | Memeriksa login dan peran sebelum controller dijalankan |
| Controller | `app/Controllers/ProductController.php` | Membaca input, memanggil model, memilih view, mengirim data |
| Model | `app/Models/ProductModel.php` | Menyusun query, pagination, dan aturan data |
| View | `app/Views/frontend/catalog.php` | Menampilkan data, tanpa logika bisnis |

---

## 5. Struktur Project

```text
shopease/
├── app/
│   ├── Config/
│   │   ├── Routes.php        map route seluruh URL
│   │   ├── Filters.php       filter + CSRF global
│   │   └── Pager.php         template pagination Bootstrap
│   ├── Controllers/
│   │   ├── HomeController.php         beranda, about, contact
│   │   ├── AuthController.php         login, register, logout
│   │   ├── ProductController.php      katalog + detail
│   │   ├── CartController.php         keranjang
│   │   ├── CheckoutController.php     checkout + transaksi
│   │   ├── OrderController.php        riwayat, detail, unggah bukti
│   │   └── Admin/                     tujuh controller area admin
│   ├── Filters/
│   │   ├── AuthFilter.php    login + peran, 403 bila ditolak
│   │   └── GuestFilter.php   halaman login hanya untuk tamu
│   ├── Models/               sepuluh model, satu tabel per model
│   ├── Views/
│   │   ├── layouts/          main.php (publik), admin.php (sidebar)
│   │   ├── partials/         navbar, flash, footer, product_card, pager
│   │   ├── frontend/         home, about, contact, catalog, detail
│   │   ├── auth/             login, register
│   │   ├── cart/, checkout/, orders/
│   │   ├── admin/            dashboard, categories, products, orders, payments, reports
│   │   └── errors/html/      error_403.php, error_404.php
│   ├── Helpers/shopease_helper.php   rupiah, label status, badge, URL gambar
│   └── Database/{Migrations,Seeds}
├── database/db_shopease.sql   hasil ekspor database
├── public/
    ├── assets/               bootstrap, chart.js, app.css (lokal)
    └── uploads/products/     gambar produk

