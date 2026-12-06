
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:080F1E,50:1D4ED8,100:7C3AED&height=180&section=header&text=USE%20CASE%20DIAGRAM&fontSize=35&fontColor=FFFFFF&animation=fadeIn&fontAlignY=38&desc=SMART%20PARKING%20DIGITAL%20TWIN&descAlignY=58&descSize=16" width="100%"/>

# SMART PARKING DIGITAL TWIN
### Sistem Monitoring dan Simulasi Area Parkir Berbasis Digital Twin

![SPRINT](https://img.shields.io/badge/SPRINT-02-2563EB?style=for-the-badge)
![UML](https://img.shields.io/badge/DIAGRAM-USE%20CASE-06B6D4?style=for-the-badge)
![KELOMPOK](https://img.shields.io/badge/KELOMPOK-08-7C3AED?style=for-the-badge)

</div>

---

## 1. Deskripsi Diagram

Use Case Diagram merupakan salah satu diagram UML yang digunakan untuk menggambarkan hubungan antara aktor dengan fungsi-fungsi yang tersedia di dalam sistem.

Pada proyek Smart Parking Digital Twin, diagram ini menjelaskan bagaimana Admin/Pengelola, Petugas Parkir, dan Pengguna Parkir berinteraksi dengan sistem untuk melakukan pemantauan serta simulasi aktivitas parkir.

## 2. Tujuan Diagram

- Menggambarkan fungsi utama sistem parkir digital.
- Menjelaskan hubungan antara aktor dan sistem.
- Menunjukkan aktivitas yang dapat dilakukan setiap aktor.
- Menjadi gambaran kebutuhan fungsional sistem.

## 3. Identifikasi Aktor

| No. | Aktor | Deskripsi |
|---|---|---|
| 1 | Admin/Pengelola | Mengelola kondisi slot, preset parkir, dan riwayat aktivitas. |
| 2 | Petugas Parkir | Memantau area parkir serta menjalankan simulasi kendaraan masuk dan keluar. |
| 3 | Pengguna Parkir | Melihat denah, mencari slot, dan mengecek ketersediaan parkir. |

## 4. Use Case Diagram

<div align="center">

<img src="./02-diagram-use-case.png" width="100%" alt="Use Case Diagram Smart Parking Digital Twin">

**Gambar 1. Use Case Diagram Smart Parking Digital Twin**

</div>

## 5. Daftar Use Case

| No. | Use Case | Keterangan |
|---|---|---|
| 1 | Melihat Dashboard | Menampilkan ringkasan kondisi area parkir. |
| 2 | Melihat Denah dan Status Slot | Menampilkan posisi dan kondisi slot parkir. |
| 3 | Mencari Slot / Plat Kendaraan | Mencari berdasarkan kode slot atau nomor kendaraan. |
| 4 | Melihat Rekomendasi Slot | Menampilkan saran slot parkir yang tersedia. |
| 5 | Mengecek Ketersediaan Slot | Memeriksa kondisi slot parkir. |
| 6 | Simulasi Kendaraan Masuk | Menjalankan simulasi kendaraan memasuki area parkir. |
| 7 | Simulasi Kendaraan Keluar | Menjalankan simulasi kendaraan meninggalkan area parkir. |
| 8 | Mengubah Status Slot | Mengubah status slot sesuai kondisi simulasi. |
| 9 | Menjalankan Preset Kondisi Parkir | Menggunakan skenario kondisi parkir yang tersedia. |
| 10 | Mengatur Status Slot Tidak Aktif | Menandai slot yang tidak dapat digunakan. |
| 11 | Melihat Riwayat Aktivitas | Melihat catatan aktivitas parkir. |
| 12 | Mengekspor Riwayat JSON | Mengunduh riwayat aktivitas dalam format JSON. |
| 13 | Menghapus Riwayat Aktivitas | Menghapus catatan aktivitas yang tersimpan. |

## 6. Penjelasan Hubungan Aktor dengan Sistem

**Admin/Pengelola**

Admin/Pengelola memiliki hubungan dengan fungsi pemantauan dashboard, melihat denah parkir, mengubah status slot, menjalankan preset kondisi parkir, mengatur slot tidak aktif, serta mengelola riwayat aktivitas.

**Petugas Parkir**

Petugas Parkir berhubungan dengan fungsi pemantauan dashboard, melihat denah parkir, mencari kendaraan, menjalankan simulasi kendaraan masuk dan keluar, mengubah status slot, serta melihat riwayat aktivitas.

**Pengguna Parkir**

Pengguna Parkir berhubungan dengan fungsi melihat denah dan status slot, mencari slot atau nomor kendaraan, melihat rekomendasi slot, serta mengecek ketersediaan parkir.

*Catatan: Pembagian aktor merupakan pemodelan peran, bukan bukti bahwa website sudah memiliki akun atau hak akses yang berbeda.*

## 7. Kesimpulan

Use Case Diagram Smart Parking Digital Twin menggambarkan hubungan antara aktor dengan fungsi utama sistem parkir digital. Melalui diagram ini, aktivitas pemantauan, pencarian slot, simulasi kendaraan, pengelolaan status parkir, dan pencatatan riwayat dapat dijelaskan secara terstruktur. Diagram ini menjadi dasar untuk memahami kebutuhan fungsional sistem dalam proses pengembangan proyek.

---

<div align="center">

**KELOMPOK 8 — REKAYASA PERANGKAT LUNAK**

<sub>SMART PARKING DIGITAL TWIN | SPRINT 02</sub>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:080F1E,50:1D4ED8,100:7C3AED&height=100&section=footer" width="100%"/>

</div>
