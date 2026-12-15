## Pertemuan 9 - Latihan Code Igniter 1 & 2

Nama : Haenu Narendra Ramadhani
NRP  : 5025231272

Di latihan ini saya memakai CodeIgniter 4 versi 4.7.6 untuk mengerjakan tiga aplikasi sekaligus: KosKu (manajemen rumah kos), SIAKAD (sistem informasi akademik), dan ThriftIn (toko thrift online). Alasannya karena CodeIgniter 4 masih memakai pola MVC yang sama seperti materi kuliah, tetapi sudah memakai Composer, namespace, dan migration bawaan, jadi tidak perlu menyusun struktur folder dari nol seperti di CI3. Ketiga aplikasi berjalan bersamaan di localhost dengan port berbeda (8081, 8082, 8083) dan database terpisah, sehingga bisa dibandingkan tanpa saling mengganggu.

Sebagian besar materi Latihan 1 ditulis untuk CodeIgniter 3, jadi ada beberapa penyesuaian yang saya lakukan: $this->load->model() diganti pemanggilan model dengan namespace, $this->load->view() diganti helper view(), aturan validasi dipindah ke properti model, dan routes.php memakai closure/grup dengan filter. Semua perbedaan yang saya temui saya catat di bagian penutup.
