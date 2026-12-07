&#x20;\<div align="center">

\<img src="[https://readme-typing-svg.demolab.com?font=Orbitron&weight=700&size=28&duration=3000&pause=1000&color=38BDF8&center=true&vCenter=true&width=850&lines=SMART+PARKING+DIGITAL+TWIN;UI%2FUX+DESIGN+%26+MOCKUP;SPRINT+01+-+KELOMPOK+08](https://readme-typing-svg.demolab.com?font=Orbitron\&weight=700\&size=28\&duration=3000\&pause=1000\&color=38BDF8\&center=true\&vCenter=true\&width=850\&lines=SMART+PARKING+DIGITAL+TWIN;UI%2FUX+DESIGN+%26+MOCKUP;SPRINT+01+-+KELOMPOK+08)" width="100%"/>

\<img src="[https://img.shields.io/badge/PROJECT-SMART%20PARKING-2563EB?style=for-the-badge](https://img.shields.io/badge/PROJECT-SMART%20PARKING-2563EB?style=for-the-badge)"/> \<img src="[https://img.shields.io/badge/DESIGN-UI%2FUX-0891B2?style=for-the-badge](https://img.shields.io/badge/DESIGN-UI%2FUX-0891B2?style=for-the-badge)"/> \<img src="[https://img.shields.io/badge/SPRINT-01-7C3AED?style=for-the-badge](https://img.shields.io/badge/SPRINT-01-7C3AED?style=for-the-badge)"/> \<img src="[https://img.shields.io/badge/TEAM-KELOMPOK%2008-0F766E?style=for-the-badge](https://img.shields.io/badge/TEAM-KELOMPOK%2008-0F766E?style=for-the-badge)"/>

**SISTEM MONITORING DAN SIMULASI AREA PARKIR BERBASIS DIGITAL TWIN**

\<sub>USER INTERFACE · USER EXPERIENCE · SYSTEM DESIGN\</sub>

\</div>

---

\<div align="center">

## ◈ 01 — UI/UX MOCKUP DESIGN

### SMART PARKING MOBILE INTERFACE

*Visualisasi rancangan antarmuka sistem pada perangkat smartphone.*

\</div>

Mockup UI/UX merupakan rancangan tampilan yang digunakan sebagai gambaran awal sebelum sistem dikembangkan. Pada proyek Smart Parking Digital Twin, rancangan ini berfokus pada kemudahan dalam melihat kondisi area parkir, mengetahui ketersediaan slot, serta menjalankan simulasi kendaraan masuk dan keluar.

\<div align="center">

\<img src="./mockup-smart-parking.png" width="100%" alt="Mockup UI UX Smart Parking Digital Twin"/>

**FIGURE 01 — SMART PARKING DIGITAL TWIN MOBILE MOCKUP**

\<sub>Rancangan tampilan aplikasi pada perangkat smartphone\</sub>

\</div>

---

## ◈ 02 — DESIGN IDENTITY

\<div align="center">

### VISUAL CONCEPT & INTERFACE STYLE

*Modern parking system with a clean digital experience.*

\</div>

Perancangan tampilan menggunakan konsep teknologi modern dengan dominasi warna gelap dan aksen biru. Pemilihan warna tersebut bertujuan memberikan identitas visual yang konsisten dengan tema Smart Parking Digital Twin.

\<details> \<summary>\<b>◈ COLOR PALETTE — IDENTITAS WARNA\</b>\</summary>

| WARNA     | KODE      | PENGGUNAAN              |
| --------- | --------- | ----------------------- |
| Navy      | `#080F1E` | Latar belakang utama    |
| Dark Blue | `#123B66` | Panel dan area navigasi |
| Blue      | `#2563EB` | Tombol dan elemen utama |
| Cyan      | `#38BDF8` | Informasi dan aksen     |
| Purple    | `#7C3AED` | Aksen pendukung         |
| Green     | `#2DD4BF` | Penanda slot tersedia   |

