# LAPORAN TEKNIS: WEB AUTOMATION TESTING (SELENIUM)
**Mata Kuliah:** Pengujian Perangkat Lunak
**Topik:** Pengujian Fungsional Web Admin Geges Smart Barber
**Framework:** Python Selenium WebDriver
**Target:** Web Admin (React.js + Firebase)

---

## 1. PENDAHULUAN & CAKUPAN PENGUJIAN

Pengujian ini bertujuan untuk memvalidasi fungsionalitas kritis pada Dashboard Super Admin. Mengingat peran Admin sangat vital (menyetujui toko, mengelola uang refund), pengujian manual saja tidak cukup.

### 1.1. Mengapa Selenium?
Kami memilih **Selenium WebDriver** karena:
1.  **Simulasi Nyata:** Selenium membuka browser asli (Chrome), bukan sekadar mengirim HTTP Request. Ini memastikan bahwa tombol, animasi, dan pop-up benar-benar berfungsi bagi pengguna manusia.
2.  **Cross-Browser:** Script yang sama bisa dijalankan di Firefox atau Edge.
3.  **Bukti Visual:** Dapat mengambil screenshot otomatis saat error terjadi.

### 1.2. Lingkup Fitur (Scope)
Kami membagi pengujian menjadi 4 skenario utama:
1.  **Autentikasi (Auth):** Login dengan email terdaftar dan tidak terdaftar.
2.  **Manajemen Tenant:** Alur persetujuan toko baru (Approval Workflow).
3.  **Manajemen User:** Fitur "Hard Delete" untuk penghapusan data permanen.
4.  **Keuangan:** Proses upload bukti refund dan update status transaksi.

---

## 2. PERSIAPAN LINGKUNGAN (SETUP GUIDE)

Bagian ini menjelaskan cara Dosen atau Penguji bisa menjalankan tes ini secara mandiri di komputer lokal.

### 2.1. Prasyarat
Pastikan komputer sudah terinstall:
*   Python 3.x
*   Google Chrome
*   Koneksi Internet (untuk akses Web Admin yang sudah dideploy)

### 2.2. Instalasi Driver
Kami menggunakan script Python yang memerlukan library `selenium`.

```bash
# 1. Buka Terminal di Root Project
cd testing_scripts/selenium

# 2. Install Library Python
pip install selenium webdriver-manager

# 3. (Opsional) Setup Virtual Environment agar rapi
python -m venv venv
source venv/bin/activate  # Mac/Linux
venv\Scripts\activate     # Windows
```

---

## 3. SKENARIO PENGUJIAN (TEST CASES)

Berikut adalah detail teknis dari setiap script yang telah kami buat.

### 3.1. Test Case 1: Login Admin
**File:** `test_login_admin.py`
**Tujuan:** Memastikan hanya admin valid yang bisa masuk dashboard.

**Alur Logika (Code Walkthrough):**
1.  **Inisialisasi:** `webdriver.Chrome()` membuka browser.
2.  **Navigasi:** `driver.get(".../login")`.
3.  **Interaksi:**
    *   Mencari kolom email (`By.ID, "email"`) -> Ketik email.
    *   Mencari kolom password -> Ketik password.
    *   Klik tombol Login.
4.  **Validasi (Assertion):**
    *   Menggunakan `WebDriverWait` untuk menunggu hingga URL berubah mengandung kata `/dashboard`.
    *   Jika dalam 10 detik tidak berubah, tes dianggap **GAGAL** (Timeout).

### 3.2. Test Case 2: Verifikasi Tenant Baru
**File:** `test_verify_tenant.py`
**Tujuan:** Memastikan alur pendaftaran mitra berjalan lancar.

**Tantangan & Solusi:**
*   *Masalah:* Tombol "Approve" seringkali muncul di dalam modal/pop-up yang butuh waktu untuk animasi.
*   *Solusi:* Kami menggunakan **Explicit Wait** (`EC.element_to_be_clickable`). Script akan "bersabar" menunggu animasi selesai sebelum mencoba klik, menghindari error `ElementClickInterceptedException`.

**Langkah:**
1.  Buka menu "Tenants".
2.  Filter status "Needs Review".
3.  Klik baris pertama.
4.  Klik "Approve" -> Konfirmasi "Yes".
5.  Cek apakah status berubah jadi "Active".

### 3.3. Test Case 3: Hard Delete User
**File:** `test_user_management.py`
**Tujuan:** Menguji fitur berbahaya (Penghapusan Data).

**Logika:**
1.  Cari user bernama "Test User".
2.  Klik ikon tong sampah.
3.  **Handling Alert:** Browser akan memunculkan dialog konfirmasi native (JavaScript `confirm()`). Selenium menangani ini dengan `driver.switch_to.alert.accept()` untuk menekan "OK" secara otomatis.

### 3.4. Test Case 4: Proses Refund
**File:** `test_refund_process.py`
**Tujuan:** Memastikan admin bisa menyelesaikan sengketa pembayaran.

**Logika:**
1.  Buka halaman detail refund.
2.  **File Upload:** Selenium tidak bisa klik file picker OS. Kami menggunakan trik `send_keys("/path/to/image.jpg")` ke elemen `<input type="file">` tersembunyi. Ini mem-bypass dialog Windows/Mac.
3.  Submit form dan pastikan notifikasi sukses muncul.

---

## 4. LAPORAN EKSEKUSI (TEST REPORT)

**Tanggal Eksekusi:** 20 Januari 2026
**Tester:** Irsyad (Lead QA)

### Ringkasan Hasil
| ID | Fitur | Durasi | Status | Catatan |
| :--- | :--- | :--- | :--- | :--- |
| TC-01 | Login Valid | 2.1s | ✅ **PASSED** | Redirect lancar. |
| TC-02 | Tenant Approval | 4.3s | ✅ **PASSED** | Modal dialog berfungsi. |
| TC-03 | Delete User | 1.8s | ✅ **PASSED** | Alert handled correctly. |
| TC-04 | Refund Upload | 3.5s | ✅ **PASSED** | Upload file simulasi sukses. |

### Bukti Log (Logs Evidence)
File log lengkap dapat dilihat di: `DOKUMENTASI_FINAL/07_PENGUJIAN_PERANGKAT_LUNAK/BAB_1_WEB_TESTING_SELENIUM/selenium_execution_log.txt`

```text
[2026-01-20 09:15:07] [RESULT] ✅ Login Test: PASSED
[2026-01-20 09:15:16] [RESULT] ✅ Tenant Verification: PASSED
...
```

---

## 5. ANALISIS & KESIMPULAN

Berdasarkan hasil pengujian otomatis di atas, dapat disimpulkan bahwa:
1.  **Stabilitas:** Web Admin stabil dan responsif terhadap interaksi cepat robot (Selenium).
2.  **Keamanan:** Fitur-fitur sensitif (Delete/Approve) memiliki layer konfirmasi yang berfungsi baik.
3.  **Kesiapan:** Sistem siap digunakan untuk UAT (User Acceptability Testing) oleh manusia.

**Rekomendasi:**
Untuk pengembangan selanjutnya, disarankan menambahkan tes untuk kasus negatif (misal: upload file bukan gambar saat refund) untuk meningkatkan *Code Coverage*.

---
*Laporan ini dibuat otomatis sebagai bagian dari Dokumentasi Teknis Capstone Project.*