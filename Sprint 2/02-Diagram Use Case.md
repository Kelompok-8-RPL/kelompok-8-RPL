
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=venom&height=220&color=0:080D20,40:123B66,75:075985,100:312E81&text=USE%20CASE%20DIAGRAM&fontColor=FFFFFF&fontSize=39&fontAlignY=38&desc=ACTOR%20%7C%20INTERACTION%20%7C%20SYSTEM%20FUNCTION&descSize=13&descAlignY=58&animation=fadeIn" width="100%"/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=16&duration=2800&pause=900&color=22D3EE&center=true&vCenter=true&width=750&lines=IDENTIFYING+SYSTEM+ACTORS;MAPPING+USER+INTERACTIONS;UNDERSTANDING+SYSTEM+FUNCTIONS;SMART+PARKING+DIGITAL+TWIN" />

<img src="https://img.shields.io/badge/SPRINT-02-0891B2?style=for-the-badge"/>
<img src="https://img.shields.io/badge/DIAGRAM-USE%20CASE-2563EB?style=for-the-badge"/>
<img src="https://img.shields.io/badge/TEAM-KELOMPOK%208-7C3AED?style=for-the-badge"/>

</div>

---

<div align="center">

## ◈ 01 — DIAGRAM OVERVIEW

### UNDERSTANDING SYSTEM INTERACTIONS

*Menggambarkan hubungan aktor dengan fungsi utama sistem.*

</div>

Use Case Diagram merupakan salah satu diagram UML yang digunakan untuk menggambarkan interaksi antara aktor dengan sistem. Pada proyek Smart Parking Digital Twin, diagram ini menunjukkan bagaimana setiap aktor berhubungan dengan fitur pemantauan dan simulasi area parkir.

<details>
<summary><b>◈ Informasi Diagram</b></summary>

| IDENTITAS | KETERANGAN |
|---|---|
| Nama Diagram | Use Case Diagram |
| Nama Project | Smart Parking Digital Twin |
| Jenis Diagram | UML Behavioral Diagram |
| Sprint | Sprint 2 |
| Platform | Website |
| Jumlah Aktor | 3 aktor konseptual |

</details>

---

## ◈ 02 — SYSTEM ACTORS

<div align="center">

### THE PEOPLE BEHIND THE SYSTEM

*Three roles interacting with one digital parking environment.*

</div>

<table>
<tr>
<td width="33%" align="center">

### ◉ ACTOR 01

**ADMIN / PENGELOLA**

<img src="https://img.shields.io/badge/ROLE-SYSTEM%20MANAGEMENT-2563EB?style=flat-square"/>

</td>
<td width="33%" align="center">

### ◉ ACTOR 02

**PETUGAS PARKIR**

<img src="https://img.shields.io/badge/ROLE-PARKING%20OPERATION-0891B2?style=flat-square"/>

</td>
<td width="33%" align="center">

### ◉ ACTOR 03

**PENGGUNA PARKIR**

<img src="https://img.shields.io/badge/ROLE-PARKING%20INFORMATION-7C3AED?style=flat-square"/>

</td>
</tr>
</table>

| AKTOR | TANGGUNG JAWAB |
|---|---|
| Admin/Pengelola | Mengelola kondisi slot, preset parkir, dan riwayat aktivitas. |
| Petugas Parkir | Memantau area parkir serta menjalankan simulasi kendaraan masuk dan keluar. |
| Pengguna Parkir | Melihat denah, mencari slot, dan mengecek ketersediaan parkir. |

---

## ◈ 03 — USE CASE UML DIAGRAM

<div align="center">

### SMART PARKING DIGITAL TWIN

*Visual representation of actors and system functionality.*

<img src="./02-diagram-use-case.png" width="100%" alt="Use Case UML Smart Parking Digital Twin"/>

**FIGURE 01 — USE CASE DIAGRAM**

</div>

---

## ◈ 04 — FUNCTIONAL IDENTIFICATION

### SYSTEM USE CASE LIST

Berikut merupakan fungsi-fungsi yang digambarkan dalam Use Case Diagram berdasarkan fitur simulasi pada website Smart Parking Digital Twin.