\</details>

\<details> \<summary>\<b>◈ DESIGN PRINCIPLES — PRINSIP DESAIN\</b>\</summary>

- **Consistency:** penggunaan warna, ikon, dan elemen yang seragam.
- **Clarity:** informasi slot parkir ditampilkan secara jelas.
- **Simplicity:** navigasi dibuat sederhana dan mudah dipahami.
- **Responsiveness:** rancangan mempertimbangkan tampilan pada perangkat mobile.
- **Accessibility:** informasi status dibedakan dengan warna dan label.

\</details>

---

## ◈ 03 — APPLICATION INTERFACE

\<div align="center">

### TEN SCREEN DESIGN CONCEPT

*Gambaran halaman yang direncanakan dalam sistem.*

\</div>

| NO. | HALAMAN                   | DESKRIPSI TAMPILAN                                                           |
| :-: | ------------------------- | ---------------------------------------------------------------------------- |
|  01 | Splash Screen             | Menampilkan identitas dan nama Smart Parking Digital Twin.                   |
|  02 | Dashboard                 | Menampilkan ringkasan jumlah slot tersedia, terisi, dan kondisi area parkir. |
|  03 | Denah Parkir              | Memvisualisasikan pembagian area Zona A dan Zona B beserta status slot.      |
|  04 | Detail Slot               | Menampilkan kode slot, zona, serta informasi status parkir.                  |
|  05 | Simulasi Kendaraan Masuk  | Menampilkan input nomor plat dan proses simulasi kendaraan masuk.            |
|  06 | Simulasi Kendaraan Keluar | Menampilkan proses simulasi kendaraan keluar dari slot parkir.               |
|  07 | Riwayat Aktivitas         | Menampilkan catatan aktivitas kendaraan masuk dan keluar.                    |
|  08 | Pengaturan                | Menampilkan pilihan preset kondisi parkir dan pengaturan slot tidak aktif.   |
|  09 | Notifikasi                | Konsep pemberitahuan hasil proses simulasi.                                  |
|  10 | Profil                    | Konsep halaman informasi aplikasi.                                           |

---

## ◈ 04 — MAIN SYSTEM FEATURES

\<div align="center">

### CORE INTERFACE COMPONENTS

*Komponen tampilan yang mendukung fungsi utama sistem.*

\</div>

\<details>
\<summary>\<b>01 — DASHBOARD MONITORING\</b>\</summary>

Dashboard menjadi halaman utama yang memberikan gambaran kondisi area parkir. Informasi ditampilkan melalui ringkasan jumlah slot, status parkir, dan akses menuju denah area.

\</details>

\<details>
\<summary>\<b>02 — DIGITAL PARKING MAP\</b>\</summary>

Denah parkir digunakan untuk menampilkan posisi slot berdasarkan pembagian zona. Setiap slot memiliki penanda status agar kondisi area lebih mudah dipahami.

| STATUS        | KETERANGAN                           |
| ------------- | ------------------------------------ |
| 🟢 Tersedia   | Slot dapat digunakan dalam simulasi  |
| 🔵 Terisi     | Slot sedang digunakan dalam simulasi |
| ⚪ Tidak Aktif | Slot tidak digunakan                 |

\</details>

\<details>
\<summary>\<b>03 — VEHICLE SIMULATION\</b>\</summary>

Halaman simulasi digunakan untuk menggambarkan proses kendaraan masuk dan keluar. Pengguna dapat memasukkan nomor plat kendaraan dan menjalankan proses sesuai kondisi slot.

\</details>

\<details>
\<summary>\<b>04 — ACTIVITY HISTORY\</b>\</summary>

Riwayat aktivitas menampilkan catatan simulasi yang telah dilakukan. Data riwayat juga dapat diekspor dalam format JSON sesuai fitur sistem.

\</details>

\<details> \<summary>\<b>05 — PARKING SETTINGS\</b>\</summary>

