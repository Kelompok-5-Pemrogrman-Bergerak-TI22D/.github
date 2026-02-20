# 🚀 Kelompok 5 — Pemrograman Bergerak TI22D

<div align="center">

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Ionic](https://img.shields.io/badge/Ionic-3880FF?style=for-the-badge&logo=ionic&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

</div>

---

## 👨‍💻 Anggota Kelompok

<div align="center">

| No | Nama | NIM |
|:--:|:-----|:---:|
| 1 | 🧑‍💻 **Alan Kalla** | `220511076` |
| 2 | 🧑‍💻 **Moh Syafiq Ade Luwindra** | `220511095` |
| 3 | 👩‍💻 **Nurkholifah** | `220511111` |

**Mata Kuliah:** Pemrograman Bergerak &nbsp;|&nbsp; **Kelas:** TI22D &nbsp;|&nbsp; **Dosen:** Rosidin, S.Kom., M.Kom.

</div>

---

## 📚 Daftar Repositori Praktikum

<div align="center">

| # | Repositori | Topik | Teknologi Utama |
|:-:|:-----------|:------|:----------------|
| 🔵 | **[Pertemuan-8](../../Pertemuan-8)** | HTTP Client, Observable & Gemini AI | `HttpClient` `Observable` `Gemini API` |
| 🟠 | **[Pertemuan-9](../../Pertemuan-9)** | Integrasi Backend & Keamanan Dasar (CORS) | `Express.js` `CORS` `REST API` |
| 🟢 | **[pertemuan-10-dan-11](../../pertemuan-10-dan-11)** | CRUD Lengkap & User Experience | `MySQL` `AlertController` `ToastController` |
| 🔴 | **[pertemuan-12](../../pertemuan-12)** | Keamanan Aplikasi & Autentikasi JWT | `JWT` `Bcrypt` `Auth Guard` `Capacitor Preferences` |
| 🟣 | **[Pertemuan-13](../../Pertemuan-13)** | Kontrol Kamera & Google Maps | `Capacitor Camera` `Geolocation` `Google Maps SDK` `ML Kit` |
| 🟡 | **[Pertmuan-14](../../Pertmuan-14)** | E-Wallet Clone Gen Z UI & AI Integration | `Glassmorphism` `QRIS Scanner` `ML Kit Barcode` |
| ⚫ | **[Pertemuan-15](../../Pertemuan-15)** | Mobile Security Defense & Digital Forensics | `SQL Injection` `Fake GPS Detection` `Forensic Logging` |

</div>

---

## 🗺️ Ringkasan Materi

### 📡 P8 — HTTP Client, Observable & Gemini AI
Membangun aplikasi chatbot AI menggunakan **Google Gemini API**. Mempelajari perbedaan antara `Promise` (one-shot) vs `Observable` (stream data), serta implementasi `debounceTime` dan `switchMap` untuk live grammar checker.

### 🔒 P9 — Integrasi Backend & Keamanan Dasar (CORS)
Menghubungkan **Ionic Frontend** dengan **Express.js Backend**. Menerapkan **CORS Whitelist** sebagai proteksi endpoint agar hanya request dari `localhost:8100` yang diizinkan masuk ke server.

### 🗃️ P10 & P11 — CRUD Lengkap & UX
Implementasi penuh siklus **Create, Read, Update, Delete** dengan MySQL via Laragon. Dilengkapi fitur UX: `AlertController` untuk konfirmasi hapus, `ToastController` untuk feedback, sliding item, dan live search.

### 🔐 P12 — Keamanan Aplikasi & JWT
Sistem **Login & Register** terenkripsi menggunakan **Bcrypt** untuk hashing password dan **JSON Web Token (JWT)** sebagai token autentikasi. Token disimpan aman di native storage menggunakan **Capacitor Preferences**. Auth Guard bertugas sebagai "satpam" halaman.

### 🗺️ P13 — Kontrol Kamera & Google Maps
Aplikasi **GeoPatrol** — sistem absensi lapangan berbasis lokasi. Menggabungkan **Google Maps SDK Native**, **Geolocation GPS**, **Kamera Capacitor**, dan **ML Kit Barcode Scanner** dalam satu alur patroli.

### 💳 P14 — E-Wallet Clone (DanaKilat)
Kloning UI **E-Wallet modern** bergaya Gen Z dengan efek **Glassmorphism** dan **Vibrant Gradient**. Fitur scan QRIS menggunakan **Google ML Kit** yang memotong saldo secara real-time.

### 🛡️ P15 — Mobile Security & Digital Forensics
Simulasi **Red Team vs Blue Team** pada aplikasi OjekSiber. Mendemonstrasikan serangan **SQL Injection**, **Fake GPS Detection**, dan **API Manipulation**, serta cara membangun sistem **Immutable Forensic Log** sebagai barang bukti digital.

---

## 🛠️ Tech Stack

<div align="center">

```
Frontend                Backend               Database & Tools
─────────────────       ─────────────────     ─────────────────────
Ionic Framework    ───► Express.js        ───► MySQL (Laragon)
Angular (v17+)          Node.js                phpMyAdmin / HeidiSQL
TypeScript              JWT + Bcrypt           Capacitor Preferences
Capacitor Native        CORS Middleware         Google Cloud Platform
RxJS (Observable)       REST API               ML Kit (Google AI)
```

</div>

---

## ⚡ Cara Menjalankan

```bash
# Clone repositori yang diinginkan
git clone https://github.com/Kelompok-5-Pemrogrman-Bergerak-TI22D/<nama-repo>.git
cd <nama-repo>

# Install dependencies
npm install

# Jalankan frontend Ionic
ionic serve

# (Untuk repo yang punya backend — jalankan di terminal terpisah)
cd server-*
npm install
node server.js
```

> **Catatan:** Pastikan **Laragon** sudah berjalan (Apache + MySQL) sebelum menjalankan backend. Sesuaikan konfigurasi database di `server.js` jika diperlukan.

---

<div align="center">

**Kelompok 5 · TI22D · Pemrograman Bergerak · 2025**

*Built with ❤️ using Ionic, Angular & Node.js*

</div>
