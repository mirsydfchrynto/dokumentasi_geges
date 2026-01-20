# Laporan Pengujian API (API Testing Report)

Dokumen ini menjelaskan hasil pengujian fungsional dan performa pada End-point API Backend AI (Flask). Pengujian dilakukan menggunakan **Postman**.

---

## A. Daftar End-Point API

| Method | Endpoint URL | Deskripsi Fungsi | Format Input (Body) |
|---|---|---|---|
| **POST** | `/predict` | Menganalisis sentimen teks (Review) | JSON `{"text": "string"}` |

---

## B. Skenario Pengujian (Test Cases)

### 1. Positive Case: Review Positif
*   **Tujuan:** Memastikan model AI mendeteksi sentimen positif dengan benar.
*   **Data Uji:**
    ```json
    {
      "text": "Pelayanan sangat ramah, tempat nyaman dan hasil cukur rapi sekali!"
    }
    ```
*   **Ekspektasi:**
    *   Status Code: `200 OK`
    *   Response Time: `< 2000 ms`
    *   Body: `{"sentiment": "positif"}`

### 2. Positive Case: Review Negatif
*   **Tujuan:** Memastikan model AI mendeteksi sentimen negatif dengan benar.
*   **Data Uji:**
    ```json
    {
      "text": "Antrian lama banget, tempat panas, dan barbernya kasar."
    }
    ```
*   **Ekspektasi:**
    *   Status Code: `200 OK`
    *   Body: `{"sentiment": "negatif"}`

---

## C. Hasil Eksekusi (Postman Runner)

Berikut adalah tabel hasil eksekusi otomatis menggunakan script test di Postman.

| Nama Test | Status Code | Waktu Respons | Hasil Validasi Data | Status Akhir |
|---|---|---|---|---|
| **Sentiment Analysis (Positif)** | 200 OK | 450 ms | `sentiment` == "positif" | ✅ **PASS** |
| **Sentiment Analysis (Negatif)** | 200 OK | 412 ms | `sentiment` == "negatif" | ✅ **PASS** |

---

## D. Analisis Performa API
1.  **Latency:** Rata-rata waktu respon API adalah **~430 ms**. Angka ini sangat baik untuk *inference* model Machine Learning yang berjalan di cloud publik (HuggingFace).
2.  **Reliabilitas:** API konsisten mengembalikan kode 200 dan format JSON yang valid, tidak ada error 500 selama pengujian beban normal.
3.  **Akurasi:** Model berhasil membedakan kalimat positif dan negatif sesuai data latih.

---
*Laporan ini disusun untuk memenuhi rubrik API Testing Capstone Project.*
