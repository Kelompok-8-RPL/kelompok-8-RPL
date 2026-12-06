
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

*Gambaran interaksi aktor dengan fungsi sistem pada Smart Parking Digital Twin.*

</div>

## ◈ 1. Deskripsi Diagram

Use Case Diagram merupakan salah satu diagram UML yang digunakan untuk menggambarkan hubungan antara aktor dengan fungsi-fungsi yang tersedia di dalam suatu sistem.

Pada proyek **Smart Parking Digital Twin**, diagram ini menjelaskan interaksi antara Admin/Pengelola, Petugas Parkir, dan Pengguna Parkir dengan aplikasi simulasi area parkir berbasis web.

Sistem ini memiliki 10 slot parkir yang terbagi menjadi dua zona, yaitu Zona A (`P01–P05`) dan Zona B (`P06–P10`). Setiap slot memiliki tiga kemungkinan status, yaitu **Tersedia**, **Terisi**, dan **Tidak Aktif**. Informasi perubahan kondisi parkir disimpan melalui *Browser LocalStorage*.

## ◈ 2. Visualisasi Diagram Use Case

<div align="center">

<img src="https://img.shields.io/badge/UML%20MODEL-USE%20CASE-0E7490?style=flat-square"/>
<img src="https://img.shields.io/badge/ACTORS-03-2563EB?style=flat-square"/>
<img src="https://img.shields.io/badge/USE%20CASES-13-7C3AED?style=flat-square"/>

<br/>

<img src="./02-diagram%20use%20case.png" alt="Diagram Use Case Smart Parking Digital Twin" width="100%"/>

<sub>Gambar 2. Diagram Use Case Smart Parking Digital Twin</sub>

</div>

### Keterangan Notasi UML

| Simbol | Keterangan |
|:---:|---|
| Stick Figure | Aktor yang berinteraksi dengan sistem |
| Oval | Fungsi atau layanan yang disediakan sistem |
| Garis Asosiasi | Hubungan antara aktor dengan fungsi sistem |
| System Boundary | Batas ruang lingkup aplikasi Smart Parking Digital Twin |

## ◈ 3. Identifikasi Aktor dan Hak Akses

### <img src="https://img.shields.io/badge/01-ADMIN%20%2F%20PENGELOLA-2563EB?style=flat-square"/>

Admin/Pengelola bertanggung jawab memantau kondisi area parkir dan mengelola beberapa fungsi simulasi pada sistem.

**Aktivitas:**
- Melihat dashboard dan informasi okupansi parkir.
- Melihat denah serta status seluruh slot.
- Mengubah status slot parkir.
- Menjalankan preset kondisi parkir.
- Mengatur status slot tidak aktif.
- Melihat, mengekspor, dan menghapus riwayat aktivitas.

### <img src="https://img.shields.io/badge/02-PETUGAS%20PARKIR-0891B2?style=flat-square"/>

Petugas Parkir berperan dalam menjalankan simulasi aktivitas kendaraan serta memantau perubahan kondisi slot parkir.

**Aktivitas:**
- Melihat dashboard dan denah parkir.
- Mencari slot atau plat kendaraan.
- Menjalankan simulasi kendaraan masuk.
- Menjalankan simulasi kendaraan keluar.
- Mengubah status slot sesuai kondisi simulasi.
- Melihat riwayat aktivitas parkir.

### <img src="https://img.shields.io/badge/03-PENGGUNA%20PARKIR-7C3AED?style=flat-square"/>

Pengguna Parkir dapat memanfaatkan sistem untuk memperoleh informasi mengenai kondisi dan ketersediaan slot parkir.

**Aktivitas:**
- Melihat dashboard dan informasi okupansi.
- Melihat denah serta status slot parkir.
- Mencari slot parkir berdasarkan informasi yang tersedia.
- Melihat rekomendasi slot parkir.
- Memeriksa ketersediaan slot untuk proses reservasi simulasi.

## ◈ 4. Daftar dan Deskripsi Use Case

