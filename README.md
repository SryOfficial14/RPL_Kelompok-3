# SIVIN — Sistem Informasi Inventori

## 1. Tentang Proyek
**SIVIN (Sistem Informasi Inventori)** merupakan aplikasi berbasis web yang dibuat untuk membantu proses pengelolaan dan pencatatan persediaan barang. Aplikasi ini dikembangkan sebagai proyek kelompok pada mata kuliah **Rekayasa Perangkat Lunak (RPL)**.

Sistem ini dirancang untuk mempermudah pengguna dalam mengelola data barang, mencatat barang masuk dan barang keluar, mengelola data pemasok (*supplier*), lokasi penyimpanan, peminjaman barang, serta memantau laporan stok secara terstruktur dan efisien.

---

## 2. Anggota Kelompok 3
- **Arib Alfakhri** (2501141001)
- **Rida Putri Aulia** (2501142001)
- **Nurma Riska Alivia** (2501142003)
- **Surya Adi Pratama Sianturi** (2501143006)

---

## 3. Struktur & Fitur Utama
- **Manajemen Pengguna & Autentikasi**: Fitur login dan pembatasan hak akses pengguna (Admin, Petugas, Peminjam).
- **Data Master**: Pengelolaan data barang, kategori barang, lokasi penyimpanan, dan data *supplier*.
- **Transaksi Inventori**: Pencatatan barang masuk, barang keluar, peminjaman, pengembalian barang, serta riwayat mutasi stok.
- **Laporan & Dokumentasi**: Rekapitulasi stok barang, dashboard ringkasan, dan dokumentasi pengujian perangkat lunak.

---

## 4. Teknologi yang Digunakan
* **Bahasa Pemrograman:** PHP Native (Pola MVC)
* **Basis Data:** MySQL / MariaDB
* **Antarmuka (UI):** HTML5, CSS3, JavaScript, AdminLTE 3 / Bootstrap
* **Lingkungan Server:** Apache (Laragon / XAMPP)

