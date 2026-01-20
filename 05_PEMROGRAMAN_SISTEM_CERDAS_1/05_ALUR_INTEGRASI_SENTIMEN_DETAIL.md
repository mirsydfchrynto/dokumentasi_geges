# BEDAH KODE & ALUR INTEGRASI: KLASIFIKASI TEKS (SENTIMENT ANALYSIS)
**Mata Kuliah:** Pemrograman Sistem Cerdas 1
**Topik:** Hybrid Sentiment Analysis (Regex + TF-IDF)
**Status:** TERVERIFIKASI (Sesuai Codebase)

---

## 1. PENDAHULUAN & LOGIKA BISNIS

Fitur ini bertujuan untuk melakukan analisis otomatis terhadap ulasan yang diberikan pelanggan.
**Logika Cerdas:** Sistem tidak hanya menyimpan ulasan, tetapi "membacanya" terlebih dahulu menggunakan AI. Jika AI mendeteksi sentimen positif atau negatif yang kuat, ulasan tersebut akan diproses khusus (misalnya ditandai untuk laporan). Jika netral/biasa saja, sistem bisa memilih untuk mengabaikannya atau menyimpannya sebagai data standar.

---

## 2. IMPLEMENTASI FRONTEND (FLUTTER)

Interaksi dimulai dari layar pemberian rating setelah transaksi selesai.

### 2.1. UI: AppRatingScreen
**Lokasi File:** `geges_smartbarber/lib/screens/customer/app_rating_screen.dart`

Layar ini menangkap input bintang (`_rating`) dan teks komentar (`_feedbackController`).

```dart
// Snippet Implementasi UI
class _AppRatingScreenState extends State<AppRatingScreen> {
  // Controller untuk teks input
  final TextEditingController _feedbackController = TextEditingController();
  
  // Service yang menghubungkan ke Backend
  final RatingService _ratingService = RatingService();

  Future<void> _submit() async {
    // 1. Validasi Input (Wajib isi kritik saran)
    if (_feedbackController.text.trim().isEmpty) {
      ScaffoldMessenger.of(context).showSnackBar(
        const SnackBar(content: Text('Kritik dan saran wajib diisi')),
      );
      return;
    }

    // 2. Membungkus data ke Model
    final rating = AppRating(
      userId: user.uid,
      rating: _rating,
      feedback: _feedbackController.text.trim(), // Teks ulasan
      createdAt: DateTime.now(),
      // ... field lain
    );

    // 3. Panggil Service untuk dikirim ke AI & Database
    await _ratingService.submitRating(rating);
  }
}
```

### 2.2. Service Layer: RatingService
**Lokasi File:** `geges_smartbarber/lib/services/rating_service.dart`

Ini adalah bagian krusial. Service ini bertindak sebagai "Decision Maker" di sisi klien. Ia menghubungi API AI dulu, baru memutuskan apakah data perlu disimpan ke Firestore.

```dart
import 'package:http/http.dart' as http;

class RatingService {
  // Endpoint API Sentimen di Hugging Face
  static const String _sentimentApiUrl = 'https://mirsydfchyrnto-review-api.hf.space/predict';

  Future<void> submitRating(AppRating rating) async {
    try {
      // LANGKAH 1: Analisis Sentimen via API
      final sentimentResult = await _analyzeSentiment(rating.feedback);
      
      final prediction = sentimentResult['prediction']; // 'positif' / 'negatif' / 'netral'
      final confidence = sentimentResult['confidence'];
      
      // LANGKAH 2: Logika Filter Cerdas (Business Logic Innovation)
      // Hanya simpan ke database khusus jika sentimennya KUAT (Positif/Negatif).
      // Data netral/ambigu dianggap noise dan tidak diprioritaskan.
      if (prediction == 'positif' || prediction == 'negatif') {
         
         // Siapkan data JSON
         final data = rating.toJson();
         
         // Perkaya data dengan hasil AI (Enrichment)
         data['sentiment'] = prediction;
         data['sentimentConfidence'] = confidence;
         
         // Simpan ke Cloud Firestore
         await _firestore.collection('app_ratings').add(data);
         
      } else {
        // Skip penyimpanan jika hasil tidak signifikan
        debugPrint('⚠️ SKIPPED: Sentiment is "$prediction".');
        return;
      }
    } catch (e) {
      rethrow;
    }
  }

  // Fungsi Privat untuk Request HTTP
  Future<Map<String, dynamic>> _analyzeSentiment(String text) async {
    final response = await _client.post(
      Uri.parse(_sentimentApiUrl),
      headers: {'Content-Type': 'application/json'},
      body: jsonEncode({'review': text}), // Payload sesuai Pydantic Backend
    );

    if (response.statusCode == 200) {
      return jsonDecode(response.body);
    } else {
      throw Exception('Sentiment analysis failed');
    }
  }
}
```

---

## 3. IMPLEMENTASI BACKEND (PYTHON FASTAPI)

**Lokasi Repo:** `@review-api`
**File:** `main.py`

Backend menggunakan pendekatan **Hybrid AI** yang menggabungkan kecepatan Regex dengan kecerdasan Statistik.

### 3.1. Validasi Data
Menggunakan Pydantic untuk memastikan input valid sebelum diproses.
```python
class ReviewInput(BaseModel):
    review: str = Field(..., min_length=5) # Minimal 5 karakter
```

### 3.2. Layer 1: Domain Knowledge & Rule-Based
Sistem mengecek apakah ulasan relevan dengan konteks Barbershop.
```python
# Cek apakah ada kata kunci 'cukur', 'rambut', 'antrian', dll.
if not DomainKnowledge.check_domain_relevance(clean_text):
    return {"prediction": "di_luar_konteks"}

# Cek Pola Regex Pasti (Misal: "error", "gagal", "rusak")
rule_sentiment, match_pattern = DomainKnowledge.analyze_rule_based(clean_text)
if rule_sentiment:
    # Jika pola ditemukan, langsung kembalikan hasil (Confidence 1.0)
    return {"prediction": rule_sentiment, "confidence": 1.0}
```

### 3.3. Layer 2: Machine Learning (Scikit-Learn)
Jika tidak ada pola pasti, model statistik bekerja.
```python
# Transformasi Teks ke Angka (TF-IDF)
vector = self.ai_engine.tfidf.transform([clean_text])

# Prediksi Probabilitas
probs = self.ai_engine.model.predict_proba(vector)[0]
max_prob = np.max(probs)

# Thresholding 0.55 (Agar AI tidak 'sotoy')
if max_prob >= 0.55:
    return pred_label
else:
    return "netral_atau_ambigu"
```

---

## 4. KESIMPULAN ALUR DATA

1.  **User Input:** "Pelayanan sangat ramah, potongannya rapi!"
2.  **Flutter:** Kirim teks ke API Hugging Face.
3.  **Backend:**
    *   Cek kata kunci -> Relevan.
    *   Cek Rule -> Tidak ada kata "error".
    *   Cek ML -> Probabilitas "Positif" 0.95.
    *   Return: `{"prediction": "positif", "confidence": 0.95}`.
4.  **RatingService:** Menerima "positif".
5.  **Firestore:** Karena "positif", data disimpan ke database untuk ditampilkan di Dashboard Admin.

Dokumentasi ini menunjukkan integrasi penuh dari UI Mobile, Logika Bisnis (Service), hingga Kecerdasan Buatan di Cloud.