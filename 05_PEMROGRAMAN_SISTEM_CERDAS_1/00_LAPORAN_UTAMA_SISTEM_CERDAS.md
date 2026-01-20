# BEDAH KODE & IMPLEMENTASI: PEMROGRAMAN SISTEM CERDAS 1
**Mata Kuliah:** Pemrograman Sistem Cerdas 1 (Soal No. 5)
**Topik:** Chatbot RAG & Klasifikasi Teks Hybrid
**Kode Sumber:** `ChatAssistantScreen.dart`, `ChatbotService.dart`, `RatingService.dart`, `app.py`

---

## BAGIAN 1: CHATBOT CERDAS (RAG ENGINE)

Implementasi Chatbot ini bukan sekadar pola *if-else*, melainkan menggunakan arsitektur **RAG (Retrieval-Augmented Generation)**. Sistem mencari referensi dokumen PDF sebelum menjawab pertanyaan user.

### 1.1. Antarmuka Pengguna (Frontend Flutter)
**File:** `lib/screens/customer/tabs/chat_assistant_screen.dart`

Tampilan UI menggunakan pola pesan gelembung (Bubble Chat). Saat pengguna mengirim pesan, logika berikut dieksekusi:

```dart
// Logic di dalam _ChatAssistantScreenState

// 1. Fungsi Utama saat Tombol Kirim Ditekan
void _handleSend() {
  final text = _textController.text.trim();
  if (text.isNotEmpty) {
    // Tambahkan pesan user ke UI
    _addUserMessage(text); 
  }
}

// 2. Logika Pemanggilan AI
Future<void> _handleGiaLogic({required String userText}) async {
  // Update UI: Tampilkan indikator "GIA sedang mengetik..."
  setState(() {
    _messages.add(ChatMessage(text: "GIA sedang mengetik...", isUser: false));
  });

  try {
    // MEMANGGIL SERVICE (CORE INTEGRATION)
    // Menggunakan ChatbotService yang khusus menangani RAG API
    final response = await _chatbotService.askQuestion(userText);
    
    if (mounted) {
      // Menampilkan jawaban final dari AI
      _addGiaMessage(response.answer);
    }
  } catch (e) {
    // Fallback jika server error
    _addGiaMessage("Maaf, GIA sedang gangguan.");
  }
}
```

### 1.2. Logic Penghubung (Service Layer)
**File:** `lib/services/chatbot_service.dart`

Service ini bertugas membungkus pertanyaan ke format JSON dan mengirimkannya ke endpoint API.

```dart
class ChatbotService {
  // Endpoint Publik di Hugging Face Spaces
  static const String _baseUrl = 'https://mirsydfchyrnto-chatbot-api-demo.hf.space/chat';

  Future<ChatbotResponse> askQuestion(String question) async {
    // 1. Setup Header & Body
    final response = await http.post(
      Uri.parse(_baseUrl),
      headers: {
        'Content-Type': 'application/json', // Wajib JSON
        'Accept': 'application/json',
      },
      body: jsonEncode({
        'question': question, // Sesuai dengan skema Pydantic di Python
      }),
    );

    // 2. Parsing Respon
    if (response.statusCode == 200) {
      return ChatbotResponse.fromJson(jsonDecode(response.body));
    } else {
      throw Exception('Gagal menghubungi otak AI');
    }
  }
}
```

### 1.3. Backend Processing (Python FastAPI)
**File:** `chatbot-api-demo/app.py`

Di sisi server, logika kecerdasan terjadi dengan alur RAG:

**A. Input Validation:**
Menggunakan Pydantic untuk memastikan data aman.
```python
class ChatRequest(BaseModel):
    question: str = Field(..., min_length=1)
```

**B. Retrieval (Pencarian Dokumen):**
Sistem mengubah pertanyaan jadi vektor dan mencari di FAISS.
```python
def retrieve_context(self, query: str):
    # Encode pertanyaan jadi angka
    q_emb = self.embedder.encode([query], convert_to_numpy=True)
    # Cari 3 dokumen termirip di database
    scores, ids = self.index.search(q_emb, k=3)
    return [self.chunks[i] for i in ids[0] if scores[0][i] > 0.26]
```

**C. Generation (LLM Menjawab):**
```python
# Jika ada dokumen relevan, gunakan mode RAG
if relevant_docs:
    context_str = "\n".join([d['text'] for d in relevant_docs])
    prompt = f"Jawab berdasarkan data ini:\n{context_str}\n\nPertanyaan: {req.question}"
    
    # Generate jawaban menggunakan Model Qwen2.5
    answer = model.generate(prompt)
```

---

## BAGIAN 2: KLASIFIKASI TEKS (SENTIMENT ANALYSIS)

Fitur ini menganalisis ulasan pengguna apakah positif atau negatif untuk evaluasi otomatis.

### 2.1. Integrasi Frontend
**File:** `lib/services/rating_service.dart`

Berbeda dengan Chatbot, fitur ini disematkan dalam `RatingService`.

```dart
class RatingService {
  // Endpoint API Sentimen (Review API)
  static const String _sentimentApiUrl = 'https://mirsydfchyrnto-review-api.hf.space/predict';

  // Fungsi Privat untuk Analisis Sentimen
  Future<String> _analyzeSentiment(String comment) async {
    try {
      final response = await http.post(
        Uri.parse(_sentimentApiUrl),
        headers: {'Content-Type': 'application/json'},
        body: jsonEncode({'review': comment}),
      );

      if (response.statusCode == 200) {
        final data = jsonDecode(response.body);
        return data['prediction']; // "positif", "negatif", atau "netral"
      }
    } catch (e) {
      return "netral"; // Default jika gagal
    }
    return "netral";
  }
}
```

### 2.2. Backend Logic (Hybrid AI)
**File:** `review-api/main.py`

Kami menggunakan pendekatan **Hybrid** (Aturan + Statistik) untuk akurasi tinggi.

**A. Rule-Based (Filter Kata Kunci):**
```python
# Cek apakah ada kata "error", "gagal", "kecewa"
rule_sentiment, pattern = DomainKnowledge.analyze_rule_based(clean_text)
if rule_sentiment:
    # Jika cocok, langsung vonis hasil tanpa ML (Hemat Resource)
    return {"prediction": rule_sentiment, "method": "rule_based"}
```

**B. Machine Learning (TF-IDF):**
```python
# Jika tidak ada pola pasti, gunakan statistik
vector = tfidf.transform([clean_text])
probs = model.predict_proba(vector)[0]

# Threshold 0.55 agar tidak asal tebak
if max(probs) >= 0.55:
    return model.classes_[argmax(probs)]
else:
    return "netral_atau_ambigu"
```

---

## KESIMPULAN ALUR DATA
1.  **HP User:** Mengirim JSON berisi teks.
2.  **API Gateway:** Menerima Request POST.
3.  **Preprocessing:** Membersihkan teks (lowercase, hapus simbol).
4.  **Inference:**
    *   *Chatbot:* Cari dokumen -> LLM mikir -> Jawab.
    *   *Review:* Cek kamus -> Hitung probabilitas -> Labeli.
5.  **Output:** JSON dikirim balik ke HP untuk ditampilkan.

```