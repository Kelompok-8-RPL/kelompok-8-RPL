<div align="center">

<img src="[https://readme-typing-svg.demolab.com?font=Orbitron&weight=700&size=28&duration=3000&pause=1000&color=38BDF8¢er=true&vCenter=true&width=800&lines=SMART+PARKING+DIGITAL+TWIN;SYSTEM+ANALYSIS+%26+DESIGN;SPRINT+02+-+KELOMPOK+08](https://readme-typing-svg.demolab.com?font=Orbitron&weight=700&size=28&duration=3000&pause=1000&color=38BDF8¢er=true&vCenter=true&width=800&lines=SMART+PARKING+DIGITAL+TWIN;SYSTEM+ANALYSIS+%26+DESIGN;SPRINT+02+-+KELOMPOK+08)" width="100%"/>

<img src="[https://img.shields.io/badge/PROJECT-SMART%20PARKING-2563EB?style=for-the-badge](https://img.shields.io/badge/PROJECT-SMART%20PARKING-2563EB?style=for-the-badge)"/>
<img src="[https://img.shields.io/badge/SPRINT-02-0891B2?style=for-the-badge](https://img.shields.io/badge/SPRINT-02-0891B2?style=for-the-badge)"/>
<img src="[https://img.shields.io/badge/TEAM-KELOMPOK%2008-7C3AED?style=for-the-badge](https://img.shields.io/badge/TEAM-KELOMPOK%2008-7C3AED?style=for-the-badge)"/>

**SISTEM MONITORING DAN SIMULASI AREA PARKIR BERBASIS DIGITAL TWIN**

</div>

---

<div align="center">

<img src="[https://img.shields.io/badge/02-USE%20CASE-2563EB?style=for-the-badge](https://img.shields.io/badge/02-USE%20CASE-2563EB?style=for-the-badge)"/>

# DIAGRAM USE CASE

*Gambaran interaksi aktor dengan fungsi sistem pada Smart Parking Digital Twin.*

</div>

## ◈ 1. Deskripsi Diagram

Diagram Use Case menggambarkan hubungan interaksi antara aktor dan fitur/fungsi yang ada di dalam sistem **Smart Parking Digital Twin**.

Sistem ini dirancang sebagai aplikasi simulasi dan pemantauan area parkir berbasis web **tanpa perangkat keras sensor IoT fisik**. Area simulasi terdiri dari **10 slot parkir** (`P01–P10` pada Zona A dan Zona B) dengan tiga status slot (**Tersedia**, **Terisi**, dan **Tidak Aktif**), di mana data slot dan riwayat aktivitas disimpan pada *Browser LocalStorage* di sisi klien.

Terdapat tiga aktor yang berinteraksi dengan sistem, yaitu **Admin / Pengelola**, **Petugas Parkir**, dan **Pengguna Parkir**.

## ◈ 2. Visualisasi Diagram Use Case

<div align="center">

<img src="[https://img.shields.io/badge/USE%20CASE%20MODEL-3%20AKTOR-0E7490?style=flat-square](https://img.shields.io/badge/USE%20CASE%20MODEL-3%20AKTOR-0E7490?style=flat-square)"/>
<img src="[https://img.shields.io/badge/TOTAL-13%20USE%20CASE-2563EB?style=flat-square](https://img.shields.io/badge/TOTAL-13%20USE%20CASE-2563EB?style=flat-square)"/>
<img src="[https://img.shields.io/badge/SYSTEM-DIGITAL%20TWIN-7C3AED?style=flat-square](https://img.shields.io/badge/SYSTEM-DIGITAL%20TWIN-7C3AED?style=flat-square)"/>

<br/>

<img src="./02-diagram%20use%20case.png" alt="Diagram Use Case Smart Parking Digital Twin" width="100%"/>

</div>

<div align="center">

| Notasi UML | Keterangan |
|:---:|:---|
| Aktor | Peran pengguna yang berinteraksi dengan sistem |
| Oval Use Case | Fungsi atau layanan yang disediakan sistem |
| Garis Asosiasi | Hubungan interaksi antara aktor dan use case |
| Kotak Sistem | Batas ruang lingkup sistem **Smart Parking Digital Twin** |

</div>

## ◈ 3. Identifikasi Aktor & Hak Akses

