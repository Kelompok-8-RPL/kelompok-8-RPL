
<div align="center">

# 🚗 SMART PARKING DIGITAL TWIN

### UI/UX DESIGN & RENCANA MOCKUP

*Sistem Simulasi dan Monitoring Area Parkir Berbasis Web*

![Sprint](https://img.shields.io/badge/SPRINT-2-blue?style=for-the-badge)
![Design](https://img.shields.io/badge/DESIGN-UI%2FUX-purple?style=for-the-badge)
![Project](https://img.shields.io/badge/PROJECT-SMART_PARKING-green?style=for-the-badge)

</div>

---

## 📖 1. Gambaran Umum

Rencana Mockup merupakan rancangan awal tampilan antarmuka dari sistem Smart Parking Digital Twin. Mockup dibuat untuk memberikan gambaran mengenai bentuk halaman, tata letak menu, informasi, dan fitur yang akan digunakan oleh pengguna.

Sistem ini dirancang dengan tampilan dashboard modern yang memudahkan pengguna dalam memantau kondisi area parkir secara digital.

Melalui rancangan ini, pengguna dapat melihat ketersediaan tempat parkir, memantau perubahan status slot, serta melakukan simulasi kendaraan masuk dan keluar.

## 🎯 2. Tujuan Pembuatan Mockup

Pembuatan mockup bertujuan untuk:

- Memberikan gambaran visual sebelum proses pengembangan aplikasi.
- Mempermudah pengguna memahami navigasi sistem.
- Menentukan tata letak setiap fitur pada halaman aplikasi.
- Membuat tampilan yang sederhana, modern, dan mudah digunakan.
- Menyesuaikan desain antarmuka dengan kebutuhan setiap aktor.

---

## 🎨 3. Konsep Desain Antarmuka

Smart Parking Digital Twin menggunakan konsep desain **Modern Digital Dashboard** dengan tampilan yang bersih dan informatif.

| Elemen | Rancangan |
|---|---|
| Tema | Modern Digital Dashboard |
| Warna Utama | Biru, putih, dan navy |
| Warna Status Tersedia | Hijau |
| Warna Status Terisi | Merah |
| Warna Status Tidak Aktif | Abu-abu |
| Tata Letak | Sidebar dan Dashboard |
| Navigasi | Menu samping |
| Tampilan | Responsif dan mudah digunakan |

### ✨ Karakteristik Desain

1. **Modern:** menggunakan tampilan dashboard yang mengikuti konsep aplikasi digital.
2. **Informatif:** informasi jumlah slot tersedia dan terisi ditampilkan secara jelas.
3. **Sederhana:** menu disusun agar mudah dipahami pengguna.
4. **Interaktif:** menyediakan simulasi perubahan status slot parkir.
5. **Konsisten:** penggunaan warna, ikon, dan komponen dibuat seragam.

---

## 🖥️ 4. Rancangan Halaman Dashboard

Dashboard merupakan halaman utama yang menampilkan ringkasan kondisi area parkir.

### Komponen Dashboard

| Komponen | Keterangan |
|---|---|
| Sidebar | Berisi navigasi menu aplikasi. |
| Header | Menampilkan nama sistem dan informasi pengguna. |
| Total Slot | Menampilkan jumlah keseluruhan tempat parkir. |
| Slot Tersedia | Menampilkan jumlah tempat parkir yang kosong. |
| Slot Terisi | Menampilkan jumlah tempat parkir yang digunakan. |
| Peta Parkir | Menampilkan visualisasi 10 slot parkir. |
| Aktivitas Parkir | Menampilkan informasi perubahan status jika fitur riwayat tersedia. |

### Gambaran Tata Letak Dashboard

```text
+------------------------------------------------------+
| SMART PARKING DIGITAL TWIN          ADMIN / PETUGAS  |
+----------------+-------------------------------------+
|                |                                     |
|  DASHBOARD     |       RINGKASAN KONDISI PARKIR      |
|                |                                     |
|  Menu Utama    |  +----------+ +--------+ +--------+ |
|                |  | TOTAL    | | KOSONG | | TERISI | |
|  Dashboard     |  | 10 SLOT  | |   6    | |   4    | |
|  Peta Parkir   |  +----------+ +--------+ +--------+ |
|  Simulasi      |                                     |
|  Riwayat       |          PETA AREA PARKIR           |
|                |                                     |
|                |  [P01] [P02] [P03] [P04] [P05]      |
|                |  [P06] [P07] [P08] [P09] [P10]      |
|                |                                     |
|                |        INFORMASI AKTIVITAS          |
|                |                                     |
+----------------+-------------------------------------+
```

*Gambaran ini merupakan rancangan tata letak, bukan hasil akhir aplikasi.*

---

## 🅿️ 5. Rancangan Peta Digital Parkir

Peta digital merupakan salah satu fitur utama dalam Smart Parking Digital Twin.

Sistem dirancang menampilkan 10 slot parkir yang masing-masing memiliki kode dan status tersendiri.

### Pembagian Status Slot

| Warna | Status | Keterangan |
|---|---|---|
| 🟢 Hijau | Tersedia | Slot dapat digunakan. |
| 🔴 Merah | Terisi | Slot sedang digunakan kendaraan. |
| ⚪ Abu-abu | Tidak Aktif | Slot tidak dapat digunakan sementara jika status ini diterapkan. |

### Contoh Tampilan Slot Parkir

```text
             PETA DIGITAL PARKIR

       +--------+  +--------+  +--------+
       |  P01   |  |  P02   |  |  P03   |
       | KOSONG |  | TERISI |  | KOSONG |
       +--------+  +--------+  +--------+

       +--------+  +--------+  +--------+
       |  P04   |  |  P05   |  |  P06   |
       | TERISI |  | KOSONG |  | TERISI |
       +--------+  +--------+  +--------+

       +--------+  +--------+  +--------+
       |  P07   |  |  P08   |  |  P09   |
       | KOSONG |  | TERISI |  | KOSONG |
       +--------+  +--------+  +--------+

                  +--------+
                  |  P10   |
                  | KOSONG |
                  +--------+
```

*Status pada contoh hanya ilustrasi. Status sebenarnya mengikuti data simulasi aplikasi.*

---

## 🚘 6. Rancangan Fitur Simulasi Parkir

Halaman simulasi dirancang untuk membantu admin dan petugas melakukan simulasi aktivitas kendaraan.

### A. Simulasi Kendaraan Masuk

- Memilih slot parkir yang masih tersedia.
- Mengubah status slot menjadi terisi.
- Memperbarui informasi jumlah slot pada dashboard.

### B. Simulasi Kendaraan Keluar

- Memilih slot parkir yang sedang terisi.
- Mengubah status slot menjadi tersedia.
- Memperbarui informasi jumlah slot pada dashboard.

### C. Informasi Perubahan Status

- Menampilkan perubahan kondisi slot.
- Memberikan informasi aktivitas simulasi.
- Menyediakan riwayat perubahan apabila fitur tersebut diimplementasikan.

---

## 👥 7. Rancangan Tampilan Berdasarkan Aktor

Mockup dirancang dengan memperhatikan kebutuhan tiga jenis pengguna.

| Aktor | Tampilan dan Fitur |
|---|---|
| Admin / Pengelola Parkir | Dashboard, peta parkir, simulasi kendaraan, dan riwayat perubahan. |
| Petugas Parkir | Dashboard, pemantauan slot, dan simulasi kendaraan masuk atau keluar. |
| Pengguna Area Parkir | Dashboard, peta digital, dan informasi slot tersedia serta terisi. |

---

## 📱 8. Rancangan Responsivitas

Antarmuka direncanakan dapat menyesuaikan ukuran layar perangkat.

- **Desktop:** sidebar dan dashboard ditampilkan berdampingan.
- **Tablet:** ukuran komponen menyesuaikan lebar layar.
- **Smartphone:** navigasi dan kartu informasi disusun secara vertikal agar mudah dibaca.

---

## 🛠️ 9. Rencana Implementasi Mockup

Setelah rancangan tampilan disepakati, tahap berikutnya adalah mengimplementasikan desain ke dalam aplikasi.

| Tahapan | Kegiatan |
|---|---|
| 1 | Menentukan struktur halaman aplikasi. |
| 2 | Membuat tampilan dashboard menggunakan HTML. |
| 3 | Mengatur desain antarmuka menggunakan CSS. |
| 4 | Menambahkan fungsi simulasi menggunakan JavaScript. |
| 5 | Menghubungkan perubahan status slot dengan tampilan dashboard. |
| 6 | Melakukan pengujian tampilan dan fungsi aplikasi. |

---

## 🎯 10. Kesimpulan

Rencana Mockup Smart Parking Digital Twin dibuat sebagai pedoman visual sebelum aplikasi dikembangkan. Rancangan ini mencakup dashboard utama, peta digital 10 slot parkir, informasi ketersediaan tempat parkir, serta fitur simulasi kendaraan masuk dan keluar.

Dengan adanya mockup, proses pengembangan diharapkan menjadi lebih terarah karena struktur halaman, navigasi, dan fitur utama sudah direncanakan sejak awal.

---

<div align="center">

**SMART PARKING DIGITAL TWIN**

*UI/UX Design — Sprint 2*

**KELOMPOK 8 | REKAYASA PERANGKAT LUNAK**

</div>
