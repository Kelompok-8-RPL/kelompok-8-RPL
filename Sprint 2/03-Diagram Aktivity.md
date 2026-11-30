# 🅿️ SMART PARKING DIGITAL TWIN

![Activity](https://img.shields.io/badge/SPRINT_2-ACTIVITY_DIAGRAM-9333EA?style=for-the-badge)
![Project](https://img.shields.io/badge/PROJECT-SMART_PARKING-2563EB?style=for-the-badge)

> **Dokumentasi Activity Diagram**
>
> Menggambarkan alur aktivitas dan pengambilan keputusan sistem berdasarkan ketersediaan slot parkir.

---

## 📌 01. Deskripsi Diagram

Activity Diagram merupakan diagram yang digunakan untuk menggambarkan urutan aktivitas atau proses kerja dalam suatu sistem.

Pada project **Smart Parking Digital Twin**, diagram ini menjelaskan aktivitas mulai dari pengguna membuka aplikasi, sistem melakukan pengecekan ketersediaan slot parkir, hingga menentukan tindakan berdasarkan hasil pemeriksaan tersebut.

## 🖼️ 02. Visualisasi Diagram

<p align="center">
  <img src="./Diagram%20aktivity.drawio.png" alt="Activity Diagram Smart Parking Digital Twin" width="700">
</p>

<p align="center">
  <em>Gambar 1. Activity Diagram Smart Parking Digital Twin</em>
</p>

---

## 🎯 03. Tujuan Diagram

Activity Diagram dibuat untuk:

- Menjelaskan tahapan aktivitas dalam sistem.
- Menggambarkan proses pengecekan ketersediaan slot parkir.
- Memperlihatkan pengambilan keputusan berdasarkan kondisi parkir.
- Menjelaskan tindakan sistem ketika slot tersedia maupun penuh.
- Mempermudah pemahaman terhadap alur kerja aplikasi.

---

## 🔄 04. Alur Aktivitas Sistem

### 🚀 A. Proses Memulai Aplikasi

Tahap awal dimulai ketika pengguna ingin mengetahui kondisi ketersediaan parkir.

Urutan aktivitas:

1. Pengguna memulai proses.
2. Pengguna membuka aplikasi Smart Parking.
3. Sistem melakukan pengecekan ketersediaan slot parkir.

### 🔍 B. Pemeriksaan Ketersediaan Slot

Setelah aplikasi dibuka, sistem melakukan pemeriksaan terhadap kondisi slot parkir.

Hasil pemeriksaan akan menentukan salah satu dari dua kondisi berikut:

### 🟢 C. Kondisi Pertama — Slot Parkir Tersedia

Apabila hasil pemeriksaan menunjukkan bahwa slot parkir masih tersedia, aktivitas dilanjutkan sebagai berikut:

1. Sistem mengalokasikan slot parkir.
2. Aplikasi menampilkan informasi slot parkir.
3. Pengguna menerima informasi mengenai lokasi parkir.
4. Pengguna menuju lokasi parkir.
5. Proses selesai.

**Hasil:** Pengguna mendapatkan informasi mengenai slot parkir yang tersedia dan lokasi parkir yang dapat dituju.

### 🔴 D. Kondisi Kedua — Slot Parkir Penuh

Apabila hasil pemeriksaan menunjukkan bahwa slot parkir sudah penuh, sistem menjalankan aktivitas alternatif.

Urutan aktivitas:

1. Aplikasi menampilkan pesan bahwa slot parkir penuh.
2. Pengguna menerima pemberitahuan bahwa parkir tidak tersedia.
3. Pengguna mencari slot parkir lain.
4. Proses selesai.

**Hasil:** Pengguna mengetahui bahwa parkir sudah penuh dan dapat mencari alternatif tempat parkir lainnya.

---

## ⚖️ 05. Pengambilan Keputusan

Pada Activity Diagram terdapat simbol keputusan (*decision*) yang digunakan untuk menentukan kelanjutan aktivitas berdasarkan hasil pengecekan slot parkir.

| Keputusan | Aktivitas Selanjutnya |
|---|---|
| 🟢 **Ya** | Sistem mengalokasikan slot, menampilkan informasi parkir, dan pengguna menuju lokasi parkir. |
| 🔴 **Tidak** | Aplikasi menampilkan pesan parkir penuh dan pengguna mencari slot parkir lain. |

---

## 📊 06. Ringkasan Hasil Aktivitas

| Kondisi | Respons Sistem | Hasil Akhir |
|---|---|---|
| 🟢 Slot tersedia | Mengalokasikan dan menampilkan informasi slot. | Pengguna menuju lokasi parkir. |
| 🔴 Slot penuh | Menampilkan pemberitahuan parkir penuh. | Pengguna mencari parkir lain. |

---

## 📝 07. Kesimpulan

Berdasarkan Activity Diagram, sistem Smart Parking Digital Twin memiliki alur aktivitas yang dimulai dari pengguna membuka aplikasi hingga sistem menentukan tindakan berdasarkan ketersediaan slot parkir.

Sistem memiliki dua kemungkinan proses. Ketika slot parkir tersedia, sistem akan mengalokasikan slot dan menampilkan informasi lokasi parkir kepada pengguna. Sementara itu, ketika parkir penuh, aplikasi akan memberikan pemberitahuan agar pengguna dapat mencari tempat parkir lain.

Dengan adanya Activity Diagram, proses kerja sistem dapat digambarkan secara lebih terstruktur dan menjadi acuan dalam tahap perancangan serta pengembangan aplikasi Smart Parking Digital Twin.

---

<div align="center">

**SMART PARKING DIGITAL TWIN**

*Smart Monitoring • Parking Availability • Digital Parking System*

<sub>Dokumentasi Rekayasa Perangkat Lunak — Sprint 2</sub>

</div>
