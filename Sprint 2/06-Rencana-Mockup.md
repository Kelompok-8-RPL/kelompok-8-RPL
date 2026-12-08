
<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Orbitron&weight=700&size=28&duration=3000&pause=1000&color=38BDF8&center=true&vCenter=true&width=800&lines=SMART+PARKING+DIGITAL+TWIN;DIAGRAM+ACTIVITY;SPRINT+02+-+KELOMPOK+08" width="100%"/>

<img src="https://img.shields.io/badge/PROJECT-SMART%20PARKING-2563EB?style=for-the-badge"/>
<img src="https://img.shields.io/badge/SPRINT-02-0891B2?style=for-the-badge"/>
<img src="https://img.shields.io/badge/DIAGRAM-ACTIVITY-7C3AED?style=for-the-badge"/>

# SMART PARKING DIGITAL TWIN

**RANCANGAN ANTARMUKA DAN PENGALAMAN PENGGUNA**

<sub>USER INTERFACE DESIGN · USER EXPERIENCE · SYSTEM PROTOTYPE</sub>

---

## ◈ 01 — GAMBARAN UMUM

Rencana mockup ini merupakan gambaran awal dari tampilan antarmuka sistem **Smart Parking Digital Twin**. Perancangan dilakukan untuk memperlihatkan bagaimana pengguna berinteraksi dengan sistem dalam memantau kondisi area parkir, melihat ketersediaan slot, serta melakukan simulasi aktivitas kendaraan.

Tampilan dirancang dengan konsep dashboard digital yang mengutamakan kemudahan penggunaan, informasi yang mudah dibaca, dan navigasi yang sederhana.

### Tujuan Perancangan

- Memberikan gambaran visual sebelum sistem dikembangkan lebih lanjut.
- Mempermudah pengguna dalam memahami informasi area parkir.
- Menampilkan kondisi slot parkir secara lebih terstruktur.
- Menyediakan tampilan simulasi kendaraan masuk dan keluar.
- Menyesuaikan desain antarmuka dengan fungsi sistem yang dikembangkan.

---

## ◈ 02 — RANCANGAN TAMPILAN MOCKUP

Mockup dibagi menjadi tiga bagian utama untuk memperlihatkan rancangan antarmuka sistem secara keseluruhan.

### 01. Dashboard dan Monitoring

<p align="center">
  <img src="./mockup-ui-smart-parking-1.png" width="90%" alt="Mockup Dashboard Smart Parking"/>
</p>

Bagian ini menggambarkan halaman utama yang menampilkan ringkasan kondisi parkir, jumlah slot tersedia, slot terisi, slot tidak aktif, serta informasi aktivitas parkir.

### 02. Denah dan Informasi Slot Parkir

<p align="center">
  <img src="./mockup-ui-smart-parking-2.png" width="90%" alt="Mockup Denah dan Informasi Slot Parkir"/>
</p>

Bagian ini memperlihatkan rancangan visual area parkir berdasarkan pembagian zona. Pengguna dapat melihat kondisi setiap slot dan memperoleh informasi lebih lanjut mengenai slot yang dipilih.

### 03. Simulasi dan Pengelolaan Parkir

<p align="center">
  <img src="./mockup-ui-smart-parking-3.png" width="90%" alt="Mockup Simulasi dan Pengelolaan Parkir"/>
</p>

Bagian ini menggambarkan fitur pengelolaan parkir, seperti simulasi kendaraan masuk dan keluar, pengaturan status slot, serta pencatatan aktivitas parkir.

---

## ◈ 03 — KOMPONEN ANTARMUKA

Berikut merupakan komponen utama yang direncanakan dalam sistem Smart Parking Digital Twin.

| No. | Komponen | Fungsi |
|:--:|---|---|
| 01 | Dashboard | Menampilkan ringkasan kondisi parkir |
| 02 | Digital Parking Map | Menampilkan denah dan posisi slot |
| 03 | Slot Information | Menampilkan informasi setiap slot |
| 04 | Vehicle Simulation | Simulasi kendaraan masuk dan keluar |
| 05 | Slot Management | Mengatur status ketersediaan slot |
| 06 | Activity History | Menampilkan riwayat aktivitas parkir |
| 07 | Search & Filter | Membantu pencarian slot dan penyaringan status |
| 08 | Slot Recommendation | Memberikan rekomendasi slot tersedia |
| 09 | Parking Settings | Mengatur kondisi dan skenario parkir |
| 10 | Data Export | Mengekspor data aktivitas dalam format JSON |

