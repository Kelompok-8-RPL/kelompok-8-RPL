
<div align="center">

# SMART PARKING DIGITAL TWIN
### SYSTEM CONTEXT DIAGRAM

<img src="https://img.shields.io/badge/PROJECT-SMART%20PARKING-0EA5E9?style=for-the-badge"/>
<img src="https://img.shields.io/badge/SPRINT-02-2563EB?style=for-the-badge"/>
<img src="https://img.shields.io/badge/TEAM-KELOMPOK%2008-7C3AED?style=for-the-badge"/>

<p><b>Sistem Monitoring dan Simulasi Area Parkir Berbasis Digital Twin</b></p>

<img src="https://capsule-render.vercel.app/api?type=rect&height=8&color=0:38BDF8,50:2563EB,100:7C3AED" width="100%"/>

</div>

# 01 — Diagram Konteks

## Gambaran Umum

Diagram Konteks merupakan gambaran awal yang menunjukkan hubungan antara sistem Smart Parking Digital Twin dengan pihak-pihak yang berinteraksi di luar sistem.

Pada diagram ini, sistem digambarkan sebagai satu proses utama yang menerima data dari entitas eksternal dan memberikan informasi sesuai kebutuhan masing-masing pihak.

### Visualisasi Diagram

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#123B66","primaryTextColor":"#FFFFFF","primaryBorderColor":"#38BDF8","lineColor":"#38BDF8","secondaryColor":"#172554","tertiaryColor":"#312E81","fontFamily":"Arial"}}}%%

flowchart LR

    A["ADMIN / PENGELOLA PARKIR"]
    P["PETUGAS PARKIR"]
    U["PENGGUNA AREA PARKIR"]

    S(("0<br/>SISTEM SMART PARKING<br/>DIGITAL TWIN"))

    A -->|"Pengaturan status slot<br/>Pengelolaan area parkir<br/>Permintaan monitoring"| S
    S -->|"Dashboard monitoring<br/>Informasi okupansi<br/>Riwayat aktivitas parkir"| A

    P -->|"Simulasi kendaraan masuk<br/>Simulasi kendaraan keluar"| S
    S -->|"Informasi status slot<br/>Hasil simulasi parkir"| P

    U -->|"Permintaan informasi parkir<br/>Pencarian slot tersedia"| S
    S -->|"Informasi ketersediaan slot<br/>Denah dan rekomendasi parkir"| U

    style A fill:#123B66,color:#FFFFFF,stroke:#38BDF8,stroke-width:2px
    style P fill:#172554,color:#FFFFFF,stroke:#818CF8,stroke-width:2px
    style U fill:#312E81,color:#FFFFFF,stroke:#A78BFA,stroke-width:2px
    style S fill:#075985,color:#FFFFFF,stroke:#22D3EE,stroke-width:4px
