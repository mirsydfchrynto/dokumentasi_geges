# DOKUMENTASI BAB 2: MOBILE TESTING (FLUTTER)
**Mata Kuliah:** Pengujian Perangkat Lunak
**Fokus:** Unit, Widget, & Integration Testing
**Bobot:** 30 Poin

---

## 1. STRUKTUR PENGUJIAN

Pengujian aplikasi mobile Geges Smart Barber dilakukan secara menyeluruh (Comprehensive Testing) mencakup 3 lapisan piramida testing.

### 1.1. Unit Testing (Logika Bisnis)
Menguji fungsi matematis dan logika tanpa antarmuka grafis.
*   **Fokus:** `QueueService` (Antrian), `TransactionService` (Hitung Biaya).
*   **Lokasi Kode:** `geges_smartbarber/test/unit/`
*   **Contoh:** Memastikan bahwa booking di hari libur (Off-Day) otomatis ditolak.

### 1.2. Widget Testing (Antarmuka Pengguna)
Menguji komponen visual individu.
*   **Fokus:** Tombol Login, Kartu Antrian, Form Input.
*   **Lokasi Kode:** `geges_smartbarber/test/widget/`
*   **Contoh:** Memastikan pesan error "Email Wajib Diisi" muncul saat form kosong disubmit.

### 1.3. Integration Testing (Alur Robot)
Menguji alur aplikasi dari awal sampai akhir di emulator/device nyata.
*   **Fokus:** Alur User Login -> Pilih Toko -> Booking -> Logout.
*   **Lokasi Kode:** `geges_smartbarber/integration_test/app_test.dart`

---

## 2. HASIL EKSEKUSI (LOG FILES)

Semua bukti eksekusi tersimpan secara otomatis dalam file log berikut di direktori proyek:

*   **Laporan Ringkas:** `/home/irsyad/Documents/project/geges_smartbarber/final_test_result.log`
*   **Laporan Detail (JSON):** `/home/irsyad/Documents/project/geges_smartbarber/test_report.json`
*   **Riwayat Run Terakhir:** `/home/irsyad/Documents/project/geges_smartbarber/test_final.log`

### Ringkasan Hasil (Per 20 Januari 2026):
*   **Total Tests:** 180 Skenario
*   **Passed:** 180 (100%)
*   **Failed:** 0
*   **Skipped:** 0

---

## 3. CARA MENJALANKAN TEST (DEMO)

Jika dosen meminta demo menjalankan testing secara langsung:

**1. Menjalankan Semua Test:**
```bash
cd geges_smartbarber
flutter test
```

**2. Menjalankan Integration Test (Robot):**
```bash
flutter test integration_test/app_test.dart
```

**3. Membuat Laporan Coverage:**
```bash
flutter test --coverage
genhtml coverage/lcov.info -o coverage/html
```
*(File coverage akan menunjukkan berapa persen kode yang sudah teruji)*

---

**Poin Penting untuk Presentasi:**
"Kami tidak hanya menguji 'Happy Path' (skenario berhasil), tapi juga 'Negative Path' (skenario gagal), seperti mematikan internet saat booking untuk memastikan aplikasi tidak crash."
