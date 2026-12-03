# 🚗 Sistem Informasi Parkir

Aplikasi Sistem Informasi Parkir merupakan aplikasi berbasis web yang dikembangkan untuk membantu pengelolaan operasional parkir secara lebih terstruktur dan efisien.

Aplikasi ini dirancang dengan beberapa hak akses pengguna, yaitu Admin, Owner, dan Petugas. Setiap pengguna memiliki akses sesuai perannya untuk mendukung pengelolaan sistem parkir.

## 🛠️ Tech Stack

- **Frontend:** HTML, CSS, JavaScript
- **Backend:** PHP Native
- **Database:** MySQL / MariaDB
- **Web Server:** Apache (XAMPP)
- **Version Control:** Git & GitHub
- **Code Editor:** Visual Studio Code

## ⚙️ Persyaratan Sistem (Prerequisites)

Sebelum menjalankan aplikasi, pastikan perangkat sudah memiliki:

- Windows / Linux
- XAMPP
- PHP 8.x atau versi yang kompatibel
- MySQL / MariaDB
- Web Browser (Google Chrome, Microsoft Edge, dan lainnya)
- Git (opsional)

## 🚀 Panduan Instalasi Lokal

### 1. Clone Repository

Buka terminal atau CMD, kemudian jalankan perintah:

```bash
git clone https://github.com/aazzraaa/parkir-arly.git
```

Masuk ke direktori proyek:

```bash
cd parkir-arly
```

### 2. Pindahkan Folder Proyek

Jika menggunakan XAMPP, letakkan folder proyek di:

```text
C:/xampp/htdocs/parkir-arly
```

### 3. Jalankan XAMPP

- Buka XAMPP Control Panel.
- Aktifkan Apache.
- Aktifkan MySQL.

### 4. Konfigurasi Database

- Buka browser.
- Akses `http://localhost/phpmyadmin`.
- Buat database baru sesuai nama database yang digunakan dalam konfigurasi aplikasi.
- Pilih database tersebut.
- Import file SQL yang tersedia di folder `database`.

**Catatan:** Sesuaikan nama database, username, dan password MySQL pada file konfigurasi koneksi database di folder `config`.

### 5. Jalankan Aplikasi

Buka browser dan akses:

```text
http://localhost/parkir-arly
```

Aplikasi siap dijalankan setelah konfigurasi database berhasil dilakukan.

## 📂 Struktur Direktori

```text
parkir-arly/
│
├── admin/          # Halaman dan fitur administrator
│
├── owner/          # Halaman dan fitur pemilik
│
├── petugas/        # Halaman dan fitur petugas parkir
│
├── assets/
│   └── css/        # File stylesheet aplikasi
│
├── config/         # Konfigurasi koneksi database
│
├── database/       # File database dan SQL
│
├── index.php       # Halaman utama aplikasi
├── login.php       # Halaman login
├── logout.php      # Proses logout
│
└── README.md       # Dokumentasi proyek
```

## 👥 Hak Akses Pengguna

| Role | Hak Akses |
|---|---|
| Admin | Mengelola sistem melalui halaman administrator |
| Owner | Mengakses halaman khusus pemilik |
| Petugas | Mengakses halaman operasional petugas parkir |

## 🔐 Keamanan Aplikasi

Beberapa hal yang perlu diperhatikan dalam penggunaan aplikasi:

- Gunakan akun sesuai hak akses masing-masing.
- Jangan membagikan username dan password kepada pihak lain.
- Pastikan konfigurasi database dilakukan dengan benar.
- Jangan mengunggah informasi kredensial database ke repository publik.

## 🔄 Version Control (Git)

Proyek ini menggunakan Git dan GitHub untuk mengelola perubahan kode program.

Perintah dasar untuk memperbarui repository:

```bash
git add .
git commit -m "Update aplikasi parkir"
git push origin main
```

## 👨‍💻 Kontributor

**Arly Yulia Az Zahra**

Role: Full-Stack Web Developer

Repository: https://github.com/aazzraaa/parkir-arly

---

© 2026 Sistem Informasi Parkir. All Rights Reserved.
