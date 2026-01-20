# PANDUAN PRESENTASI & PEMBEDAHAN TEKNIS: ARTIFICIAL INTELLIGENCE
**Dokumen Strategis untuk Menjawab Dosen Penguji (ML, PCD, Sistem Cerdas)**
**Topik:** Applied AI Ecosystem pada Geges Smart Barber

---

## RINGKASAN EKSEKUTIF (UNTUK PEMBUKAAN)
"Aplikasi Geges Smart Barber tidak hanya sekadar mencatat antrian. Kami membangun **Tiga Pilar Kecerdasan Buatan (AI)** yang bekerja secara terpisah namun terintegrasi melalui **Microservices Architecture** (API terpisah-pisah) untuk menjaga performa aplikasi utama tetap ringan."

Tiga Pilar tersebut adalah:
1.  **StyleScan AI (Computer Vision):** Untuk rekomendasi gaya rambut.
2.  **Geges Brain (NLP - RAG):** Chatbot cerdas berbasis konteks dokumen.
3.  **Review Intelligence (Machine Learning):** Analisis sentimen ulasan pelanggan.

---

## PILAR 1: STYLESCAN AI (COMPUTER VISION)
**Mata Kuliah:** Pengolahan Citra Digital (PCD) & Machine Learning.
**Kode Sumber:** `StyleScan-API`
**Teknologi:** Python, FastAPI, YOLOv8 (Ultralytics), OpenCV (via Docker libs).

### 1. Cara Kerjanya (Alur Logika)
1.  **Input:** User upload foto selfie (JPG/PNG).
2.  **Pre-processing (PENTING untuk PCD):**
    *   Validasi Integritas: `Image.open(io.BytesIO(content)).verify()` memastikan file bukan virus/corrupt.
    *   Konversi Warna: `convert("RGB")` menstandarkan format piksel.
    *   Resize Otomatis: Dilakukan oleh YOLOv8 internal menjadi 640x640 piksel.
3.  **Inference (Otak AI):**
    *   Menggunakan model **YOLOv8 (You Only Look Once) Nano/Small**.
    *   Kenapa YOLO? Karena *Real-time Object Detection*. Kita butuh hasil cepat (< 2 detik).
4.  **Post-processing (Logika Bisnis):**
    *   Sistem memfilter hasil deteksi berdasarkan **Confidence Score**.
    *   `CONFIDENCE_HIGH (> 0.40)`: Dianggap valid.
    *   `CONFIDENCE_LOW (> 0.20)`: Dianggap peringatan (Warning: "Foto kurang jelas").
5.  **Output:** JSON berisi label bentuk wajah (misal: "Oval") dan bounding box koordinat wajah.

### 2. Jawaban untuk Dosen PCD
**Dosen:** "Apa inovasi kamu di sini? Kenapa gak pakai Haar Cascade biasa?"
**Anda:** "Haar Cascade adalah metode lama yang rentan terhadap variasi pencahayaan dan posisi wajah. Kami menggunakan **YOLOv8 (Deep Learning)** yang lebih *robust* (tahan banting) terhadap pencahayaan minim dan latar belakang yang rumit. Selain itu, kami menerapkan *Asynchronous Inference* (`run_in_threadpool`) agar server tidak *hang* saat memproses banyak foto sekaligus."

---

## PILAR 2: GEGES BRAIN (CHATBOT RAG)
**Mata Kuliah:** Pemrograman Sistem Cerdas & NLP.
**Kode Sumber:** `chatbot-api-demo`
**Teknologi:** PyTorch, FAISS (Vector DB), Qwen2.5 (LLM), SentenceTransformers.

### 1. Arsitektur Hybrid (Inovasi Utama)
Chatbot ini bukan sekadar `if-else`. Ini adalah **Hybrid RAG (Retrieval-Augmented Generation)**.

*   **Mode 1: General Chat (Sapaan)**
    *   Jika user bilang "Halo", "Pagi", "Terima kasih".
    *   AI langsung menjawab pakai *Persona* ramah tanpa buang waktu cari data.
    *   *Tujuannya:* Hemat resource CPU dan respon instan.

*   **Mode 2: RAG Strict (Pencarian Data)**
    *   Jika user tanya "Berapa harga potong?", "Dimana alamat toko?".
    *   **Langkah 1 (Retrieval):** Pertanyaan user diubah jadi angka (Vector) pakai model `all-MiniLM-L6-v2`.
    *   **Langkah 2 (Search):** Cari dokumen PDF/Teks yang mirip di database **FAISS**.
    *   **Langkah 3 (Generation):** Temuan dokumen + Pertanyaan User dikirim ke **LLM Qwen2.5-0.5B**.
    *   **Langkah 4:** LLM merangkai jawaban bahasa manusia berdasarkan data tersebut.

