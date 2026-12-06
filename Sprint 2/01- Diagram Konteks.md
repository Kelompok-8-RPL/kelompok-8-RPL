
---

<div align="center">

# ◈ SYSTEM OVERVIEW
### Memahami Interaksi dalam Smart Parking Digital Twin

<img src="https://img.shields.io/badge/SYSTEM-PARKING%20MONITORING-0891B2?style=for-the-badge"/>
<img src="https://img.shields.io/badge/ACTORS-03-2563EB?style=for-the-badge"/>
<img src="https://img.shields.io/badge/STATUS-SYSTEM%20DESIGN-7C3AED?style=for-the-badge"/>

</div>

## 02. Gambaran Umum Sistem

Smart Parking Digital Twin merupakan sistem berbasis website yang dirancang untuk membantu pemantauan dan simulasi kondisi area parkir secara digital.

Melalui sistem ini, kondisi tempat parkir dapat ditampilkan dalam bentuk peta digital sehingga pengguna dapat mengetahui slot yang tersedia maupun yang sedang terisi. Sistem juga menyediakan fitur simulasi kendaraan masuk dan keluar untuk membantu pengelolaan perubahan status tempat parkir.

Secara keseluruhan, interaksi sistem dibagi menjadi tiga pihak utama yang memiliki fungsi berbeda.

## 03. Entitas yang Berinteraksi

<details open>
<summary><b>01 — ADMIN / PENGELOLA PARKIR</b></summary>

<img src="https://img.shields.io/badge/ROLE-SYSTEM%20MANAGEMENT-2563EB?style=flat-square"/>

Admin atau Pengelola Parkir memiliki peran dalam mengatur dan memantau kondisi area parkir melalui sistem. Admin dapat melakukan pengaturan status slot serta melihat informasi yang ditampilkan pada dashboard monitoring.

**Tanggung jawab utama:**
- Mengatur status tempat parkir.
- Mengelola kondisi area parkir.
- Memantau jumlah slot kosong dan terisi.
- Melihat informasi serta riwayat aktivitas parkir.

</details>

<details open>
<summary><b>02 — PETUGAS PARKIR</b></summary>

<img src="https://img.shields.io/badge/ROLE-PARKING%20OPERATIONS-0891B2?style=flat-square"/>

Petugas Parkir berperan dalam menjalankan simulasi aktivitas kendaraan pada area parkir. Melalui sistem, petugas dapat menggambarkan proses kendaraan masuk dan keluar sehingga perubahan kondisi slot dapat dipantau secara digital.

**Tanggung jawab utama:**
- Menjalankan simulasi kendaraan masuk.
- Menjalankan simulasi kendaraan keluar.
- Memantau perubahan status slot.
- Melihat hasil simulasi aktivitas parkir.

</details>

<details open>
<summary><b>03 — PENGGUNA AREA PARKIR</b></summary>

<img src="https://img.shields.io/badge/ROLE-PARKING%20USER-7C3AED?style=flat-square"/>

Pengguna Area Parkir merupakan pihak yang memanfaatkan sistem untuk memperoleh informasi mengenai kondisi tempat parkir. Melalui website, pengguna dapat melihat denah area parkir dan mengetahui ketersediaan slot sebelum memilih tempat parkir.

**Tanggung jawab utama:**
- Meminta informasi ketersediaan tempat parkir.
- Melakukan pencarian slot parkir.
- Melihat denah digital area parkir.
- Melihat rekomendasi slot yang tersedia.

</details>

## 04. Mekanisme Pertukaran Data

Pertukaran data terjadi ketika setiap entitas memberikan input kepada sistem dan menerima informasi sesuai dengan kebutuhan masing-masing.

### A. Admin / Pengelola Parkir

<kbd>INPUT</kbd> **Data yang dikirim ke sistem**

- Pengaturan status slot parkir.
- Pengelolaan area parkir.
- Permintaan informasi monitoring.

<kbd>OUTPUT</kbd> **Informasi yang diterima**

- Dashboard monitoring.
- Jumlah slot kosong dan terisi.
- Informasi tingkat okupansi.
- Riwayat aktivitas parkir.

### B. Petugas Parkir

<kbd>INPUT</kbd> **Data yang dikirim ke sistem**

- Simulasi kendaraan masuk.
- Simulasi kendaraan keluar.

<kbd>OUTPUT</kbd> **Informasi yang diterima**

- Status slot parkir.
- Perubahan kondisi tempat parkir.
- Hasil simulasi aktivitas parkir.

### C. Pengguna Area Parkir

<kbd>INPUT</kbd> **Data yang dikirim ke sistem**

- Permintaan informasi parkir.
- Pencarian tempat parkir.
- Permintaan rekomendasi slot.

<kbd>OUTPUT</kbd> **Informasi yang diterima**

- Informasi ketersediaan slot.
- Denah digital area parkir.
- Rekomendasi tempat parkir.

## 05. Ringkasan Aliran Informasi

| Entitas | Informasi Masuk ke Sistem | Informasi dari Sistem |
|:---|:---|:---|
| Admin | Pengaturan dan monitoring | Dashboard dan laporan aktivitas |
| Petugas | Simulasi kendaraan masuk/keluar | Status slot dan hasil simulasi |
| Pengguna | Pencarian dan permintaan informasi | Ketersediaan serta denah parkir |

## 06. Hubungan dengan Area Parkir Digital

Sistem Smart Parking Digital Twin memiliki area simulasi yang terdiri dari **10 slot parkir**, yang dibagi menjadi dua zona.

<div align="center">

| ZONA A | ZONA B |
|:---:|:---:|
| P01 · P02 · P03 | P06 · P07 · P08 |
| P04 · P05 | P09 · P10 |

<img src="https://img.shields.io/badge/ZONA%20A-05%20SLOT-2563EB?style=for-the-badge"/>
<img src="https://img.shields.io/badge/ZONA%20B-05%20SLOT-0891B2?style=for-the-badge"/>

</div>

Pembagian zona tersebut membantu penyajian informasi parkir agar lebih teratur. Setiap slot memiliki kode tersendiri sehingga kondisi tempat parkir dapat dikenali melalui peta digital sistem.

## 07. Kesimpulan

Berdasarkan Diagram Konteks, Smart Parking Digital Twin menjadi pusat pengelolaan informasi dan simulasi area parkir. Ketiga entitas memiliki peran yang saling melengkapi, mulai dari pengaturan sistem, pelaksanaan simulasi kendaraan, hingga pencarian informasi tempat parkir.

Dengan adanya sistem ini, pemantauan kondisi area parkir dapat dilakukan melalui tampilan digital yang lebih terstruktur dan mudah dipahami.

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&height=110&color=0:081426,50:123B66,100:312E81&text=SMART%20PARKING%20DIGITAL%20TWIN&fontSize=20&fontColor=FFFFFF" width="100%"/>

**KELOMPOK 08 — REKAYASA PERANGKAT LUNAK**

<sub>SYSTEM ANALYSIS & DESIGN · SPRINT 02</sub>

</div>
