<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Orbitron&weight=700&size=28&duration=3000&pause=1000&color=38BDF8¢er=true&vCenter=true&width=800&lines=SMART+PARKING+DIGITAL+TWIN;SYSTEM+ANALYSIS+%26+DESIGN;SPRINT+02+-+KELOMPOK+08" width="100%"/>

<img src="https://img.shields.io/badge/PROJECT-SMART%20PARKING-2563EB?style=for-the-badge"/>
<img src="https://img.shields.io/badge/SPRINT-02-0891B2?style=for-the-badge"/>
<img src="https://img.shields.io/badge/TEAM-KELOMPOK%2008-7C3AED?style=for-the-badge"/>

**SISTEM MONITORING DAN SIMULASI AREA PARKIR BERBASIS DIGITAL TWIN**

</div>

---

<div align="center">

<img src="https://img.shields.io/badge/02-USE%20CASE-2563EB?style=for-the-badge"/>

# DIAGRAM USE CASE

*Gambaran kebutuhan fungsional sistem, hak akses aktor, dan relasi proses pada Smart Parking Digital Twin.*

</div>

## ◈ 1. Deskripsi & Panduan Membaca Diagram

**Diagram Use Case** menggambarkan fungsi-fungsi utama (*use case*) yang disediakan oleh sistem **Smart Parking Digital Twin** serta aktor mana saja yang dapat mengaksesnya.

### Konteks Sistem Simulasi Tanpa IoT
Sistem ini dirancang sebagai aplikasi pemantauan dan simulasi area parkir berbasis web **tanpa sensor IoT fisik**. Data simulasi mencakup **10 slot parkir** (`P01–P10` pada Zona A dan Zona B) dengan tiga status (`Tersedia`, `Terisi`, dan `Tidak Aktif`), serta disimpan secara lokal di sisi klien menggunakan *Browser LocalStorage*.

### Cara Membaca Notasi pada Diagram
* **Aktor (Kotak di luar batas sistem):** Pihak yang berinteraksi dengan sistem (**Admin / Pengelola Parkir**, **Petugas Parkir**, dan **Pengguna Area Parkir**).
* **Batas Sistem (`SMART PARKING DIGITAL TWIN`):** Menunjukkan ruang lingkup fitur dan proses yang berada di dalam aplikasi web.
* **Use Case (Bentuk Oval / Kapsul):** Menunjukkan fungsi atau layanan yang dapat dijalankan oleh aktor atau sistem.
* **Garis Lurus (`---`):** Menunjukkan aktor terlibat atau berhak menjalankan *use case* tersebut.
* **Garis Putus-Putus `<<include>>`:** Menunjukkan *use case* utama **selalu** memanggil *use case* lain sebagai bagian wajib dari prosesnya.

---

## ◈ 2. Visualisasi Diagram Use Case

<div align="center">

<img src="https://img.shields.io/badge/USE%20CASE%20MODEL-3%20AKTOR-0E7490?style=flat-square"/>
<img src="https://img.shields.io/badge/TOTAL-15%20USE%20CASE-2563EB?style=flat-square"/>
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

        subgraph GK["Akses & Pemantauan Bersama"]
            UC1(["UC01: Login"])
            UC2(["UC02: Registrasi"])
            UC3(["UC03: Lihat dashboard"])
            UC4(["UC04: Lihat denah slot"])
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
            UC15(["UC15: Cek & pesan slot"])
        end

        subgraph GS["Proses Sistem"]
            UC13(["UC13: Perbarui status slot"])
            UC14(["UC14: Simpan data ke LocalStorage"])
        end
    end

    A --- UC1
    A --- UC3
    A --- UC4
    A --- UC9
    A --- UC10
    A --- UC11
    A --- UC12

    P --- UC1
    P --- UC3
    P --- UC4
    P --- UC5
    P --- UC6
    P --- UC7
    P --- UC8

    U --- UC1
    U --- UC2
    U --- UC3
    U --- UC4
    U --- UC15

    UC5 -.->|"<<include>>"| UC13
    UC6 -.->|"<<include>>"| UC13
    UC7 -.->|"<<include>>"| UC13
    UC15 -.->|"<<include>>"| UC13
    UC13 -.->|"<<include>>"| UC14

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

    class UC1,UC2,UC3,UC4 ucK;
    class UC9,UC10,UC11,UC12 ucA;
    class UC5,UC6,UC7,UC8 ucP;
    class UC15 ucU;
    class UC13,UC14 ucS;
