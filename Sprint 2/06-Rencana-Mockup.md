&#x20;\<div align="center">

\<img src="[https://capsule-render.vercel.app/api?type=venom&height=220&color=0:080D20,40:123B66,75:075985,100:312E81&text=UI%2FUX%20MOCKUP&fontColor=FFFFFF&fontSize=43&fontAlignY=38&desc=SMART%20PARKING%20DIGITAL%20TWIN&descSize=14&descAlignY=58&animation=fadeIn](https://capsule-render.vercel.app/api?type=venom\&height=220\&color=0:080D20,40:123B66,75:075985,100:312E81\&text=UI%2FUX%20MOCKUP\&fontColor=FFFFFF\&fontSize=43\&fontAlignY=38\&desc=SMART%20PARKING%20DIGITAL%20TWIN\&descSize=14\&descAlignY=58\&animation=fadeIn)" width="100%"/>

\<img src="[https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=16&duration=2800&pause=900&color=22D3EE&center=true&vCenter=true&width=700&lines=DESIGNING+THE+USER+INTERFACE;PLANNING+THE+MOBILE+EXPERIENCE;SMART+PARKING+SYSTEM](https://readme-typing-svg.demolab.com?font=JetBrains+Mono\&weight=700\&size=16\&duration=2800\&pause=900\&color=22D3EE\&center=true\&vCenter=true\&width=700\&lines=DESIGNING+THE+USER+INTERFACE;PLANNING+THE+MOBILE+EXPERIENCE;SMART+PARKING+SYSTEM)"/>

\<img src="[https://img.shields.io/badge/DOCUMENT-UI%2FUX%20MOCKUP-0891B2?style=for-the-badge](https://img.shields.io/badge/DOCUMENT-UI%2FUX%20MOCKUP-0891B2?style=for-the-badge)"/> \<img src="[https://img.shields.io/badge/SPRINT-02-2563EB?style=for-the-badge](https://img.shields.io/badge/SPRINT-02-2563EB?style=for-the-badge)"/> \<img src="[https://img.shields.io/badge/TEAM-KELOMPOK%2008-7C3AED?style=for-the-badge](https://img.shields.io/badge/TEAM-KELOMPOK%2008-7C3AED?style=for-the-badge)"/>

\</div>

---

\<div align="center">

# ◈ RANCANGAN ANTARMUKA SISTEM

### Smart Parking Digital Twin

*UI/UX Design & Rencana Mockup*

\</div>

## 01 / GAMBARAN MOCKUP

Rancangan mockup ini dibuat sebagai gambaran awal tampilan dan alur penggunaan sistem **Smart Parking Digital Twin**. Desain antarmuka mengutamakan tampilan yang sederhana, modern, dan mudah digunakan.

Mockup dirancang dengan konsep tampilan aplikasi mobile, menggunakan kombinasi warna navy, biru, dan cyan agar sesuai dengan tema teknologi dan sistem parkir digital.

Rancangan ini menjadi acuan dalam proses pengembangan tampilan website, mulai dari dashboard hingga pengelolaan aktivitas parkir.

### Design Concept

| ELEMEN        | KONSEP PERANCANGAN             |
| :------------ | :----------------------------- |
| Tema          | Modern Digital Parking         |
| Platform      | Mobile UI/UX Concept           |
| Warna utama   | Navy, Blue, Cyan               |
| Gaya tampilan | Minimalis dan modern           |
| Navigasi      | Sederhana dan terstruktur      |
| Fokus desain  | Monitoring dan simulasi parkir |

## 02 / RANCANGAN TAMPILAN

### Mobile Application Interface

Mockup direncanakan memiliki beberapa halaman utama yang saling terhubung. Setiap halaman memiliki fungsi berbeda untuk mendukung proses monitoring dan simulasi parkir.

| NO. | HALAMAN                   | RANCANGAN FUNGSI                                                     |
| :-: | :------------------------ | :------------------------------------------------------------------- |
|  01 | Splash Screen             | Tampilan pembuka dengan identitas Smart Parking Digital Twin.        |
|  02 | Dashboard                 | Menampilkan ringkasan kondisi parkir dan jumlah slot.                |
|  03 | Denah Parkir              | Menampilkan peta digital slot parkir Zona A dan Zona B.              |
|  04 | Detail Slot               | Menampilkan informasi kode slot dan status parkir.                   |
|  05 | Simulasi Kendaraan Masuk  | Menampilkan proses simulasi kendaraan masuk dan pemilihan slot.      |
|  06 | Simulasi Kendaraan Keluar | Menampilkan proses kendaraan keluar dari area parkir.                |
|  07 | Riwayat Aktivitas         | Menampilkan catatan aktivitas kendaraan dan perubahan status slot.   |
|  08 | Pengaturan                | Menyediakan pengaturan status slot dan preset kondisi parkir.        |
|  09 | Notifikasi                | Menampilkan informasi perubahan kondisi parkir.                      |
|  10 | Profil                    | Menampilkan informasi pengguna sebagai rancangan antarmuka tambahan. |

### Alur Fitur Antarmuka

```mermaid
flowchart TD
    A["SPLASH SCREEN"] --> B["DASHBOARD"]
    B --> C["DENAH PARKIR"]
    B --> D["RIWAYAT AKTIVITAS"]
    B --> E["PENGATURAN"]

    C --> F["DETAIL SLOT"]
    F --> G["SIMULASI KENDARAAN MASUK"]
    F --> H["SIMULASI KENDARAAN KELUAR"]

    B --> I["NOTIFIKASI"]
    B --> J["PROFIL"]

    style A fill:#164E63,color:#fff,stroke:#22D3EE
    style B fill:#1E3A8A,color:#fff,stroke:#60A5FA
    style C fill:#312E81,color:#fff,stroke:#818CF8
    style F fill:#4C1D95,color:#fff,stroke:#C084FC
    style G fill:#115E59,color:#fff,stroke:#2DD4BF
    style H fill:#115E59,color:#fff,stroke:#2DD4BF
```

