# Smart Fashion Inventory



### Sistem Manajemen Inventaris Pakaian Berbasis Internet of Things (IoT)



**Kelompok 6 — Tugas Besar Internet of Things**



---



## 1. Tentang Proyek



**Smart Fashion Inventory** merupakan sistem manajemen inventaris pakaian yang memanfaatkan teknologi Internet of Things (IoT) untuk membantu proses pengelolaan, pemantauan, dan pencatatan stok pakaian.



Proyek ini dikembangkan untuk mengintegrasikan perangkat keras IoT dengan aplikasi berbasis web sehingga proses pengelolaan inventaris dapat dilakukan secara lebih terstruktur dan efisien.



Sistem dirancang untuk membantu pengguna mengetahui informasi produk, jumlah stok yang tersedia, lokasi penyimpanan barang, serta aktivitas barang keluar melalui satu sistem terintegrasi.



## 2. Latar Belakang



Pengelolaan inventaris pakaian membutuhkan pencatatan yang teratur agar informasi mengenai jumlah dan lokasi barang dapat diketahui dengan mudah.



Proses pencatatan secara manual berpotensi menimbulkan kesalahan dalam pengelolaan data, keterlambatan pembaruan stok, serta kesulitan dalam mengetahui lokasi penyimpanan barang.



Oleh karena itu, Smart Fashion Inventory dikembangkan dengan memanfaatkan teknologi IoT dan aplikasi web untuk mendukung proses pengelolaan inventaris secara digital.



## 3. Tujuan Proyek



- Mengembangkan sistem inventaris pakaian berbasis IoT.

- Membantu pengelolaan data produk pakaian secara digital.

- Mempermudah pemantauan jumlah stok barang.

- Membantu identifikasi produk menggunakan QR Code.

- Mendukung pemantauan lokasi penyimpanan barang.

- Mempermudah pencatatan transaksi barang keluar.

- Mengintegrasikan perangkat IoT dengan aplikasi web.



## 4. Fitur Utama



### A. Manajemen Produk



- Menampilkan informasi produk pakaian.

- Menyimpan identitas dan kategori produk.

- Menampilkan SKU produk.

- Menampilkan informasi stok yang tersedia.



### B. Pemantauan Inventaris



- Memantau jumlah stok produk.

- Menampilkan status ketersediaan barang.

- Menampilkan informasi lokasi rak terakhir.

- Mendukung pengelolaan kapasitas penyimpanan rak.



### C. Identifikasi QR Code



- Menyediakan QR Code untuk identifikasi produk.

- Menghubungkan identitas produk dengan informasi detail produk.

- Mempermudah akses informasi produk melalui QR Code.



### D. Transaksi Barang Keluar



- Mencatat transaksi barang keluar.

- Memilih produk yang akan dikeluarkan.

- Mengatur jumlah barang yang keluar.

- Mencatat tanggal transaksi.

- Menambahkan keterangan transaksi.

- Mengelola data transaksi melalui fitur edit dan hapus.



### E. Integrasi Internet of Things



- Menggunakan ESP32 sebagai perangkat mikrokontroler.

- Mendukung penggunaan sensor untuk proses pendeteksian barang.

- Mengintegrasikan perangkat keras dengan sistem inventaris.



## 5. Teknologi yang Digunakan



| Teknologi | Kegunaan |

|---|---|

| Laravel | Pengembangan aplikasi web |

| PHP | Bahasa pemrograman backend |

| MySQL | Pengelolaan basis data |

| Tailwind CSS | Styling antarmuka web |

| JavaScript | Interaksi pada halaman web |

| ESP32 | Mikrokontroler perangkat IoT |

| QR Code | Identifikasi produk |

| Internet of Things | Integrasi perangkat dan sistem |



## 6. Perangkat Keras



- **ESP32 DevKit V1** — Mikrokontroler utama.

- **Sensor Infrared (IR)** — Mendukung pendeteksian objek.

- **Rotary Encoder** — Mendukung pembacaan pergerakan mekanis.

- **LED Indicator** — Memberikan indikator kondisi sistem.

- **Rak penyimpanan** — Media penyimpanan produk pakaian.



## 7. Struktur Repository



Repository ini memiliki dua direktori utama:



```text

kelompok6_web-smart-fashion-inventory/

├── backend/

│   └── Sistem backend

├── frontend/

│   └── Aplikasi frontend

└── README.md

```



## 8. Gambaran Alur Sistem



1\. Produk pakaian didaftarkan ke dalam sistem inventaris.

2\. Setiap produk memiliki identitas berupa SKU dan QR Code.

3\. Perangkat IoT mendukung proses pendeteksian dan pemantauan barang.

4\. Informasi produk dan stok dikelola melalui aplikasi web.

5\. Lokasi penyimpanan produk dapat ditampilkan pada halaman detail produk.

6\. Transaksi barang keluar dicatat melalui aplikasi.

7\. Informasi inventaris diperbarui sesuai aktivitas pengelolaan barang.



## 9. Instalasi dan Penggunaan



Persiapan umum untuk pengembangan proyek:



- PHP dan Composer.

- MySQL atau MariaDB.

- Node.js dan NPM apabila diperlukan oleh frontend.

- Web server seperti Apache atau Nginx.

- Perangkat ESP32 untuk pengembangan bagian IoT.



Konfigurasi aplikasi mengikuti kebutuhan masing-masing direktori `backend/` dan `frontend/`.



Pastikan konfigurasi lingkungan dan basis data sudah disesuaikan sebelum menjalankan aplikasi.



## 10. Pengembangan Proyek



Proyek ini dikembangkan secara berkelompok dengan pembagian tanggung jawab pada beberapa bagian, meliputi:



- Pengembangan backend.

- Pengembangan frontend.

- Pengembangan dan integrasi perangkat IoT.

- Pengelolaan basis data.

- Pengujian dan integrasi sistem.



## 11. Tim Pengembang



**Kelompok 6**



Tugas Besar Mata Kuliah Internet of Things (IoT).



## 12. Status Proyek



Smart Fashion Inventory merupakan proyek pengembangan sistem inventaris pakaian berbasis Internet of Things yang dikerjakan sebagai bagian dari tugas besar perkuliahan.



---



**Smart Fashion Inventory — Kelompok 6**



Sistem Inventaris Pakaian Berbasis Internet of Things



