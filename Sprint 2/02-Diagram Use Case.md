<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Orbitron&weight=700&size=28&duration=3000&pause=1000&color=38BDF8¢er=true&vCenter=true&width=800&lines=SMART+PARKING+DIGITAL+TWIN;SYSTEM+ANALYSIS+%26+DESIGN;SPRINT+02+-+KELOMPOK+08" width="100%"/>

<img src="https://img.shields.io/badge/PROJECT-SMART%20PARKING-2563EB?style=for-the-badge"/>
<img src="https://img.shields.io/badge/SPRINT-02-0891B2?style=for-the-badge"/>
<img src="https://img.shields.io/badge/TEAM-KELOMPOK%2008-7C3AED?style=for-the-badge"/>

**SISTEM MONITORING DAN SIMULASI AREA PARKIR BERBASIS DIGITAL TWIN**

</div>

---

<div align="center">

<img src="https://img.shields.io/badge/01-SYSTEM%20CONTEXT-2563EB?style=for-the-badge"/>

# DIAGRAM KONTEKS

*Gambaran batasan sistem dan pertukaran informasi antara sistem dengan entitas eksternal.*

</div>

## ◈ 1. Deskripsi Sistem

Diagram Konteks merupakan gambaran umum tingkat tinggi (DFD Level 0) yang mendefinisikan batas sistem **Smart Parking Digital Twin** serta hubungan pertukaran data antara sistem dengan entitas eksternal yang berinteraksi dengannya.

Sistem ini dirancang sebagai aplikasi simulasi dan pemantauan area parkir berbasis web **tanpa perangkat keras sensor IoT fisik**. Seluruh pembaruan status slot, simulasi pergerakan kendaraan masuk/keluar, preset skenario, pengecekan dan pemesanan slot, hingga pencatatan log riwayat aktivitas dikelola melalui antarmuka web dan disimpan pada *Browser LocalStorage* di sisi klien.

Terdapat tiga entitas eksternal utama yang berinteraksi dengan sistem, yaitu **Admin / Pengelola Parkir**, **Petugas Parkir**, dan **Pengguna Area Parkir**.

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

    A -->|"Data pengaturan status slot<br/>Data skenario preset & area<br/>Parameter filter monitoring"| S
    S -->|"Informasi dashboard & okupansi<br/>Status keseluruhan slot<br/>Log riwayat aktivitas parkir"| A

    P -->|"Data simulasi kendaraan masuk<br/>Data simulasi kendaraan keluar"| S
    S -->|"Informasi perubahan status slot<br/>Laporan hasil simulasi kendaraan"| P

    U -->|"Kriteria pencarian slot<br/>Data pemesanan (reservasi) slot"| S
    S -->|"Informasi ketersediaan & rekomendasi<br/>Denah digital & konfirmasi slot"| U

    style A fill:#123B66,color:#FFFFFF,stroke:#38BDF8,stroke-width:2px
    style P fill:#172554,color:#FFFFFF,stroke:#818CF8,stroke-width:2px
    style U fill:#312E81,color:#FFFFFF,stroke:#A78BFA,stroke-width:2px
    style S fill:#075985,color:#FFFFFF,stroke:#22D3EE,stroke-width:4px