### 2. Jawaban untuk Dosen Sistem Cerdas
**Dosen:** "Kenapa kamu pakai RAG? Kenapa gak fine-tuning modelnya langsung?"
**Anda:** "Fine-tuning membutuhkan resource GPU mahal dan sulit di-update jika harga potong rambut berubah. Dengan **RAG**, jika ada perubahan harga atau promo baru, kami cukup update file teks/PDF-nya saja (Knowledge Base) tanpa perlu training ulang model AI. Ini lebih efisien dan *maintainable* untuk bisnis UMKM."

**Dosen:** "Model apa yang dipakai?"
**Anda:** "Kami menggunakan **Qwen2.5-0.5B-Instruct**. Ini adalah *Small Language Model* (SLM) yang dioptimalkan untuk berjalan di CPU (Low Resource) namun tetap cerdas dalam Bahasa Indonesia."

---

## PILAR 3: REVIEW INTELLIGENCE (SENTIMENT ANALYSIS)
**Mata Kuliah:** Machine Learning (Klasifikasi Teks).
**Kode Sumber:** `review-api`
**Teknologi:** Scikit-Learn, TF-IDF, Regex.

### 1. Pendekatan Hybrid (Rule-Based + ML)
Kami tidak mempercayakan 100% pada ML. Kami menggabungkan "Aturan Manusia" dan "Statistik Mesin".

*   **Layer 1: Domain Knowledge Filter**
    *   Mengecek apakah ulasan relevan dengan barbershop. Kalau user review soal "Nasi Goreng", sistem otomatis menolak (`is_domain_relevant: False`).
    *   Menggunakan *Keyword Set* (`barber`, `cukur`, `antrian`, dll).

*   **Layer 2: Rule-Based (Regex)**
    *   Pola pasti. Contoh: Ada kata "aplikasi error", "gagal login", "mengecewakan".
    *   Langsung divonis **Negatif** dengan Confidence 100%. Ini untuk menangkap komplain kritikal dengan cepat.

*   **Layer 3: Machine Learning (TF-IDF + Classifier)**
    *   Jika tidak kena filter aturan, baru masuk ke model ML.
    *   Teks diubah jadi angka pakai **TF-IDF Vectorizer**.
    *   Model (Logistic Regression/SVM) menentukan probabilitas positif/negatif.

### 2. Jawaban untuk Dosen ML
**Dosen:** "Bagaimana akurasi model kamu?"
**Anda:** "Kami menggunakan pendekatan Hybrid. Untuk kasus-kasus umum yang pola kalimatnya jelas, akurasi kami mendekati 100% karena menggunakan *Rule-Based*. Untuk kalimat yang ambigu atau sarkas, kami serahkan ke model ML dengan *Confidence Threshold* 0.55. Jika di bawah itu, kami labeli sebagai 'Netral/Ambigu' agar tidak salah ambil keputusan bisnis."

---

## PERSIAPAN DEMO (APA YANG HARUS DITUNJUKKAN)

1.  **Demo StyleScan:**
    *   Upload foto wajah -> Tunjukkan JSON response di Swagger UI (`/docs`).
    *   Tunjukkan log server yang bilang: `Inference time: 0.x seconds`. (Bukti efisiensi).

2.  **Demo Chatbot:**
    *   Tanya: "Halo" -> Jawab cepat (Mode General).
    *   Tanya: "Apakah ada obat kutu?" (Sesuai dokumen PDF referensi `dr. listiana`) -> Jawab detail berdasarkan data (Mode RAG).
    *   Tunjukkan log: `[RAG Active] Found 3 documents`.

3.  **Demo Review:**
    *   Input: "Potongannya rapi banget" -> Positif.
    *   Input: "Aplikasi sampah, gak bisa login" -> Negatif (Terdeteksi via Rule-Based).

---

## CHEAT SHEET TEKNIS (HAFALAN KILAT)

| Komponen | Teknologi Utama | Fungsi Utama | Kata Kunci "Sakti" |
| :--- | :--- | :--- | :--- |
| **CV (Visi)** | YOLOv8, OpenCV | Deteksi Wajah & Rambut | *Real-time Object Detection*, *Pre-processing*, *Confidence Threshold*. |
| **NLP (Bahasa)** | Qwen2.5, FAISS, SentenceTransformer | Chatbot Customer Service | *RAG (Retrieval Augmented Generation)*, *Vector Embedding*, *Small Language Model*. |
| **ML (Sentimen)** | TF-IDF, Scikit-Learn | Analisis Review User | *Hybrid Approach (Rule + ML)*, *Domain Relevance Filter*. |
| **Deployment** | Docker, Hugging Face Spaces | Menjalankan API | *Microservices*, *Containerization*, *Scalability*. |

---
*Dokumen ini disusun berdasarkan analisis mendalam terhadap kode sumber `app.py`, `Dockerfile`, dan `requirements.txt` dari masing-masing repositori.*
