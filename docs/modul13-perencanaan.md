
# DOKUMEN PERENCANAAN PRAKTIKUM MODUL 13
## PERENCANAAN PRAKTIK APLIKASI TERINTEGRASI

### 1. Analisis Kebutuhan Pengguna

Aplikasi yang dikembangkan adalah aplikasi katalog buku laboratorium berbasis web menggunakan Laravel. Aplikasi ini memiliki dua jenis pengguna, yaitu Admin dan Pembaca.

Admin merupakan petugas laboratorium yang bertanggung jawab mengelola data buku. Pembaca merupakan mahasiswa yang menggunakan aplikasi untuk mencari dan melihat informasi buku tanpa dapat mengubah data.

#### A. Kebutuhan Admin

Masalah:
Daftar buku sulit ditelusuri apabila jumlah buku semakin banyak.

Kebutuhan:
1. Admin dapat melakukan login dan logout.
2. Admin dapat melihat seluruh daftar buku.
3. Admin dapat mencari buku berdasarkan judul.
4. Admin dapat memfilter buku berdasarkan kategori.
5. Admin dapat menambah buku.
6. Admin dapat mengubah data buku.
7. Admin dapat menghapus data buku.

#### B. Kebutuhan Pembaca

Masalah:
Pembaca membutuhkan cara yang lebih mudah dan cepat untuk menemukan buku yang diinginkan.

Kebutuhan:
1. Pembaca dapat melakukan login dan logout.
2. Pembaca dapat melihat daftar buku.
3. Pembaca dapat mencari buku berdasarkan judul.
4. Pembaca dapat memfilter buku berdasarkan kategori.
5. Pembaca tidak dapat menambah buku.
6. Pembaca tidak dapat mengubah buku.
7. Pembaca tidak dapat menghapus buku.

### 2. Matriks Kebutuhan dan Hak Akses

| Fitur | Admin | Pembaca | Kriteria Penerimaan |
|---|---|---|---|
| Login/logout | Ya | Ya | Pengguna dapat masuk dan keluar dari aplikasi |
| Daftar buku | Ya | Ya | Kedua peran dapat melihat daftar buku |
| Pencarian judul | Ya | Ya | Pencarian Laravel menghasilkan BK002 |
| Filter kategori | Ya | Ya | Kategori Pemrograman menampilkan BK001 dan BK002 |
| Tambah buku | Ya | Tidak | Hanya admin dapat menambahkan buku |
| Ubah buku | Ya | Tidak | Hanya admin dapat mengubah buku |
| Hapus buku | Ya | Tidak | Hanya admin dapat menghapus buku |

### 3. Batasan Sistem

1. Aplikasi meneruskan project Laravel dari Modul 12.
2. Aplikasi memiliki dua peran, yaitu admin dan pembaca.
3. Pencarian menggunakan metode GET.
4. Pencarian dilakukan berdasarkan judul buku.
5. Filter dilakukan berdasarkan kategori buku.
6. Fungsi CRUD hanya dapat digunakan oleh admin.
7. Pembaca hanya memiliki hak akses untuk melihat dan mencari buku.
8. Tidak menambahkan fitur peminjaman buku.
9. Tidak menambahkan tabel baru di luar kebutuhan Modul 13.
10. Rancangan menggunakan HTML dan kontrol browser biasa tanpa CSS.


### 4. Rancangan Use Case

#### Aktor 1: Admin

Admin memiliki hak akses untuk:
1. Login ke aplikasi.
2. Melihat daftar buku.
3. Mencari buku berdasarkan judul.
4. Memfilter buku berdasarkan kategori.
5. Menambah buku.
6. Mengubah buku.
7. Menghapus buku.
8. Logout dari aplikasi.

#### Aktor 2: Pembaca

Pembaca memiliki hak akses untuk:
1. Login ke aplikasi.
2. Melihat daftar buku.
3. Mencari buku berdasarkan judul.
4. Memfilter buku berdasarkan kategori.
5. Logout dari aplikasi.

Pembaca tidak memiliki hak akses untuk melakukan operasi tambah, ubah, dan hapus data buku.


### 5. Rancangan Skema Database

Aplikasi menggunakan tiga tabel utama, yaitu users, kategoris, dan bukus.

#### A. Tabel users

| Atribut | Keterangan |
|---|---|
| id | Primary Key |
| name | Nama pengguna |
| email | Email pengguna dan bersifat unik |
| password | Password yang disimpan dalam bentuk hash |
| role | Peran pengguna: admin atau pembaca |

Fungsi:
Menyimpan informasi pengguna yang dapat mengakses aplikasi.

#### B. Tabel kategoris