```

---

# 02 — Gambaran Entitas Sistem

Sistem memiliki tiga entitas eksternal. Masing-masing entitas mempunyai peran dan kebutuhan informasi yang berbeda.

## A. Admin / Pengelola Parkir

<img src="https://img.shields.io/badge/ROLE-SYSTEM%20MANAGEMENT-2563EB?style=flat-square"/>

Admin merupakan pihak yang bertanggung jawab terhadap pengelolaan dan pemantauan area parkir melalui sistem.

**Aktivitas utama:**
- Mengatur status slot parkir.
- Mengelola informasi area parkir.
- Memantau jumlah slot kosong dan terisi.
- Melihat dashboard dan riwayat aktivitas parkir.

## B. Petugas Parkir

<img src="https://img.shields.io/badge/ROLE-PARKING%20OPERATIONS-0891B2?style=flat-square"/>

Petugas Parkir berperan dalam menjalankan simulasi aktivitas kendaraan pada area parkir. Setiap simulasi dapat menggambarkan perubahan kondisi slot pada peta digital.

**Aktivitas utama:**
- Menjalankan simulasi kendaraan masuk.
- Menjalankan simulasi kendaraan keluar.
- Memantau perubahan status slot.
- Melihat hasil simulasi parkir.

## C. Pengguna Area Parkir

<img src="https://img.shields.io/badge/ROLE-PARKING%20USER-7C3AED?style=flat-square"/>

Pengguna Area Parkir merupakan pihak yang memanfaatkan sistem untuk memperoleh informasi mengenai kondisi tempat parkir.

**Aktivitas utama:**
- Mencari tempat parkir yang tersedia.
- Melihat denah digital area parkir.
- Mengetahui ketersediaan slot.
- Melihat rekomendasi tempat parkir.

---

# 03 — Mekanisme Aliran Data

Aliran data menggambarkan informasi yang dikirimkan oleh setiap entitas ke dalam sistem serta informasi yang diberikan kembali oleh sistem.

<details open>
<summary><b>01. Aliran Data Admin / Pengelola Parkir</b></summary>

<kbd>DATA MASUK</kbd>

- Pengaturan status slot parkir.
- Pengelolaan area parkir.
- Permintaan monitoring.

<kbd>DATA KELUAR</kbd>

- Dashboard monitoring.
- Informasi jumlah slot kosong dan terisi.
- Informasi okupansi parkir.
- Riwayat aktivitas parkir.

</details>

<details open>
<summary><b>02. Aliran Data Petugas Parkir</b></summary>

<kbd>DATA MASUK</kbd>

- Simulasi kendaraan masuk.
- Simulasi kendaraan keluar.

<kbd>DATA KELUAR</kbd>

- Informasi status slot.
- Perubahan kondisi tempat parkir.
- Hasil simulasi kendaraan.

</details>

<details open>
<summary><b>03. Aliran Data Pengguna Area Parkir</b></summary>

<kbd>DATA MASUK</kbd>

- Permintaan informasi parkir.
- Pencarian slot tersedia.
- Permintaan rekomendasi parkir.

<kbd>DATA KELUAR</kbd>

- Informasi ketersediaan slot.
- Denah digital area parkir.
- Rekomendasi tempat parkir.

</details>

---

# 04 — Ringkasan Pertukaran Data

| Entitas | Data Masuk ke Sistem | Data Keluar dari Sistem |
|:---|:---|:---|
| Admin | Pengaturan dan permintaan monitoring | Dashboard dan riwayat aktivitas |
| Petugas | Simulasi kendaraan masuk/keluar | Status slot dan hasil simulasi |
| Pengguna | Pencarian dan permintaan informasi | Ketersediaan dan denah parkir |

---

# 05 — Representasi Area Parkir

Sistem Smart Parking Digital Twin menggunakan area simulasi yang terdiri dari **10 slot parkir**. Slot tersebut dibagi menjadi dua zona agar pemantauan area parkir lebih terstruktur.

<div align="center">

### DIGITAL PARKING AREA

</div>

| ZONA A | ZONA B |
|:---:|:---:|
| P01 | P06 |
| P02 | P07 |
| P03 | P08 |
| P04 | P09 |
| P05 | P10 |

<div align="center">

<img src="https://img.shields.io/badge/ZONA%20A-5%20SLOT-2563EB?style=for-the-badge"/>
<img src="https://img.shields.io/badge/ZONA%20B-5%20SLOT-0891B2?style=for-the-badge"/>

</div>

Pembagian ini membantu sistem menampilkan kondisi setiap slot berdasarkan kode tempat parkir. Dengan demikian, perubahan status tempat parkir dapat dipantau melalui peta digital.

---

# 06 — Hubungan Diagram dengan Sistem

Diagram Konteks ini menjadi dasar untuk memahami bagaimana sistem berinteraksi dengan pihak luar. Setiap entitas mempunyai kebutuhan informasi yang berbeda, tetapi seluruh proses tersebut terhubung melalui satu sistem utama.

Melalui rancangan ini, Smart Parking Digital Twin diharapkan dapat membantu proses pemantauan, pengelolaan, dan simulasi area parkir secara lebih terstruktur.

---

# 07 — Kesimpulan

Berdasarkan Diagram Konteks yang telah dibuat, Smart Parking Digital Twin berfungsi sebagai pusat pengelolaan informasi dan simulasi area parkir. Admin bertugas mengelola serta memantau sistem, petugas menjalankan simulasi kendaraan, sedangkan pengguna memperoleh informasi mengenai ketersediaan tempat parkir.

Hubungan antara ketiga entitas tersebut menggambarkan bagaimana data masuk dan keluar dari sistem sehingga aktivitas pemantauan area parkir dapat dilakukan melalui satu platform digital.

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:081426,50:123B66,100:312E81&height=120&section=footer&text=SMART%20PARKING%20DIGITAL%20TWIN&fontSize=20&fontColor=FFFFFF&animation=fadeIn" width="100%"/>

**KELOMPOK 08**

<sub>REKAYASA PERANGKAT LUNAK · SPRINT 02</sub>

</div>
