<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Orbitron&weight=700&size=28&duration=3000&pause=1000&color=38BDF8&center=true&vCenter=true&width=800&lines=SMART+PARKING+DIGITAL+TWIN;DIAGRAM+ACTIVITY;SPRINT+02+-+KELOMPOK+08" width="100%"/>

<img src="https://img.shields.io/badge/PROJECT-SMART%20PARKING-2563EB?style=for-the-badge"/>
<img src="https://img.shields.io/badge/SPRINT-02-0891B2?style=for-the-badge"/>
<img src="https://img.shields.io/badge/DIAGRAM-ACTIVITY-7C3AED?style=for-the-badge"/>

**RANCANGAN ANTARMUKA PENGGUNA**

*Monitoring dan Simulasi Area Parkir Berbasis Digital Twin*

</div>

---

## ◈ 01 — Pendahuluan

Perancangan UI/UX dilakukan untuk memberikan gambaran mengenai tampilan dan alur penggunaan sistem Smart Parking Digital Twin sebelum masuk ke tahap implementasi. Antarmuka dirancang agar informasi kondisi parkir mudah dipahami dan fitur utama dapat diakses dengan praktis.

Desain mengusung konsep modern dengan dominasi warna biru gelap, biru, dan cyan yang menggambarkan teknologi serta sistem digital.

## ◈ 02 — Hasil Rancangan Mockup

Mockup berikut memperlihatkan rancangan antarmuka Smart Parking Digital Twin secara keseluruhan. Rancangan terdiri dari sepuluh halaman yang menggambarkan tampilan awal aplikasi, monitoring area parkir, simulasi kendaraan, hingga pengelolaan sistem.

### 01 — Gambaran Keseluruhan Mockup

<div align="center">

<img src="./mockup-ui-smart-parking-1.png" width="100%" alt="Gambaran keseluruhan mockup Smart Parking Digital Twin"/>

<sub>Gambar 1. Gambaran keseluruhan sepuluh rancangan halaman aplikasi Smart Parking Digital Twin</sub>

</div>

---

### 02 — Pembagian Tampilan Utama dan Fitur Lanjutan

<div align="center">

<img src="./mockup-ui-smart-parking-2.png" width="100%" alt="Pembagian tampilan utama dan fitur lanjutan"/>

<sub>Gambar 2. Pembagian rancangan halaman utama dan fitur lanjutan aplikasi</sub>

</div>

---

### 03 — Rancangan Alur dan Fitur Aplikasi

<div align="center">

<img src="./mockup-ui-smart-parking-3.png" width="100%" alt="Rancangan alur dan fitur aplikasi"/>

<sub>Gambar 3. Rancangan halaman awal, simulasi, dan pengelolaan aplikasi</sub>

</div>

## ◈ 03 — Deskripsi Halaman

Berikut merupakan penjelasan fungsi dari setiap halaman yang ditampilkan pada rancangan mockup.

| No. | Halaman | Fungsi |
|:---:|---|---|
| 01 | Splash Screen | Menampilkan identitas dan tampilan awal aplikasi. |
| 02 | Dashboard | Menampilkan ringkasan kondisi area parkir. |
| 03 | Denah Parkir | Memperlihatkan posisi dan status setiap slot parkir. |
| 04 | Detail Slot | Menampilkan informasi kode, zona, dan status slot. |
| 05 | Simulasi Masuk | Menggambarkan proses kendaraan memasuki area parkir. |
| 06 | Simulasi Keluar | Menggambarkan proses kendaraan meninggalkan area parkir. |
| 07 | Riwayat Aktivitas | Menampilkan catatan kendaraan masuk dan keluar. |
| 08 | Pengaturan | Menyediakan pengaturan kondisi dan status slot parkir. |
| 09 | Notifikasi | Menampilkan informasi hasil simulasi dan pemberitahuan sistem. |
| 10 | Profil | Menampilkan informasi aplikasi dan menu pendukung. |

## ◈ 04 — Konsep Desain UI/UX

Perancangan antarmuka menggunakan konsep visual modern dengan tampilan yang konsisten pada setiap halaman.

| Elemen | Penerapan |
|---|---|
| Warna | Navy, biru, cyan, dan aksen hijau |
| Tipografi | Mengutamakan keterbacaan informasi |
| Navigasi | Menu disusun secara terstruktur |
| Komponen | Kartu informasi, indikator status, dan tabel |
| Tata Letak | Mengutamakan kemudahan pemantauan |
| Responsivitas | Dirancang agar menyesuaikan ukuran layar perangkat |

**Indikator status slot:**

- 🟢 **Tersedia** — Slot dapat digunakan.
- 🔴 **Terisi** — Slot sedang digunakan kendaraan.
- ⚪ **Tidak Aktif** — Slot tidak dapat digunakan sementara.

## ◈ 05 — Alur Penggunaan Sistem

Alur penggunaan aplikasi dirancang agar pengguna dapat memantau kondisi parkir dan menjalankan simulasi melalui beberapa tahapan.

```mermaid
flowchart TD
    A([Mulai]) --> B[Splash Screen]
    B --> C[Dashboard]
    C --> D[Denah Parkir]
    D --> E[Memilih Slot]
    E --> F[Detail Slot]
    F --> G{Pilih Aktivitas}
    G -->|Kendaraan Masuk| H[Simulasi Masuk]
    G -->|Kendaraan Keluar| I[Simulasi Keluar]
    H --> J[Notifikasi Hasil]
    I --> J
    J --> K[Riwayat Aktivitas]
    K --> C
```

## ◈ 06 — Tujuan Perancangan

Rancangan ini menjadi acuan dalam proses pengembangan antarmuka sistem. Dengan tampilan yang terstruktur, pengguna diharapkan dapat:

- Memantau kondisi area parkir dengan mudah.
- Melihat informasi dan status setiap slot.
- Menemukan slot parkir yang tersedia.
- Memahami proses simulasi kendaraan masuk dan keluar.
- Melihat riwayat aktivitas serta mengelola kondisi parkir.

## ◈ 07 — Catatan Pengembangan

Mockup ini merupakan rancangan visual yang digunakan sebagai pedoman dalam proses implementasi Smart Parking Digital Twin. Beberapa elemen tampilan dapat disesuaikan kembali berdasarkan kebutuhan dan fitur yang diterapkan pada sistem.

Sistem dikembangkan sebagai simulasi parkir berbasis web. Oleh karena itu, aktivitas kendaraan dan perubahan status slot dilakukan melalui interaksi pengguna, bukan melalui sensor parkir fisik.

## ◈ 08 — Penutup

Perancangan UI/UX merupakan salah satu bagian penting dalam pengembangan Smart Parking Digital Twin. Hasil mockup ini memberikan gambaran mengenai tampilan, navigasi, dan fitur aplikasi yang akan dikembangkan. Dengan adanya rancangan tersebut, proses implementasi diharapkan dapat berjalan lebih terarah dan sesuai dengan kebutuhan sistem.

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:080F1E,45:123B66,100:312E81&height=120&section=footer&text=SMART%20PARKING%20DIGITAL%20TWIN&fontSize=20&fontColor=FFFFFF&animation=fadeIn" width="100%"/>

**KELOMPOK 08 · REKAYASA PERANGKAT LUNAK**

<sub>SYSTEM ANALYSIS & DESIGN — SPRINT 02</sub>

</div>