| ID | Nama Use Case | Aktor | Deskripsi |
|:---:|---|---|---|
| UC1 | Melihat Dashboard | Admin, Petugas, Pengguna | Menampilkan ringkasan informasi dan kondisi area parkir. |
| UC2 | Melihat Denah dan Status Slot | Semua Aktor | Menampilkan denah digital Zona A dan Zona B beserta kondisi setiap slot. |
| UC3 | Mencari Slot / Plat Kendaraan | Petugas, Pengguna | Membantu menemukan slot berdasarkan kode slot atau informasi kendaraan. |
| UC4 | Melihat Rekomendasi Slot | Pengguna | Menampilkan pilihan slot berdasarkan ketersediaan. |
| UC5 | Mengecek Ketersediaan Slot | Pengguna | Memeriksa kondisi slot sebelum melakukan reservasi simulasi. |
| UC6 | Simulasi Kendaraan Masuk | Petugas | Mensimulasikan kendaraan yang memasuki area parkir. |
| UC7 | Simulasi Kendaraan Keluar | Petugas | Mensimulasikan kendaraan yang meninggalkan area parkir. |
| UC8 | Mengubah Status Slot | Admin, Petugas | Memperbarui status slot menjadi tersedia, terisi, atau tidak aktif. |
| UC9 | Menjalankan Preset Kondisi Parkir | Admin | Menggunakan pilihan preset untuk mengatur kondisi simulasi parkir. |
| UC10 | Mengatur Status Tidak Aktif | Admin | Mengatur slot yang tidak dapat digunakan dalam simulasi. |
| UC11 | Melihat Riwayat Aktivitas | Admin, Petugas | Menampilkan catatan perubahan status dan aktivitas parkir. |
| UC12 | Mengekspor Riwayat JSON | Admin | Mengunduh data riwayat aktivitas dalam format JSON. |
| UC13 | Menghapus Riwayat Aktivitas | Admin | Menghapus catatan riwayat aktivitas pada sistem. |

## ◈ 5. Skenario Ringkas Use Case Utama

<details>
<summary><b>UC6 — Simulasi Kendaraan Masuk</b></summary>

- **Aktor:** Petugas Parkir.
- **Kondisi Awal:** Terdapat slot dengan status Tersedia.
- **Alur:** Petugas memilih slot yang tersedia → menjalankan simulasi kendaraan masuk → sistem memperbarui status slot menjadi Terisi → aktivitas dicatat dalam riwayat.
- **Hasil Akhir:** Status slot berubah menjadi Terisi dan data simulasi diperbarui.

</details>

<details>
<summary><b>UC7 — Simulasi Kendaraan Keluar</b></summary>

- **Aktor:** Petugas Parkir.
- **Kondisi Awal:** Terdapat slot dengan status Terisi.
- **Alur:** Petugas memilih slot yang terisi → menjalankan simulasi kendaraan keluar → sistem mengubah status slot menjadi Tersedia → aktivitas dicatat dalam riwayat.
- **Hasil Akhir:** Slot kembali tersedia untuk simulasi parkir berikutnya.

</details>

<details>
<summary><b>UC4 dan UC5 — Rekomendasi dan Ketersediaan Slot</b></summary>

- **Aktor:** Pengguna Parkir.
- **Kondisi Awal:** Pengguna membuka halaman informasi parkir.
- **Alur:** Pengguna melihat denah → memeriksa status slot → mencari slot yang tersedia → sistem menampilkan rekomendasi berdasarkan kondisi slot.
- **Hasil Akhir:** Pengguna memperoleh informasi ketersediaan slot untuk proses reservasi simulasi.

</details>

<details>
<summary><b>UC9 dan UC10 — Pengelolaan Kondisi Parkir</b></summary>

- **Aktor:** Admin/Pengelola.
- **Alur:** Admin memilih fitur preset atau pengaturan status tidak aktif → menentukan kondisi yang ingin diterapkan → sistem memperbarui data simulasi → perubahan ditampilkan pada denah parkir.
- **Hasil Akhir:** Kondisi slot pada area parkir diperbarui sesuai pengaturan simulasi.

</details>

## ◈ 6. Pembagian Area Parkir

Area parkir pada sistem Smart Parking Digital Twin dibagi menjadi dua zona dengan total 10 slot.

<div align="center">

| ZONA A | ZONA B |
|:---:|:---:|
| P01 · P02 · P03 | P06 · P07 · P08 |
| P04 · P05 | P09 · P10 |
| **5 SLOT** | **5 SLOT** |

<img src="https://img.shields.io/badge/TOTAL-10%20PARKING%20SLOTS-2563EB?style=for-the-badge"/>

</div>

## ◈ 7. Kesimpulan

Berdasarkan Use Case Diagram, sistem Smart Parking Digital Twin memiliki sejumlah fungsi yang mendukung pemantauan dan simulasi aktivitas parkir. Admin/Pengelola, Petugas Parkir, dan Pengguna Parkir memiliki aktivitas yang berbeda sesuai kebutuhan interaksi dengan sistem. Seluruh proses simulasi dilakukan melalui aplikasi berbasis web dengan penyimpanan data menggunakan Browser LocalStorage. Diagram ini menjadi dasar untuk memahami kebutuhan fungsional sistem sebelum dilanjutkan ke perancangan aktivitas dan interaksi secara lebih terperinci.

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:080F1E,45:123B66,100:312E81&height=120&section=footer&text=SMART%20PARKING%20DIGITAL%20TWIN&fontSize=20&fontColor=FFFFFF&animation=fadeIn" width="100%"/>

**KELOMPOK 08 · REKAYASA PERANGKAT LUNAK**

<sub>SYSTEM ANALYSIS & DESIGN — SPRINT 02</sub>

</div>
