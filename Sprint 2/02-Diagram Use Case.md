<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Orbitron&weight=700&size=28&duration=3000&pause=1000&color=38BDF8&center=true&vCenter=true&width=800&lines=SMART+PARKING+DIGITAL+TWIN;SYSTEM+ANALYSIS+%26+DESIGN;SPRINT+02+-+KELOMPOK+08" width="100%"/>

<img src="https://img.shields.io/badge/PROJECT-SMART%20PARKING-2563EB?style=for-the-badge"/>
<img src="https://img.shields.io/badge/SPRINT-02-0891B2?style=for-the-badge"/>
<img src="https://img.shields.io/badge/TEAM-KELOMPOK%2008-7C3AED?style=for-the-badge"/>

**SISTEM MONITORING DAN SIMULASI AREA PARKIR BERBASIS DIGITAL TWIN**

</div>

---

<div align="center">

<img src="https://img.shields.io/badge/02-USE%20CASE-2563EB?style=for-the-badge"/>

# DIAGRAM USE CASE

*Gambaran fungsi sistem yang dapat dilakukan oleh setiap aktor.*

</div>

## ◈ 1. Deskripsi Diagram

Diagram Use Case menjelaskan **siapa melakukan apa** di dalam sistem **Smart Parking Digital Twin**. Setiap aktor memiliki fungsi yang berbeda sesuai perannya dalam pemantauan dan simulasi area parkir.

Terdapat tiga aktor, yaitu Admin/Pengelola Parkir, Petugas Parkir, dan Pengguna Area Parkir. Seluruh aktor harus melakukan **login** terlebih dahulu sebelum menggunakan fitur lainnya.

## ◈ 2. Visualisasi Diagram Use Case

<div align="center">

<img src="https://img.shields.io/badge/USE%20CASE%20MODEL-3%20AKTOR-0E7490?style=flat-square"/>
<img src="https://img.shields.io/badge/TOTAL-14%20USE%20CASE-2563EB?style=flat-square"/>
<img src="https://img.shields.io/badge/RELASI-INCLUDE-7C3AED?style=flat-square"/>

</div>

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#102B4C","primaryTextColor":"#FFFFFF","primaryBorderColor":"#38BDF8","lineColor":"#38BDF8","secondaryColor":"#172554","tertiaryColor":"#312E81","fontFamily":"Arial"}}}%%
flowchart LR

    A["ADMIN / PENGELOLA PARKIR"]
    P["PETUGAS PARKIR"]
    U["PENGGUNA AREA PARKIR"]

    subgraph SYS["SMART PARKING DIGITAL TWIN"]
        direction TB

        subgraph GK["Akses Akun"]
            UC1(["UC01: Login"])
            UC2(["UC02: Registrasi"])
        end

        subgraph GA["Fitur Admin"]
            UC9(["UC09: Kelola akun"])
            UC10(["UC10: Kelola data slot"])
            UC11(["UC11: Lihat laporan/riwayat"])
            UC12(["UC12: Reset data simulasi"])
        end

        subgraph GP["Fitur Petugas"]
            UC5(["UC05: Catat kendaraan masuk"])
            UC6(["UC06: Catat kendaraan keluar"])
            UC7(["UC07: Ubah status slot manual"])
            UC8(["UC08: Lihat riwayat parkir"])
        end

        subgraph GU["Fitur Pengguna"]
            UC3(["UC03: Lihat dashboard"])
            UC4(["UC04: Lihat denah slot"])
        end

        subgraph GS["Proses Sistem"]
            UC13(["UC13: Perbarui status slot"])
            UC14(["UC14: Simpan data ke LocalStorage"])
        end
    end

    A --- UC1
    A --- UC9
    A --- UC10
    A --- UC11
    A --- UC12

    P --- UC1
    P --- UC5
    P --- UC6
    P --- UC7
    P --- UC8

    U --- UC1
    U --- UC2
    U --- UC3
    U --- UC4

    UC5 -.->|include| UC13
    UC6 -.->|include| UC13
    UC7 -.->|include| UC13
    UC13 -.->|include| UC14

    style A fill:#123B66,color:#FFFFFF,stroke:#38BDF8,stroke-width:2px
    style P fill:#172554,color:#FFFFFF,stroke:#818CF8,stroke-width:2px
    style U fill:#312E81,color:#FFFFFF,stroke:#A78BFA,stroke-width:2px

    style SYS fill:#0B1730,color:#FFFFFF,stroke:#22D3EE,stroke-width:3px
    style GK fill:#0F2744,color:#FFFFFF,stroke:#94A3B8,stroke-dasharray:5 5
    style GA fill:#0E2A4D,color:#FFFFFF,stroke:#38BDF8,stroke-dasharray:5 5
    style GP fill:#16224F,color:#FFFFFF,stroke:#818CF8,stroke-dasharray:5 5
    style GU fill:#251F5C,color:#FFFFFF,stroke:#A78BFA,stroke-dasharray:5 5
    style GS fill:#06394F,color:#FFFFFF,stroke:#22D3EE,stroke-dasharray:5 5

    classDef ucK fill:#1E3A5F,color:#FFFFFF,stroke:#94A3B8,stroke-width:1px;
    classDef ucA fill:#075985,color:#FFFFFF,stroke:#38BDF8,stroke-width:1px;
    classDef ucP fill:#3730A3,color:#FFFFFF,stroke:#818CF8,stroke-width:1px;
    classDef ucU fill:#5B21B6,color:#FFFFFF,stroke:#A78BFA,stroke-width:1px;
    classDef ucS fill:#0E7490,color:#FFFFFF,stroke:#22D3EE,stroke-width:1px;

    class UC1,UC2 ucK;
    class UC9,UC10,UC11,UC12 ucA;
    class UC5,UC6,UC7,UC8 ucP;
    class UC3,UC4 ucU;
    class UC13,UC14 ucS;
