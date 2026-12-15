# ShopEase
---

Nama : Haenu Narendra Ramadhani
NRP  : 5025231272


---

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


| Layer | Berkas | Tugas |
|---|---|---|
| Routes | `app/Config/Routes.php` | Memetakan URL ke controller, menempelkan filter per peran, memberi nama route |
| Filter | `app/Filters/AuthFilter.php`, `app/Config/Filters.php` | Memeriksa login dan peran sebelum controller dijalankan |
| Controller | `app/Controllers/ProductController.php` | Membaca input, memanggil model, memilih view, mengirim data |
| Model | `app/Models/ProductModel.php` | Menyusun query, pagination, dan aturan data |
| View | `app/Views/frontend/catalog.php` | Menampilkan data, tanpa logika bisnis |

---


