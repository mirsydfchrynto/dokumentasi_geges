# BEDAH KODE & ALUR INTEGRASI: TEXT CLASSIFICATION (SENTIMEN)
**Dokumen Teknis Detail untuk Mata Kuliah Machine Learning**
**Topik:** Hybrid Sentiment Analysis (Regex + TF-IDF)

---

## BAB 1: FRONTEND (FLUTTER) - FORM ULASAN

Fitur ini muncul setelah transaksi selesai ("Served"), meminta user memberikan rating dan komentar.

### 1.1. User Interface (ReviewDialog.dart)
Form sederhana dengan validasi input.

```dart
// Lokasi: lib/widgets/review_dialog.dart

final TextEditingController _commentController = TextEditingController();
double _rating = 5.0;

// 1. Tombol Submit
ElevatedButton(
  onPressed: () async {
    // Validasi panjang komentar (Minimal 5 karakter)
    if (_commentController.text.length < 5) {
      return showToast("Tulis ulasan minimal 5 huruf ya!");
    }

    // Panggil Service
    _submitReview();
  },
  child: Text("Kirim Ulasan"),
)

// 2. Fungsi Submit
Future<void> _submitReview() async {
  final reviewText = _commentController.text;
  
  // Kirim ke AI untuk dianalisis
  final sentiment = await ReviewService.analyzeSentiment(reviewText);
  
  // Jika sentimen Negatif, mungkin kita mau tampilkan form "Komplain" tambahan
  if (sentiment.prediction == 'negatif') {
    _showApologyDialog(); // "Maaf atas ketidaknyamanan Anda..."
  }
  
  // Simpan ke Firebase (Database utama)
  await FirestoreService.saveReview(reviewText, _rating, sentiment.prediction);
}
```

### 1.2. Service Logic (ReviewService.dart)
Mengirim teks JSON ke API Analisis Sentimen.

```dart
// Lokasi: lib/services/review_service.dart
import 'package:http/http.dart' as http;

class ReviewService {
  // Endpoint API Sentimen (Sesuai referensi @review-api)
  static const String _url = "https://mirsydfchyrnto-review-api.hf.space/predict";

  static Future<SentimentResult> analyzeSentiment(String text) async {
    try {
      final response = await http.post(
        Uri.parse(_url),
        headers: {"Content-Type": "application/json"},
        body: jsonEncode({
          "review": text // Key harus 'review' sesuai Pydantic di Python
        }),
      );

      if (response.statusCode == 200) {
        return SentimentResult.fromJson(jsonDecode(response.body));
      } else {
        // Fallback jika AI error: Anggap Netral
        return SentimentResult(prediction: 'netral', confidence: 0.0);
      }
    } catch (e) {
      return SentimentResult(prediction: 'netral', confidence: 0.0);
    }
  }
}
```

---

## BAB 2: BACKEND (PYTHON FASTAPI) - HYBRID CLASSIFIER

Server `@review-api/main.py` menggunakan dua lapis otak: **Rule-Based** (Kamus) dan **Machine Learning** (Statistik).

### 2.1. Validasi Input
Menggunakan Pydantic untuk memastikan data bersih.

```python
class ReviewInput(BaseModel):
    # Minimal 5 karakter, contoh input yang valid
    review: str = Field(..., min_length=5, example="Tempatnya nyaman banget")
```

### 2.2. Tahap 1: Domain Knowledge Filter (Layer Pertahanan)
Sebelum dianalisis sentimennya, kita cek dulu: *Apakah ini review tentang barbershop?*

```python
# Class DomainKnowledge

@staticmethod
def check_domain_relevance(text: str) -> bool:
    # Set kata kunci: cukur, rambut, antrian, mahal, murah, dll
    words = set(text.split())
    # Cek irisan (intersection) antara kata di teks user dengan kata kunci
    return bool(words.intersection(DomainKnowledge.DOMAIN_KEYWORDS))

# Di dalam fungsi predict():
clean_text = DomainKnowledge.preprocess_text(raw_text)

if not DomainKnowledge.check_domain_relevance(clean_text):
    # Jika user review "Nasi goreng enak", sistem tolak.
    return {"prediction": "di_luar_konteks", "is_domain_relevant": False}
```

### 2.3. Tahap 2: Rule-Based Analysis (Hard Rules)
Ini adalah **Inovasi** kami. ML kadang salah paham, tapi Regex (Pola Teks) tidak pernah bohong untuk kasus spesifik.

```python
# Cek Pola Negatif dulu (Prioritas Tinggi untuk Komplain)
# Contoh pola: "aplikasi error", "gagal login", "mengecewakan"
rule_sentiment, match_pattern = DomainKnowledge.analyze_rule_based(clean_text)

if rule_sentiment:
    # Jika ketemu pola pasti, LANGSUNG return. Jangan buang resource ke ML.
    return {
        "prediction": rule_sentiment, # misal: "negatif"
        "confidence": 1.0,            # Yakin 100%
        "method": f"rule_based_match: {match_pattern}" 
    }
```

### 2.4. Tahap 3: Machine Learning Inference (Soft Rules)
Jika lolos dari Regex (kalimatnya ambigu/unik), barulah AI bekerja.

```python
# Jika tidak ada rule yang cocok, masuk ke Scikit-Learn
try:
    # 1. Transformasi Teks ke Angka (TF-IDF Vectorizer)
    # Ini mengubah kata menjadi bobot statistik
    vector = self.ai_engine.tfidf.transform([clean_text])
    
    # 2. Prediksi Probabilitas
    # predict_proba mengembalikan array [prob_negatif, prob_netral, prob_positif]
    probs = self.ai_engine.model.predict_proba(vector)[0]
    max_prob = np.max(probs) # Ambil probabilitas tertinggi
    pred_label = self.ai_engine.model.classes_[np.argmax(probs)] # Ambil labelnya

    # 3. Thresholding Logic
    # Jika AI ragu-ragu (confidence < 55%), lebih baik bilang "Netral" daripada salah tebak.
    if max_prob >= 0.55:
        final_prediction = pred_label
    else:
        final_prediction = "netral_atau_ambigu"

    return {
        "prediction": final_prediction,
        "confidence": round(float(max_prob), 4),
        "method": "machine_learning"
    }
```

---

## KESIMPULAN ALUR (SUMMARY)
1.  **Flutter** kirim teks ulasan.
2.  **FastAPI** cek: "Apakah ini soal Barbershop?". Kalau bukan, stop.
3.  **FastAPI** cek: "Apakah ada kata kasar/error pasti?". Kalau ada, vonis **Negatif (Rule Based)**.
4.  **Scikit-Learn** (jika lolos): Ubah ke TF-IDF -> Hitung Probabilitas.
5.  Hasil sentimen dikembalikan ke Flutter untuk menentukan aksi selanjutnya (misal: minta maaf jika negatif).
