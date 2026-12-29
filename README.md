![Kedai Kopi](screenshots/banner.svg)

# ☕ Kedai Kopi

![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

Website kedai kopi yang dibangun dengan framework [Laravel](https://laravel.com).

🔗 **Demo:** https://kedai-kopi-hnll.vercel.app/

## 📸 Tampilan Hasil

### 🏠 Halaman Utama
![Halaman Utama](screenshots/home.png)

### 📋 Halaman Menu
![Halaman Menu](screenshots/menu.png)

## ✨ Fitur

- 🧭 Navigasi ke Menu, Tentang, dan Lokasi
- 🕘 Keterangan status buka atau tutup kedai
- 🔎 Filter menu: Semua, Kopi, dan Non-kopi
- 💰 Daftar menu lengkap dengan deskripsi, harga, dan tombol tambah
- 🥤 Ilustrasi gelas untuk menu yang dipilih

## 🛠️ Teknologi

- 🐘 PHP & Laravel
- 🧩 Blade (templating)
- ⚡ Vite (build aset frontend)
- ▲ Vercel (deployment)

## ✅ Prasyarat

- PHP 8.3 atau lebih baru
- Composer
- Node.js & npm

## 📦 Instalasi

```bash
git clone https://github.com/karenarchives/kedai-kopi.git
cd kedai-kopi

composer install
npm install

cp .env.example .env
php artisan key:generate
```

Sesuaikan pengaturan database di file `.env`, lalu jalankan migrasi:

```bash
php artisan migrate
```

## 🚀 Menjalankan Aplikasi

Jalankan dua perintah berikut di dua terminal terpisah:

```bash
php artisan serve
```

```bash
npm run dev
```

Buka http://localhost:8000 di browser.

## 📁 Struktur Folder Utama

| Folder | Isi |
|---|---|
| `app/` | Logika aplikasi |
| `routes/` | Definisi rute |
| `resources/` | View, CSS, dan JavaScript |
| `database/` | Migrasi dan seeder |
| `public/` | File yang diakses publik |

## 👤 Pembuat

**Karen Agus Welas** ([@karenarchives](https://github.com/karenarchives))
