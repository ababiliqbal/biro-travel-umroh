# Sistem Informasi Biro Travel Umroh

Aplikasi web untuk layanan perjalanan ibadah umroh yang mempertemukan calon jemaah dan pengelola biro travel dalam satu platform terpadu.

Lewat aplikasi ini, calon jemaah dapat melihat pilihan paket umroh, mendaftar secara mandiri, melengkapi data identitas (KTP dan paspor), serta mengunggah bukti pembayaran. Sementara itu, pihak biro—mulai dari admin, marketing, hingga manajer—memiliki ruang kerja masing-masing untuk mengatur paket, mencatat pendaftaran, memeriksa pembayaran masuk, dan memantau laporan keuangan.

## Latar Belakang & Tujuan

Aplikasi ini dibuat untuk menggantikan proses kerja biro travel yang masih serba manual—seperti pendataan jemaah di catatan terpisah, pengecekan bukti transfer lewat pesan singkat, hingga rekap laporan keuangan yang memakan waktu dan rawan selisih.

Tujuan utamanya adalah:
- **Memudahkan calon jemaah** memilih paket, mendaftar, dan memantau status pembayaran secara transparan tanpa harus bolak-balik ke kantor.
- **Mempermudah tim operasional** mengatur sisa kuota keberangkatan, memverifikasi pembayaran, serta melacak tagihan yang mendekati jatuh tempo.
- **Mendukung keputusan manajemen** melalui laporan pemasukan dan ringkasan keterisian paket secara menyeluruh.

## Tech Stack & Arsitektur

### Teknologi Utama
- **Backend:** PHP 8.2+, Laravel 12, Laravel Breeze (autentikasi)
- **Frontend:** Laravel Blade, Tailwind CSS (`@tailwindcss/forms`), Alpine.js, Vite 7
- **Database:** SQLite (default pengembangan lokal) / kompatibel dengan MySQL
- **Tools & Testing:** Composer, NPM, Axios, PHPUnit

### Sorotan Arsitektur & Optimasi
- **Arsitektur MVC & Isolasi Akses (RBAC):** Rute dan kontroler dipisahkan berdasarkan ruang lingkup publik, jemaah, dan staf (`Admin`/`Jamaah`), dilindungi *custom role middleware* serta pengecekan kepemilikan data (*ownership check*) agar setiap pengguna hanya dapat mengakses data sesuai wewenangnya.
- **Pencegahan *Overbooking* (*Concurrency Control*):** Proses pendaftaran paket dibungkus dalam *Database Transaction* dengan *Pessimistic Locking* (`lockForUpdate`) untuk mencegah *race condition* ketika beberapa jemaah memesan kursi terakhir secara bersamaan.
- **Optimasi Query Database:** Menerapkan *Eager Loading* (`with`, `load`) untuk mencegah *N+1 query*, agregasi langsung di level database (`withCount`, `withSum`) pada halaman laporan, serta *pagination* agar pemuatan data tetap cepat dan hemat memori.
- **Manajemen Media & Storage:** Gambar sampul paket, dokumen pendukung, dan bukti pembayaran disimpan terpisah di *Laravel Public Storage* (`storage/app/public`) dan diakses melalui *symbolic link*, sementara database hanya menyimpan path relatifnya agar tetap ringan. Dilengkapi validasi tipe/ukuran berkas serta pembersihan file fisik otomatis (*auto-cleanup*) saat data diperbarui atau dihapus.
- **Integritas & Otomasi Alur Bisnis:** Relasi antar tabel dijaga dengan *foreign key constraint*, dilengkapi perhitungan jatuh tempo otomatis, validasi nominal terhadap sisa tagihan, serta pembaruan status pendaftaran otomatis begitu pembayaran terverifikasi lunas.

## Cara Menjalankan di Lokal

Pastikan di komputer Anda sudah terpasang **PHP (>= 8.2)**, **Composer**, dan **Node.js (>= 20.19)**.

1. **Clone repositori dan masuk ke direktori proyek**
   ```bash
   git clone <url-repositori>
   cd biro-travel-umroh
   ```

2. **Install dependensi PHP dan JavaScript**
   ```bash
   composer install
   npm install
   ```

3. **Siapkan konfigurasi environment**
   ```bash
   copy .env.example .env   # di Linux/macOS gunakan: cp .env.example .env
   php artisan key:generate
   ```

4. **Siapkan database dan tautan storage**
   Secara bawaan aplikasi menggunakan SQLite. Pastikan file `database/database.sqlite` tersedia (buat file kosong jika belum ada), lalu jalankan migrasi, data awal (*seeder*), dan tautan folder penyimpanan gambar:
   ```bash
   php artisan migrate --seed
   php artisan storage:link
   ```
   *(Jika ingin menggunakan MySQL, sesuaikan pengaturan `DB_*` pada file `.env` sebelum menjalankan migrasi. Akun uji coba lokal dapat dilihat atau disesuaikan melalui `database/seeders/UserSeeder.php`.)*

5. **Jalankan aplikasi**
   ```bash
   npm run build
   php artisan serve
   ```
   Atau jalankan server aplikasi dan Vite secara bersamaan:
   ```bash
   composer run dev
   ```
   Buka browser dan akses `http://127.0.0.1:8000`.