| Atribut | Keterangan |
|---|---|
| id | Primary Key |
| nama | Nama kategori dan bersifat unik |

Fungsi:
Menyimpan kategori buku yang digunakan dalam katalog.

#### C. Tabel bukus

| Atribut | Keterangan |
|---|---|
| id | Primary Key |
| kode | Kode buku dan bersifat unik |
| judul | Judul buku |
| kategori_id | Foreign Key yang mengarah ke kategoris.id |

Fungsi:
Menyimpan data buku yang ditampilkan dalam aplikasi.

#### D. Relasi Antar Tabel

1. Tabel users menyimpan data akun pengguna.
2. Tabel kategoris menyimpan data kategori.
3. Tabel bukus menyimpan informasi buku.
4. Setiap buku memiliki satu kategori melalui kategori_id.
5. Satu kategori dapat memiliki banyak buku.

Relasi:
kategoris.id → bukus.kategori_id

Aturan integritas:
- Email pengguna harus unik.
- Nama kategori harus unik.
- Kode buku harus unik.
- kategori_id harus mengacu pada id yang tersedia di tabel kategoris.


### 6. Rancangan Alur MVC

Fitur pencarian dan filter buku direncanakan menggunakan arsitektur Model-View-Controller (MVC).

#### Alur Pencarian Buku

1. Pembaca memasukkan kata kunci Laravel pada form pencarian.
2. Browser mengirim permintaan GET /buku?cari=Laravel.
3. Route mengarahkan permintaan ke BukuController@index.
4. BukuController menerima dan memvalidasi parameter pencarian.
5. Model Buku mengambil data menggunakan Eloquent serta relasi Kategori.
6. Data buku yang sesuai dikirim ke halaman Blade.
7. Halaman menampilkan hasil pencarian kepada pembaca.

Hasil yang diharapkan:
Pencarian Laravel menampilkan satu data, yaitu BK002 dengan judul Belajar Laravel.

#### Alur Filter Kategori

1. Pengguna memilih kategori Pemrograman.
2. Browser mengirim permintaan GET dengan parameter kategori_id.
3. BukuController@index memproses filter kategori.
4. Model Buku mengambil data berdasarkan kategori yang dipilih.
5. View menampilkan buku yang termasuk kategori tersebut.

Hasil yang diharapkan:
Kategori Pemrograman menampilkan BK001 dan BK002.

#### Alur Pembatasan Hak Akses

1. Pembaca mencoba membuka halaman /buku/create.
2. Route memeriksa autentikasi menggunakan middleware auth.
3. Middleware can:kelola-buku memeriksa hak akses pengguna.
4. Karena pengguna memiliki role pembaca, sistem menolak permintaan.
5. Server memberikan respons 403 Forbidden.

#### Komponen MVC

- Model: Buku, Kategori, dan User.
- Controller: BukuController@index.
- View: resources/views/buku/index.blade.php.
- Route: GET /buku.
- Middleware: auth dan can:kelola-buku untuk route tulis.


### 7. Rancangan Wireframe

Wireframe dibuat menggunakan HTML sederhana tanpa CSS sesuai ketentuan praktikum.

Rancangan halaman daftar buku memiliki beberapa komponen, yaitu:
1. Judul halaman Rancangan Daftar Buku.
2. Informasi pengguna yang sedang login.
3. Tombol keluar.
4. Form pencarian berdasarkan judul.
5. Pilihan kategori buku.
6. Tombol terapkan.
7. Tabel hasil pencarian yang menampilkan kode, judul, dan kategori buku.

Contoh hasil rancangan:
- Kata kunci: Laravel.
- Kategori: Semua.
- Hasil: BK002 - Belajar Laravel - Pemrograman.

Wireframe ini merupakan rancangan antarmuka untuk implementasi Modul 14, bukan hasil implementasi aplikasi yang sudah berjalan.


### 8. Backlog Praktik Modul 14

| No | Langkah Praktik | Bukti Selesai |
|---|---|---|
| 1 | Membuat validasi pencarian maksimal 100 karakter dan kategori_id yang tersedia. | Input salah ditolak dan input benar diterima. |
| 2 | Mengembangkan BukuController@index untuk memfilter buku menggunakan Eloquent. | Pencarian Laravel hanya menampilkan BK002. |
| 3 | Menyesuaikan Blade pada halaman daftar buku dengan form pencarian dan filter kategori. | Form pencarian dan filter tampil sesuai rancangan. |
| 4 | Menguji hak akses admin dan pembaca serta relasi kategori. | Admin dapat melakukan CRUD, pembaca hanya dapat melihat dan mencari buku. |
| 5 | Melakukan commit perubahan, pemeriksaan hasil, dan penyusunan laporan. | Riwayat Git dan bukti browser tersedia. |