## 03 / PENJELASAN TAMPILAN

### Interface Description

**01 — Splash Screen**

Halaman pembuka yang menampilkan nama dan identitas sistem Smart Parking Digital Twin sebelum pengguna masuk ke halaman utama.

**02 — Dashboard**

Halaman utama yang menampilkan informasi jumlah slot parkir, slot tersedia, slot terisi, dan slot tidak aktif. Dashboard menjadi pusat monitoring kondisi area parkir.

**03 — Denah Parkir**

Menampilkan susunan 10 slot parkir yang dibagi menjadi dua zona, yaitu Zona A (P01–P05) dan Zona B (P06–P10). Setiap slot memiliki warna berdasarkan statusnya.

**04 — Detail Slot**

Menampilkan informasi lebih lanjut mengenai slot parkir yang dipilih, seperti kode slot dan kondisi ketersediaannya.

**05 — Simulasi Kendaraan Masuk**

Digunakan untuk menggambarkan proses kendaraan masuk dengan memasukkan informasi plat kendaraan dan menentukan slot parkir.

**06 — Simulasi Kendaraan Keluar**

Menggambarkan proses kendaraan meninggalkan area parkir sehingga status slot dapat diperbarui menjadi tersedia.

**07 — Riwayat Aktivitas**

Menampilkan daftar aktivitas simulasi kendaraan masuk, kendaraan keluar, serta perubahan status slot parkir.

**08 — Pengaturan**

Berisi pengaturan kondisi parkir, termasuk preset kondisi dan pengelolaan slot yang tidak aktif.

**09 — Notifikasi**

Menampilkan informasi atau pemberitahuan ketika terdapat perubahan kondisi pada sistem parkir.

**10 — Profil**

Merupakan rancangan halaman tambahan untuk menampilkan informasi pengguna. Halaman ini bersifat konseptual dan bukan fitur autentikasi pada prototype saat ini.

### Status Slot Parkir

| STATUS                                                                                                                                                   | KETERANGAN                         |
| :------------------------------------------------------------------------------------------------------------------------------------------------------- | :--------------------------------- |
| \<img src="[https://img.shields.io/badge/TERSEDIA-16A34A?style=flat-square](https://img.shields.io/badge/TERSEDIA-16A34A?style=flat-square)"/>           | Slot dapat digunakan untuk parkir. |
| \<img src="[https://img.shields.io/badge/TERISI-DC2626?style=flat-square](https://img.shields.io/badge/TERISI-DC2626?style=flat-square)"/>               | Slot sedang digunakan kendaraan.   |
| \<img src="[https://img.shields.io/badge/TIDAK%20AKTIF-64748B?style=flat-square](https://img.shields.io/badge/TIDAK%20AKTIF-64748B?style=flat-square)"/> | Slot sedang tidak dapat digunakan. |

### Pembagian Area Parkir

|    ZONA   | KODE SLOT     |    JUMLAH   |
| :-------: | :------------ | :---------: |
|   Zona A  | P01 – P05     |    5 Slot   |
|   Zona B  | P06 – P10     |    5 Slot   |
| **TOTAL** | **P01 – P10** | **10 Slot** |

## 04 / TUJUAN PERANCANGAN

Rancangan UI/UX ini dibuat untuk memberikan gambaran mengenai tampilan sistem sebelum masuk ke tahap implementasi. Dengan adanya mockup, proses pengembangan dapat dilakukan lebih terarah dan sesuai dengan kebutuhan sistem.

Tujuan utama perancangan ini adalah:

1. Memberikan gambaran visual mengenai sistem Smart Parking Digital Twin.
2. Mempermudah pengguna dalam memahami informasi kondisi parkir.
3. Menyusun navigasi antarmuka agar lebih terstruktur.
4. Menampilkan informasi slot parkir melalui peta digital.
5. Mendukung proses simulasi kendaraan masuk dan keluar.
6. Menjadi acuan dalam pengembangan tampilan website.

### Catatan Implementasi

Mockup merupakan rancangan antarmuka dan tidak seluruh halamannya menjadi fitur yang berdiri sendiri pada website. Fitur yang dikembangkan tetap mengikuti fungsi prototype Smart Parking Digital Twin, yaitu monitoring 10 slot parkir, simulasi kendaraan, pengelolaan status, dan riwayat aktivitas.

Halaman profil hanya berupa konsep tampilan dan tidak menunjukkan bahwa sistem telah memiliki fitur login atau autentikasi pengguna.

---

\<div align="center">

\<img src="[https://capsule-render.vercel.app/api?type=waving&color=0:080D20,50:075985,100:312E81&height=140&section=footer&text=SMART%20PARKING%20DIGITAL%20TWIN&fontColor=FFFFFF&fontSize=20&fontAlignY=65](https://capsule-render.vercel.app/api?type=waving\&color=0:080D20,50:075985,100:312E81\&height=140\&section=footer\&text=SMART%20PARKING%20DIGITAL%20TWIN\&fontColor=FFFFFF\&fontSize=20\&fontAlignY=65)"/>

**SMART PARKING DIGITAL TWIN**

\<sub>UI/UX DESIGN — SPRINT 02\</sub>

\<sub>KELOMPOK 08 · REKAYASA PERANGKAT LUNAK\</sub>

\</div>
