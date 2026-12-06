
<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=800&size=27&duration=3000&pause=900&color=22D3EE&center=true&vCenter=true&width=750&lines=SMART+PARKING+DIGITAL+TWIN;INTELLIGENT+PARKING+MONITORING;DIGITAL+PARKING+MANAGEMENT" />

### PARKING OPERATIONS HUB

**Sistem Monitoring dan Simulasi Area Parkir Berbasis Digital Twin**

<img src="https://img.shields.io/badge/PROJECT-SMART%20PARKING-0E7490?style=for-the-badge&logo=probot&logoColor=white"/>
<img src="https://img.shields.io/badge/TEAM-KELOMPOK%208-1D4ED8?style=for-the-badge"/>
<img src="https://img.shields.io/badge/STATUS-DEVELOPMENT-7C3AED?style=for-the-badge"/>

</div>

---

<div align="center">

## ◈ PROJECT OVERVIEW

**Menghadirkan pengelolaan parkir yang lebih terstruktur melalui representasi area parkir secara digital.**

</div>

### 01 — Identitas Proyek

| Informasi | Keterangan |
|:---|:---|
| Nama Proyek | Smart Parking Digital Twin |
| Judul | Sistem Monitoring dan Simulasi Area Parkir Berbasis Digital Twin |
| Kategori | Sistem Informasi dan Simulasi |
| Platform | Website |
| Kelompok | Kelompok 8 |
| Mata Kuliah | Rekayasa Perangkat Lunak |
| Status | Pengembangan Prototype |

### 02 — Latar Belakang

Area parkir merupakan salah satu fasilitas yang membutuhkan pengelolaan secara teratur. Dalam kondisi tertentu, pengguna dapat mengalami kesulitan mengetahui ketersediaan tempat parkir, sedangkan pengelola perlu memantau kondisi setiap slot secara lebih mudah.

Berdasarkan permasalahan tersebut, dikembangkan **Smart Parking Digital Twin**, yaitu sistem berbasis website yang merepresentasikan kondisi area parkir ke dalam bentuk digital. Sistem ini memungkinkan pengelola melihat kondisi slot, memantau tingkat keterisian, serta melakukan simulasi aktivitas kendaraan masuk dan keluar.

Melalui konsep Digital Twin, kondisi area parkir dapat digambarkan secara visual sehingga proses monitoring dan pengelolaan menjadi lebih terstruktur.

### 03 — Deskripsi Proyek

Smart Parking Digital Twin merupakan prototype sistem pengelolaan parkir berbasis website yang menggabungkan dashboard monitoring, peta digital interaktif, dan simulasi aktivitas kendaraan.

Sistem memiliki 10 slot parkir yang dibagi menjadi dua zona, yaitu Zona A (P01–P05) dan Zona B (P06–P10). Setiap slot memiliki status yang dapat ditampilkan sebagai tersedia, terisi, atau tidak aktif.

Pengelola dapat melakukan simulasi kendaraan masuk dan keluar, melihat informasi kendaraan, mencari slot berdasarkan nomor slot atau plat kendaraan, serta memantau riwayat aktivitas parkir.

### 04 — Permasalahan yang Diidentifikasi

Beberapa permasalahan yang menjadi dasar pengembangan sistem ini adalah:

- Informasi ketersediaan tempat parkir sulit dipantau apabila hanya mengandalkan pengamatan langsung.
- Pengelola membutuhkan tampilan yang dapat memperlihatkan kondisi seluruh slot dalam satu halaman.
- Perubahan status parkir perlu dicatat agar aktivitas kendaraan dapat ditelusuri.
- Pengelolaan slot yang tidak aktif membutuhkan pengaturan tersendiri.
- Simulasi kendaraan masuk dan keluar diperlukan untuk menggambarkan perubahan kondisi area parkir.

### 05 — Tujuan Pengembangan

Pengembangan Smart Parking Digital Twin memiliki beberapa tujuan:

1. Membuat representasi digital area parkir dengan 10 slot yang terbagi menjadi dua zona.
2. Menyediakan dashboard untuk memantau ketersediaan dan keterisian tempat parkir.
3. Mempermudah pengelola melihat kondisi setiap slot melalui peta digital interaktif.
4. Menyediakan simulasi kendaraan masuk dan keluar.
5. Menyediakan informasi dan riwayat aktivitas parkir.
6. Mengembangkan prototype pengelolaan parkir yang terstruktur dan mudah digunakan.

### 06 — Fitur Utama Sistem

<div align="center">

**SYSTEM FEATURE ARCHITECTURE**

</div>

