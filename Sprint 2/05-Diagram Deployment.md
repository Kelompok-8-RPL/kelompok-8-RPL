<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Orbitron&weight=700&size=28&duration=3000&pause=1000&color=38BDF8¢er=true&vCenter=true&width=800&lines=SMART+PARKING+DIGITAL+TWIN;DEPLOYMENT+DIAGRAM;SPRINT+02+-+KELOMPOK+08" width="100%"/>

<img src="https://img.shields.io/badge/PROJECT-SMART%20PARKING-2563EB?style=for-the-badge"/>
<img src="https://img.shields.io/badge/SPRINT-02-0891B2?style=for-the-badge"/>
<img src="https://img.shields.io/badge/DIAGRAM-DEPLOYMENT-7C3AED?style=for-the-badge"/>

**SISTEM MONITORING DAN SIMULASI AREA PARKIR BERBASIS DIGITAL TWIN**

</div>

---

<div align="center">

## ◈ 01 — DEPLOYMENT DIAGRAM

### UNDERSTANDING SYSTEM ENVIRONMENT

*Menggambarkan penempatan artefak perangkat lunak dan lingkungan eksekusi sistem Smart Parking Digital Twin.*

</div>

Deployment Diagram merupakan diagram UML yang digunakan untuk menggambarkan tata letak fisik maupun lingkungan eksekusi perangkat lunak beserta artefak, node, dan jalur komunikasinya[cite: 16].

Pada proyek **Smart Parking Digital Twin**, aplikasi berjalan sebagai simulasi berbasis web **tanpa sensor IoT fisik**. Berkas aplikasi web dimuat ke peramban pengguna, sementara data **10 slot parkir** (`P01–P10` di Zona A dan Zona B dengan status **Tersedia**, **Terisi**, dan **Tidak Aktif**) beserta riwayat aktivitas disimpan secara lokal pada *Browser LocalStorage*.

<details>
<summary><b>◈ Informasi Diagram</b></summary>

| IDENTITAS | KETERANGAN |
|---|---|
| Nama Diagram | Deployment Diagram |
| Nama Project | Smart Parking Digital Twin |
| Jenis Diagram | UML Deployment Diagram |
| Sprint | Sprint 02 |
| Arsitektur | Web Simulation (Tanpa Sensor IoT Fisik) |
| Node Utama | Web Hosting / Server, Web Browser, Browser LocalStorage |
| Penyimpanan | LocalStorage Browser |

</details>

---

## ◈ 02 — DEPLOYMENT OVERVIEW

<div align="center">

### SYSTEM NODES & ARTIFACTS

*Komponen utama yang menopang jalannya simulasi parkir digital.*

</div>

| NO. | NODE / KOMPONEN | ARTEFAK & PERAN |
|:---:|---|---|
| 01 | Web Hosting / Server | Menyimpan dan menyajikan berkas aplikasi web statis (HTML, CSS, JavaScript, dan aset) ke peramban. |
| 02 | Web Browser (Perangkat Klien) | Menjalankan antarmuka dashboard, denah slot (`P01–P10` Zona A & B), pencarian/rekomendasi, simulasi masuk/keluar, pengaturan status & preset, serta ekspor riwayat JSON. |
| 03 | Browser LocalStorage | Menyimpan status slot (**Tersedia**, **Terisi**, **Tidak Aktif**) dan riwayat aktivitas secara lokal di perangkat klien tanpa basis data server maupun sensor IoT fisik. |

---

## ◈ 03 — DEPLOYMENT UML DIAGRAM

<div align="center">

### SMART PARKING DIGITAL TWIN

*Visual representation of the deployment nodes, artifacts, and runtime connections.*

<img src="./04-diagram-deployment.png" width="100%" alt="Deployment Diagram Smart Parking Digital Twin"/>

**FIGURE 01 — DEPLOYMENT DIAGRAM SMART PARKING DIGITAL TWIN**

</div>

---

## ◈ 04 — DEPLOYMENT DESCRIPTION

### EXPLANATION OF RUNTIME ARCHITECTURE

Berikut penjelasan penempatan artefak dan interaksi antar bagian pada Deployment Diagram.

<details>
<summary><b>01 — WEB HOSTING & STATIC ARTIFACTS</b></summary>

**Penyediaan Berkas Aplikasi Web**

Server atau layanan *web hosting* menyediakan berkas antarmuka dan skrip simulasi *Smart Parking Digital Twin* agar dapat diakses dan diunduh oleh peramban pengguna melalui protokol HTTP/HTTPS.

