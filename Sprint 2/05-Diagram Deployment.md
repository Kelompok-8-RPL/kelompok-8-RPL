<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Orbitron&weight=700&size=28&duration=3000&pause=1000&color=38BDF8¢er=true&vCenter=true&width=800&lines=SMART+PARKING+DIGITAL+TWIN;DEPLOYMENT+DIAGRAM;SPRINT+02+-+KELOMPOK+08" width="100%"/>

<img src="https://img.shields.io/badge/PROJECT-SMART%20PARKING-2563EB?style=for-the-badge"/>
<img src="https://img.shields.io/badge/SPRINT-02-0891B2?style=for-the-badge"/>
<img src="https://img.shields.io/badge/TEAM-KELOMPOK%2008-7C3AED?style=for-the-badge"/>

**SISTEM MONITORING DAN SIMULASI AREA PARKIR BERBASIS DIGITAL TWIN**

</div>

---

<div align="center">

## ◈ 01 — DEPLOYMENT OVERVIEW

### SYSTEM ARCHITECTURE & RUNTIME ENVIRONMENT

*Menggambarkan penempatan artefak aplikasi web dan penyimpanan data pada lingkungan eksekusi.*

</div>

Deployment Diagram merupakan diagram UML yang menggambarkan tata letak fisik maupun lingkungan eksekusi perangkat lunak beserta artefak dan jalur komunikasinya. Pada proyek **Smart Parking Digital Twin**, aplikasi berjalan sebagai simulasi berbasis web **tanpa sensor IoT fisik**, di mana berkas antarmuka/logika web dimuat ke peramban pengguna dan seluruh status **10 slot parkir** (`P01–P10` pada Zona A dan Zona B dengan status **Tersedia**, **Terisi**, dan **Tidak Aktif**) serta riwayat aktivitas disimpan secara lokal pada *Browser LocalStorage*.

<details>
<summary><b>◈ Informasi Deployment</b></summary>

| IDENTITAS | KETERANGAN |
|---|---|
| Nama Diagram | Deployment Diagram |
| Nama Project | Smart Parking Digital Twin |
| Jenis Diagram | UML Deployment Diagram |
| Sprint | Sprint 2 |
| Model Eksekusi | Web Client-Side Simulation (Tanpa Sensor IoT Fisik) |
| Penyimpanan Data | Browser LocalStorage |

</details>

---

## ◈ 02 — DEPLOYMENT NODES & ARTIFACTS

<div align="center">

### ENVIRONMENT LAYERS

*Tiga komponen utama yang menopang operasional simulasi parkir digital.*

</div>

<table>
<tr>
<td width="33%" align="center">

### ⬡ NODE 01

**STATIC WEB HOSTING**

<img src="https://img.shields.io/badge/LAYER-WEB%20ARTIFACTS-2563EB?style=flat-square"/>

</td>
<td width="33%" align="center">

### ⬡ NODE 02

**WEB BROWSER RUNTIME**

<img src="https://img.shields.io/badge/LAYER-UI%20%26%20SIMULATION-0891B2?style=flat-square"/>

</td>
<td width="33%" align="center">

### ⬡ NODE 03

**BROWSER LOCALSTORAGE**

<img src="https://img.shields.io/badge/LAYER-CLIENT%20PERSISTENCE-7C3AED?style=flat-square"/>

</td>
</tr>
</table>

| KOMPONEN / NODE | PERAN DALAM SISTEM |
|---|---|
| Static Web Hosting | Menyediakan berkas aplikasi web statis (HTML, gaya visual, skrip logika, dan aset) agar dapat diakses melalui peramban. |
| Web Browser Runtime | Menjalankan antarmuka dashboard, denah slot (`P01–P10` Zona A & B), pencarian/rekomendasi, simulasi masuk/keluar, preset, serta ekspor riwayat JSON. |
| Browser LocalStorage | Menyimpan data kondisi slot (**Tersedia**, **Terisi**, **Tidak Aktif**) dan catatan riwayat aktivitas secara persisten di peramban klien tanpa server basis data eksternal maupun sensor IoT. |

