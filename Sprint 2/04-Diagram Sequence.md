# 🅿️ SMART PARKING DIGITAL TWIN

![Sequence](https://img.shields.io/badge/SPRINT_2-SEQUENCE_DIAGRAM-9333EA?style=for-the-badge)
![Project](https://img.shields.io/badge/PROJECT-SMART_PARKING-2563EB?style=for-the-badge)

> **Dokumentasi Sequence Diagram**
>
> Menggambarkan proses komunikasi antara pengguna, aplikasi, dan sistem parkir dalam pengecekan serta pemesanan slot parkir.

---

## 📌 01. Deskripsi Diagram

Sequence Diagram merupakan diagram yang menggambarkan urutan interaksi dan komunikasi antara beberapa komponen dalam sebuah sistem berdasarkan urutan waktu.

Pada project **Smart Parking Digital Twin**, diagram ini menjelaskan bagaimana pengguna berinteraksi dengan aplikasi, kemudian aplikasi berkomunikasi dengan sistem parkir untuk memeriksa ketersediaan slot dan memproses pemesanan parkir.

## 🖼️ 02. Visualisasi Diagram

<p align="center">
  <img src="./Diagram%20sequence.drawio.png" alt="Sequence Diagram Smart Parking Digital Twin" width="850">
</p>

<p align="center">
  <em>Gambar 1. Sequence Diagram Smart Parking Digital Twin</em>
</p>

---

## 👥 03. Komponen yang Terlibat

| No. | Komponen | Penjelasan |
|:---:|---|---|
| 1 | 👤 Pengguna | Membuka aplikasi, memilih slot parkir, dan menerima informasi pemesanan. |
| 2 | 📱 Aplikasi | Menjadi penghubung antara pengguna dengan sistem parkir serta menampilkan informasi. |
| 3 | 🅿️ Sistem Parkir | Memeriksa ketersediaan slot, memproses pemesanan, dan memberikan konfirmasi. |

---

## 🔄 04. Alur Interaksi Sistem

### 🔵 Tahap 1 — Pengecekan Ketersediaan Parkir

Tahap pertama dilakukan untuk mengetahui apakah masih terdapat slot parkir yang dapat digunakan.

Urutan proses:

1. Pengguna membuka aplikasi Smart Parking.
2. Aplikasi mengirimkan permintaan pengecekan slot parkir kepada sistem.
3. Sistem parkir melakukan pemeriksaan ketersediaan slot.
4. Sistem mengirimkan informasi hasil pengecekan kepada aplikasi.

**Hasil:** Aplikasi menerima informasi mengenai kondisi slot parkir dari sistem.

### 🟢 Tahap 2 — Pemesanan Slot Parkir

Apabila hasil pengecekan menunjukkan bahwa slot parkir masih tersedia, proses dilanjutkan dengan pemesanan.

Urutan proses:

1. Pengguna memilih slot parkir melalui aplikasi.
2. Aplikasi mengirimkan permintaan pemesanan slot kepada sistem parkir.
3. Sistem parkir memproses permintaan pemesanan.
4. Sistem mengirimkan konfirmasi bahwa pemesanan berhasil.
5. Aplikasi menyampaikan informasi keberhasilan pemesanan kepada pengguna.

**Hasil:** Pengguna menerima pemberitahuan bahwa slot parkir berhasil dipesan.

### 🔴 Kondisi Alternatif — Parkir Penuh

Apabila sistem menemukan bahwa slot parkir sudah penuh, proses pemesanan tidak dilanjutkan.

Urutan proses:

1. Sistem parkir mengirimkan informasi bahwa parkir sudah penuh kepada aplikasi.
2. Aplikasi menerima informasi tersebut.
3. Aplikasi menampilkan pemberitahuan bahwa slot parkir tidak tersedia kepada pengguna.

**Hasil:** Pengguna mengetahui bahwa parkir sedang penuh.

---

## 📊 05. Ringkasan Kondisi Sistem

| Kondisi | Proses Sistem | Hasil |
|---|---|---|
| 🟢 Slot tersedia | Sistem melanjutkan proses pemesanan. | Slot berhasil dipesan. |
| 🔴 Slot penuh | Sistem mengirimkan informasi parkir penuh. | Pengguna menerima pemberitahuan. |

---

## 🎯 06. Tujuan Penerapan

Sequence Diagram ini dibuat untuk:

- Memperjelas komunikasi antara pengguna, aplikasi, dan sistem parkir.
- Menjelaskan urutan pengecekan ketersediaan slot.
- Menggambarkan proses pemesanan slot parkir.
- Menunjukkan respons sistem ketika parkir penuh.
- Menjadi acuan dalam pengembangan fitur Smart Parking Digital Twin.

---

## 📝 07. Kesimpulan

Berdasarkan Sequence Diagram, sistem Smart Parking Digital Twin melibatkan tiga komponen utama, yaitu pengguna, aplikasi, dan sistem parkir. Proses dimulai ketika pengguna membuka aplikasi, kemudian sistem melakukan pengecekan ketersediaan slot parkir.

Apabila slot masih tersedia, pengguna dapat melanjutkan proses pemesanan hingga menerima konfirmasi keberhasilan. Namun, apabila parkir sudah penuh, aplikasi akan menampilkan pemberitahuan kepada pengguna.

Dengan adanya diagram ini, urutan komunikasi antar komponen dapat dipahami dengan lebih jelas sehingga dapat dijadikan acuan dalam proses pengembangan sistem.

---

<div align="center">

**SMART PARKING DIGITAL TWIN**

*Smart Monitoring • Parking Availability • Digital Reservation*

<sub>Dokumentasi Rekayasa Perangkat Lunak — Sprint 2</sub>

</div>
