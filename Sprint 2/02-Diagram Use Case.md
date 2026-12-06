%%{init: {"theme":"base","themeVariables":{"primaryColor":"#0F294A","primaryTextColor":"#F8FAFC","primaryBorderColor":"#818CF8","lineColor":"#818CF8","secondaryColor":"#1E1B4B","tertiaryColor":"#0B1730","fontFamily":"Arial"}}}%%
flowchart TD
    subgraph PENGGUNA["SWIMLANE: PENGGUNA AREA PARKIR"]
        direction TB
        UStart([● Start]) --> BukaWeb[Akses Dashboard & Denah Digital]
        BukaWeb --> KlikCek[Jalankan Pengecekan Ketersediaan Slot]
    end

    subgraph ENGINE["SWIMLANE: DIGITAL TWIN ENGINE"]
        direction TB
        KlikCek --> ReadStorage[(Baca Data Slot dari LocalStorage)]
        ReadStorage --> FilterSlot{Ada Slot Berstatus Tersedia?}
        FilterSlot -->|Tidak 0/10| InfoPenuh[Tampilkan Notifikasi Parkir Penuh]
        FilterSlot -->|Ya >= 1 Slot| TampilRekomendasi[Tampilkan Daftar Slot Kosong & Rekomendasi]
    end

    subgraph RESERVASI["SWIMLANE: KONFIRMASI PEMESANAN"]
        direction TB
        TampilRekomendasi --> PilihSlot[Pilih Kode Slot Tujuan P01–P10]
        PilihSlot --> Konfirmasi[Konfirmasi Pemesanan Slot]
        Konfirmasi --> LockSlot[Ubah Status Slot → Terisi / Dipesan]
        LockSlot --> SaveLog[(Simpan Log & Status ke LocalStorage)]
        SaveLog --> UpdateDenah[Sinkronisasi Denah 2D & Notifikasi Berhasil]
    end

    InfoPenuh --> UEnd([◉ End])
    UpdateDenah --> UEnd

    style PENGGUNA fill:#131638,color:#A78BFA,stroke:#A78BFA,stroke-width:1.5px
    style ENGINE fill:#081224,color:#38BDF8,stroke:#38BDF8,stroke-width:1.5px
    style RESERVASI fill:#0B192C,color:#22D3EE,stroke:#22D3EE,stroke-width:1.5px
