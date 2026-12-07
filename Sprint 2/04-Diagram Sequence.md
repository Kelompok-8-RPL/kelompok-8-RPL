<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Orbitron&weight=700&size=28&duration=3000&pause=1000&color=22D3EE¢er=true&vCenter=true&width=800&lines=SMART+PARKING+DIGITAL+TWIN;SEQUENCE+INTERACTION+FLOW;SPRINT+02+-+KELOMPOK+08" width="100%"/>

<img src="https://img.shields.io/badge/DIGITAL%20TWIN-SEQUENCE%20DIAGRAM-0284C7?style=for-the-badge"/>
<img src="https://img.shields.io/badge/STORAGE-LOCALSTORAGE%20%28NO%20IOT%29-0D9488?style=for-the-badge"/>
<img src="https://img.shields.io/badge/SLOTS-P01--P10%20%28ZONE%20A%20%26%20B%29-0369A1?style=for-the-badge"/>

**SISTEM MONITORING DAN SIMULASI AREA PARKIR BERBASIS DIGITAL TWIN**

</div>

---

<div align="center">

## ◈ 01 — SEQUENCE OVERVIEW

### STEP-BY-STEP SYSTEM MESSAGE FLOW

*Urutan eksekusi dan pertukaran pesan antar komponen pada simulasi parkir digital.*

</div>

Sequence Diagram pada proyek **Smart Parking Digital Twin** memetakan alur interaksi berurutan antara aktor, antarmuka web, modul simulasi/pengelolaan, dan *Browser LocalStorage* pada sistem simulasi **tanpa sensor IoT fisik**. Lingkungan simulasi mencakup **10 slot parkir** (`P01–P10` pada Zona A dan Zona B) dengan status **Tersedia**, **Terisi**, dan **Tidak Aktif**, di mana seluruh perubahan status dan log aktivitas disimpan secara lokal pada *Browser LocalStorage*.

<details>
<summary><b>◈ Spesifikasi Teknis Diagram</b></summary>

| ATRIBUT | DETAIL |
|---|---|
| Diagram | Sequence Diagram |
| Proyek | Smart Parking Digital Twin |
| Kategori | UML Interaction Diagram |
| Iterasi | Sprint 2 |
| Arsitektur Simulasi | Web Simulation (Tanpa IoT Fisik, Browser LocalStorage) |
| Cakupan Slot | 10 Slot (`P01–P10`, Zona A & B · Tersedia / Terisi / Tidak Aktif) |

</details>

---

## ◈ 02 — INTERACTION TRACKS

<div align="center">

### CORE EXECUTION SCENARIOS

*Tiga jalur interaksi utama yang menopang simulasi area parkir.*

</div>

<table>
<tr>
<td width="33%" align="center">

### ⬡ TRACK 01

**VIEW & SEARCH**

<img src="https://img.shields.io/badge/SCOPE-DENAH%20%26%20SLOT%20INFO-0284C7?style=flat-square"/>

</td>
<td width="33%" align="center">

### ⬡ TRACK 02

**VEHICLE SIMULATION**

<img src="https://img.shields.io/badge/SCOPE-ENTRY%20%26%20EXIT%20FLOW-0D9488?style=flat-square"/>

</td>
<td width="33%" align="center">

### ⬡ TRACK 03

**CONTROL & HISTORY**

<img src="https://img.shields.io/badge/SCOPE-PRESET%2C%20STATUS%20%26%20JSON-0369A1?style=flat-square"/>

</td>
</tr>
</table>

| JALUR ALUR | FUNGSI UTAMA |
|---|---|
| View & Search | Membaca data slot dari *LocalStorage* untuk melihat denah dan status slot, mencari slot atau plat kendaraan, melihat rekomendasi, serta mengecek ketersediaan. |
| Vehicle Simulation | Memproses simulasi kendaraan masuk ke slot **Tersedia** atau keluar dari slot **Terisi**, memperbarui status dan okupansi, mencatat log, dan menyimpan ke *LocalStorage*. |
| Control & History | Mengubah status slot (termasuk menandai **Tidak Aktif**), menjalankan preset kondisi parkir, serta melihat, mengekspor JSON, atau menghapus riwayat aktivitas. |

---

## ◈ 03 — SEQUENCE DIAGRAM VISUALS

<div align="center">

### SMART PARKING DIGITAL TWIN

*Visualisasi urutan pesan antar objek dan komponen sistem.*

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

## ◈ 04 — MESSAGE SEQUENCE MATRIX

### KEY PROCESS & STORAGE STEPS

Rangkuman urutan proses utama dari antarmuka pengguna hingga penyimpanan data di *Browser LocalStorage*.

| NO. | TAHAP SEQUENCE | MEKANISME PROSES |
|:---:|---|---|
| 01 | Muat Data Denah & Slot | UI meminta data slot (`P01–P10`) dari *LocalStorage* lalu memperbarui tampilan denah dan dashboard. |
| 02 | Pencarian Slot / Plat | Sistem menyaring slot aktif berdasarkan kode slot atau nomor/plat kendaraan yang dicari. |
| 03 | Cek Ketersediaan & Rekomendasi | Sistem mengecek slot berstatus **Tersedia** dan menyajikan rekomendasi slot kosong. |
| 04 |
