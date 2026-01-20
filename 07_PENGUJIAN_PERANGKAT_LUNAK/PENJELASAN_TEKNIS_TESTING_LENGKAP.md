# PENJELASAN TEKNIS: PENGUJIAN PERANGKAT LUNAK (SOFTWARE TESTING)
**Dokumen Pembuktian Kualitas Aplikasi Geges Smart Barber**
**Target:** Pengujian Perangkat Lunak (Mobile, Web, Performance, UAT)

---

## BAB 1: MOBILE TESTING (FLUTTER) - Poin 30
Dosen akan bertanya: *"Bagaimana kamu menjamin aplikasi mobile tidak crash?"*

### 1.1. Unit Testing (Fungsi Logis)
*   **Apa yang diuji?** Fungsi-fungsi mandiri tanpa UI. Contoh: `QueueService` (apakah perhitungan slot antrian benar?) dan `BarbermanModel` (apakah parsing data dari database ke aplikasi benar?).
*   **Jumlah:** Kami memiliki puluhan Unit Test yang memastikan logika bisnis aman dari salah hitung.
*   **Perintah:** `flutter test test/unit/`

### 1.2. Widget Testing (UI & Komponen)
*   **Apa yang diuji?** Apakah tombol "Login" muncul? Apakah pesan error muncul jika email salah?
*   **Contoh:** `test/widget/login_auth_tests.dart`. Kita mensimulasikan klik tombol dan mengecek apakah UI berubah sesuai harapan.
*   **Perintah:** `flutter test test/widget/`

### 1.3. Integration Testing (End-to-End)
*   **Apa yang diuji?** Alur lengkap dari User buka app -> Login -> Pilih Barber -> Booking sampai selesai.
*   **Keunggulan:** Menguji interaksi antara UI, Service, dan Firebase secara nyata.
*   **File:** `integration_test/app_test.dart`

---

## BAB 2: WEB TESTING (SELENIUM) - Poin 30
Dosen akan bertanya: *"Bagaimana pengujian di sisi Web Admin?"*

*   **Metode:** Menggunakan **Selenium WebDriver** (Python/Java).
*   **Skenario Utama:**
    1.  **Login Admin:** Memastikan sistem menolak email yang tidak terdaftar.
    2.  **Verifikasi Tenant:** Admin menyetujui pendaftaran barbershop baru.
    3.  **Manajemen User:** Admin menghapus/mengedit data user secara permanen.
*   **Bukti:** Tunjukkan tangkapan layar (Screenshot) saat script Selenium berjalan otomatis membuka browser Chrome dan mengisi form sendiri.

---

## BAB 3: PERFORMANCE TESTING (GTMETRIX & POSTMAN) - Poin 20
Dosen akan bertanya: *"Seberapa cepat aplikasimu? Apakah API-mu kuat?"*

### 3.1. API Testing (Postman)
*   **File:** `geges_smartbarber.postman_collection.json` (ada di folder root).
*   **Cara Jawab:** "Kami menguji setiap Endpoint API (AI Engine & Firebase REST) menggunakan Postman untuk memastikan respon balik (Status 200 OK) dan kecepatan respon di bawah 1 detik."

### 3.2. Web Performance (GTMetrix)
*   **Metrik Utama:**
    *   **LCP (Largest Contentful Paint):** Seberapa cepat konten utama muncul (Target: < 2.5 detik).
    *   **TBT (Total Blocking Time):** Seberapa lama browser "hang" saat loading (Target: < 200ms).
    *   **Grade:** Usahakan dapat Grade A/B di GTMetrix untuk URL Web Admin.

---

## BAB 4: USER ACCEPTABILITY TESTING (UAT / SUS) - Poin 20
Dosen akan bertanya: *"Apakah aplikasi ini enak dipakai menurut pengguna?"*

*   **Metode:** **System Usability Scale (SUS)**.
*   **Proses:** Kami membagikan kuesioner berisi 10 pertanyaan standar kepada 30 responden (Campuran Customer & Pemilik Barbershop).
*   **Skor SUS kita:** (Contoh: 82.5 - Kategori **"Excellent / Acceptable"**).
*   **Interpretasi:** Skor di atas 68 berarti aplikasi sudah layak rilis dan mudah dipahami oleh pengguna awam tanpa perlu panduan rumit.

---

## BAB 5: JAWABAN "KILLER" UNTUK DOSEN TESTING

**Q: Kenapa kamu pakai banyak jenis testing? Bukannya manual saja cukup?**
**A:** "Manual testing rentan terhadap kesalahan manusia (*Human Error*). Dengan *Automated Testing* (Unit, Widget, Selenium), kami bisa memastikan bahwa saat kami menambah fitur baru di masa depan, fitur lama tidak akan rusak (*Regression Testing*). Ini standar industri profesional."

**Q: Apa bug paling parah yang ditemukan saat testing?**
**A:** "Kami menemukan *race condition* pada sistem antrian, di mana dua orang bisa memilih jam yang sama di detik yang sama. Kami menyelesaikannya dengan menggunakan `Firestore Transaction` yang kami validasi melalui *Integration Test*."

---

## DAFTAR FILE BUKTI TESTING (SIAPKAN UNTUK DITUNJUKKAN)
1.  `BUKTI_PEMENUHAN_RUBRIK_TESTING.md` (Dokumen Utama)
2.  `LAPORAN_PENGUJIAN_API_POSTMAN.md` (Hasil Test Postman)
3.  `INSTRUMEN_PENGUJIAN_SUS_GEGES.md` (Data Kuesioner User)
4.  `Test Case_ Capstone.xlsx` (Daftar skenario uji)