Pengaturan digunakan untuk menjalankan preset kondisi parkir dan mengatur slot yang berstatus tidak aktif.

\</details>

---

## ◈ 05 — USER FLOW

\<div align="center">

### SYSTEM INTERACTION FLOW

*Alur sederhana penggunaan sistem Smart Parking Digital Twin.*

\</div>

```text
       MEMBUKA WEBSITE
              |
              v
          DASHBOARD
              |
              v
        DENAH AREA PARKIR
              |
              v
         PILIH SLOT
              |
              v
      CEK STATUS KETERSEDIAAN
              |
        +-----+-----+
        |           |
        v           v
    TERSEDIA    TIDAK TERSEDIA
        |           |
        v           v
 SIMULASI MASUK  PILIH SLOT LAIN
        |
        v
   SLOT MENJADI TERISI
        |
        v
   RIWAYAT DIPERBARUI
        |
        v
   SIMULASI SELESAI
```

---

## ◈ 06 — DESIGN SPECIFICATION

### SYSTEM DISPLAY INFORMATION

Rancangan antarmuka mengikuti pembagian area parkir yang digunakan dalam proyek, yaitu 10 slot parkir yang dibagi menjadi dua zona.

| KOMPONEN             | SPESIFIKASI                    |
| -------------------- | ------------------------------ |
| Nama Sistem          | Smart Parking Digital Twin     |
| Total Slot           | 10 Slot                        |
| Zona A               | P01–P05                        |
| Zona B               | P06–P10                        |
| Status Slot          | Tersedia, Terisi, Tidak Aktif  |
| Platform             | Website                        |
| Penyimpanan Simulasi | Browser LocalStorage           |
| Fokus Tampilan       | Monitoring dan simulasi parkir |

---

## ◈ 07 — DESIGN OBJECTIVES

\<div align="center">

### PURPOSE OF THE INTERFACE

\</div>

| NO. | TUJUAN PERANCANGAN                                          |
| :-: | ----------------------------------------------------------- |
|  01 | Mempermudah pemantauan kondisi area parkir.                 |
|  02 | Menampilkan informasi ketersediaan slot secara terstruktur. |
|  03 | Mempermudah proses simulasi kendaraan masuk dan keluar.     |
|  04 | Menyajikan riwayat aktivitas parkir dengan jelas.           |
|  05 | Memberikan tampilan yang konsisten dan mudah digunakan.     |

---

## ◈ 08 — DESIGN CONCLUSION

### UI/UX DESIGN OVERVIEW

Rancangan UI/UX Smart Parking Digital Twin dibuat untuk memberikan gambaran mengenai tampilan dan alur penggunaan sistem. Setiap halaman dirancang berdasarkan kebutuhan utama proyek, mulai dari dashboard monitoring, denah parkir, informasi slot, simulasi kendaraan, hingga pengelolaan riwayat aktivitas.

Dengan adanya rancangan ini, proses pengembangan sistem memiliki acuan visual yang lebih terarah. Desain juga disesuaikan dengan konsep Digital Twin agar informasi kondisi area parkir dapat ditampilkan secara lebih terstruktur.

---

\<div align="center">

\<img src="[https://capsule-render.vercel.app/api?type=waving&color=0:080F1E,45:123B66,100:312E81&height=120&section=footer&text=SMART%20PARKING%20DIGITAL%20TWIN&fontSize=20&fontColor=FFFFFF&animation=fadeIn](https://capsule-render.vercel.app/api?type=waving\&color=0:080F1E,45:123B66,100:312E81\&height=120\&section=footer\&text=SMART%20PARKING%20DIGITAL%20TWIN\&fontSize=20\&fontColor=FFFFFF\&animation=fadeIn)" width="100%"/>

**KELOMPOK 08 · REKAYASA PERANGKAT LUNAK**

\<sub>USER INTERFACE & USER EXPERIENCE — SPRINT 01\</sub>

\</div>
