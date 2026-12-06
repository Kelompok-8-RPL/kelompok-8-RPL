<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Orbitron&weight=700&size=28&duration=3000&pause=1000&color=38BDF8&center=true&vCenter=true&width=800&lines=SMART+PARKING+DIGITAL+TWIN;SYSTEM+ANALYSIS+%26+DESIGN;SPRINT+02+-+KELOMPOK+08" width="100%"/>

<img src="https://img.shields.io/badge/PROJECT-SMART%20PARKING-2563EB?style=for-the-badge"/>
<img src="https://img.shields.io/badge/SPRINT-02-0891B2?style=for-the-badge"/>
<img src="https://img.shields.io/badge/TEAM-KELOMPOK%2008-7C3AED?style=for-the-badge"/>

**SISTEM MONITORING DAN SIMULASI AREA PARKIR BERBASIS DIGITAL TWIN**

</div>

---

<div align="center">

<img src="https://img.shields.io/badge/02-USE%20CASE-2563EB?style=for-the-badge"/>

# DIAGRAM USE CASE

*Gambaran interaksi aktor dengan fitur sistem simulasi parkir berbasis web tanpa IoT.*

</div>

## ◈ 1. Deskripsi Diagram

Diagram Use Case menggambarkan hubungan interaksi antara aktor dan fitur yang tersedia pada **Smart Parking Digital Twin**[cite: 10]. Sistem berjalan sebagai aplikasi web simulasi **tanpa sensor IoT fisik** dengan **10 slot parkir** (`P01–P10` pada Zona A dan Zona B), tiga status slot (**Tersedia**, **Terisi**, dan **Tidak Aktif**), serta penyimpanan data lokal di *Browser LocalStorage*.

## ◈ 2. Visualisasi Diagram Use Case

<div align="center">

<img src="https://img.shields.io/badge/USE%20CASE%20MODEL-3%20AKTOR-0E7490?style=flat-square"/>
<img src="https://img.shields.io/badge/SYSTEM-DIGITAL%20TWIN-2563EB?style=flat-square"/>
<img src="https://img.shields.io/badge/STORAGE-LOCALSTORAGE-7C3AED?style=flat-square"/>

<br/>

<img src="./02-diagram%20use%20case.png" alt="Diagram Use Case Smart Parking Digital Twin" width="100%"/>

</div>

```plantuml
@startuml
title USE CASE DIAGRAM\nSMART PARKING DIGITAL TWIN

left to right direction

skinparam backgroundColor #080F1E
skinparam shadowing false
skinparam defaultFontName Arial
skinparam defaultFontColor white

skinparam actor {
    BackgroundColor #172554
    BorderColor #38BDF8
    FontColor white
}

skinparam usecase {
    BackgroundColor #102A43
    BorderColor #38BDF8
    FontColor white
}

skinparam rectangle {
    BackgroundColor #0B1426
    BorderColor #2563EB
    FontColor #38BDF8
}

skinparam note {
    BackgroundColor #0F172A
    BorderColor #38BDF8
    FontColor #E2E8F0
}

actor "Admin / Pengelola" as Admin
actor "Petugas Parkir" as Petugas
actor "Pengguna Parkir" as User

rectangle "SMART PARKING DIGITAL TWIN" {
    usecase "Melihat Dashboard & Okupansi" as UC1
    usecase "Melihat Denah Slot (P01-P10)" as UC2
    usecase "Melihat Riwayat Aktivitas" as UC3

    usecase "Mencari & Melihat Rekomendasi Slot" as UC4
    usecase "Cek & Pesan Slot Parkir" as UC5

    usecase "Simulasi Kendaraan Masuk" as UC6
    usecase "Simulasi Kendaraan Keluar" as UC7
    usecase "Mengubah Status Slot Manual\n(Tersedia / Terisi / Tidak Aktif)" as UC8

    usecase "Mengatur Data Slot & Area" as UC9
    usecase "Reset Data Simulasi" as UC10
}

Admin -- UC1
Admin -- UC2
Admin -- UC3
Admin -- UC9
Admin -- UC10

Petugas -- UC1
Petugas -- UC2
Petugas -- UC3
Petugas -- UC6
Petugas -- UC7
Petugas -- UC8

User -- UC1
User -- UC2
User -- UC4
User -- UC5

note right of UC8
  Simulasi web tanpa IoT:
  10 slot (Zona A & B) dan riwayat
  disimpan pada Browser LocalStorage.
end note

@enduml