---

## ◈ 03 — DEPLOYMENT UML DIAGRAM

<div align="center">

### SMART PARKING DIGITAL TWIN

*Visualisasi lingkungan deployment, artefak, dan jalur komunikasi sistem.*

<img src="./04-diagram-deployment.png" width="100%" alt="Deployment Diagram Smart Parking Digital Twin"/>

**FIGURE 01 — DEPLOYMENT DIAGRAM SMART PARKING DIGITAL TWIN**

</div>

---

## ◈ 04 — ARTIFACT & CONNECTION MATRIX

### RUNTIME DISTRIBUTION DETAILS

Rangkuman penempatan artefak dan interaksi antar bagian pada lingkungan deployment simulasi web.

| NO. | ELEMEN DEPLOYMENT | FUNGSI & KETERANGAN |
|:---:|---|---|
| 01 | Berkas Aplikasi Web | Memuat struktur halaman, tata letak denah (`P01–P10` Zona A & B), dan skrip simulasi ke peramban. |
| 02 | Antarmuka Web (UI) | Menampilkan dashboard okupansi, denah slot, pencarian slot/plat, rekomendasi, panel kontrol, dan riwayat. |
| 03 | Modul Simulasi & Pengelolaan | Memproses simulasi kendaraan masuk/keluar, perubahan status slot (**Tersedia**, **Terisi**, **Tidak Aktif**), preset, dan ekspor JSON. |
| 04 | Browser LocalStorage | Menyimpan dan memuat ulang data slot serta log aktivitas agar tetap terjaga saat halaman dimuat ulang. |

---

## ◈ 05 — DEPLOYMENT NOTES

### ENVIRONMENT CHARACTERISTICS

<details>
<summary><b>01 — SIMULASI WEB TANPA SENSOR IOT FISIK</b></summary>

Seluruh perubahan kondisi parkir pada 10 slot (`P01–P10` Zona A dan Zona B) dihasilkan melalui simulasi antarmuka (simulasi kendaraan masuk/keluar, ubah status manual, slot tidak aktif, dan preset), bukan dari perangkat keras sensor IoT di lapangan.

</details>

<details>
<summary><b>02 — PENYIMPANAN LOKAL DI BROWSER LOCALSTORAGE</b></summary>

Data slot dan riwayat aktivitas dikelola di sisi klien menggunakan *Browser LocalStorage*, sehingga perubahan tetap tersimpan di peramban perangkat yang digunakan dan dapat diekspor ke berkas JSON.

</details>

---

## ◈ 06 — DIAGRAM OBJECTIVES

<div align="center">

| OBJECTIVE | DESCRIPTION |
|:---:|---|
| **01** | Menggambarkan lingkungan tempat aplikasi web simulasi dijalankan. |
| **02** | Menunjukkan artefak utama yang dimuat dan dieksekusi di sisi klien. |
| **03** | Menjelaskan hubungan antara antarmuka/logika simulasi dengan *Browser LocalStorage*. |
| **04** | Memperjelas batas arsitektur simulasi web tanpa sensor IoT fisik. |

</div>

---

## ◈ 07 — CONCLUSION

### DEFINING THE SYSTEM DEPLOYMENT

Deployment Diagram **Smart Parking Digital Twin** menegaskan bahwa sistem diimplementasikan sebagai aplikasi web yang dimuat ke peramban klien dengan logika simulasi dan penyimpanan data pada *Browser LocalStorage*, tanpa ketergantungan pada perangkat keras sensor IoT fisik. Struktur ini selaras dengan Use Case, Activity, dan Sequence Diagram serta memudahkan pengujian maupun publikasi proyek.

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:080F1E,45:123B66,100:312E81&height=120§ion=footer&text=SMART%20PARKING%20DIGITAL%20TWIN&fontSize=20&fontColor=FFFFFF&animation=fadeIn" width="100%"/>

**KELOMPOK 08 · REKAYASA PERANGKAT LUNAK**

<sub>SYSTEM ANALYSIS & DESIGN — SPRINT 02</sub>

</div>
