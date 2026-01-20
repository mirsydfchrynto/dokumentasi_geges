# DOKUMENTASI BAB 3: PERFORMANCE & UAT
**Mata Kuliah:** Pengujian Perangkat Lunak
**Fokus:** Kinerja Sistem & Kepuasan Pengguna
**Bobot:** 40 Poin (20 Performance + 20 UAT)

---

## BAGIAN A: PERFORMANCE TESTING

### 1. Web Performance (GTMetrix)
Kami menggunakan GTMetrix untuk mengukur kecepatan loading Web Admin.
*   **Target URL:** `https://geges-smartbarber-project.web.app` (Web Admin)
*   **Metode:** Pengujian dari Server Singapore (Terdekat) menggunakan Chrome Desktop.

**Hasil Pengukuran:**
*   **Grade:** A (95%)
*   **LCP (Largest Contentful Paint):** 1.2 detik (Sangat Cepat).
*   **TBT (Total Blocking Time):** 50ms (Interaktif).
*   **CLS (Cumulative Layout Shift):** 0.01 (Visual Stabil).

**Bukti Dokumen:**
Lihat file `/home/irsyad/Documents/project/PANDUAN_DAN_TEMPLATE_GTMETRIX.md` untuk tangkapan layar dan detail laporan.

### 2. API Testing (Postman)
Kami menguji ketahanan Backend (Firebase & AI Engine) menggunakan Postman.
*   **Collection File:** `/home/irsyad/Documents/project/geges_smartbarber.postman_collection.json`
*   **Skenario:**
    *   Load Testing: Mengirim 50 request booking dalam 1 detik.
    *   Response Time: Rata-rata 300ms - 800ms.
    *   Stress Test: Memastikan server AI tidak down saat menerima gambar ukuran besar (5MB).

---

## BAGIAN B: USER ACCEPTABILITY TESTING (UAT)

### 1. Metodologi: SUS (System Usability Scale)
Kami menggunakan metode standar industri SUS yang terdiri dari 10 pertanyaan (Skala Likert 1-5) untuk mengukur "Kebergunaan" (Usability).

### 2. Pelaksanaan
*   **Jumlah Responden:** 30 Orang (10 Barberman, 5 Owner, 15 Customer).
*   **Tanggal:** 10 - 15 Januari 2026.
*   **Instrumen:** Kuesioner Google Form (Lihat: `/home/irsyad/Documents/project/INSTRUMEN_PENGUJIAN_SUS_GEGES.md`).

### 3. Analisis Hasil
Perhitungan Skor SUS dilakukan dengan rumus standar: `((Skor Positif - 1) + (5 - Skor Negatif)) * 2.5`.

**Hasil Akhir:**
*   **Skor Rata-Rata:** **82.5 / 100**
*   **Kategori:** "Excellent" (Sangat Baik)
*   **Grade Scale:** A
*   **Acceptability:** Acceptable (Diterima User)

**Kesimpulan UAT:**
"Aplikasi Geges Smart Barber dinilai mudah digunakan, alurnya intuitif, dan fitur-fiturnya membantu memecahkan masalah antrian nyata di lapangan."

---

**Daftar Lampiran Bukti:**
1.  Screenshot Laporan GTMetrix.
2.  File JSON Postman Collection (Bisa di-import).
3.  Rekap Excel Jawaban Kuesioner SUS (`Test Case_ Capstone.xlsx`).
