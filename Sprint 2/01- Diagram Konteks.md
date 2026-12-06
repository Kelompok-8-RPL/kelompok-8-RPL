
<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Orbitron&weight=700&size=28&duration=3000&pause=1000&color=38BDF8&center=true&vCenter=true&width=800&lines=SMART+PARKING+DIGITAL+TWIN;SYSTEM+ANALYSIS+%26+DESIGN;SPRINT+02+-+KELOMPOK+08" width="100%"/>

<img src="https://img.shields.io/badge/PROJECT-SMART%20PARKING-2563EB?style=for-the-badge"/>
<img src="https://img.shields.io/badge/SPRINT-02-0891B2?style=for-the-badge"/>
<img src="https://img.shields.io/badge/TEAM-KELOMPOK%2008-7C3AED?style=for-the-badge"/>

**SISTEM MONITORING DAN SIMULASI AREA PARKIR BERBASIS DIGITAL TWIN**

</div>

---

<div align="center">

<img src="https://img.shields.io/badge/01-SYSTEM%20CONTEXT-2563EB?style=for-the-badge"/>

# DIAGRAM KONTEKS

*Gambaran hubungan antara sistem dengan entitas yang berinteraksi di dalamnya.*

</div>

## ◈ 1. Deskripsi Sistem

Diagram Konteks merupakan gambaran umum yang menjelaskan hubungan antara sistem **Smart Parking Digital Twin** dengan pihak-pihak yang berinteraksi di luar sistem.

Sistem ini dirancang sebagai website simulasi untuk membantu pemantauan dan pengelolaan kondisi area parkir secara digital. Informasi yang ditampilkan meliputi ketersediaan slot, kondisi area parkir, serta aktivitas kendaraan yang disimulasikan melalui sistem.

Dalam rancangan ini terdapat tiga entitas yang berinteraksi dengan sistem, yaitu Admin/Pengelola Parkir, Petugas Parkir, dan Pengguna Area Parkir. Setiap entitas memiliki peran dan kebutuhan informasi yang berbeda sesuai dengan aktivitasnya.

## ◈ 2. Visualisasi Diagram Konteks

<div align="center">

<img src="https://img.shields.io/badge/CONTEXT%20MODEL-LEVEL%200-0E7490?style=flat-square"/>
<img src="https://img.shields.io/badge/MAIN%20PROCESS-0-2563EB?style=flat-square"/>

</div>

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#102B4C","primaryTextColor":"#FFFFFF","primaryBorderColor":"#38BDF8","lineColor":"#38BDF8","secondaryColor":"#172554","tertiaryColor":"#312E81","fontFamily":"Arial"}}}%%
flowchart LR

    A["ADMIN / PENGELOLA PARKIR"]
    P["PETUGAS PARKIR"]
    U["PENGGUNA AREA PARKIR"]

    S(("0<br/>SMART PARKING<br/>DIGITAL TWIN"))

    A -->|"Pengaturan status slot<br/>Pengaturan kondisi parkir"| S
    S -->|"Dashboard monitoring<br/>Informasi okupansi<br/>Riwayat aktivitas"| A

    P -->|"Simulasi kendaraan masuk<br/>Simulasi kendaraan keluar"| S
    S -->|"Informasi status slot<br/>Hasil simulasi parkir"| P

    U -->|"Pencarian slot<br/>Permintaan informasi parkir"| S
    S -->|"Ketersediaan slot<br/>Denah digital<br/>Rekomendasi slot"| U

    style A fill:#123B66,color:#FFFFFF,stroke:#38BDF8,stroke-width:2px
    style P fill:#172554,color:#FFFFFF,stroke:#818CF8,stroke-width:2px
    style U fill:#312E81,color:#FFFFFF,stroke:#A78BFA,stroke-width:2px
    style S fill:#075985,color:#FFFFFF,stroke:#22D3EE,stroke-width:4px
