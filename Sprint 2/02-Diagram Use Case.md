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

*Gambaran kebutuhan fungsional sistem, hak akses aktor, dan interaksi proses pada Smart Parking Digital Twin.*

</div>

## ◈ 1. Deskripsi Diagram

Diagram Use Case merupakan pemodelan kebutuhan fungsional yang menjelaskan **siapa melakukan apa** di dalam sistem **Smart Parking Digital Twin** serta relasi antar-proses di dalamnya.

Sistem ini dirancang sebagai aplikasi monitoring dan simulasi area parkir berbasis web **tanpa perangkat keras sensor IoT fisik**. Area parkir terdiri dari **10 slot parkir** (`P01–P10` pada Zona A dan Zona B) dengan tiga status slot (**Tersedia**, **Terisi**, dan **Tidak Aktif**), di mana seluruh perubahan status dan riwayat aktivitas disimpan secara lokal pada sisi klien menggunakan *Browser LocalStorage*.

Terdapat tiga aktor utama yang berinteraksi dengan sistem, yaitu **Admin / Pengelola**, **Petugas Parkir**, dan **Pengguna Parkir**.

## ◈ 2. Visualisasi Diagram Use Case

<div align="center">

<img src="https://img.shields.io/badge/USE%20CASE%20MODEL-3%20AKTOR-0E7490?style=flat-square"/>
<img src="https://img.shields.io/badge/TOTAL-14%20USE%20CASE-2563EB?style=flat-square"/>
<img src="https://img.shields.io/badge/RELASI-INCLUDE-7C3AED?style=flat-square"/>

<br/>

<img src="./02-diagram%20use%20case.png" alt="Diagram Use Case Smart Parking Digital Twin" width="100%"/>

</div>

<div align="center">

| Notasi UML | Keterangan |
|:---:|:---|
| Garis Lurus (`—`) | Asosiasi antara aktor dengan use case yang dapat diakses |
| Garis Putus-Putus (`<<include>>`) | Use case utama selalu memanggil proses pembaruan status dan penyimpanan data |
| Kotak Sistem | Batas ruang lingkup fungsional aplikasi **Smart Parking Digital Twin** |

</div>

## ◈ 3. Identifikasi Aktor & Hak Akses

Tiga aktor memiliki hubungan langsung dengan sistem sesuai peran dan tanggung jawab masing-masing dalam pemantauan maupun simulasi parkir.

### <img src="https://img.shields.io/badge/01-ADMIN%20%2F%20PENGELOLA-2563EB?style=flat-square"/>

Admin / Pengelola bertanggung jawab mengatur konfigurasi area dan slot parkir, mengelola akun pengguna, memantau okupansi serta laporan riwayat, dan mereset data simulasi.

**Use Case yang Diakses:**
- Login ke Sistem (`UC1`).
- Melihat Dashboard & Okupansi (`UC3`) dan Melihat Denah Slot `P01–P10` (`UC4`).
- Melihat Riwayat & Laporan (`UC5`).
- Mengelola Data Area & Slot (`UC11`).
- Mengelola Akun Pengguna (`UC12`).
- Reset Data Simulasi (`UC13`).

### <img src="https://img.shields.io/badge/02-PETUGAS%20PARKIR-0891B2?style=flat-square"/>

Petugas Parkir berperan menjalankan operasional simulasi kendaraan masuk dan keluar serta mengubah status slot secara manual sesuai kondisi simulasi.

**Use Case yang Diakses:**
- Login ke Sistem (`UC1`).
- Melihat Dashboard & Okupansi (`UC3`) dan Melihat Denah Slot `P01–P10` (`UC4`).
- Melihat Riwayat & Laporan (`UC5`).
- Simulasi Kendaraan Masuk (`UC8`).
- Simulasi Kendaraan Keluar (`UC9`).
- Mengubah Status Slot Manual: Tersedia / Terisi / Tidak Aktif (`UC10`).

### <img src="https://img.shields.io/badge/03-PENGGUNA%20PARKIR-7C3AED?style=flat-square"/>

Pengguna Parkir memanfaatkan sistem untuk mendaftar/masuk, memantau ketersediaan slot melalui dashboard dan denah, mencari rekomendasi slot, serta melakukan pengecekan dan pemesanan slot.

**Use Case yang Diakses:**
- Login ke Sistem (`UC1`) dan Registrasi Akun (`UC2`).
- Melihat Dashboard & Okupansi (`UC3`) dan Melihat Denah Slot `P01–P10` (`UC4`).
- Mencari & Melihat Rekomendasi Slot (`UC6`).
- Cek & Pesan Slot Parkir (`UC7`).

## ◈ 4. Daftar & Deskripsi Use Case

| ID | Nama Use Case | Aktor | Deskripsi |
|:---|:---|:---|:---|
| UC1 | Login ke Sistem | Admin, Petugas, Pengguna | Masuk ke sistem sesuai peran masing-masing |
| UC2 | Registrasi Akun | Pengguna | Mendaftarkan akun baru untuk mengakses fitur pengguna |
| UC3 | Melihat Dashboard & Okupansi | Admin, Petugas, Pengguna | Melihat ringkasan total 10 slot, slot Tersedia, Terisi, Tidak Aktif, dan persentase okupansi |
| UC4 | Melihat Denah Slot (P01–P10) | Admin, Petugas, Pengguna | Melihat visualisasi denah 2D Zona A dan Zona B beserta status tiap slot |
| UC5 | Melihat Riwayat & Laporan | Admin, Petugas | Melihat catatan log perubahan status slot dan aktivitas kendaraan |
| UC6 | Mencari & Melihat Rekomendasi Slot | Pengguna | Mencari slot kosong dan melihat rekomendasi posisi slot terbaik |
| UC7 | Cek & Pesan Slot Parkir | Pengguna | Memeriksa ketersediaan slot kosong dan melakukan pemesanan slot |
| UC8 | Simulasi Kendaraan Masuk | Petugas | Mens
