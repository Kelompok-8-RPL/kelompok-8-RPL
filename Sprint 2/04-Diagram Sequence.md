<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Orbitron&weight=700&size=28&duration=3000&pause=1000&color=38BDF8&center=true&vCenter=true&width=800&lines=SMART+PARKING+DIGITAL+TWIN;DIAGRAM+SEQUENCE;SPRINT+02+-+KELOMPOK+08" width="100%"/>

<img src="https://img.shields.io/badge/PROJECT-SMART%20PARKING-2563EB?style=for-the-badge"/>
<img src="https://img.shields.io/badge/SPRINT-02-0891B2?style=for-the-badge"/>
<img src="https://img.shields.io/badge/DIAGRAM-ACTIVITY-7C3AED?style=for-the-badge"/>

**SISTEM MONITORING DAN SIMULASI AREA PARKIR BERBASIS DIGITAL TWIN**

</div>

---

<div align="center">

## ◈ 01 — SEQUENCE DIAGRAM

### INTERACTION FLOW OVER TIME

*Menggambarkan urutan pesan antar aktor, antarmuka web, modul simulasi, dan Browser LocalStorage.*

</div>

Sequence Diagram merupakan diagram UML yang menggambarkan urutan interaksi antar objek atau komponen berdasarkan waktu eksekusi. Pada proyek Smart Parking Digital Twin, diagram ini menunjukkan alur proses pemantauan area parkir, simulasi kendaraan masuk/keluar, pengelolaan slot serta preset, dan pencatatan riwayat aktivitas pada aplikasi web simulasi tanpa sensor IoT fisik (10 slot `P01–P10` Zona A & B, status **Tersedia**, **Terisi**, dan **Tidak Aktif**, tersimpan di *Browser LocalStorage*).

<details>
<summary><b>◈ Informasi Diagram</b></summary>

| IDENTITAS | KETERANGAN |
|---|---|
| Nama Diagram | Sequence Diagram |
| Nama Project | Smart Parking Digital Twin |
| Jenis Diagram | UML Interaction Diagram |
| Sprint | Sprint 2 |
| Platform | Website (Simulasi tanpa IoT, LocalStorage) |
| Komponen Utama | Aktor, UI Web, Modul Simulasi/Pengelolaan, LocalStorage |

</details>

---

## ◈ 02 — SEQUENCE SCENARIOS

<div align="center">

### MAIN INTERACTION FLOWS

*Three core sequence scenarios across the digital parking simulation.*

</div>

<table>
<tr>
<td width="33%" align="center">

### ◉ FLOW 01

**INFORMASI & PENCARIAN**

<img src="https://img.shields.io/badge/FLOW-USER%20%26%20VIEW-2563EB?style=flat-square"/>

</td>
<td width="33%" align="center">

### ◉ FLOW 02

**SIMULASI KENDARAAN**

<img src="https://img.shields.io/badge/FLOW-ENTRY%20%26%20EXIT-0891B2?style=flat-square"/>

</td>
<td width="33%" align="center">

### ◉ FLOW 03

**SLOT, PRESET & RIWAYAT**

<img src="https://img.shields.io/badge/FLOW-ADMIN%20%26%20LOG-7C3AED?style=flat-square"/>

</td>
</tr>
</table>

| SKENARIO | RINGKASAN ALUR |
|---|---|
| Informasi & Pencarian | Memuat data slot dari *LocalStorage* untuk melihat denah/status, mencari slot atau plat kendaraan, melihat rekomendasi, dan mengecek ketersediaan slot. |
| Simulasi Kendaraan | Menjalankan simulasi kendaraan masuk ke slot **Tersedia** atau keluar dari slot **Terisi**, memperbarui status dan okupansi, mencatat log, lalu menyimpan ke *LocalStorage*. |
| Slot, Preset & Riwayat | Mengubah status slot (termasuk slot **Tidak Aktif**), menjalankan preset kondisi parkir, serta melihat, mengekspor JSON, atau menghapus riwayat aktivitas. |

---

## ◈ 03 — SEQUENCE UML DIAGRAMS

<div align="center">

### SMART PARKING DIGITAL TWIN

*Visual representation of sequential interactions over time.*

<img src="./03-sequence-informasi-parkir.png" width="100%" alt="Sequence Diagram Informasi dan Pencarian Slot Parkir"/>

**FIGURE 01 — SEQUENCE DIAGRAM INFORMASI & PENCARIAN SLOT**

<br/>

<img src="./03-sequence-simulasi-kendaraan.png" width="100%" alt="Sequence Diagram Simulasi Kendaraan Masuk dan Keluar"/>

**FIGURE 02 — SEQUENCE DIAGRAM SIMULASI KENDARAAN MASUK & KELUAR**

<br/>

<img src="./03-sequence-pengelolaan-riwayat.png" width="100%" alt="Sequence Diagram Pengelolaan Slot, Preset, dan Riwayat"/>

**FIGURE 03 — SEQUENCE DIAGRAM PENGELOLAAN SLOT, PRESET & RIWAYAT**