</details>

<details>
<summary><b>02 — WEB BROWSER EXECUTION</b></summary>

**Antarmuka & Modul Simulasi di Sisi Klien**

Setelah dimuat, peramban menjalankan halaman dashboard, denah slot `P01–P10` pada Zona A dan Zona B, fitur pencarian/rekomendasi slot, simulasi kendaraan masuk/keluar, perubahan status/preset, serta pengelolaan riwayat JSON langsung di perangkat pengguna.

</details>

<details>
<summary><b>03 — LOCALSTORAGE PERSISTENCE</b></summary>

**Penyimpanan Status Slot & Riwayat Aktivitas**

Seluruh kondisi slot (**Tersedia**, **Terisi**, **Tidak Aktif**) dan log aktivitas dibaca serta disimpan pada *Browser LocalStorage* di sisi klien, sehingga data tetap bertahan saat halaman dimuat ulang tanpa ketergantungan pada sensor IoT fisik maupun server basis data eksternal.

</details>

---

## ◈ 05 — SLOT & STORAGE CHARACTERISTICS

### SIMULATION ENVIRONMENT RULES

| ASPEK | KONDISI SISTEM | KETERANGAN |
|---|---|---|
| <img src="https://img.shields.io/badge/SENSOR-TANPA%20IOT%20FISIK-2563EB?style=flat-square"/> | Simulasi Web | Perubahan kondisi 10 slot (`P01–P10` Zona A & B) dilakukan lewat simulasi dan kontrol di antarmuka. |
| <img src="https://img.shields.io/badge/STATUS%20SLOT-3%20KONDISI-0891B2?style=flat-square"/> | Tersedia / Terisi / Tidak Aktif | Menentukan ketersediaan slot pada denah, pencarian, rekomendasi, dan simulasi. |
| <img src="https://img.shields.io/badge/PENYIMPANAN-LOCALSTORAGE-7C3AED?style=flat-square"/> | Penyimpanan Lokal Browser | Menyimpan data slot dan riwayat aktivitas di peramban serta mendukung ekspor JSON. |

---

## ◈ 06 — DEPLOYMENT COMPONENTS

### ELEMENTS USED IN THE DIAGRAM

| KOMPONEN | FUNGSI |
|---|---|
| Node | Merepresentasikan lingkungan komputasi atau perangkat keras tempat artefak berjalan. |
| Artifact | Merepresentasikan berkas atau modul perangkat lunak yang di-deploy dan dijalankan. |
| Database / Storage | Merepresentasikan media penyimpanan data (*Browser LocalStorage*) pada sisi klien. |
| Communication Path | Menunjukkan jalur pertukaran data atau interaksi antar node dan komponen. |
| Note | Memberikan keterangan tambahan mengenai karakteristik simulasi tanpa sensor IoT fisik. |

---

## ◈ 07 — DIAGRAM OBJECTIVES

<div align="center">

| OBJECTIVE | DESCRIPTION |
|:---:|---|
| **01** | Menggambarkan lingkungan tempat aplikasi web simulasi dijalankan. |
| **02** | Menunjukkan artefak aplikasi web dan modul simulasi di sisi klien. |
| **03** | Menjelaskan jalur komunikasi dan penyimpanan data pada *Browser LocalStorage*. |
| **04** | Memperjelas bahwa sistem berjalan sebagai simulasi web tanpa sensor IoT fisik. |
| **05** | Menjadi acuan teknis dalam memahami arsitektur implementasi proyek. |

</div>

---

## ◈ 08 — CONCLUSION

### DEFINING THE SYSTEM DEPLOYMENT

Deployment Diagram Smart Parking Digital Twin menggambarkan bagaimana artefak aplikasi web ditempatkan dan dijalankan pada peramban klien dengan penyimpanan data di *Browser LocalStorage*, tanpa memerlukan perangkat keras sensor IoT fisik.

Dengan struktur deployment yang jelas ini, alur kerja sistem menjadi lebih mudah dipahami, diuji, dan selaras dengan diagram UML lainnya pada Sprint 02.

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:080F1E,45:123B66,100:312E81&height=120§ion=footer&text=SMART%20PARKING%20DIGITAL%20TWIN&fontSize=20&fontColor=FFFFFF&animation=fadeIn" width="100%"/>

**KELOMPOK 08 · REKAYASA PERANGKAT LUNAK**

<sub>SYSTEM ANALYSIS & DESIGN — SPRINT 02</sub>

</div>