#### Urutan Prioritas

Prioritas pertama adalah membuat validasi input karena data yang diterima harus sesuai dengan ketentuan.

Selanjutnya, proses pencarian dan filter dikembangkan pada BukuController@index.

Setelah itu, tampilan Blade disesuaikan agar pengguna dapat melakukan pencarian dan memilih kategori.

Tahap berikutnya adalah melakukan pengujian terhadap fungsi pencarian, filter, CRUD, serta hak akses kedua peran.

Tahap terakhir adalah menyimpan perubahan melalui Git dan menyusun laporan hasil praktik.


### 9. Kriteria Penerimaan

Kriteria penerimaan digunakan untuk menentukan apakah fitur yang akan dikembangkan sudah memenuhi kebutuhan pengguna.

#### Kriteria 1: Pencarian Buku

Diberikan pengguna yang telah login dan terdapat data BK001 serta BK002.

Ketika pengguna memasukkan kata kunci Laravel pada form pencarian.

Maka sistem menampilkan BK002 dengan judul Belajar Laravel.

#### Kriteria 2: Filter Kategori

Diberikan data buku dengan kategori Pemrograman.

Ketika pengguna memilih kategori Pemrograman.

Maka sistem menampilkan BK001 dan BK002.

#### Kriteria 3: Pencarian Kosong

Diberikan pengguna yang membuka halaman daftar buku tanpa memasukkan kata kunci.

Ketika pengguna membuka GET /buku tanpa parameter pencarian.

Maka sistem menampilkan daftar buku sesuai hak akses pengguna.

#### Kriteria 4: Hak Akses Admin

Diberikan pengguna yang login menggunakan akun admin.

Ketika admin membuka halaman daftar buku.

Maka sistem menampilkan daftar buku beserta fungsi tambah, ubah, dan hapus.

#### Kriteria 5: Hak Akses Pembaca

Diberikan pengguna yang login menggunakan akun pembaca.

Ketika pembaca membuka halaman daftar buku.

Maka sistem hanya menampilkan data buku tanpa fungsi tambah, ubah, dan hapus.

#### Kriteria 6: Perlindungan Route

Diberikan pengguna dengan role pembaca.

Ketika pengguna mencoba mengakses GET /buku/create secara langsung.

Maka sistem memberikan respons 403 Forbidden.

#### Kriteria 7: Validasi Input

Diberikan pengguna memasukkan kata kunci lebih dari 100 karakter atau kategori_id yang tidak tersedia.

Ketika pengguna mengirimkan permintaan pencarian.

Maka sistem menolak input yang tidak memenuhi validasi.


### 10. Catatan Konsultasi dan Revisi Rancangan

#### A. Catatan Konsultasi

Tanggal konsultasi:
[Isi tanggal konsultasi sebenarnya]

Pihak yang memberikan konsultasi:
[Isi dosen atau pihak yang memberikan masukan]

Materi yang dikonsultasikan:
1. Kebutuhan admin dan pembaca.
2. Matriks hak akses.
3. Relasi tiga tabel database.
4. Alur pencarian dan filter buku.
5. Rancangan wireframe.
6. Backlog praktik Modul 14.

Masukan yang diperoleh:
[Isi berdasarkan hasil konsultasi sebenarnya]

#### B. Revisi Rancangan

| Komponen | Rancangan Sebelumnya | Rancangan Setelah Revisi |
|---|---|---|
| Hak akses | Hak akses pengguna dirancang berdasarkan dua role. | CRUD hanya dapat dilakukan admin, sedangkan pembaca hanya dapat melihat dan mencari buku. |
| Pencarian | Pengguna dapat mencari buku berdasarkan judul. | Pencarian dirancang menggunakan parameter GET dan validasi maksimal 100 karakter. |

Alasan revisi:
Revisi dilakukan untuk memperjelas pembagian hak akses dan memastikan proses pencarian mengikuti kebutuhan aplikasi.

Catatan:
Revisi dan masukan konsultasi perlu disesuaikan dengan hasil konsultasi yang benar-benar dilakukan.


### 11. Repository dan Rencana Pengembangan

Repository project:
https://github.com/Jian56/praktikum-web-2401020056

Project menggunakan repository individu yang telah dibuat dan dikembangkan sejak Modul 12.

Pengembangan Modul 13 tetap menggunakan repository yang sama dan mempertahankan branch utama yang sudah berjalan.

Pada Modul 14 direncanakan pembuatan branch:

praktik/filter-buku

Perubahan yang direncanakan difokuskan pada BukuController@index, halaman resources/views/buku/index.blade.php, serta pengujian dan dokumentasi.
