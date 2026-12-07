
<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Orbitron&weight=700&size=28&duration=3000&pause=1000&color=38BDF8&center=true&vCenter=true&width=800&lines=SMART+PARKING+DIGITAL+TWIN;SYSTEM+ANALYSIS+%26+DESIGN;SPRINT+02+-+KELOMPOK+08" width="100%"/>

<img src="https://img.shields.io/badge/PROJECT-SMART%20PARKING-2563EB?style=for-the-badge"/>
<img src="https://img.shields.io/badge/SPRINT-02-0891B2?style=for-the-badge"/>
<img src="https://img.shields.io/badge/TEAM-KELOMPOK%2008-7C3AED?style=for-the-badge"/>

### SISTEM MONITORING DAN SIMULASI AREA PARKIR BERBASIS DIGITAL TWIN

**SPRINT 02 · KELOMPOK 08**

</div>

---

## 01 — Pengertian

Activity Diagram merupakan diagram UML yang menggambarkan urutan aktivitas dalam suatu sistem, mulai dari proses awal hingga proses berakhir.

Pada proyek **Smart Parking Digital Twin**, diagram ini menjelaskan alur simulasi kendaraan masuk ke area parkir. Proses tersebut melibatkan Petugas sebagai pengguna dan Sistem Smart Parking sebagai pihak yang memproses setiap aktivitas.

## 02 — Tujuan

Activity Diagram dibuat untuk:

- Menggambarkan proses simulasi kendaraan masuk.
- Menjelaskan interaksi antara petugas dan sistem.
- Menunjukkan proses pemeriksaan ketersediaan slot.
- Menggambarkan perubahan status slot parkir.
- Menjelaskan penyimpanan riwayat dan pembaruan dashboard.

## 03 — Diagram Aktivitas

Diagram berikut menunjukkan alur simulasi kendaraan masuk pada sistem Smart Parking Digital Twin.

<div align="center">

<img src="./03-activity-diagram.png" width="100%" alt="Activity Diagram Smart Parking Digital Twin"/>

**Gambar 1. Activity Diagram Simulasi Kendaraan Masuk**

</div>

## 04 — Penjelasan Alur Aktivitas

### A. Proses Awal

**1. Membuka Halaman Smart Parking**

Petugas membuka website Smart Parking Digital Twin untuk mulai menggunakan sistem.

**2. Menampilkan Dashboard dan Peta Parkir**

Sistem menampilkan dashboard yang berisi informasi kondisi parkir dan peta visual slot parkir pada Zona A dan Zona B.

**3. Memilih Slot Parkir**

Petugas memilih salah satu slot parkir yang akan digunakan untuk simulasi kendaraan masuk.

### B. Pemeriksaan Ketersediaan Slot

**4. Memeriksa Status Slot**

Sistem memeriksa status slot yang telah dipilih untuk mengetahui apakah slot tersedia atau tidak.

**5. Keputusan Ketersediaan Slot**

Pada tahap ini terdapat dua kemungkinan:

- **Jika tidak tersedia:** Sistem menampilkan informasi bahwa slot tidak tersedia. Petugas kemudian memilih slot lainnya dan sistem melakukan pemeriksaan kembali.
- **Jika tersedia:** Proses dilanjutkan ke tahap memasukkan nomor plat kendaraan.

### C. Proses Kendaraan Masuk

**6. Memasukkan Nomor Plat Kendaraan**

Petugas memasukkan nomor plat kendaraan sebagai informasi kendaraan yang menggunakan slot parkir.

**7. Mengubah Status Slot**

Sistem mengubah status slot dari *Tersedia* menjadi *Terisi* berdasarkan simulasi yang dilakukan.

**8. Menyimpan Riwayat Aktivitas**

Sistem menyimpan informasi aktivitas simulasi ke dalam LocalStorage pada browser.

**9. Memperbarui Dashboard**

Sistem memperbarui tampilan dashboard dan peta parkir agar perubahan status slot dapat terlihat.

**10. Proses Selesai**

Setelah seluruh tahapan berhasil dilakukan, simulasi kendaraan masuk dinyatakan selesai.

## 05 — Aktor yang Terlibat

| Aktor | Peran |
|:---|:---|
| Petugas | Membuka sistem, memilih slot parkir, dan memasukkan nomor plat kendaraan. |
| Sistem Smart Parking | Memeriksa status slot, memperbarui data, menyimpan riwayat, dan menampilkan informasi parkir. |

## 06 — Aturan Proses

Beberapa aturan yang diterapkan dalam simulasi kendaraan masuk adalah:

- Slot berstatus **Tersedia** dapat digunakan.
- Slot berstatus **Terisi** tidak dapat digunakan oleh kendaraan lain.
- Slot berstatus **Tidak Aktif** tidak dapat digunakan selama belum diaktifkan kembali.
- Jika slot tidak tersedia, petugas harus memilih slot lainnya.
- Setelah simulasi berhasil, sistem memperbarui status slot dan menyimpan riwayat aktivitas.

## 07 — Kesimpulan

Activity Diagram ini menggambarkan proses simulasi kendaraan masuk pada Smart Parking Digital Twin secara terstruktur. Melalui diagram tersebut, dapat diketahui bagaimana petugas memilih slot parkir, bagaimana sistem memeriksa ketersediaannya, serta bagaimana perubahan status dan riwayat aktivitas diproses. Diagram ini menjadi gambaran alur kerja sistem sebelum proses implementasi lebih lanjut.

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:080F1E,45:123B66,100:312E81&height=120&section=footer&text=SMART%20PARKING%20DIGITAL%20TWIN&fontSize=20&fontColor=FFFFFF&animation=fadeIn" width="100%"/>

**KELOMPOK 08 · REKAYASA PERANGKAT LUNAK**

<sub>SYSTEM ANALYSIS & DESIGN — SPRINT 02</sub>

</div>