</div>

---

## ◈ 04 — MESSAGE & PROCESS LIST

### SYSTEM SEQUENCE DETAILS

Berikut merupakan rincian alur pesan utama yang digambarkan pada Sequence Diagram Smart Parking Digital Twin.

| NO. | ALUR SEQUENCE | PROSES UTAMA |
|:---:|---|---|
| 01 | Memuat Data Slot & Denah | UI meminta data slot (`P01–P10`) dari *LocalStorage* dan menampilkannya pada denah serta dashboard. |
| 02 | Pencarian Slot / Plat Kendaraan | Sistem memfilter daftar slot berdasarkan kode slot atau nomor/plat kendaraan yang dimasukkan. |
| 03 | Rekomendasi & Cek Ketersediaan | Sistem memeriksa slot berstatus **Tersedia** dan menampilkan rekomendasi slot kosong. |
| 04 | Simulasi Kendaraan Masuk | Sistem memvalidasi slot kosong, mengubah status menjadi **Terisi**, mencatat log, dan menyimpan ke *LocalStorage*. |
| 05 | Simulasi Kendaraan Keluar | Sistem mengubah status slot **Terisi** menjadi **Tersedia**, mencatat log, dan menyimpan ke *LocalStorage*. |
| 06 | Ubah Status & Slot Tidak Aktif | Sistem memperbarui status slot (**Tersedia**, **Terisi**, atau **Tidak Aktif**) lalu menyimpannya ke *LocalStorage*. |
| 07 | Menjalankan Preset Kondisi Parkir | Sistem menerapkan preset kondisi parkir ke slot terkait dan memperbarui ringkasan okupansi. |
| 08 | Riwayat, Ekspor JSON & Hapus Log | Sistem menampilkan riwayat aktivitas, mengunduh file JSON, atau menghapus log sesuai aksi pengguna/admin. |

---

## ◈ 05 — SCENARIO DETAILS

### HOW COMPONENTS COMMUNICATE

<details>
<summary><b>01 — INFORMASI & PENCARIAN SLOT PARKIR</b></summary>

Pengguna dan Petugas berinteraksi dengan UI untuk melihat denah dan status slot (`P01–P10` Zona A & B), mencari slot atau plat kendaraan, melihat rekomendasi slot, dan mengecek ketersediaan berdasarkan data yang dibaca dari *Browser LocalStorage*.

</details>

<details>
<summary><b>02 — SIMULASI KENDARAAN MASUK & KELUAR</b></summary>

Petugas memilih slot kosong (**Tersedia**) untuk simulasi masuk atau slot terisi (**Terisi**) untuk simulasi keluar. Modul simulasi memperbarui status slot, mencatat riwayat aktivitas, menyegarkan tampilan okupansi, dan menyimpan perubahan ke *Browser LocalStorage*.

</details>

<details>
<summary><b>03 — PENGELOLAAN SLOT, PRESET & RIWAYAT</b></summary>

Admin mengelola perubahan status slot (termasuk menandai slot **Tidak Aktif**), menjalankan preset kondisi parkir, serta melihat, mengekspor riwayat ke format JSON, atau menghapus catatan riwayat aktivitas yang tersimpan di *Browser LocalStorage*.

</details>

---

## ◈ 06 — DIAGRAM OBJECTIVES

<div align="center">

| OBJECTIVE | DESCRIPTION |
|:---:|---|
| **01** | Menggambarkan urutan interaksi antar komponen seiring waktu. |
| **02** | Memperjelas alur simulasi kendaraan masuk/keluar dan perubahan status slot. |
| **03** | Menunjukkan alur penyimpanan data dan log pada *Browser LocalStorage*. |
| **04** | Menjadi acuan penyusunan *class diagram*, alur kode, dan pengujian. |

</div>

---

## ◈ 07 — CONCLUSION

### DEFINING SEQUENTIAL SYSTEM INTERACTIONS

Sequence Diagram Smart Parking Digital Twin memperjelas urutan komunikasi antar aktor, antarmuka web, modul simulasi/pengelolaan, dan *Browser LocalStorage* pada sistem simulasi parkir tanpa sensor IoT fisik. Melalui diagram ini, setiap skenario pemantauan, pencarian, simulasi kendaraan, pengaturan preset/status slot, dan pengelolaan riwayat dapat dipahami secara runtut dan konsisten dengan Use Case serta Activity Diagram.

Diagram ini menjadi salah satu dasar dalam memahami alur eksekusi sistem sebelum proses pengembangan lebih lanjut.

---
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:080F1E,45:123B66,100:312E81&height=120&section=footer&text=SMART%20PARKING%20DIGITAL%20TWIN&fontSize=20&fontColor=FFFFFF&animation=fadeIn" width="100%"/>

**KELOMPOK 08 · REKAYASA PERANGKAT LUNAK**

<sub>SYSTEM ANALYSIS & DESIGN — SPRINT 02</sub>

</div>
