# BEDAH KODE & ALUR INTEGRASI: CHATBOT AI (RAG)
**Dokumen Teknis Detail untuk Mata Kuliah Pemrograman Sistem Cerdas 1**
**Topik:** Implementasi RAG (Retrieval-Augmented Generation) dari Hulu ke Hilir

---

## BAB 1: FRONTEND (FLUTTER) - SISI PENGGUNA

Pada sisi aplikasi mobile, fokus utama adalah menangkap input pengguna dan menampilkan respon *streaming* atau *awaiting* dari server.

### 1.1. User Interface (ChatScreen.dart)
Di sini kita memiliki TextField dan ListView. Saat tombol kirim ditekan, logika berikut berjalan:

```dart
// Lokasi: lib/screens/chat_screen.dart

// 1. Controller untuk menangkap teks input
final TextEditingController _controller = TextEditingController();

// 2. Fungsi saat tombol kirim (Arrow Icon) ditekan
void _sendMessage() async {
  if (_controller.text.isEmpty) return;

  final String userQuestion = _controller.text;
  
  // Update UI: Tampilkan chat user & Loading Indicator
  setState(() {
    messages.add(MessageBubble(text: userQuestion, isUser: true));
    isTyping = true; // Memunculkan animasi '...'
  });

  _controller.clear();

  try {
    // MEMANGGIL SERVICE (Jembatan ke Backend)
    // Kita mengirim pertanyaan ke class logic terpisah biar kode rapi
    final response = await ChatService.sendMessageToAI(userQuestion);

    setState(() {
      isTyping = false; // Matikan loading
      // Tampilkan balasan dari AI
      messages.add(MessageBubble(
        text: response.answer, 
        isUser: false,
        source: response.source // Menampilkan referensi jurnal jika ada
      ));
    });
  } catch (e) {
    // Error Handling jika server down
    setState(() => isTyping = false);
    ScaffoldMessenger.of(context).showSnackBar(SnackBar(content: Text("Gagal terhubung ke AI")));
  }
}
```

### 1.2. Service Logic (ChatService.dart)
Ini adalah "Kurir" yang mengantar data dari HP ke Server Hugging Face.

```dart
// Lokasi: lib/services/chat_service.dart
import 'dart:convert';
import 'package:http/http.dart' as http;

class ChatService {
  // Endpoint API yang sudah dideploy (Sesuai referensi @chatbot-api-demo)
  static const String _baseUrl = "https://mirsydfchyrnto-chatbot-api-demo.hf.space/chat";

  static Future<ChatResponse> sendMessageToAI(String question) async {
    try {
      // 1. Persiapan Payload JSON
      final Map<String, dynamic> body = {
        "question": question, // Key harus sama dengan 'ChatRequest' di Python
      };

      // 2. HTTP POST Request
      final http.Response response = await http.post(
        Uri.parse(_baseUrl),
        headers: {
          "Content-Type": "application/json",
          "Accept": "application/json",
        },
        body: jsonEncode(body),
      );

      // 3. Validasi Respon
      if (response.statusCode == 200) {
        // Parsing JSON balasan dari server
        final data = jsonDecode(response.body);
        return ChatResponse.fromJson(data);
      } else {
        throw Exception("Server Error: ${response.statusCode}");
      }
    } catch (e) {
      throw Exception("Connection Failed: $e");
    }
  }
}
```

---

## BAB 2: BACKEND (PYTHON FASTAPI) - OTAK KECERDASAN

Request dari Flutter diterima oleh server `@chatbot-api-demo/app.py`. Berikut adalah detail alur pemrosesannya.

### 2.1. Inisialisasi Engine (Startup Event)
Sebelum bisa menjawab, server memuat "Otak" dan "Ingatan" ke RAM.

```python
# File: app.py

@asynccontextmanager
async def lifespan(app: FastAPI):
    # Dijalankan di background thread agar tidak memblokir server
    # Fungsi ini memuat Model Qwen dan Index FAISS
    await asyncio.to_thread(ai_engine.load_resources)
    yield
```

### 2.2. Validasi Input (Pydantic)
Data JSON `{"question": "..."}` dari Flutter divalidasi formatnya.

```python
class ChatRequest(BaseModel):
    # Memastikan input string minimal 1 karakter, maksimal 1000
    question: str = Field(..., min_length=1, max_length=1000)
```

### 2.3. Core Logic: Retrieval (Pencarian Data)
Ini adalah langkah **RAG (Retrieval)**. AI tidak langsung menjawab, tapi mencari contekan dulu.

```python
# Class AIEngine method retrieve_context

def retrieve_context(self, query: str) -> List[Dict]:
    # 1. Encoding: Pertanyaan user diubah jadi angka (Vektor)
    # Menggunakan model 'all-MiniLM-L6-v2'
    q_emb = self.embedder.encode([query], convert_to_numpy=True)
    
    # 2. Searching: Mencari kemiripan di database FAISS
    # k=3 artinya ambil 3 potongan teks paling mirip
    scores, ids = self.index.search(q_emb, k=config.TOP_K_RETRIEVAL)
    
    results = []
    for score, idx in zip(scores[0], ids[0]):
        # Filter: Hanya ambil jika kemiripan > 0.26 (Threshold)
        # Agar AI tidak menjawab pakai data yang tidak nyambung
        if score >= config.SIMILARITY_THRESHOLD:
            results.append(self.chunks[idx])
            
    return results
```

### 2.4. Core Logic: Generation (Penyusunan Jawaban)
Setelah dapat data jurnal, AI menyusun jawaban bahasa manusia.

```python
# Endpoint /chat

# 1. Tentukan Mode: Apakah perlu baca jurnal atau cuma sapaan?
if len(relevant_docs) > 0:
    mode = "RAG_STRICT"
    # Gabungkan teks jurnal jadi satu string konteks
    context_str = "\n".join([d['text'] for d in relevant_docs])
    
    # Prompt Engineering: Instruksi tegas ke AI
    sys_prompt = "Jawab pertanyaan HANYA berdasarkan DATA PENDUKUNG..."
    usr_prompt = f"DATA PENDUKUNG:\n{context_str}\n\nPERTANYAAN: {req.question}"
else:
    mode = "GENERAL_CHAT"
    sys_prompt = "Anda adalah Asisten Resepsionis yang ramah..."
    usr_prompt = req.question

# 2. Generate Jawaban (LLM Inference)
# Dijalankan async agar server bisa handle banyak user sekaligus
answer = await asyncio.to_thread(
    ai_engine.generate_response, 
    sys_prompt, 
    usr_prompt
)
```

### 2.5. Response Structure
Server mengirim balik JSON yang rapi ke Flutter:

```python
return ChatResponse(
    answer=answer,          # Teks jawaban AI
    detection_mode=mode,    # Info apakah pakai jurnal/tidak
    confidence="High",      
    sources=sources_fmt,    # Daftar judul PDF yang dipakai referensi
    process_time=duration   # Waktu proses (detik)
)
```

---

## KESIMPULAN ALUR (SUMMARY)
1.  **User Ketik** di Flutter -> **ChatService** Kirim JSON.
2.  **FastAPI** Terima -> **Pydantic** Validasi.
3.  **SentenceTransformer** ubah teks jadi Vektor.
4.  **FAISS** cari potongan PDF yang relevan di memori.
5.  **Qwen 2.5 LLM** membaca potongan PDF + Pertanyaan User.
6.  **LLM** menulis jawaban -> Dikirim balik ke Flutter.

```