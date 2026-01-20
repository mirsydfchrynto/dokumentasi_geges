# BEDAH KODE & ALUR INTEGRASI: CHATBOT RAG (SISTEM CERDAS)
**Mata Kuliah:** Pemrograman Sistem Cerdas 1
**Topik:** Retrieval-Augmented Generation (RAG) dengan LLM
**Status:** TERVERIFIKASI (Sesuai Codebase)

---

## 1. PENDAHULUAN

Chatbot **GIA (Geges Intelligent Assistant)** dirancang untuk menjawab pertanyaan pelanggan menggunakan basis pengetahuan (Knowledge Base) internal dari dokumen PDF, bukan hanya mengandalkan data pelatihan bawaan LLM.

---

## 2. IMPLEMENTASI FRONTEND (FLUTTER)

### 2.1. UI: ChatAssistantScreen
**Lokasi File:** `geges_smartbarber/lib/screens/customer/tabs/chat_assistant_screen.dart`

Layar ini menggunakan `AutomaticKeepAliveClientMixin` agar riwayat chat tidak hilang saat pengguna berpindah tab lain.

```dart
class _ChatAssistantScreenState extends State<ChatAssistantScreen> {
  // Service Chatbot khusus
  late final ChatbotService _chatbotService = ChatbotService();
  final List<ChatMessage> _messages = [];

  // Fungsi Kirim Pesan
  Future<void> _handleGiaLogic({required String userText}) async {
    // 1. Tampilkan Indikator Mengetik
    setState(() {
      _messages.add(ChatMessage(text: "GIA sedang mengetik...", isUser: false));
    });

    try {
      // 2. Panggil API Chatbot
      final response = await _chatbotService.askQuestion(userText);
      
      // 3. Tampilkan Jawaban
      if (mounted) {
        _addGiaMessage(response.answer);
      }
    } catch (e) {
      _addGiaMessage("Maaf, GIA sedang gangguan.");
    }
  }
}
```

### 2.2. Service Layer: ChatbotService
**Lokasi File:** `geges_smartbarber/lib/services/chatbot_service.dart`

Service ini sangat sederhana, fokus pada pengiriman payload JSON ke endpoint.

```dart
class ChatbotService {
  static const String _baseUrl = 'https://mirsydfchyrnto-chatbot-api-demo.hf.space/chat';

  Future<ChatbotResponse> askQuestion(String question) async {
    // Kirim POST Request
    final response = await http.post(
      Uri.parse(_baseUrl),
      headers: {
        'Content-Type': 'application/json',
        'Accept': 'application/json',
      },
      body: jsonEncode({
        'question': question, // Sesuai schema Pydantic Backend
      }),
    );

    if (response.statusCode == 200) {
      // Parse JSON menjadi Objek Dart
      return ChatbotResponse.fromJson(jsonDecode(response.body));
    } else {
      throw Exception('Gagal menghubungi otak AI');
    }
  }
}
```

---

## 3. IMPLEMENTASI BACKEND (PYTHON RAG ENGINE)

**Lokasi Repo:** `@chatbot-api-demo`
**File:** `app.py`

Backend ini adalah "Otak" utama yang menjalankan logika RAG (Search + Generate).

### 3.1. Inisialisasi (Loading Model)
Saat server nyala, model dimuat ke RAM.
```python
@asynccontextmanager
async def lifespan(app: FastAPI):
    # Load Model Embedding & LLM di background
    await asyncio.to_thread(ai_engine.load_resources)
    yield
```

### 3.2. Tahap 1: Retrieval (Pencarian Vektor)
Mencari dokumen yang relevan di database **FAISS**.
```python
def retrieve_context(self, query: str):
    # Ubah pertanyaan user jadi angka (Embedding)
    q_emb = self.embedder.encode([query], convert_to_numpy=True)
    
    # Cari di Index FAISS
    scores, ids = self.index.search(q_emb, k=3)
    
    # Ambil teks aslinya
    results = []
    for i in ids[0]:
        results.append(self.chunks[i])
    return results
```

### 3.3. Tahap 2: Generation (LLM Menjawab)
Menggabungkan temuan dokumen dengan pertanyaan user menjadi Prompt.
```python
# Jika ada dokumen relevan
if relevant_docs:
    context_str = "\n".join([d['text'] for d in relevant_docs])
    
    # Prompt Engineering: Paksa AI baca data
    sys_prompt = "Jawab pertanyaan HANYA berdasarkan DATA PENDUKUNG di bawah ini."
    usr_prompt = f"DATA PENDUKUNG:\n{context_str}\n\nPERTANYAAN: {req.question}"
    
    # Kirim ke Qwen2.5 LLM
    answer = await asyncio.to_thread(ai_engine.generate_response, sys_prompt, usr_prompt)
```

---

## 4. KESIMPULAN ALUR

1.  **Flutter UI:** User mengetik "Apa obat ketombe?".
2.  **ChatbotService:** Mengirim JSON `{"question": "Apa obat ketombe?"}`.
3.  **Backend (Retrieval):** FAISS menemukan paragraf tentang "Ketombe disebabkan jamur...".
4.  **Backend (Generation):** LLM merangkai kalimat: "Berdasarkan dokumen, ketombe disebabkan jamur...".
5.  **Output:** Teks jawaban muncul di layar HP user.

```
