# Deployment Diagram — Smart Parking Digital Twin

**Sprint 2 · Kelompok 08 · Rekayasa Perangkat Lunak**

---

## Gambaran Umum

Deployment diagram menggambarkan hubungan antara perangkat lunak, artefak, dan lingkungan tempat sistem dijalankan. Pada **Smart Parking Digital Twin**, aplikasi berjalan sebagai simulasi berbasis web **tanpa sensor IoT fisik**, dengan **10 slot parkir** (`P01–P10` di Zona A dan Zona B; status **Tersedia**, **Terisi**, dan **Tidak Aktif**) serta riwayat aktivitas yang disimpan pada **Browser LocalStorage**.

| Atribut | Detail |
|---|---|
| Proyek | Smart Parking Digital Twin |
| Diagram | Deployment Diagram (UML) |
| Sprint | Sprint 2 |
| Arsitektur | Web Simulation (Tanpa Sensor IoT Fisik) |
| Penyimpanan | Browser LocalStorage |

---

## Diagram Deployment

<p align="center">
  <img src="./04-diagram-deployment.png" width="100%" alt="Deployment Diagram Smart Parking Digital Twin" />
</p>

---

## Komponen & Penempatan

| Node / Komponen | Artefak & Peran |
|---|---|
| **Web Hosting / Server** | Menyimpan dan menyajikan berkas aplikasi web statis (HTML, CSS, JavaScript, serta aset) kepada peramban. |
| **Web Browser** | Menjalankan antarmuka dashboard, denah slot (`P01–P10` Zona A & B), pencarian/rekomendasi, simulasi kendaraan masuk/keluar, pengaturan status & preset, serta ekspor riwayat JSON. |
| **Browser LocalStorage** | Menyimpan kondisi slot (**Tersedia**, **Terisi**, **Tidak Aktif**) dan riwayat aktivitas secara lokal di sisi klien tanpa perangkat keras sensor IoT fisik maupun basis data server. |

---

## Catatan

* **Tanpa Sensor IoT Fisik:** Seluruh perubahan kondisi slot pada `P01–P10` (Zona A dan Zona B) terjadi melalui simulasi antarmuka dan pengelolaan pengguna, petugas, atau admin.
* **Persistensi LocalStorage:** Data slot dan riwayat aktivitas tersimpan di *Browser LocalStorage* pada peramban klien dan dapat diekspor ke format JSON.
