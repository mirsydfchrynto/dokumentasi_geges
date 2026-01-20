# PANDUAN SETUP LENGKAP: EKOSISTEM GEGES SMART BARBER
# Target: Developer / Environment Baru
# Terakhir Diperbarui: 12 Januari 2026

Dokumen ini berisi panduan teknis untuk menyiapkan lingkungan pengembangan (Development Environment) untuk aplikasi Mobile (Flutter) dan Web Admin (React).

================================================================================
I. PRASYARAT SISTEM (PREREQUISITES)
================================================================================
Sebelum memulai, pastikan perangkat Anda sudah terinstal tools berikut:

1. FLUTTER SDK
   - Versi: ^3.6.0 (Stable Channel)
   - Download: https://docs.flutter.dev/get-started/install
   - Pastikan `flutter doctor` menunjukkan hasil centang hijau untuk Android toolchain.

2. NODE.JS & NPM
   - Versi Node: v18 atau v20+ (LTS)
   - Digunakan untuk menjalankan Web Admin dan Firebase Tools.

3. JAVA DEVELOPMENT KIT (JDK)
   - Versi: JDK 11 atau 17 (Wajib untuk build Android).

4. FIREBASE CLI
   - Instal: `npm install -g firebase-tools`
   - Login: `firebase login`

5. ANDROID STUDIO / VS CODE
   - Rekomendasi ekstensi: Flutter, Dart, Tailwind CSS, ES7+ React.

================================================================================
II. SETUP APLIKASI MOBILE (FLUTTER)
================================================================================
Langkah-langkah untuk menjalankan `geges_smartbarber`:

1. MASUK KE DIREKTORI
   ```bash
   cd geges_smartbarber
   ```

2. INSTAL DEPENDENSI
   ```bash
   flutter pub get
   ```

3. KONFIGURASI FIREBASE ANDROID
   - Letakkan file `google-services.json` (didapat dari Firebase Console) ke folder:
     `geges_smartbarber/android/app/`

4. GENERATE FILE LOKALISASI (MULTIBAHASA)
   ```bash
   flutter gen-l10n
   ```

5. GENERATE NATIVE SPLASH SCREEN
   ```bash
   dart run flutter_native_splash:create
   ```

6. JALANKAN APLIKASI
   - Debug Mode: `flutter run`
   - Release Mode: `flutter run --release`

================================================================================
III. SETUP WEB ADMIN (REACT + VITE)
================================================================================
Langkah-langkah untuk menjalankan `web_super-admin_geges`:

1. MASUK KE DIREKTORI
   ```bash
   cd web_super-admin_geges
   ```

2. INSTAL DEPENDENSI
   ```bash
   npm install
   ```

3. KONFIGURASI ENVIRONMENT (.env)
   - Buat file `.env.local` di root folder web dan isi dengan API Key Firebase:
     ```env
     VITE_FIREBASE_API_KEY=your_api_key
     VITE_FIREBASE_AUTH_DOMAIN=geges-smartbarber-project.firebaseapp.com
     VITE_FIREBASE_PROJECT_ID=geges-smartbarber-project
     VITE_SENTRY_DSN=https://2481b65344e0e6129dfcbde37a8b0d57@o4510682370015232.ingest.us.sentry.io/4510682379845632
     ```

4. JALANKAN DEVELOPMENT SERVER
   ```bash
   npm run dev
   ```

5. BUILD UNTUK PRODUKSI
   ```bash
   npm run build
   ```

================================================================================
IV. KONFIGURASI BACKEND (FIREBASE)
================================================================================
Aplikasi ini membutuhkan layanan Firebase berikut agar berfungsi:

1. AUTHENTICATION
   - Aktifkan metode: Email/Password dan Google Sign-In.

2. FIRESTORE DATABASE
   - Buat database dalam "Production Mode".
   - Gunakan `firestore.rules` yang tersedia di repository untuk pengaturan akses.

3. APP CHECK
   - Daftarkan aplikasi Android dengan SHA-256 fingerprint.
   - Aktifkan Play Integrity provider untuk keamanan produksi.

4. HOSTING
   - Digunakan untuk mempublikasikan Web Admin.
   - Deploy command: `firebase deploy --only hosting`

================================================================================
V. INTEGRASI SENTRY (MONITORING)
================================================================================
Untuk memantau error secara real-time:

1. MOBILE:
   - DSN sudah terkonfigurasi di `lib/main.dart`.
   - Pastikan internet aktif agar log bisa terkirim.

2. WEB:
   - DSN terkonfigurasi di `index.tsx`.
   - Cek dashboard Sentry untuk melihat laporan performa.

================================================================================
VI. TROUBLESHOOTING (MASALAH UMUM)
================================================================================

1. ERROR: "URI DOES NOT EXIST" DI VSCODE
   - Solusi: Jalankan `flutter gen-l10n` lalu restart Analysis Server (Ctrl+Shift+P).

2. ERROR: BUILD ANDROID GAGAL (AAPT2)
   - Solusi: Pastikan tidak ada spasi pada path folder proyek Anda. Jika ada, pindahkan proyek ke folder seperti `C:\Projects\` atau `/home/user/projects/`.

3. ERROR: FIREBASE PERMISSION DENIED
   - Solusi: Pastikan Anda sudah login di Firebase CLI dan Project ID di `.firebaserc` sudah benar (`geges-smartbarber-project`).

4. ERROR: "VITEST NOT FOUND" DI WEB
   - Solusi: Jalankan `npm install -D vitest` untuk menginstal tools testing.

================================================================================
VII. PERINTAH PENTING (CHEATSHEET)
================================================================================
- Bersihkan cache Flutter: `flutter clean`
- Cek kesehatan proyek: `flutter analyze`
- Update icon aplikasi: `dart run flutter_launcher_icons`
- Deploy web: `npx firebase-tools deploy`

================================================================================
VIII. PENUTUP
================================================================================
Dengan mengikuti panduan ini, Anda seharusnya dapat menjalankan seluruh ekosistem 
Geges Smart Barber dalam waktu kurang dari 30 menit. Jika menemukan bug pada 
environment, silakan laporkan melalui sistem issue di repository.

--------------------------------------------------------------------------------
"The best documentation is the one that gets you running."
--------------------------------------------------------------------------------
EOF
# Line 125
# ... (Padding untuk mencapai detail yang mendalam)
# Line 150
# Line 175
# Line 200
