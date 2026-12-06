
<div align="center">

# SMART PARKING DIGITAL TWIN
### SPRINT 02 — SYSTEM ANALYSIS & DESIGN

![Sprint](https://img.shields.io/badge/SPRINT-02-2563EB?style=for-the-badge)
![Diagram](https://img.shields.io/badge/DIAGRAM-01-0891B2?style=for-the-badge)
![Team](https://img.shields.io/badge/KELOMPOK-08-7C3AED?style=for-the-badge)

</div>

---

# 01. DIAGRAM KONTEKS

## A. Deskripsi

Diagram Konteks merupakan gambaran umum yang menunjukkan hubungan antara sistem Smart Parking Digital Twin dengan pihak yang berinteraksi di dalamnya. Diagram ini menjelaskan data yang diberikan kepada sistem dan informasi yang dihasilkan oleh sistem.

Pada proyek ini terdapat dua entitas eksternal, yaitu Admin/Pengelola dan Pengguna Parkir. Admin/Pengelola bertugas mengatur serta memantau kondisi area parkir melalui fitur simulasi dan pengelolaan slot. Sementara itu, Pengguna Parkir dapat melihat ketersediaan tempat parkir, mencari slot, memperoleh rekomendasi, dan melakukan pengecekan reservasi.

## B. Diagram Konteks

```mermaid
flowchart LR
    A["ADMIN / PENGELOLA"]
    P["PENGGUNA PARKIR"]

    S(("SMART PARKING<br/>DIGITAL TWIN"))

    A -->|"Input simulasi kendaraan<br/>Pengaturan status slot<br/>Pemilihan skenario parkir"| S

    S -->|"Dashboard monitoring<br/>Informasi okupansi<br/>Peta dan riwayat parkir"| A

    P -->|"Pencarian slot<br/>Filter ketersediaan<br/>Permintaan rekomendasi<br/>Pengecekan reservasi"| S

    S -->|"Informasi slot parkir<br/>Hasil rekomendasi<br/>Hasil pengecekan reservasi"| P

    style A fill:#172554,color:#FFFFFF,stroke:#38BDF8,stroke-width:2px
    style P fill:#312E81,color:#FFFFFF,stroke:#A78BFA,stroke-width:2px
    style S fill:#075985,color:#FFFFFF,stroke:#22D3EE,stroke-width:3px
```

## C. Entitas yang Terlibat

| No. | Entitas | Keterangan |
|:---:|---|---|
| 1 | Admin/Pengelola | Mengelola kondisi slot, menjalankan simulasi kendaraan, mengatur status slot, dan memantau aktivitas parkir. |
| 2 | Pengguna Parkir | Melihat ketersediaan slot, mencari tempat parkir, menggunakan rekomendasi slot, dan melakukan pengecekan reservasi. |

## D. Aliran Data

**1. Admin/Pengelola ke Sistem**

Admin/Pengelola memberikan input berupa simulasi kendaraan masuk dan keluar, pengaturan status slot parkir, serta pemilihan skenario kondisi parkir.

**2. Sistem ke Admin/Pengelola**

Sistem menampilkan informasi dashboard, jumlah slot tersedia dan terisi, tingkat okupansi, peta digital area parkir, serta riwayat perubahan status parkir.

**3. Pengguna Parkir ke Sistem**

Pengguna memberikan permintaan pencarian slot, pemilihan filter ketersediaan, permintaan rekomendasi slot, dan pengecekan reservasi.

**4. Sistem ke Pengguna Parkir**

Sistem memberikan informasi mengenai kondisi slot parkir, hasil pencarian dan rekomendasi, serta hasil pengecekan ketersediaan slot untuk reservasi.

## E. Kesimpulan

Diagram Konteks menggambarkan Smart Parking Digital Twin sebagai sistem utama yang mengelola informasi dan simulasi kondisi area parkir. Admin/Pengelola berperan dalam mengatur serta memantau aktivitas parkir, sedangkan Pengguna Parkir memanfaatkan sistem untuk memperoleh informasi tempat parkir yang tersedia.

---

<div align="center">

**SMART PARKING DIGITAL TWIN**

<sub>KELOMPOK 8 — REKAYASA PERANGKAT LUNAK</sub>

</div>
