
<div align="center">

# 🚗 SMART PARKING DIGITAL TWIN

### DEPLOYMENT DIAGRAM

*Sistem Simulasi dan Monitoring Area Parkir Berbasis Web*

![Sprint](https://img.shields.io/badge/SPRINT-2-blue?style=for-the-badge)
![Dokumentasi](https://img.shields.io/badge-DOKUMENTASI-DEPLOYMENT-green?style=for-the-badge)
![Project](https://img.shields.io/badge/PROJECT-SMART_PARKING-purple?style=for-the-badge)

</div>

---

## 📖 1. Gambaran Umum

Deployment Diagram merupakan diagram yang menggambarkan bagaimana komponen suatu sistem ditempatkan dan dijalankan pada perangkat tertentu.

Pada proyek **Smart Parking Digital Twin**, Deployment Diagram menjelaskan hubungan antara perangkat pengguna, web browser, dan komponen aplikasi yang digunakan untuk menjalankan sistem simulasi parkir.

Sistem ini dirancang untuk membantu pengguna memantau kondisi area parkir secara digital, melihat ketersediaan slot, serta mengetahui perubahan status tempat parkir melalui dashboard.

---

## 🖥️ 2. Deployment Diagram

Berikut merupakan rancangan Deployment Diagram dari sistem Smart Parking Digital Twin.

<div align="center">

![Deployment Diagram Smart Parking Digital Twin](<Diagram Deployment.drawio.png>)

**Gambar 1. Deployment Diagram Smart Parking Digital Twin**

</div>

Diagram tersebut memperlihatkan hubungan antara perangkat pengguna, browser, dan komponen aplikasi yang mendukung proses simulasi parkir.

---

## ⚙️ 3. Komponen Sistem

Berikut adalah komponen yang terdapat dalam rancangan Deployment Diagram.

| No. | Komponen | Fungsi |
|:---:|---|---|
| 01 | Perangkat Pengguna | Perangkat untuk mengakses aplikasi. |
| 02 | Web Browser | Menjalankan dan menampilkan aplikasi web. |
| 03 | HTML | Membentuk struktur halaman aplikasi. |
| 04 | CSS | Mengatur tampilan dan tata letak halaman. |
| 05 | JavaScript | Menjalankan fungsi dan simulasi parkir. |
| 06 | LocalStorage | Menyimpan data pada browser apabila diterapkan dalam program. |

---

## 🔄 4. Alur Kerja Sistem

Proses kerja Smart Parking Digital Twin berlangsung melalui tahapan berikut:

**01. Akses Aplikasi**

Pengguna membuka aplikasi Smart Parking Digital Twin melalui perangkat yang digunakan.

**02. Pemrosesan melalui Browser**

Web browser memuat halaman aplikasi agar dapat digunakan oleh pengguna.

**03. Tampilan Antarmuka**

HTML membentuk struktur halaman, sedangkan CSS mengatur tampilan dan tata letak aplikasi.

**04. Proses Simulasi**

JavaScript menjalankan fungsi sistem, seperti simulasi kendaraan masuk, kendaraan keluar, dan perubahan status slot parkir.

**05. Informasi Dashboard**

Hasil simulasi ditampilkan pada dashboard sehingga kondisi area parkir dapat dipantau secara digital.

---

## 👥 5. Aktor dan Hak Akses

Sistem Smart Parking Digital Twin memiliki tiga jenis aktor dengan peran masing-masing.

### 🛠️ Admin / Pengelola Parkir

- Melihat informasi melalui dashboard.
- Memantau kondisi slot parkir.
- Melakukan simulasi kendaraan masuk dan keluar.
- Melihat riwayat perubahan status apabila fitur tersedia.

### 🅿️ Petugas Parkir

- Memantau kondisi area parkir.
- Melihat status ketersediaan slot.
- Melakukan simulasi kendaraan masuk dan keluar.

### 👤 Pengguna Area Parkir

- Melihat dashboard parkir.
- Melihat peta digital yang menampilkan 10 slot parkir.
- Mengetahui jumlah slot yang tersedia dan terisi.

---

## 📌 6. Batasan Implementasi

Smart Parking Digital Twin dirancang sebagai sistem simulasi berbasis web. Oleh karena itu, perubahan status slot parkir dilakukan melalui fitur aplikasi dan bukan berdasarkan pembacaan sensor fisik atau perangkat IoT secara langsung.

Penyimpanan data menggunakan LocalStorage hanya berlaku apabila fitur tersebut benar-benar diterapkan dalam kode program.

---

## 🎯 7. Kesimpulan

Berdasarkan Deployment Diagram yang telah dibuat, Smart Parking Digital Twin dirancang untuk dijalankan melalui perangkat pengguna dengan bantuan web browser dan komponen aplikasi berbasis web.

Diagram ini memberikan gambaran mengenai hubungan antarbagian sistem sehingga proses pengembangan dan implementasi dapat dilakukan secara lebih terarah.

---

<div align="center">

**SMART PARKING DIGITAL TWIN**

*RPL — SPRINT 2 | KELOMPOK 8*

</div>
