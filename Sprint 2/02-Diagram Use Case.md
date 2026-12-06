<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Orbitron&weight=700&size=28&duration=3000&pause=1000&color=38BDF8¢er=true&vCenter=true&width=800&lines=SMART+PARKING+DIGITAL+TWIN;SYSTEM+ANALYSIS+%26+DESIGN;SPRINT+02+-+KELOMPOK+08" width="100%"/>

<img src="https://img.shields.io/badge/PROJECT-SMART%20PARKING-2563EB?style=for-the-badge"/>
<img src="https://img.shields.io/badge/SPRINT-02-0891B2?style=for-the-badge"/>
<img src="https://img.shields.io/badge/TEAM-KELOMPOK%2008-7C3AED?style=for-the-badge"/>

**SISTEM MONITORING DAN SIMULASI AREA PARKIR BERBASIS DIGITAL TWIN**

</div>

---

<div align="center">

<img src="https://img.shields.io/badge/03-ACTIVITY%20DIAGRAM-2563EB?style=for-the-badge"/>

# DIAGRAM ACTIVITY

*Gambaran alur kerja operasional, logika validasi, dan transisi status sistem Smart Parking Digital Twin.*

</div>

## ◈ 1. Deskripsi Diagram

Diagram Activity menjelaskan urutan langkah proses, percabangan keputusan (*decision*), serta perpindahan status di dalam sistem **Smart Parking Digital Twin** berbasis web tanpa perangkat keras IoT fisik. Seluruh validasi status slot (`P01–P10` pada Zona A & Zona B), pembaruan okupansi, pencatatan riwayat, dan penyimpanan data dijalankan pada sisi klien (*Browser LocalStorage*).

Untuk menjaga kejelasan alur kerja, diagram ini menyajikan dua alur utama yang terhubung langsung dengan **Use Case Diagram (02)**:
1. **Alur Simulasi Kendaraan Masuk & Keluar** (`UC01`, `UC03–UC08`, `UC13–UC14`)
2. **Alur Cek Ketersediaan & Pemesanan Slot** (`UC01`, `UC03–UC04`, `UC13–UC15`)

## ◈ 2. Visualisasi Activity Diagram: Simulasi Kendaraan Masuk & Keluar

<div align="center">

<img src="https://img.shields.io/badge/FLOW%2001-SIMULASI%20KENDARAAN-0E7490?style=flat-square"/>
<img src="https://img.shields.io/badge/ACTOR-PETUGAS%20PARKIR-2563EB?style=flat-square"/>

</div>

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#102B4C","primaryTextColor":"#FFFFFF","primaryBorderColor":"#38BDF8","lineColor":"#38BDF8","secondaryColor":"#172554","tertiaryColor":"#312E81","fontFamily":"Arial"}}}%%
flowchart TD
    subgraph P["PETUGAS PARKIR"]
        S1([● Mulai]) --> A1["Login ke Sistem (UC01)"]
        A1 --> D1{"Jenis Simulasi?"}
        D1 -->|"Masuk"| A2["Pilih Slot & Input Data Kendaraan (UC05)"]
        D1 -->|"Keluar"| A3["Pilih Slot Terisi untuk Keluar (UC06)"]
    end

    subgraph SYS["SMART PARKING DIGITAL TWIN"]
        A2 --> D2{"Status Slot == Tersedia?"}
        D2 -->|"Tidak (Terisi / Tidak Aktif)"| E1["Tampilkan Notifikasi Slot Tidak Valid"]
        E1 --> A2
        D2 -->|"Ya"| B1["Set Status Slot → Terisi (UC13)"]

        A3 --> D3{"Status Slot == Terisi?"}
        D3 -->|"Tidak (Tersedia / Tidak Aktif)"| E2["Tampilkan Notifikasi Slot Tidak Sesuai"]
        E2 --> A3
        D3 -->|"Ya"| B2["Set Status Slot → Tersedia (UC13)"]

        B1 --> B3["Hitung Ulang Okupansi & Rekomendasi"]
        B2 --> B3
        B3 --> B4["Catat Log Riwayat Aktivitas (UC08)"]
        B4 --> B5[("Simpan State ke LocalStorage (UC14)")]
        B5 --> B6["Perbarui Dashboard & Denah 10 Slot (UC03, UC04)"]
    end

    B6 --> S2([◉ Selesai])

    style P fill:#123B66,color:#FFFFFF,stroke:#38BDF8,stroke-width:2px
    style SYS fill:#075985,color:#FFFFFF,stroke:#22D3EE,stroke-width:2px