| NO. | USE CASE | FUNGSI |
|:---:|---|---|
| 01 | Melihat Dashboard | Menampilkan ringkasan kondisi area parkir. |
| 02 | Melihat Denah dan Status Slot | Menampilkan posisi dan kondisi slot parkir. |
| 03 | Mencari Slot / Plat Kendaraan | Mencari berdasarkan kode slot atau nomor kendaraan. |
| 04 | Melihat Rekomendasi Slot | Menampilkan rekomendasi slot parkir. |
| 05 | Mengecek Ketersediaan Slot | Memeriksa kondisi slot parkir. |
| 06 | Simulasi Kendaraan Masuk | Menjalankan simulasi kendaraan memasuki area parkir. |
| 07 | Simulasi Kendaraan Keluar | Menjalankan simulasi kendaraan meninggalkan area parkir. |
| 08 | Mengubah Status Slot | Mengubah status slot sesuai kondisi simulasi. |
| 09 | Menjalankan Preset Kondisi Parkir | Menggunakan skenario kondisi parkir yang tersedia. |
| 10 | Mengatur Status Slot Tidak Aktif | Menandai slot yang tidak dapat digunakan. |
| 11 | Melihat Riwayat Aktivitas | Menampilkan catatan aktivitas parkir. |
| 12 | Mengekspor Riwayat JSON | Mengunduh riwayat aktivitas dalam format JSON. |
| 13 | Menghapus Riwayat Aktivitas | Menghapus catatan aktivitas yang tersimpan. |

---

## ◈ 05 — ACTOR INTERACTION

### HOW ACTORS INTERACT WITH THE SYSTEM

<details>
<summary><b>01 — ADMIN / PENGELOLA</b></summary>

Admin/Pengelola berhubungan dengan fungsi pemantauan dashboard, melihat denah parkir, mengubah status slot, menjalankan preset kondisi parkir, mengatur slot tidak aktif, dan mengelola riwayat aktivitas.

</details>

<details>
<summary><b>02 — PETUGAS PARKIR</b></summary>

Petugas Parkir berhubungan dengan fungsi pemantauan dashboard, melihat denah parkir, mencari kendaraan, menjalankan simulasi kendaraan masuk dan keluar, mengubah status slot, serta melihat riwayat aktivitas.

</details>

<details>
<summary><b>03 — PENGGUNA PARKIR</b></summary>

Pengguna Parkir berhubungan dengan fungsi melihat denah dan status slot, mencari slot atau nomor kendaraan, melihat rekomendasi, serta mengecek ketersediaan parkir.

</details>

---

## ◈ 06 — DIAGRAM OBJECTIVES

<div align="center">

| OBJECTIVE | DESCRIPTION |
|:---:|---|
| **01** | Mengidentifikasi aktor yang berinteraksi dengan sistem. |
| **02** | Menggambarkan fungsi utama sistem parkir digital. |
| **03** | Menjelaskan hubungan aktor dengan fitur sistem. |
| **04** | Menjadi dasar analisis kebutuhan fungsional. |

</div>

---

## ◈ 07 — CONCLUSION

### DEFINING THE SYSTEM INTERACTION

Use Case Diagram Smart Parking Digital Twin menggambarkan hubungan antara aktor dengan berbagai fungsi utama sistem. Melalui diagram ini, proses pemantauan area parkir, pencarian slot, simulasi kendaraan, pengelolaan status parkir, dan pencatatan aktivitas dapat dijelaskan secara terstruktur.

Diagram ini menjadi salah satu dasar dalam memahami kebutuhan fungsional sistem sebelum proses pengembangan lebih lanjut.

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:071426,50:075985,100:0891B2&height=110&section=footer&text=ONE%20SYSTEM.%20CONNECTED%20INTERACTIONS.&fontSize=19&fontColor=FFFFFF&animation=fadeIn" width="100%"/>

**SMART PARKING DIGITAL TWIN**

*Universitas Samudra · Informatika · Kelompok 8*

<sub>SPRINT 02 — USE CASE UML DOCUMENTATION</sub>

</div>
