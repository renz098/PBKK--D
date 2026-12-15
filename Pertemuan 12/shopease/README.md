# ShopEase
---


| Item | Keterangan |
|---|---|
| Nama | Haenu Narendra R. |
| NRP | 5025221272 |
| Kelas | PBKK D |

---

ShopEase adalah aplikasi toko online sederhana. Pembeli mencari produk, memesan,
membayar lewat transfer, lalu melacak statusnya. Penjual (admin/operator)
memverifikasi pembayaran dan mengirim paket.

| Peran | Yang dilakukan di laporan ini |
|---|---|
| Customer | Lihat katalog, beli, bayar, lacak pesanan |
| Admin | Verifikasi pembayaran, kelola pesanan |
| Operator | Proses pesanan, kirim paket |

---

| Status | Arti bagi pembeli | Dipicu oleh |
|---|---|---|
| `pending_payment` | Pesanan dibuat, menunggu transfer | Checkout |
| `waiting_verification` | Bukti transfer sudah diunggah | Pembeli mengunggah bukti |
| `processing` | Pembayaran diterima, barang disiapkan | Admin menyetujui |
| `shipped` | Paket dikirim, resi bisa dilihat | Operator mengisi resi |
| `completed` | Pesanan selesai | Operator menandai selesai |
| `cancelled` | Pesanan dibatalkan | Admin membatalkan |

## 7. Alur Lengkap Singkat

| No| Aksi | Oleh | Kode |
|---|---|---|---|
| 1 | Lihat katalog / cari / filter | Pembeli | `ProductController::catalog` |
| 2 | Lihat detail produk | Pembeli | `ProductController::detail` |
| 3 | Tambah ke keranjang | Pembeli | `CartController::add` |
| 4 | Checkout | Pembeli | `CheckoutController::process` |
| 5 | Unggah bukti transfer | Pembeli | `OrderController::uploadProof` |
| 6 | Setujui / tolak pembayaran | Admin | `Admin\PaymentController::approve` |
| 7 | Isi kurir + resi | Operator | `Admin\ShipmentController::store` |
| 8 | Tandai selesai | Operator | `Admin\OrderController::updateStatus` |
| 9 | Lihat riwayat & resi | Pembeli | `OrderController::index/detail` |
