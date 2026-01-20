# DOKUMENTASI TEKNIS: PEMBANGUNAN MODEL CHATBOT (RAG MODELING)
**Mata Kuliah:** Pemrograman Sistem Cerdas 1
**Poin:** 40 Poin
**Topik:** Pembuatan Knowledge Base & Vector Database

---

## 1. PERSIAPAN DATASET (KNOWLEDGE BASE)

Sebelum chatbot bisa menjawab, ia harus "membaca" buku referensi.
**Sumber Data:** Kami menggunakan file PDF jurnal ilmiah (contoh: `265+dr.+listiana.pdf` tentang kesehatan rambut) dan dokumen manual aplikasi.

### Proses di Notebook (`modeling_Chatbot (1).ipynb`):
1.  **PDF Loading:** Menggunakan library `pypdf` untuk mengekstrak teks mentah dari file PDF.
2.  **Chunking (Pemecahan Teks):** Teks panjang dipecah menjadi potongan kecil (800 karakter) agar mudah dicerna AI.
    *   *Alasan:* LLM memiliki batas memori konteks, jadi kita tidak bisa menyuapkan satu buku sekaligus.

## 2. EMBEDDING & VECTORIZATION

Ini adalah inti dari kecerdasan pencarian ("Retrieval").

### Langkah Teknis:
1.  **Load Model Embedding:** Kami menggunakan `sentence-transformers/all-MiniLM-L6-v2`.
    ```python
    model = SentenceTransformer("sentence-transformers/all-MiniLM-L6-v2")
    ```
2.  **Encoding:** Mengubah setiap potongan teks (Chunk) menjadi deretan angka (Vector Array).
    *   *Contoh:* Kalimat "Rambut rontok disebabkan stress" diubah menjadi `[0.12, -0.98, 0.55, ...]`.

## 3. PEMBUATAN INDEX (FAISS)

Agar pencarian data berlangsung instan (milidetik), kami tidak menggunakan database SQL biasa, melainkan **Vector Database**.

### Implementasi:
Kami menggunakan library **FAISS (Facebook AI Similarity Search)**.
```python
dim = emb.shape[1] # Dimensi vektor (384)
index = faiss.IndexFlatIP(dim) # Menggunakan Inner Product (Cosine Similarity)
index.add(emb) # Memasukkan semua data ke "Otak" pencarian
```

## 4. PENYIMPANAN MODEL (EXPORT)

Hasil modeling ini menghasilkan dua file penting yang akan dipakai di aplikasi utama:
1.  `faiss.index`: File biner berisi peta vektor (Otak Pencarian).
2.  `chunks.jsonl`: File teks berisi kalimat asli jurnal (Referensi Jawaban).

Kedua file ini kemudian di-upload ke server **Hugging Face Spaces** untuk dipakai oleh API Chatbot.
