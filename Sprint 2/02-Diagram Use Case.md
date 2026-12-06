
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
| UC8 | Simulasi Kendaraan Masuk | Petugas | Mensimulasikan kendaraan masuk ke slot yang berstatus **Tersedia** |
| UC9 | Simulasi Kendaraan Keluar | Petugas | Mensimulasikan kendaraan keluar dari slot yang berstatus **Terisi** |
| UC10 | Mengubah Status Slot Manual | Petugas | Mengubah status slot secara manual menjadi **Tersedia**, **Terisi**, atau **Tidak Aktif** |
| UC11 | Mengelola Data Area & Slot | Admin | Mengatur data zona dan konfigurasi slot pada Zona A (`P01–P05`) dan Zona B (`P06–P10`) |
| UC12 | Mengelola Akun Pengguna | Admin | Mengelola data akun Petugas dan Pengguna pada sistem |
| UC13 | Reset Data Simulasi | Admin | Mengembalikan seluruh status slot dan riwayat simulasi ke kondisi awal |
| UC14 | Memperbarui Status Slot & Menyimpan ke LocalStorage | Sistem *(Internal)* | Memperbarui status slot pada tampilan dan menyimpan data simulasi ke *Browser LocalStorage* |

## ◈ 5. Mekanisme Relasi Include (`<<include>>`)

Relasi `<<include>>` menunjukkan bahwa proses pada `UC14` **selalu dijalankan** setiap kali salah satu *use case* pengubah data dieksekusi:

<details>
<summary><b>01 — Cek & Pesan Slot Parkir (UC7)</b></summary>

- **Memanggil:** `UC14` (Memperbarui Status Slot & Menyimpan ke LocalStorage).
- **Penjelasan:** Saat pengguna berhasil memesan slot yang tersedia, status slot otomatis diperbarui dan disimpan ke *LocalStorage* browser beserta log riwayatnya.

</details>

<details>
<summary><b>02 — Simulasi Kendaraan Masuk & Keluar (UC8 & UC9)</b></summary>

- **Memanggil:** `UC14` (Memperbarui Status Slot & Menyimpan ke LocalStorage).
- **Penjelasan:** Simulasi kendaraan masuk mengubah status slot menjadi **Terisi**, sedangkan kendaraan keluar mengubahnya menjadi **Tersedia**, lalu menyimpannya ke *LocalStorage*.

</details>

<details>
<summary><b>03 — Ubah Status Manual & Reset Simulasi (UC10 & UC13)</b></summary>

- **Memanggil:** `UC14` (Memperbarui Status Slot & Menyimpan ke LocalStorage).
- **Penjelasan:** Perubahan status manual (*Tersedia / Terisi / Tidak Aktif*) oleh petugas maupun *reset* data simulasi oleh admin langsung disinkronkan ke *LocalStorage* agar data tetap konsisten.

</details>

## ◈ 6. Skenario Use Case Utama

| Skenario | Aktor | Kondisi Awal | Alur Singkat & Hasil |
|:---|:---|:---|:---|
| Simulasi Kendaraan Masuk (`UC8`) | Petugas Parkir | Slot berstatus **Tersedia** | Petugas memilih slot kosong → input data simulasi → status berubah **Terisi**, okupansi naik, dan tersimpan di *LocalStorage* (`UC14`) |
| Simulasi Kendaraan Keluar (`UC9`) | Petugas Parkir | Slot berstatus **Terisi** | Petugas memilih slot terisi → jalankan keluar → status kembali **Tersedia**, slot kosong bertambah, dan log tercatat (`UC14`) |
| Cek & Pesan Slot (`UC7`) | Pengguna Parkir | Terdapat slot **Tersedia** | Pengguna mengecek ketersediaan → memilih rekomendasi slot → konfirmasi pesan → status slot diperbarui dan tersimpan (`UC14`) |

## ◈ 7. Kesimpulan

Berdasarkan Diagram Use Case, sistem **Smart Parking Digital Twin** membagi hak akses secara terstruktur kepada **Admin / Pengelola**, **Petugas Parkir**, dan **Pengguna Parkir** tanpa memerlukan perangkat keras IoT fisik. Seluruh aktor dapat memantau dashboard dan denah 10 slot (`P01–P10`) dengan status **Tersedia**, **Terisi**, dan **Tidak Aktif**, sementara setiap aksi yang mengubah kondisi slot selalu diproses melalui `UC14` untuk memperbarui tampilan dan menyimpannya ke *Browser LocalStorage*.

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:080F1E,45:123B66,100:312E81&height=120&section=footer&text=SMART%20PARKING%20DIGITAL%20TWIN&fontSize=20&fontColor=FFFFFF&animation=fadeIn" width="100%"/>

**KELOMPOK 08 · REKAYASA PERANGKAT LUNAK**

<sub>SYSTEM ANALYSIS & DESIGN — SPRINT 02</sub>

</div>