### <img src="[https://img.shields.io/badge/01-ADMIN%20%2F%20PENGELOLA-2563EB?style=flat-square](https://img.shields.io/badge/01-ADMIN%20%2F%20PENGELOLA-2563EB?style=flat-square)"/>

Mengelola konfigurasi area dan slot, mengelola akun pengguna, memantau laporan/riwayat, serta mereset data simulasi.

- **Akses:** `UC1` (Login ke Sistem), `UC3` (Melihat Dashboard & Okupansi), `UC4` (Melihat Denah Slot `P01–P10`), `UC5` (Melihat Riwayat & Laporan), `UC11` (Mengelola Data Area & Slot), `UC12` (Mengelola Akun Pengguna), dan `UC13` (Reset Data Simulasi).

### <img src="[https://img.shields.io/badge/02-PETUGAS%20PARKIR-0891B2?style=flat-square](https://img.shields.io/badge/02-PETUGAS%20PARKIR-0891B2?style=flat-square)"/>

Menjalankan simulasi kendaraan masuk dan keluar serta mengubah status slot secara manual.

- **Akses:** `UC1` (Login ke Sistem), `UC3` (Melihat Dashboard & Okupansi), `UC4` (Melihat Denah Slot `P01–P10`), `UC5` (Melihat Riwayat & Laporan), `UC8` (Simulasi Kendaraan Masuk), `UC9` (Simulasi Kendaraan Keluar), dan `UC10` (Mengubah Status Slot Manual: *Tersedia / Terisi / Tidak Aktif*).

### <img src="[https://img.shields.io/badge/03-PENGGUNA%20PARKIR-7C3AED?style=flat-square](https://img.shields.io/badge/03-PENGGUNA%20PARKIR-7C3AED?style=flat-square)"/>

Mendaftar/masuk ke sistem, memantau dashboard dan denah, mencari rekomendasi slot, serta mengecek dan memesan slot.

- **Akses:** `UC1` (Login ke Sistem), `UC2` (Registrasi Akun), `UC3` (Melihat Dashboard & Okupansi), `UC4` (Melihat Denah Slot `P01–P10`), `UC6` (Mencari & Melihat Rekomendasi Slot), dan `UC7` (Cek & Pesan Slot Parkir).

## ◈ 4. Daftar & Deskripsi Use Case

| ID | Nama Use Case | Aktor | Deskripsi |
|:---|:---|:---|:---|
| UC1 | Login ke Sistem | Admin, Petugas, Pengguna | Masuk ke sistem menggunakan akun terdaftar |
| UC2 | Registrasi Akun | Pengguna | Mendaftarkan akun baru untuk pengguna area parkir |
| UC3 | Melihat Dashboard & Okupansi | Admin, Petugas, Pengguna | Melihat total slot, jumlah slot Tersedia, Terisi, Tidak Aktif, dan okupansi |
| UC4 | Melihat Denah Slot (P01–P10) | Admin, Petugas, Pengguna | Melihat denah digital Zona A (`P01–P05`) dan Zona B (`P06–P10`) beserta status tiap slot |
| UC5 | Melihat Riwayat & Laporan | Admin, Petugas | Melihat catatan log perubahan status slot dan aktivitas simulasi |
| UC6 | Mencari & Melihat Rekomendasi Slot | Pengguna | Mencari slot kosong dan melihat rekomendasi slot yang tersedia |
| UC7 | Cek & Pesan Slot Parkir | Pengguna | Memeriksa ketersediaan slot kosong dan melakukan pemesanan slot |
| UC8 | Simulasi Kendaraan Masuk | Petugas | Mensimulasikan kendaraan masuk ke slot berstatus **Tersedia** |
| UC9 | Simulasi Kendaraan Keluar | Petugas | Mensimulasikan kendaraan keluar dari slot berstatus **Terisi** |
| UC10 | Mengubah Status Slot Manual | Petugas | Mengubah status slot secara manual ke **Tersedia**, **Terisi**, atau **Tidak Aktif** |
| UC11 | Mengelola Data Area & Slot | Admin | Mengatur konfigurasi area dan data slot pada Zona A dan Zona B |
| UC12 | Mengelola Akun Pengguna | Admin | Mengelola data akun Petugas dan Pengguna pada sistem |
| UC13 | Reset Data Simulasi | Admin | Mengembalikan data simulasi slot dan riwayat ke kondisi awal |