## 5. Tautan Form & Dokumentasi
- **Formulir Wawancara UAT (GitHub Pages)**: [Buka Formulir UAT](https://sryofficial14.github.io/RPL_Kelompok-3/)
- **Laporan Pengujian Perangkat Lunak**: [laporan rpl_kel3.pdf](./laporan%20rpl_kel3.pdf)
- **Persentasi Materi Kelompok Kami**: [ppt_rpl kel 3.pptx](./Kelompok%203%20RPL%20(Surya%2C%20Arib%2C%20Rida%2C%20Nurma).pptx)
- **Repositori GitHub**: [RPL_Kelompok-3](https://github.com/SryOfficial14/RPL_Kelompok-3)

---

## 6. Arsitektur & Struktur Basis Data

Basis data dirancang menggunakan DBMS **MySQL / MariaDB** dengan *storage engine* **InnoDB** untuk menjamin integritas referensial melalui relasi *Foreign Key*, *Cascading*, dan penerapan kaidah normalisasi data.

* **Nama Database:** `db_sivin`
* **Karakter Set:** `utf8mb4`
* **Collation:** `utf8mb4_unicode_ci`

### Pengelompokan Tabel Basis Data

#### A. Tabel Master Data
1. **`users` / `pengguna`**: Menyimpan identitas pengelola, kredensial login (username & password hash), status akun, serta hak akses (`admin`, `petugas`, `peminjam`).
2. **`kategori`**: Klasifikasi jenis barang atau aset inventaris (contoh: Peralatan Elektronik, ATK, Perkakas, Mebel).
3. **`lokasi` / `ruangan`**: Data penempatan fisik aset (contoh: Lab Komputer, Ruang Dosen, Gudang Utama).
4. **`supplier` / `pemasok`**: Informasi profil penyedia atau distributor pengadaan aset barang.
5. **`barang`**: Data induk inventaris yang mencakup kode barang, nama, relasi kategori, lokasi, batas stok minimum, dan stok yang tersedia.

#### B. Tabel Transaksi (Pola Header-Detail)
6. **`barang_masuk` (Header)**: Mencatat nomor faktur/surat jalan pengadaan, tanggal penerimaan, supplier rekanan, dan petugas pencatat.
7. **`barang_masuk_detail` (Detail)**: Rincian item barang beserta kuantitas dan harga satuan yang masuk pada satu nota pengadaan.
8. **`peminjaman` (Header)**: Mencatat kode transaksi peminjaman, identitas peminjam, tanggal pinjam, batas waktu kembali, dan status nota.
9. **`peminjaman_detail` (Detail)**: Rincian item barang yang dipinjam dalam satu transaksi peminjaman.
10. **`pengembalian` & `pengembalian_detail`**: Pencatatan fisik barang saat kembali, verifikasi kondisi aset (baik, rusak, hilang), serta pembaruan status peminjaman.

#### C. Tabel Mutasi Stok (Ledger / Audit Trail)
11. **`stok_mutasi`**: Buku besar mutasi inventaris yang mencatat riwayat pergerakan stok per barang secara otomatis saat terjadi barang masuk, peminjaman, atau pengembalian.
    * Rumus integritas saldo: `stok_akhir = stok_awal + jumlah_masuk - jumlah_keluar`
   
---

## 7. Evaluasi & Formulir Wawancara (UAT)

Untuk memvalidasi kelayakan sistem dan memastikan seluruh fungsi berjalan sesuai kebutuhan operasional, dilakukan pengujian penerimaan pengguna (*User Acceptance Testing* / UAT) serta penyebaran kuesioner kepuasan pengguna (*User Satisfaction Questionnaire*).

### A. Tujuan Evaluasi
* **Validasi Fungsionalitas:** Menilai apakah modul inventori (master data, barang masuk/keluar, peminjaman, serta ledger mutasi) bekerja tanpa kendala teknis sesuai skenario alur kerja nyata.
* **Pengukuran Kebergunaan (*Usability*):** Mengetahui tingkat kemudahan antarmuka (UI/UX) aplikasi bagi pengguna dengan berbagai tingkat literasi digital.
* **Umpan Balik Kualitatif:** Mengumpulkan kritik, saran, dan kendala operasional langsung dari calon pengguna akhir guna perbaikan berkelanjutan.

### B. Indikator Penilaian
Formulir evaluasi menggunakan pengukuran berbasis Skala Likert (1–5) dengan beberapa indikator utama:
1. **Kemudahan Penggunaan (*Ease of Use*):** Sejauh mana alur navigasi, menu input, dan tata letak sistem dapat dipahami secara intuitif tanpa memerlukan pelatihan rumit.
2. **Kecepatan & Responsivitas Sistem (*Performance*):** Waktu respon sistem saat memuat data, melakukan pencarian katalog, maupun menyimpan transaksi mutasi.
3. **Akurasi Data (*Data Reliability*):** Ketepatan sistem dalam menghitung sisa stok fisik, perubahan saldo mutasi, dan pencocokan nota transaksi.
4. **Kesesuaian Kebutuhan (*Functionality Fit*):** Sejauh mana fitur-fitur SIVIN mampu menggantikan atau menyederhanakan proses pencatatan inventaris manual.
5. **Kualitas Antarmuka (*Aesthetics & Layout*):** Kerapian visual dashboard AdminLTE, kejelasan tipografi, dan kekompakan penyajian informasi.

### C. Alur Pengisian Formulir
* Penguji/responden menjalankan skenario pengujian mandiri (*test case*) berdasarkan modul yang disediakan.
* Responden mengakses formulir evaluasi digital melalui tautan GitHub Pages yang tersedia.
* Data hasil tanggapan dianalisis untuk menghasilkan persentase kepuasan pengguna dan dimasukkan ke dalam dokumen `laporan rpl_kel3.pdf` sebagai bukti penerimaan sistem.
