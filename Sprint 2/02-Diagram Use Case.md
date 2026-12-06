<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Orbitron&weight=700&size=26&duration=3000&pause=1000&color=38BDF8¢er=true&vCenter=true&width=800&lines=SMART+PARKING+DIGITAL+TWIN;SYSTEM+ANALYSIS+%26+DESIGN;SPRINT+02+-+ACTIVITY+DIAGRAM" width="100%"/>

<img src="https://img.shields.io/badge/DOC-03%20ACTIVITY%20DIAGRAM-2563EB?style=for-the-badge"/>
<img src="https://img.shields.io/badge/ARCHITECTURE-CLIENT--SIDE%20SIMULATION-0E7490?style=for-the-badge"/>
<img src="https://img.shields.io/badge/TEAM-KELOMPOK%2008-7C3AED?style=for-the-badge"/>

</div>

---

## ◈ 1. Spesifikasi Alur Aktivitas

**Activity Diagram** memodelkan alur kerja operasional (*control flow*) dan transisi status di dalam sistem **Smart Parking Digital Twin** tanpa perangkat keras IoT fisik. Seluruh pemrosesan logika, validasi ketersediaan slot (`P01–P10`), serta persistensi status dijalankan secara lokal pada sisi klien (*Browser LocalStorage*).

Untuk menjaga keterbacaan arsitektur sistem, alur aktivitas dibagi menjadi **dua proses inti**:
1. **Alur 01 — Simulasi Kendaraan Masuk & Keluar (Petugas Parkir)**
2. **Alur 02 — Pengecekan Ketersediaan & Pemesanan Slot (Pengguna Area Parkir)**

---

## ◈ 2. Alur 01: Simulasi Kendaraan Masuk & Keluar

Diagram berikut menggambarkan proses operasional **Petugas Parkir** dalam menjalankan simulasi kendaraan masuk atau keluar, validasi status slot (`Tersedia`, `Terisi`, `Tidak Aktif`), hingga pembaruan metrik okupansi dan riwayat aktivitas.

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#0F294A","primaryTextColor":"#F8FAFC","primaryBorderColor":"#38BDF8","lineColor":"#38BDF8","secondaryColor":"#172554","tertiaryColor":"#0B1730","fontFamily":"Arial"}}}%%
flowchart TD
    subgraph PETUGAS["SWIMLANE: PETUGAS PARKIR"]
        direction TB
        Start([● Start]) --> Login[Login sebagai Petugas Parkir]
        Login --> PilihAksi{Pilih Jenis Simulasi}
        PilihAksi -->|Kendaraan Masuk| InputMasuk[Pilih Slot & Input Data Kendaraan]
        PilihAksi -->|Kendaraan Keluar| InputKeluar[Pilih Slot Terisi untuk Keluar]
    end

    subgraph SISTEM["SWIMLANE: SMART PARKING DIGITAL TWIN"]
        direction TB
        InputMasuk --> CekMasuk{Status Slot == Tersedia?}
        CekMasuk -->|Tidak / Terisi / Nonaktif| ErrMasuk[Tampilkan Notifikasi Slot Tidak Valid]
        ErrMasuk --> InputMasuk
        CekMasuk -->|Ya| SetTerisi[Ubah Status Slot → Terisi]

        InputKeluar --> CekKeluar{Status Slot == Terisi?}
        CekKeluar -->|Tidak / Kosong / Nonaktif| ErrKeluar[Tampilkan Notifikasi Slot Kosong/Nonaktif]
        ErrKeluar --> InputKeluar
        CekKeluar -->|Ya| SetTersedia[Ubah Status Slot → Tersedia]

        SetTerisi --> UpdateState[Hitung Ulang Okupansi & Rekomendasi Slot]
        SetTersedia --> UpdateState
        UpdateState --> LogActivity[Catat Timestamp, Aktor & Perubahan ke Riwayat]
        LogActivity --> SyncStorage[(Simpan State ke Browser LocalStorage)]
        SyncStorage --> RenderUI[Perbarui Denah 2D & Metrik Dashboard]
    end

    subgraph OUTPUT["SWIMLANE: ANTARMUKA SISTEM"]
        direction TB
        RenderUI --> Selesai([◉ End])
    end

    style PETUGAS fill:#0B192C,color:#38BDF8,stroke:#38BDF8,stroke-width:1.5px
    style SISTEM fill:#081224,color:#22D3EE,stroke:#22D3EE,stroke-width:1.5px
    style OUTPUT fill:#11183C,color:#A78BFA,stroke:#818CF8,stroke-width:1.5px
