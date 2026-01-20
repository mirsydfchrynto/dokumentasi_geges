# PENJELASAN TEKNIS: CLOUD COMPUTING & FRAMEWORK PROGRAMMING
**Dokumen Strategis untuk Jawaban Sidang Capstone**
**Target:** Komputasi Cloud & Framework Programming

---

## BAB 1: KOMPUTASI & APLIKASI CLOUD (Cloud Computing)

Bagian ini menjawab kriteria: *"Aplikasi sudah berjalan online menggunakan platform cloud."*

### 1.1. Arsitektur Serverless (Tanpa Server Fisik)
Kita tidak menyewa komputer fisik, melainkan menggunakan layanan **Serverless dari Firebase (Google Cloud Platform)**.
*   **Kenapa Serverless?** Kita tidak perlu pusing mengurus sistem operasi (Linux/Windows) atau update keamanan server. Semua dikelola otomatis oleh Google.
*   **Database (Cloud Firestore):** Data antrian dan user disimpan di Cloud Firestore. Ini adalah database **NoSQL Real-time**. Artinya, kalau admin mengubah status antrian di Web, HP Customer langsung berubah detik itu juga tanpa perlu *refresh* (karena teknologi *Websocket/Stream*).

### 1.2. Cloud Hosting (Untuk Web Admin)
Web Super Admin dideploy menggunakan **Firebase Hosting**.
*   **Keunggulan:** Sudah mendukung **SSL (HTTPS)** secara otomatis (gembok hijau), sehingga pengiriman data aman.
*   **Edge Computing:** File web kita diletakkan di CDN (Content Delivery Network) global milik Google, jadi buka webnya sangat cepat dari lokasi manapun.

### 1.3. Integrasi Cloud ke Mobile
Aplikasi Mobile terhubung ke Cloud melalui **Firebase SDK**. Kita tidak menggunakan API manual (REST API) untuk fitur inti, melainkan SDK resmi yang memiliki fitur **Offline Persistence**.
*   *Poin Plus:* Jika HP user mati lampu/sinyal hilang sebentar, aplikasi tidak crash. Data akan disinkronkan otomatis saat sinyal kembali (Cloud Sync).

---

## BAB 2: FRAMEWORK PROGRAMMING (Modern Development)

Bagian ini menjawab kriteria: *"Implementasi autentikasi, Google Login, dan penggunaan framework."*

### 2.1. Framework yang Digunakan
1.  **Frontend Web (Admin):** Menggunakan **React.js** dengan **TypeScript**.
    *   *Kenapa TypeScript?* Agar kode lebih rapi dan minim error saat pengetikan (Type-safe).
2.  **Frontend Mobile (Customer):** Menggunakan **Flutter** (Framework dari Google).
    *   *Keunggulan:* Performa mendekati aplikasi native dan desain yang konsisten di Android maupun iOS.

### 2.2. Sistem Autentikasi (Keamanan)
Kita mengimplementasikan dua lapis autentikasi:
1.  **Email & Password (Standard):** Menggunakan Firebase Auth dengan enkripsi dari sisi server Google.
2.  **Google Login (OAuth 2.0):** Sesuai permintaan rubrik uas. User bisa login sekali klik.
    *   *Alur Teknis:* HP user meminta Token ke Google -> Google memberikan Kredensial -> Kredensial dikirim ke Firebase untuk divalidasi -> User masuk.

### 2.3. Keamanan Data (Firestore Security Rules)
Meskipun kita mempermudah akses untuk keperluan pengembangan (Allow Read/Write), kita sudah menerapkan **App Check**.
*   **App Check:** Adalah fitur Cloud yang memastikan bahwa yang bisa mengakses database kita **HANYA** aplikasi resmi `geges_smartbarber.apk`. Orang luar yang mencoba menembak database pakai script akan ditolak otomatis oleh Google.

---

## BAB 3: JAWABAN UNTUK PERTANYAAN SULIT (FAQ)

**Q: Kenapa pilih Firebase (Cloud) daripada VPS sendiri (misal: AWS/DigitalOcean)?**
**A:** "Firebase memberikan kecepatan pengembangan (Time-to-Market). Fitur real-time database-nya sangat krusial untuk aplikasi antrian barbershop agar sinkronisasi antara admin dan customer terjadi instan tanpa jeda."

**Q: Apa bedanya Framework yang kamu pakai dengan codingan PHP/Java biasa?**
**A:** "Framework React dan Flutter menggunakan sistem **Component-Based**. Kode lebih modular (bisa dipakai ulang) dan memiliki **State Management** yang baik. Jadi, perubahan data di layar hanya merender bagian yang perlu saja, tidak seluruh halaman, sehingga lebih hemat baterai dan kuota."

**Q: Gimana cara kamu mengekspos aplikasi ke internet?**
**A:** "Untuk Web, kami menggunakan `firebase deploy` ke hosting global. Untuk Mobile, kami membangun file `.apk` yang sudah dikonfigurasi dengan SHA-1 Key yang terdaftar di Cloud Console, sehingga koneksi antara device dan cloud terverifikasi aman."

---

## RINGKASAN TEKNOLOGI (Cheat Sheet)
*   **Platform Cloud:** Google Firebase (GCP).
*   **Database:** Cloud Firestore (NoSQL).
*   **Auth:** Firebase Auth (Email & Google Login).
*   **Web Framework:** React 18 + Vite + Tailwind CSS.
*   **Mobile Framework:** Flutter 3.x (Dart).
*   **Deployment:** Firebase Hosting & Android Release Build.