```

<div align="center">

| Notasi | Arti |
|:---:|:---|
| Garis lurus | Aktor menjalankan use case |
| Garis putus-putus `include` | Use case selalu memanggil use case lain |
| Kotak putus-putus | Pengelompokan use case berdasarkan peran |

</div>

## ◈ 3. Identifikasi Aktor

Tiga aktor memiliki hubungan langsung dengan sistem. Warna aktor pada diagram sama dengan warna kelompok use case miliknya.

### <img src="https://img.shields.io/badge/01-ADMIN%20%2F%20PENGELOLA-2563EB?style=flat-square"/>

Mengelola data dan memantau seluruh sistem.

**Use case:**
- Login.
- Kelola akun.
- Kelola data slot.
- Lihat laporan/riwayat.
- Reset data simulasi.

### <img src="https://img.shields.io/badge/02-PETUGAS%20PARKIR-0891B2?style=flat-square"/>

Menjalankan simulasi aktivitas kendaraan pada area parkir.

**Use case:**
- Login.
- Catat kendaraan masuk.
- Catat kendaraan keluar.
- Ubah status slot manual.
- Lihat riwayat parkir.

### <img src="https://img.shields.io/badge/03-PENGGUNA%20PARKIR-7C3AED?style=flat-square"/>

Memantau ketersediaan slot melalui dashboard dan denah.

**Use case:**
- Login.
- Registrasi.
- Lihat dashboard.
- Lihat denah slot.

## ◈ 4. Deskripsi Use Case

| ID | Use Case | Aktor | Deskripsi |
|:---|:---|:---|:---|
| UC01 | Login | Admin, Petugas, Pengguna | Masuk ke sistem menggunakan akun terdaftar |
| UC02 | Registrasi | Pengguna | Membuat akun baru untuk mengakses sistem |
| UC03 | Lihat dashboard | Pengguna | Melihat jumlah slot total, kosong, dan terisi |
| UC04 | Lihat denah slot | Pengguna | Melihat denah 10 slot (hijau kosong, merah terisi) beserta status tiap slot |
| UC05 | Catat kendaraan masuk | Petugas | Mensimulasikan kendaraan masuk ke slot kosong |
| UC06 | Catat kendaraan keluar | Petugas | Mensimulasikan kendaraan keluar dari slot terisi |
| UC07 | Ubah status slot manual | Petugas | Mengoreksi status slot secara langsung |
| UC08 | Lihat riwayat parkir | Petugas | Melihat daftar riwayat perubahan status slot |
| UC09 | Kelola akun | Admin | Mengelola akun Petugas dan Pengguna |
| UC10 | Kelola data slot | Admin | Mengelola data slot parkir pada Zona A dan Zona B |
| UC11 | Lihat laporan/riwayat | Admin | Melihat laporan dan riwayat aktivitas parkir |
| UC12 | Reset data simulasi | Admin | Mengembalikan data simulasi ke kondisi awal |
| UC13 | Perbarui status slot | Sistem | Mengubah status slot dan memperbarui tampilan dashboard serta denah |
| UC14 | Simpan data ke LocalStorage | Sistem | Menyimpan status slot dan riwayat ke LocalStorage browser |

## ◈ 5. Relasi Include

Relasi `include` berarti sebuah use case **selalu** memanggil use case lain sebagai bagian dari prosesnya.

| Use case utama | Meng-include | Alasan |
|:---|:---|:---|
| UC05 Catat kendaraan masuk | UC13 Perbarui status slot | Kendaraan masuk selalu mengubah status slot menjadi terisi |
| UC06 Catat kendaraan keluar | UC13 Perbarui status slot | Kendaraan keluar selalu mengubah status slot menjadi kosong |
| UC07 Ubah status slot manual | UC13 Perbarui status slot | Koreksi manual juga mengubah status slot |
| UC13 Perbarui status slot | UC14 Simpan data ke LocalStorage | Setiap perubahan status harus tersimpan agar data tidak hilang saat halaman dimuat ulang |

## ◈ 6. Skenario Use Case Utama

<details>
<summary><b>UC05 — Catat Kendaraan Masuk</b></summary>

| Elemen | Keterangan |
|:---|:---|
| Aktor | Petugas Parkir |
| Prasyarat | Petugas sudah login |
| Alur utama | 1. Petugas memilih slot kosong. 2. Petugas menekan tombol Masuk. 3. Sistem memperbarui status slot menjadi terisi. 4. Sistem menyimpan data dan riwayat ke LocalStorage. 5. Dashboard dan denah diperbarui. |
| Alur alternatif | Jika slot sudah terisi, sistem menampilkan pesan dan status tidak berubah. |
| Hasil | Slot berubah merah dan jumlah slot terisi bertambah |

</details>

<details>
<summary><b>UC06 — Catat Kendaraan Keluar</b></summary>

| Elemen | Keterangan |
|:---|:---|
| Aktor | Petugas Parkir |
| Prasyarat | Petugas sudah login |
| Alur utama | 1. Petugas memilih slot terisi. 2. Petugas menekan tombol Keluar. 3. Sistem memperbarui status slot menjadi kosong. 4. Sistem menyimpan data dan riwayat ke LocalStorage. 5. Dashboard dan denah diperbarui. |
| Alur alternatif | Jika slot sudah kosong, sistem menampilkan pesan dan status tidak berubah. |
| Hasil | Slot berubah hijau dan jumlah slot kosong bertambah |

</details>

<details>
<summary><b>UC03 — Lihat Dashboard</b></summary>

| Elemen | Keterangan |
|:---|:---|
| Aktor | Pengguna Area Parkir |
| Prasyarat | Pengguna sudah login |
| Alur utama | 1. Pengguna membuka halaman dashboard. 2. Sistem membaca data slot dari LocalStorage. 3. Sistem menampilkan jumlah slot total, kosong, dan terisi. |
| Hasil | Pengguna mengetahui ketersediaan parkir saat ini |

</details>

## ◈ 7. Kesimpulan

Berdasarkan Diagram Use Case, Smart Parking Digital Twin memiliki 12 use case aktor dan 2 proses sistem yang dibagi untuk tiga aktor. Admin mengelola data dan memantau sistem, Petugas menjalankan simulasi kendaraan, sedangkan Pengguna memantau ketersediaan slot. Login menjadi syarat awal bagi seluruh aktor, dan setiap perubahan status slot selalu disimpan ke LocalStorage.

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:080F1E,45:123B66,100:312E81&height=120&section=footer&text=SMART%20PARKING%20DIGITAL%20TWIN&fontSize=20&fontColor=FFFFFF&animation=fadeIn" width="100%"/>

**KELOMPOK 08 · REKAYASA PERANGKAT LUNAK**

<sub>SYSTEM ANALYSIS & DESIGN — SPRINT 02</sub>

</div>