---

## ◈ 04 — STATUS SLOT PARKIR

Sistem menggunakan tiga status utama untuk membedakan kondisi setiap slot parkir.

| Status | Keterangan |
|---|---|
| 🟢 Tersedia | Slot dapat digunakan |
| 🔴 Terisi | Slot sedang digunakan kendaraan |
| 🟡 Tidak Aktif | Slot tidak dapat digunakan sementara |

### Pembagian Zona Parkir

| Zona | Kode Slot | Jumlah |
|---|---|:--:|
| Zona A | P01 – P05 | 5 |
| Zona B | P06 – P10 | 5 |
| **Total** | **P01 – P10** | **10** |

---

## ◈ 05 — ALUR INTERAKSI PENGGUNA

Alur berikut menggambarkan proses penggunaan sistem dari halaman utama hingga pengelolaan kondisi parkir.

```mermaid
flowchart TD
    A([Mulai]) --> B[Dashboard]
    B --> C[Melihat Ringkasan Parkir]
    C --> D[Memilih Menu Denah Parkir]
    D --> E[Melihat Kondisi Slot]
    E --> F{Slot Dipilih?}
    F -->|Ya| G[Melihat Detail Slot]
    F -->|Tidak| D
    G --> H{Aksi Pengguna}
    H -->|Simulasi Kendaraan| I[Proses Kendaraan Masuk/Keluar]
    H -->|Pengaturan Slot| J[Mengubah Status Slot]
    H -->|Riwayat| K[Melihat Aktivitas Parkir]
    I --> L[Memperbarui Data]
    J --> L
    K --> B
    L --> B
    B --> M([Selesai])
```

---

## ◈ 06 — KONSEP PENGALAMAN PENGGUNA

Perancangan UI/UX memperhatikan beberapa hal berikut:

- **Sederhana:** Menu disusun agar mudah dipahami pengguna.
- **Informatif:** Informasi jumlah dan status slot ditampilkan dengan jelas.
- **Konsisten:** Penggunaan warna dan komponen dibuat seragam.
- **Interaktif:** Pengguna dapat melakukan simulasi dan mengubah kondisi parkir.
- **Responsif:** Tampilan dirancang agar dapat menyesuaikan ukuran layar perangkat.

---

## ◈ 07 — HUBUNGAN MOCKUP DENGAN SISTEM

Mockup ini menjadi acuan visual dalam pengembangan sistem Smart Parking Digital Twin. Setiap rancangan disesuaikan dengan fitur yang akan diterapkan pada aplikasi.

Sistem yang dikembangkan merupakan simulasi digital berbasis web. Perubahan status slot dan aktivitas kendaraan dilakukan melalui interaksi pengguna, kemudian disimpan menggunakan LocalStorage pada browser.

Dengan demikian, sistem ini berfokus pada monitoring dan simulasi kondisi parkir, bukan pengendalian perangkat parkir fisik secara langsung.

---

## ◈ 08 — CATATAN PENGEMBANGAN

Beberapa rancangan tampilan dapat mengalami penyesuaian selama proses implementasi. Penyesuaian dilakukan berdasarkan kebutuhan sistem dan kesesuaian antara desain dengan fitur yang benar-benar tersedia.

Mockup merupakan pedoman perancangan antarmuka, sehingga tidak semua elemen konseptual harus menjadi fitur terpisah dalam implementasi akhir.

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:080F1E,45:123B66,100:312E81&height=120&section=footer&text=SMART%20PARKING%20DIGITAL%20TWIN&fontSize=20&fontColor=FFFFFF&animation=fadeIn" width="100%"/>

**KELOMPOK 08 · REKAYASA PERANGKAT LUNAK**

<sub>SYSTEM ANALYSIS & DESIGN — SPRINT 02</sub>

</div>
