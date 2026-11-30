Penjelasan Diagram Use Case

Smart Parking Digital Twin

1. Deskripsi Umum

Diagram Use Case Smart Parking Digital Twin menggambarkan interaksi antara tiga aktor dengan sistem parkir digital. Sistem ini dirancang untuk membantu pengelolaan area parkir melalui simulasi kendaraan masuk dan keluar serta pemantauan kondisi slot parkir secara digital.

Sistem memiliki fitur untuk menampilkan denah 10 slot parkir, status ketersediaan slot, jumlah slot terisi, jumlah slot kosong, serta riwayat perubahan status parkir. Data perubahan status disimpan menggunakan LocalStorage sehingga informasi dapat dipertahankan pada penyimpanan lokal browser.

2. Aktor Sistem

Terdapat tiga aktor utama yang berinteraksi dengan sistem Smart Parking Digital Twin.

A. Admin / Pengelola Parkir

Admin merupakan aktor yang bertanggung jawab dalam memantau dan mengelola sistem parkir.

Hak akses dan aktivitas admin meliputi:

Melihat riwayat perubahan status parkir.

Melakukan simulasi kendaraan masuk.

Melihat dashboard sistem parkir.

Melihat denah 10 slot parkir.

Melihat status slot parkir.

B. Petugas Parkir

Petugas parkir merupakan aktor yang membantu proses operasional parkir dengan melakukan simulasi aktivitas kendaraan.

Hak akses dan aktivitas petugas meliputi:

Melakukan simulasi kendaraan masuk.

Melakukan simulasi kendaraan keluar.

Melihat dashboard sistem parkir.

Memantau perubahan status slot parkir.

C. Pengguna Area Parkir

Pengguna area parkir merupakan aktor yang membutuhkan informasi mengenai kondisi dan ketersediaan tempat parkir.

Hak akses dan aktivitas pengguna meliputi:

Melihat dashboard parkir.

Melihat denah 10 slot parkir.

Melihat status setiap slot parkir.

Melihat jumlah slot parkir yang terisi.

Melihat jumlah slot parkir yang kosong.

3. Penjelasan Use Case

Berikut merupakan penjelasan fungsi-fungsi utama yang terdapat pada diagram.

No.

Use Case

Deskripsi

1

Melihat Riwayat Perubahan Status

Menampilkan riwayat perubahan kondisi slot parkir.

2

Simulasi Kendaraan Masuk

Mensimulasikan kendaraan yang memasuki area parkir.

3

Simulasi Kendaraan Keluar

Mensimulasikan kendaraan yang meninggalkan area parkir.

4

Melihat Dashboard

Menampilkan informasi utama mengenai kondisi area parkir.

5

Melihat Denah 10 Slot

Menampilkan visualisasi 10 slot parkir beserta posisinya.

6

Melihat Status Slot

Menampilkan kondisi setiap slot, apakah sedang terisi atau kosong.

7

Melihat Jumlah Slot Terisi

Menampilkan jumlah slot parkir yang sedang digunakan.

8

Melihat Jumlah Slot Kosong

Menampilkan jumlah slot parkir yang masih tersedia.

9

Memperbarui Status Slot

Memperbarui kondisi slot berdasarkan simulasi kendaraan masuk atau keluar.

10

Menyimpan Status ke LocalStorage

Menyimpan perubahan status slot parkir pada penyimpanan lokal browser.

4. Penjelasan Relasi Include

Pada diagram terdapat relasi <<include>> yang menunjukkan bahwa suatu proses selalu melibatkan proses lainnya.

Terdapat dua relasi include utama:

A. Simulasi Kendaraan Masuk → Memperbarui Status Slot

Ketika simulasi kendaraan masuk dilakukan, sistem akan memperbarui status slot parkir dari kosong menjadi terisi. Dengan demikian, kondisi slot pada sistem akan berubah sesuai aktivitas kendaraan.

B. Simulasi Kendaraan Keluar → Memperbarui Status Slot

Ketika simulasi kendaraan keluar dilakukan, sistem akan memperbarui status slot parkir dari terisi menjadi kosong sehingga slot tersebut dapat digunakan kembali.

C. Memperbarui Status Slot → Menyimpan Status ke LocalStorage

Setelah status slot diperbarui, sistem akan menyimpan perubahan tersebut ke LocalStorage. Hal ini bertujuan agar data status parkir tetap tersimpan pada penyimpanan lokal browser.

5. Alur Kerja Sistem

Secara umum, alur kerja Smart Parking Digital Twin adalah sebagai berikut:

Aktor membuka sistem Smart Parking Digital Twin.

Sistem menampilkan dashboard dan informasi kondisi area parkir.

Admin atau petugas melakukan simulasi kendaraan masuk atau keluar.

Sistem memproses simulasi dan memperbarui status slot parkir.

Perubahan status disimpan ke LocalStorage.

Sistem menampilkan kondisi terbaru pada denah dan dashboard.

Pengguna dapat melihat informasi slot terisi dan slot kosong.

Admin dapat melihat riwayat perubahan status parkir.

6. Tujuan Sistem

Sistem Smart Parking Digital Twin memiliki beberapa tujuan utama, yaitu:

Mempermudah pemantauan kondisi area parkir secara digital.

Memberikan informasi ketersediaan slot parkir secara langsung berdasarkan simulasi.

Membantu petugas dalam memvisualisasikan aktivitas kendaraan masuk dan keluar.

Menampilkan informasi jumlah slot parkir yang terisi dan kosong.

Menyimpan perubahan status parkir menggunakan LocalStorage.

Memberikan gambaran digital mengenai kondisi area parkir melalui visualisasi 10 slot parkir.

7. Kesimpulan

Berdasarkan diagram Use Case tersebut, Smart Parking Digital Twin merupakan sistem simulasi parkir digital yang melibatkan tiga aktor, yaitu Admin/Pengelola Parkir, Petugas Parkir, dan Pengguna Area Parkir.

Sistem ini berfokus pada simulasi kendaraan masuk dan keluar, pembaruan status slot parkir, serta penyajian informasi ketersediaan tempat parkir melalui dashboard dan visualisasi 10 slot parkir.

Dengan adanya sistem ini, proses pemantauan dan pengelolaan area parkir dapat dilakukan secara lebih mudah, terstruktur, dan informatif.
