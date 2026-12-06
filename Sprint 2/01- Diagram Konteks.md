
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

Sistem ini dirancang untuk membantu pemantauan dan simulasi kondisi area parkir melalui website. Melalui sistem tersebut, informasi mengenai ketersediaan slot, kondisi area parkir, serta aktivitas kendaraan dapat ditampilkan secara digital.

Dalam rancangan ini terdapat tiga entitas yang berinteraksi dengan sistem, yaitu Admin/Pengelola Parkir, Petugas Parkir, dan Pengguna Area Parkir. Masing-masing memiliki peran yang berbeda sesuai kebutuhan pengelolaan dan penggunaan sistem.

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

    A -->|"Pengaturan status slot<br/>Pengelolaan area parkir<br/>Permintaan monitoring"| S
    S -->|"Dashboard monitoring<br/>Informasi okupansi<br/>Riwayat aktivitas"| A

    P -->|"Simulasi kendaraan masuk<br/>Simulasi kendaraan keluar"| S
    S -->|"Informasi status slot<br/>Hasil simulasi parkir"| P

    U -->|"Pencarian slot<br/>Permintaan informasi parkir"| S
    S -->|"Ketersediaan slot<br/>Denah dan rekomendasi parkir"| U

    style A fill:#123B66,color:#FFFFFF,stroke:#38BDF8,stroke-width:2px
    style P fill:#172554,color:#FFFFFF,stroke:#818CF8,stroke-width:2px
    style U fill:#312E81,color:#FFFFFF,stroke:#A78BFA,stroke-width:2px
    style S fill:#075985,color:#FFFFFF,stroke:#22D3EE,stroke-width:4px
```

## ◈ 3. Identifikasi Entitas

Terdapat tiga entitas utama yang memiliki hubungan langsung dengan sistem. Setiap entitas mempunyai tanggung jawab dan kebutuhan informasi yang berbeda.

### <img src="https://img.shields.io/badge/01-ADMIN%20%2F%20PENGELOLA-2563EB?style=flat-square"/>

Admin/Pengelola Parkir merupakan pihak yang bertanggung jawab terhadap pengelolaan dan pemantauan area parkir melalui sistem.

**Tanggung jawab:**
- Mengatur status slot parkir.
- Mengelola informasi area parkir.
- Memantau jumlah slot kosong dan terisi.
- Melihat dashboard dan riwayat aktivitas parkir.

### <img src="https://img.shields.io/badge/02-PETUGAS%20PARKIR-0891B2?style=flat-square"/>

Petugas Parkir berperan dalam menjalankan simulasi aktivitas kendaraan pada area parkir. Simulasi tersebut menggambarkan perubahan kondisi slot ketika kendaraan masuk maupun keluar.

**Tanggung jawab:**
- Menjalankan simulasi kendaraan masuk.
- Menjalankan simulasi kendaraan keluar.
- Memantau perubahan status slot.
- Melihat hasil simulasi aktivitas parkir.

### <img src="https://img.shields.io/badge/03-PENGGUNA%20PARKIR-7C3AED?style=flat-square"/>

Pengguna Area Parkir merupakan pihak yang memanfaatkan sistem untuk memperoleh informasi mengenai kondisi tempat parkir.

**Tanggung jawab:**
- Mencari tempat parkir yang tersedia.
- Melihat denah digital area parkir.
- Mengetahui ketersediaan slot.
- Melihat rekomendasi tempat parkir.

## ◈ 4. Mekanisme Aliran Data

Aliran data menjelaskan informasi yang dikirimkan oleh setiap entitas kepada sistem dan informasi yang diterima kembali sesuai kebutuhan masing-masing.

<details>
<summary><b>01 — Admin / Pengelola Parkir</b></summary>

**Data yang diberikan:**
- Pengaturan status slot parkir.
- Pengelolaan area parkir.
- Permintaan monitoring.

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

</details>

<details>
<summary><b>03 — Pengguna Area Parkir</b></summary>

**Data yang diberikan:**
- Permintaan informasi parkir.
- Pencarian slot tersedia.
- Permintaan rekomendasi parkir.

**Informasi yang diterima:**
- Informasi ketersediaan slot.
- Denah digital area parkir.
- Rekomendasi tempat parkir.

</details>

## ◈ 5. Ringkasan Pertukaran Data

| Entitas | Data Masuk ke Sistem | Data Keluar dari Sistem |
|:---|:---|:---|
| Admin | Pengaturan dan monitoring | Dashboard dan riwayat aktivitas |
| Petugas | Simulasi kendaraan masuk/keluar | Status slot dan hasil simulasi |
| Pengguna | Pencarian dan permintaan informasi | Ketersediaan dan denah parkir |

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

Setiap slot mempunyai kode tersendiri sehingga kondisi tempat parkir dapat dikenali melalui peta digital sistem.

## ◈ 7. Kesimpulan

Berdasarkan Diagram Konteks, Smart Parking Digital Twin berfungsi sebagai pusat pengelolaan informasi dan simulasi area parkir. Admin/Pengelola bertugas mengatur serta memantau sistem, Petugas menjalankan simulasi kendaraan, sedangkan Pengguna memperoleh informasi mengenai ketersediaan tempat parkir.

Hubungan antara ketiga entitas tersebut menggambarkan proses pertukaran data yang mendukung pemantauan dan pengelolaan area parkir secara digital.

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:080F1E,45:123B66,100:312E81&height=120&section=footer&text=SMART%20PARKING%20DIGITAL%20TWIN&fontSize=20&fontColor=FFFFFF&animation=fadeIn" width="100%"/>

**KELOMPOK 08 · REKAYASA PERANGKAT LUNAK**

<sub>SYSTEM ANALYSIS & DESIGN — SPRINT 02</sub>

</div>
