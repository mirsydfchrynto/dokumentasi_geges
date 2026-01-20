# DOKUMENTASI TEKNIS: IMPLEMENTASI KLASIFIKASI TEKS (SENTIMENT ANALYSIS)
**Mata Kuliah:** Pemrograman Sistem Cerdas 1
**Poin:** 20 Poin
**Topik:** Hybrid Sentiment Analysis (Rule-Based + Machine Learning)

---

## 1. DESAIN ANTARMUKA & INPUT (FRONTEND FLUTTER)

Proses klasifikasi dimulai ketika user memberikan ulasan setelah selesai cukur.

### 1.1. Komponen UI
*   **Widget:** `ReviewDialog` (Pop-up setelah transaksi selesai).
*   **Input Field:** `TextFormField` bernama `commentController`.
*   **Trigger:** Tombol `ElevatedButton` bertuliskan "Kirim Ulasan".

### 1.2. Logika Pengiriman (Flutter Code Logic)
Saat tombol ditekan, aplikasi memanggil fungsi `ReviewService`:

```dart
// Ilustrasi kode Flutter
Future<void> submitReview(String comment) async {
  final url = Uri.parse('https://review-api-geges.hf.space/predict'); // Endpoint API
  
  final response = await http.post(
    url,
    headers: {"Content-Type": "application/json"},
    body: jsonEncode({
      "review": comment // Teks ulasan dikirim di sini
    }),
  );
  
  if (response.statusCode == 200) {
    final data = jsonDecode(response.body);
    // Hasil prediksi: "positif" / "negatif" / "di_luar_konteks"
    print("Sentimen: ${data['prediction']}"); 
  }
}
```

---

## 2. PEMROSESAN DI BACKEND (REVIEW-API)

Request masuk ke server FastAPI (`review-api/main.py`). Berikut adalah alur bedah kodenya:

### 2.1. Validasi Input (Pydantic)
Sebelum diproses, data divalidasi oleh skema `ReviewInput`:
```python
class ReviewInput(BaseModel):
    review: str = Field(..., min_length=5) # Minimal 5 huruf
```

### 2.2. Tahap 1: Preprocessing & Domain Filter
Kode memanggil `DomainKnowledge.preprocess_text` untuk membersihkan simbol aneh.
Lalu, sistem mengecek apakah ulasan relevan dengan Barbershop:
```python
# Cek apakah ada kata kunci 'cukur', 'rambut', 'antrian', dll.
if not DomainKnowledge.check_domain_relevance(clean_text):
    return {"prediction": "di_luar_konteks"} 
```
*Tujuannya:* Agar jika user me-review "Nasi gorengnya enak", sistem tidak salah menilai.

### 2.3. Tahap 2: Rule-Based Logic (Hard Rules)
Sistem mengecek pola kalimat pasti menggunakan Regex (Regular Expression) yang didefinisikan di `DomainKnowledge`.
```python
# Contoh Pattern Negatif: "aplikasi error", "gagal login"
rule_sentiment, match_pattern = DomainKnowledge.analyze_rule_based(clean_text)
if rule_sentiment:
    # Jika cocok pola, LANGSUNG return hasil tanpa ML (Confidence 100%)
    return {"prediction": rule_sentiment, "confidence": 1.0}
```

### 2.4. Tahap 3: Machine Learning Inference (Soft Rules)
Jika tidak ada pola pasti, barulah masuk ke model ML (`Scikit-Learn`):
1.  **Vectorization:** Teks diubah jadi angka pakai `TF-IDF Vectorizer`.
2.  **Prediction:** Model (Logistic Regression) menghitung probabilitas.
```python
vector = self.ai_engine.tfidf.transform([clean_text])
probs = self.ai_engine.model.predict_proba(vector)[0]
max_prob = np.max(probs)

# Threshold 0.55 untuk kepastian
if max_prob >= 0.55:
    return pred_label
else:
    return "netral_atau_ambigu"
```

---

## 3. HASIL AKHIR (OUTPUT)
API mengembalikan JSON ke Flutter:
```json
{
  "original_text": "Potongannya rapi banget, suka!",
  "prediction": "positif",
  "confidence": 0.98,
  "method": "machine_learning"
}
```
Flutter kemudian menampilkan "Terima kasih atas ulasan positif Anda!" jika prediksi positif.
