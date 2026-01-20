# INSTRUMEN PENGUJIAN SYSTEM USABILITY SCALE (SUS)
**Proyek:** Geges Smart Barber (Ecosystem Evaluation)
**Metode:** Kuesioner Likert 5 Poin (1: Sangat Tidak Setuju, 5: Sangat Setuju)

---

## 1. KUESIONER SUS (DAFTAR PERTANYAAN)
Berikan kuesioner ini kepada responden (pelanggan/admin) setelah mereka mencoba aplikasi.

| No | Pertanyaan | Skor (1-5) |
|----|------------|------------|
| 1  | Saya pikir saya akan sering menggunakan aplikasi ini. | |
| 2  | Saya merasa aplikasi ini terlalu rumit padahal bisa lebih sederhana. | |
| 3  | Saya merasa aplikasi ini mudah digunakan. | |
| 4  | Saya pikir saya akan membutuhkan bantuan dari orang teknis untuk menggunakan aplikasi ini. | |
| 5  | Saya merasa berbagai fungsi dalam aplikasi ini terintegrasi dengan baik. | |
| 6  | Saya merasa ada terlalu banyak ketidakkonsistenan dalam aplikasi ini. | |
| 7  | Saya membayangkan kebanyakan orang akan belajar menggunakan aplikasi ini dengan sangat cepat. | |
| 8  | Saya merasa aplikasi ini sangat sulit/ribet saat digunakan. | |
| 9  | Saya merasa sangat percaya diri saat menggunakan aplikasi ini. | |
| 10 | Saya perlu belajar banyak hal sebelum saya bisa menggunakan aplikasi ini. | |

---

## 2. METODE PERHITUNGAN SKOR
Setelah mendapatkan skor mentah (1-5) dari responden, ikuti langkah berikut:

1.  **Untuk Pertanyaan Ganjil (1, 3, 5, 7, 9):**
    *   `Skor Pertanyaan - 1`
2.  **Untuk Pertanyaan Genap (2, 4, 6, 8, 10):**
    *   `5 - Skor Pertanyaan`
3.  **Total Skor SUS:**
    *   `Jumlah Hasil Langkah 1 & 2` dikalikan dengan **2,5**.

**Rumus:** `SUS Score = ((Σ Ganjil - 1) + Σ (5 - Genap)) * 2,5`

---

## 3. TABEL INTERPRETASI SKOR (GRADING)
Gunakan tabel ini untuk menentukan kualitas aplikasi Anda berdasarkan hasil rata-rata responden.

| Skor SUS | Grade | Judul Kategori | Acceptability |
|----------|-------|----------------|---------------|
| > 80.3   | A     | Excellent      | Acceptable    |
| 68 - 80.3| B     | Good           | Acceptable    |
| 68       | C     | Okay           | Marginal      |
| 51 - 67  | D     | Poor           | Marginal      |
| < 51     | F     | Worst Imaginable| Not Acceptable|

---

## 4. FORMULIR REKAPITULASI (TEMPLATE)
Gunakan tabel ini untuk menghitung hasil dari beberapa responden.

| Responden | Q1 | Q2 | Q3 | Q4 | Q5 | Q6 | Q7 | Q8 | Q9 | Q10 | Total SUS |
|-----------|----|----|----|----|----|----|----|----|----|-----|-----------|
| User 1    |    |    |    |    |    |    |    |    |    |     |           |
| User 2    |    |    |    |    |    |    |    |    |    |     |           |
| **Rerata**|    |    |    |    |    |    |    |    |    |     | **[SKOR]**|

---

## 5. ANALISIS HASIL UNTUK PRESENTASI
*   **Jika Skor > 70:** Aplikasi dinyatakan memiliki tingkat *usability* yang baik dan layak diproduksi.
*   **Jika Skor < 50:** Aplikasi memerlukan desain ulang (UI/UX Review) pada bagian yang dianggap rumit oleh pengguna.

---
**Dibuat oleh:** Tim QA Geges Smart Barber - 2026
