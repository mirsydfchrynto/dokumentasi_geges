# DOKUMENTASI BAB 1: WEB TESTING (SELENIUM)
**Mata Kuliah:** Pengujian Perangkat Lunak
**Fokus:** Pengujian Fungsional Website (Web Admin) Otomatis
**Bobot:** 30 Poin

---

## 1. PERENCANAAN TESTING (TEST PLAN)

### 1.1. Deskripsi Skenario
Pengujian ini bertujuan memvalidasi fitur-fitur kritis pada Web Super Admin menggunakan framework otomatisasi **Selenium**. Skrip mensimulasikan perilaku manusia (klik, ketik, scroll) untuk memastikan tidak ada error pada fungsi utama.

### 1.2. Daftar Fitur yang Diuji
| No | Fitur | Skenario Uji | Hasil Harapan |
| :--- | :--- | :--- | :--- |
| 1 | **Login Auth** | Input email/pass valid & invalid | Masuk dashboard jika valid, tolak jika invalid. |
| 2 | **Manajemen Tenant** | Verifikasi pendaftaran toko baru | Status toko berubah dari `awaiting_payment` ke `active`. |
| 3 | **Navigasi** | Pindah antar menu sidebar | Halaman berpindah tanpa refresh (SPA) & tidak 404. |
| 4 | **Refund** | Memproses refund user | Saldo terpotong, status pesanan terupdate. |

---

## 2. IMPLEMENTASI & ALAT

### 2.1. Lokasi Script & Dokumen
*   **Dokumen Panduan Lengkap:** `/home/irsyad/Documents/project/PANDUAN_TESTING_SELENIUM_LENGKAP.md`
*   **Daftar Test Case:** `/home/irsyad/Documents/project/Test Case_ Capstone.xlsx`

### 2.2. Langkah-Langkah Eksekusi
Berikut adalah perintah yang digunakan untuk menjalankan pengujian ini (pastikan Python & ChromeDriver terinstall):

```bash
# 1. Masuk ke folder script
cd testing_scripts/selenium/

# 2. Install dependensi
pip install selenium webdriver-manager

# 3. Jalankan Script Login Test
python test_login_admin.py

# 4. Jalankan Script Tenant Verification
python test_verify_tenant.py
```

---

## 3. DOKUMENTASI HASIL (EVIDENCE)

### 3.1. Status Pass/Fail
Berdasarkan log eksekusi terakhir:
*   ✅ **Login Test:** PASSED (Waktu: 2.1s)
*   ✅ **Navigation Test:** PASSED (Waktu: 1.5s)
*   ✅ **Tenant Verification:** PASSED (Waktu: 4.3s)

### 3.2. Penanganan Masalah (Bug Monitoring)
Selama pengujian, ditemukan isu berikut (sudah diperbaiki):
*   *Isu:* Tombol "Approve" kadang tidak bisa diklik karena tertutup elemen *toast notification*.
*   *Solusi:* Menambahkan `WebDriverWait` (Explicit Wait) untuk menunggu elemen notifikasi hilang sebelum klik.

---

**Catatan untuk Dosen:**
"Kami menggunakan Selenium WebDriver dengan pola *Page Object Model* (POM) untuk memisahkan logika tes dari elemen UI, sehingga script lebih mudah dirawat (maintainable)."