## ◈ 5. Penjelasan Alur & Skenario Use Case

<details>
<summary><b>01 — Ruang Lingkup & Penyimpanan LocalStorage</b></summary>

- Sistem berjalan sebagai aplikasi web simulasi **tanpa sensor IoT fisik** dengan **10 slot parkir** (`P01–P10` pada Zona A & Zona B).
- Status slot terbagi menjadi **Tersedia**, **Terisi**, dan **Tidak Aktif**.
- Setiap perubahan status slot, perhitungan okupansi, dan log riwayat aktivitas disimpan pada *Browser LocalStorage* di sisi klien.

</details>

<details>
<summary><b>02 — Cek & Pesan Slot Parkir (UC6 & UC7 — Pengguna Parkir)</b></summary>

- **Kondisi Awal:** Pengguna sudah login (`UC1`) dan membuka dashboard atau denah slot (`UC3`, `UC4`).
- **Alur:** Pengguna mencari slot kosong dan melihat rekomendasi slot (`UC6`) → mengecek ketersediaan slot → memilih slot dan mengonfirmasi pemesanan (`UC7`) → sistem memperbarui status slot dan menyimpannya ke *LocalStorage*.
- **Alternatif:** Jika seluruh slot sedang tidak tersedia/penuh, sistem menampilkan notifikasi parkir penuh.

</details>

<details>
<summary><b>03 — Simulasi Kendaraan Masuk & Keluar (UC8 & UC9 — Petugas Parkir)</b></summary>

- **Kondisi Awal:** Petugas sudah login (`UC1`).
- **Alur Masuk (`UC8`):** Petugas memilih slot berstatus **Tersedia** → menjalankan simulasi kendaraan masuk → status slot berubah menjadi **Terisi**, riwayat tercatat, dan data tersimpan di *LocalStorage*.
- **Alur Keluar (`UC9`):** Petugas memilih slot berstatus **Terisi** → menjalankan simulasi kendaraan keluar → status slot kembali menjadi **Tersedia**, riwayat tercatat, dan data tersimpan di *LocalStorage*.

</details>

<details>
<summary><b>04 — Ubah Status Manual, Kelola Area/Akun & Reset Simulasi (UC10–UC13)</b></summary>

- **Ubah Status Manual (`UC10`):** Petugas mengubah status slot secara langsung ke **Tersedia**, **Terisi**, atau **Tidak Aktif** sesuai skenario simulasi.
- **Kelola Area/Slot & Akun (`UC11`, `UC12`):** Admin mengatur zona serta data slot `P01–P10` dan mengelola data akun pada sistem.
- **Reset Data Simulasi (`UC13`):** Admin mengembalikan seluruh status slot dan log riwayat ke kondisi awal simulasi.

</details>

## ◈ 6. Kesimpulan

Diagram Use Case ini memetakan hak akses dan fungsi sistem **Smart Parking Digital Twin** untuk **Admin / Pengelola**, **Petugas Parkir**, dan **Pengguna Parkir** secara selaras dengan **Diagram Konteks (01)** serta materi pemodelan UML. Seluruh perubahan status slot (`Tersedia`, `Terisi`, `Tidak Aktif`) pada 10 slot (`P01–P10`) diproses pada aplikasi web simulasi tanpa IoT dan tersimpan pada *Browser LocalStorage*.

---

<div align="center">

<img src="[https://capsule-render.vercel.app/api?type=waving&color=0:080F1E,45:123B66,100:312E81&height=120§ion=footer&text=SMART%20PARKING%20DIGITAL%20TWIN&fontSize=20&fontColor=FFFFFF&animation=fadeIn](https://capsule-render.vercel.app/api?type=waving&color=0:080F1E,45:123B66,100:312E81&height=120§ion=footer&text=SMART%20PARKING%20DIGITAL%20TWIN&fontSize=20&fontColor=FFFFFF&animation=fadeIn)" width="100%"/>

**KELOMPOK 08 · REKAYASA PERANGKAT LUNAK**

<sub>SYSTEM ANALYSIS & DESIGN — SPRINT 02</sub>

</div>
