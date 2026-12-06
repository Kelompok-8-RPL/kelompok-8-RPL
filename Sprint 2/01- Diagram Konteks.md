
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&height=220&color=0:081426,45:123B66,100:312E81&text=SMART%20PARKING&fontSize=42&fontColor=FFFFFF&fontAlignY=38&desc=DIGITAL%20TWIN%20%7C%20SYSTEM%20ANALYSIS%20%26%20DESIGN&descSize=14&descAlignY=60&animation=fadeIn" width="100%"/>

<br>

<img src="https://img.shields.io/badge/PROJECT-SMART%20PARKING-0EA5E9?style=for-the-badge&logo=googlemaps&logoColor=white"/>
<img src="https://img.shields.io/badge/SPRINT-02-2563EB?style=for-the-badge"/>
<img src="https://img.shields.io/badge/TEAM-KELOMPOK%2008-7C3AED?style=for-the-badge"/>

<br><br>

**SYSTEM DESIGN DOCUMENTATION**

<sub>SMART MOBILITY • PARKING MONITORING • DIGITAL SYSTEM</sub>

</div>

---

# <img src="https://img.shields.io/badge/01-CONTEXT%20DIAGRAM-0891B2?style=for-the-badge"/> 

## ◈ Gambaran Umum Sistem

Diagram Konteks merupakan gambaran awal yang menjelaskan hubungan antara sistem **Smart Parking Digital Twin** dengan pihak yang berinteraksi di dalamnya.

Sistem ini dirancang untuk membantu proses pemantauan dan simulasi area parkir melalui website. Terdapat dua entitas utama, yaitu Admin/Pengelola dan Pengguna Parkir. Keduanya memiliki peran yang berbeda dalam menggunakan sistem.

<div align="center">

<img src="https://img.shields.io/badge/CORE%20SYSTEM-PARKING%20MONITORING-0F766E?style=flat-square"/>
<img src="https://img.shields.io/badge/AREA-10%20PARKING%20SLOTS-1D4ED8?style=flat-square"/>

</div>

## ◈ Diagram Konteks

Diagram berikut menunjukkan pertukaran data antara aktor dan sistem utama.

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#102B4C","primaryTextColor":"#FFFFFF","primaryBorderColor":"#38BDF8","lineColor":"#38BDF8","secondaryColor":"#172554","tertiaryColor":"#0F766E","fontFamily":"Arial"}}}%%
flowchart LR

    A["👨‍💼 ADMIN / PENGELOLA"]
    P["🚗 PENGGUNA PARKIR"]

    S(("SMART PARKING<br/>DIGITAL TWIN"))

    A -->|"Simulasi kendaraan masuk/keluar<br/>Pengaturan status slot<br/>Pengelolaan area parkir"| S

    S -->|"Dashboard monitoring<br/>Informasi okupansi<br/>Peta digital dan riwayat"| A

    P -->|"Pencarian slot<br/>Filter ketersediaan<br/>Permintaan rekomendasi<br/>Pengecekan reservasi"| S

    S -->|"Informasi slot tersedia<br/>Hasil pencarian dan rekomendasi<br/>Informasi reservasi"| P

    style A fill:#123B66,color:#FFFFFF,stroke:#38BDF8,stroke-width:2px
    style P fill:#312E81,color:#FFFFFF,stroke:#A78BFA,stroke-width:2px
    style S fill:#075985,color:#FFFFFF,stroke:#22D3EE,stroke-width:4px
```

## ◈ Entitas dan Tanggung Jawab

| Entitas | Peran dalam Sistem |
|:---|:---|
| **Admin / Pengelola** | Mengatur status slot, menjalankan simulasi kendaraan masuk dan keluar, serta memantau aktivitas parkir. |
| **Pengguna Parkir** | Melihat ketersediaan slot, mencari tempat parkir, menggunakan rekomendasi, dan mengecek reservasi. |

## ◈ Aliran Data Sistem

<details>
<summary><b>01 — Admin / Pengelola → Sistem</b></summary>

Admin memberikan masukan berupa simulasi kendaraan masuk dan keluar, pengaturan status slot parkir, serta pengelolaan kondisi area parkir.

</details>

<details>
<summary><b>02 — Sistem → Admin / Pengelola</b></summary>

Sistem menampilkan dashboard monitoring, jumlah slot tersedia dan terisi, tingkat okupansi, peta digital area parkir, serta riwayat aktivitas.

</details>

<details>
<summary><b>03 — Pengguna Parkir → Sistem</b></summary>

Pengguna memberikan permintaan pencarian slot, memilih filter ketersediaan, meminta rekomendasi tempat parkir, dan melakukan pengecekan reservasi.

</details>

<details>
<summary><b>04 — Sistem → Pengguna Parkir</b></summary>

Sistem menampilkan informasi ketersediaan slot, hasil pencarian, rekomendasi tempat parkir, serta informasi hasil pengecekan reservasi.

</details>

## ◈ Ringkasan Pertukaran Data

| Arah Komunikasi | Data yang Dipertukarkan |
|:---|:---|
| Admin → Sistem | Simulasi kendaraan dan pengaturan slot |
| Sistem → Admin | Dashboard, okupansi, dan riwayat |
| Pengguna → Sistem | Pencarian, filter, rekomendasi, reservasi |
| Sistem → Pengguna | Informasi slot dan hasil pencarian |

## ◈ Kesimpulan

Diagram Konteks menunjukkan bahwa Smart Parking Digital Twin berfungsi sebagai pusat pengelolaan informasi dan simulasi area parkir. Admin/Pengelola berperan dalam mengatur dan memantau kondisi parkir, sedangkan Pengguna Parkir memanfaatkan website untuk memperoleh informasi mengenai tempat parkir yang tersedia.

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&height=100&color=0:081426,50:123B66,100:312E81&text=SMART%20PARKING%20DIGITAL%20TWIN&fontSize=20&fontColor=FFFFFF&animation=fadeIn" width="100%"/>

**KELOMPOK 08 · REKAYASA PERANGKAT LUNAK**

<sub>BUILDING A SMARTER PARKING EXPERIENCE</sub>

</div>