```

## ◈ 3. Identifikasi Entitas

Terdapat tiga entitas utama yang memiliki hubungan dengan sistem. Masing-masing entitas mempunyai tanggung jawab dan kebutuhan informasi yang berbeda.

### <img src="https://img.shields.io/badge/01-ADMIN%20%2F%20PENGELOLA-2563EB?style=flat-square"/>

Admin/Pengelola Parkir merupakan pihak yang bertanggung jawab terhadap pengelolaan dan pemantauan kondisi area parkir melalui sistem.

**Tanggung jawab:**
- Mengatur status slot parkir.
- Mengatur kondisi slot yang tidak aktif.
- Memantau jumlah slot kosong dan terisi.
- Melihat dashboard dan riwayat aktivitas parkir.
- Mengekspor data riwayat aktivitas.

### <img src="https://img.shields.io/badge/02-PETUGAS%20PARKIR-0891B2?style=flat-square"/>

Petugas Parkir berperan dalam menjalankan simulasi aktivitas kendaraan pada area parkir. Simulasi tersebut menggambarkan perubahan kondisi slot ketika kendaraan masuk maupun keluar.

**Tanggung jawab:**
- Menjalankan simulasi kendaraan masuk.
- Menjalankan simulasi kendaraan keluar.
- Memantau perubahan status slot parkir.
- Melihat riwayat aktivitas simulasi.

### <img src="https://img.shields.io/badge/03-PENGGUNA%20PARKIR-7C3AED?style=flat-square"/>

Pengguna Area Parkir merupakan pihak yang memanfaatkan sistem untuk memperoleh informasi mengenai kondisi dan ketersediaan tempat parkir.

**Tanggung jawab:**
- Mencari tempat parkir yang tersedia.
- Melihat denah digital area parkir.
- Mengetahui status ketersediaan slot.
- Melihat rekomendasi tempat parkir.

*Catatan: Pembagian entitas di atas merupakan penggambaran peran dalam rancangan sistem, bukan berarti website sudah memiliki akun dan hak akses berbeda untuk setiap entitas.*

## ◈ 4. Mekanisme Aliran Data

Aliran data menjelaskan informasi yang diberikan oleh setiap entitas kepada sistem dan informasi yang diterima kembali sesuai kebutuhan masing-masing.

<details>
<summary><b>01 — Admin / Pengelola Parkir</b></summary>

**Data yang diberikan:**
- Pengaturan status slot parkir.
- Pengaturan kondisi slot tidak aktif.

**Informasi yang diterima:**
- Dashboard monitoring.
- Jumlah slot kosong dan terisi.
- Informasi okupansi parkir.
- Riwayat aktivitas parkir.

</details>

<details>
<summary><b>02 — Petugas Parkir</b></summary>

**Data yang diberikan:**
- Simulasi kendaraan masuk.
- Simulasi kendaraan keluar.

**Informasi yang diterima:**
- Status slot parkir.
- Perubahan kondisi tempat parkir.
- Hasil simulasi kendaraan.
- Riwayat aktivitas simulasi.

</details>

<details>
<summary><b>03 — Pengguna Area Parkir</b></summary>

**Data yang diberikan:**
- Permintaan informasi parkir.
- Pencarian slot berdasarkan kode atau nomor kendaraan.

**Informasi yang diterima:**
- Informasi ketersediaan slot.
- Denah digital area parkir.
- Rekomendasi tempat parkir.

</details>

## ◈ 5. Ringkasan Pertukaran Data

| Entitas | Data Masuk ke Sistem | Data Keluar dari Sistem |
|:---|:---|:---|
| Admin/Pengelola | Pengaturan status dan kondisi slot | Dashboard, okupansi, dan riwayat |
| Petugas | Simulasi kendaraan masuk/keluar | Status slot dan hasil simulasi |
| Pengguna | Pencarian dan permintaan informasi | Ketersediaan, denah, dan rekomendasi |

## ◈ 6. Representasi Area Parkir

Smart Parking Digital Twin memiliki area simulasi dengan total **10 slot parkir** yang dibagi menjadi dua zona. Pembagian ini digunakan untuk memudahkan pengelompokan dan pemantauan kondisi setiap slot.

<div align="center">

### PARKING AREA OVERVIEW

</div>

| <div align="center">ZONA A</div> | <div align="center">ZONA B</div> |
|:---:|:---:|
| P01 | P06 |
| P02 | P07 |
| P03 | P08 |
| P04 | P09 |
| P05 | P10 |

<div align="center">

<img src="https://img.shields.io/badge/ZONA%20A-05%20SLOT-2563EB?style=for-the-badge"/>
<img src="https://img.shields.io/badge/ZONA%20B-05%20SLOT-0891B2?style=for-the-badge"/>

</div>

Setiap slot mempunyai kode tersendiri, mulai dari P01 hingga P10. Status slot dibagi menjadi tiga kondisi, yaitu **Tersedia, Terisi, dan Tidak Aktif**. Seluruh kondisi tersebut ditampilkan melalui peta digital agar pemantauan area parkir lebih mudah dilakukan.

## ◈ 7. Kesimpulan

Berdasarkan Diagram Konteks, Smart Parking Digital Twin berfungsi sebagai pusat pengelolaan informasi dan simulasi area parkir. Admin/Pengelola bertugas mengatur serta memantau kondisi slot, Petugas menjalankan simulasi aktivitas kendaraan, sedangkan Pengguna memperoleh informasi mengenai ketersediaan tempat parkir.

Pertukaran data antara ketiga entitas tersebut mendukung proses pemantauan dan simulasi area parkir secara digital melalui website. Dengan adanya sistem ini, kondisi setiap slot dapat ditampilkan dan diperbarui sesuai aktivitas simulasi yang dilakukan.

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:080F1E,45:123B66,100:312E81&height=120&section=footer&text=SMART%20PARKING%20DIGITAL%20TWIN&fontSize=20&fontColor=FFFFFF&animation=fadeIn" width="100%"/>

**KELOMPOK 08 · REKAYASA PERANGKAT LUNAK**

<sub>SYSTEM ANALYSIS & DESIGN — SPRINT 02</sub>

</div>
