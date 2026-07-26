# SIMPA - Sistem Informasi Manajemen Persuratan Akademik

## 📖 Deskripsi
    SIMPA (Sistem Informasi Manajemen Persuratan Akademik) merupakan aplikasi berbasis web yang dikembangkan untuk mendukung digitalisasi proses administrasi persuratan akademik di Universitas Muhammadiyah Gresik.
    Sistem ini memudahkan mahasiswa dalam mengajukan surat secara online, sementara staff dan kepala program studi dapat melakukan verifikasi, disposisi, persetujuan, serta memantau status surat secara real-time. Sistem dibangun menggunakan Framework Laravel dan Filament untuk menghasilkan aplikasi yang modern, cepat, dan mudah digunakan.

## 📷Preview

Halaman Login
<img width="1100" height="439" alt="WhatsApp Image 2026-07-25 at 18 56 57(1)" src="https://github.com/user-attachments/assets/38023c32-2e21-4e4c-8090-be904409c809" />

Dashboard Mahasiswa
<img width="1100" height="439" alt="image" src="https://github.com/user-attachments/assets/a395a103-b8fa-47ed-8055-a29d9a280d42" />

Menu Surat Akun Mahasiswa
<img width="1100" height="439" alt="image" src="https://github.com/user-attachments/assets/456efc13-f923-4218-afaa-8038cda9b0e6" />

Dashboard Kaprodi
<img width="1100" height="439" alt="image" src="https://github.com/user-attachments/assets/3ac39e28-3076-4f76-b379-e1e387a836b0" />

Menu Surat Akun Kaprodi
<img width="1100" height="439" alt="image" src="https://github.com/user-attachments/assets/2f205486-2c02-4717-a289-844f9187fa62" />


## 🎯 Tujuan
- Mempermudah proses pengajuan surat akademik.
- Mengurangi penggunaan dokumen fisik.
- Mempercepat proses disposisi dan persetujuan surat.
- Meningkatkan transparansi melalui pelacakan status surat.
- Menyediakan arsip surat dalam bentuk digital.

## ✨ Fitur
- Login berdasarkan hak akses
- Dashboard statistik
- Pengajuan surat akademik
- Upload dokumen surat
- Disposisi surat
- Persetujuan surat
- Tracking status surat
- Manajemen pengguna
- Arsip surat digital
- Download template surat
- Notifikasi status surat

## 👥 Hak Akses Pengguna

### Administrator
- Mengelola pengguna
- Mengelola data surat
- Mengatur hak akses sistem

### Staff
- Memeriksa surat mahasiswa
- Melakukan disposisi
- Mengelola data surat

### Kepala Program Studi
- Memverifikasi surat
- Menyetujui surat
- Mengunggah surat yang telah disetujui

### Mahasiswa
- Login
- Download template surat
- Upload surat
- Melihat status surat
- Mengunduh surat yang telah disetujui

## 🔄 Alur Sistem

Mahasiswa
↓
Mengajukan Surat
↓
Disposisi Surat
↓
Kaprodi melakukan persetujuan
↓
Mahasiswa melihat status
↓
Mahasiswa mengunduh surat yang telah disetujui


## 📚 Yang Saya Pelajari

Selama mengembangkan proyek ini, saya mempelajari dan meningkatkan pemahaman mengenai:

- Framework Laravel
- Laravel Filament
- Pemrograman Berorientasi Objek (OOP) dengan PHP
- Perancangan Database MySQL
- Arsitektur MVC (Model-View-Controller)
- Autentikasi dan Hak Akses Pengguna (Role-Based Access Control)
- Operasi CRUD (Create, Read, Update, Delete)
- Eloquent ORM
- Migration dan Seeder Database
- Validasi Form dan Upload Dokumen
- Dashboard dan Visualisasi Data
- Git & GitHub sebagai Version Control

Saya juga mempelajari cara membangun sistem persuratan akademik yang terintegrasi, di mana:

- Mahasiswa dapat mengajukan surat secara online.
- Staff melakukan verifikasi dan disposisi surat.
- Kaprodi memberikan persetujuan terhadap surat.
- Pengguna dapat memantau status surat secara real-time.
- Seluruh dokumen dikelola secara digital untuk meningkatkan efisiensi dan transparansi.

# Laravel
> - Laravel 10  
> - php 8.1  
> - MySQL  
> - Nodejs 20 LTS
1. cloning
```bash
cp .env.example .env
```

2. setup environtment variable in ```.env```

3. serving
```bash
composer install
php artisan key:generate
npm i
npm run build
php artisan migrate
php artisan db:seed
php artisan serve --host 0.0.0.0
```