| No. | Fitur | Fungsi |
|:--:|:---|:---|
| 01 | Dashboard Monitoring | Menampilkan total slot, slot tersedia, slot terisi, dan persentase okupansi. |
| 02 | Peta Parkir Digital | Menampilkan representasi visual 10 slot parkir dalam Zona A dan Zona B. |
| 03 | Pencarian Slot | Mencari tempat parkir berdasarkan kode slot atau plat kendaraan. |
| 04 | Filter Status | Menampilkan slot berdasarkan kondisi tersedia, terisi, tidak aktif, atau semua slot. |
| 05 | Rekomendasi Slot | Menyediakan fitur rekomendasi tempat parkir. |
| 06 | Simulasi Kendaraan Masuk | Memilih slot tersedia, jenis kendaraan, dan ID atau plat kendaraan. |
| 07 | Simulasi Kendaraan Keluar | Memproses simulasi kendaraan yang meninggalkan slot parkir. |
| 08 | Pengelolaan Status Slot | Mengatur kondisi slot parkir, termasuk status tidak aktif. |
| 09 | Riwayat Aktivitas | Menampilkan catatan aktivitas parkir. |
| 10 | Reservasi Slot | Menyediakan bagian cek dan pesan slot untuk pengguna. |
| 11 | Preset Maintenance | Menyediakan bagian skenario kondisi dan pemeliharaan. |
| 12 | LocalStorage Sync | Mendukung penyimpanan data simulasi pada browser. |

### 07 — Gambaran Area Parkir

Sistem menggunakan dua zona utama dengan total 10 slot parkir.

<div align="center">

| ZONA A — FRONT BAY | ZONA B |
|:---:|:---:|
| P01 · P02 · P03 · P04 · P05 | P06 · P07 · P08 · P09 · P10 |
| 5 Slot | 5 Slot |

</div>

Setiap slot memiliki identitas tersendiri sehingga pengelola dapat membedakan posisi dan kondisi tempat parkir. Status slot ditampilkan secara visual untuk mempermudah proses monitoring.

### 08 — Alur Kerja Sistem

```mermaid
flowchart TD
    A([Mulai]) --> B[Pengelola Membuka Website]
    B --> C[Dashboard Monitoring]
    C --> D[Peta Digital 10 Slot]
    D --> E{Pilih Aktivitas}
    E -->|Kendaraan Masuk| F[Pilih Slot Tersedia]
    F --> G[Input Jenis dan ID Kendaraan]
    G --> H[Proses Simulasi Masuk]
    E -->|Kendaraan Keluar| I[Pilih Slot Terisi]
    I --> J[Proses Simulasi Keluar]
    E -->|Monitoring| K[Lihat Status Slot]
    H --> L[Perbarui Data dan Riwayat]
    J --> L
    K --> M[Dashboard Diperbarui]
    L --> M
    M --> N[(LocalStorage)]
    N --> O([Selesai])
```

### 09 — Teknologi Pengembangan

Teknologi yang digunakan dalam pengembangan prototype disesuaikan dengan implementasi website.

| Teknologi | Kegunaan |
|:---|:---|
| HTML | Menyusun struktur halaman website. |
| CSS | Mengatur desain, warna, tata letak, dan responsivitas. |
| JavaScript | Mengatur interaksi dan proses simulasi sistem. |
| LocalStorage | Menyimpan data simulasi pada browser. |
| GitHub | Menyimpan dan mengelola source code serta dokumentasi proyek. |
| GitHub Pages | Menampilkan website proyek secara online. |

### 10 — Pengguna Sistem

**Admin / Pengelola**

Memiliki akses untuk memantau dashboard, melihat peta digital, melakukan simulasi kendaraan masuk dan keluar, mengatur status slot, serta melihat riwayat aktivitas.

**Pengguna Parkir**

Memiliki bagian sistem untuk melakukan pengecekan dan pemesanan slot parkir sesuai fitur reservasi yang dikembangkan.

### 11 — Hasil yang Diharapkan

Hasil akhir dari pengembangan proyek ini adalah sebuah prototype website Smart Parking Digital Twin yang mampu menggambarkan kondisi area parkir secara digital, menyediakan informasi ketersediaan slot, serta mendukung simulasi aktivitas kendaraan.

Sistem diharapkan dapat menjadi gambaran awal penerapan teknologi Digital Twin dalam pengelolaan area parkir.

---

<div align="center">

### SMART PARKING DIGITAL TWIN

**PARKING OPERATIONS HUB — KELOMPOK 8**

<sub>Innovating Parking Management Through Digital Simulation</sub>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B132B,50:155E75,100:2563EB&height=100&section=footer"/>

</div>
