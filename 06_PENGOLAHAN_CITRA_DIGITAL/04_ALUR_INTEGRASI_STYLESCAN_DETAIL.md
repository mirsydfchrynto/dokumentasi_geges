# BEDAH KODE & ALUR INTEGRASI: STYLESCAN AI (COMPUTER VISION)
**Mata Kuliah:** Pengolahan Citra Digital
**Topik:** Face Shape Detection (YOLOv8)
**Status:** TERVERIFIKASI (Sesuai Codebase)

---

## 1. PENDAHULUAN

Fitur **StyleScan** adalah implementasi Computer Vision yang memungkinkan pengguna mendapatkan rekomendasi gaya rambut berdasarkan bentuk wajah mereka secara real-time.

---

## 2. IMPLEMENTASI FRONTEND (FLUTTER)

### 2.1. UI: StyleScanScreen
**Lokasi File:** `geges_smartbarber/lib/screens/customer/style_scan_screen.dart`

Layar ini menangani akses kamera dan pratinjau gambar.

```dart
// Import Service yang Benar
import 'package:geges_smartbarber/services/ai_service.dart';

class _StyleScanScreenState extends State<StyleScanScreen> {
  // Menggunakan AIService (Bukan StyleScanService)
  final AIService _service = AIService();
  File? _image;

  // 1. Fungsi Ambil Gambar (Camera/Gallery)
  Future<void> _pickImage(ImageSource source) async {
    final XFile? picked = await _picker.pickImage(
      source: source,
      maxWidth: 1024, // Resize di HP untuk hemat kuota
      imageQuality: 80,
    );
    if (picked != null) {
      setState(() => _image = File(picked.path));
    }
  }

  // 2. Fungsi Scan ke AI
  Future<void> _scan() async {
    setState(() => _loading = true);
    
    // Panggil Service
    final resp = await _service.scanImage(_image!);
    
    // Tampilkan Hasil JSON
    if (resp['success'] == true) {
      _buildResultCard(resp['data']); // Tampilkan bentuk wajah
    }
  }
}
```

### 2.2. Service Layer: AIService
**Lokasi File:** `geges_smartbarber/lib/services/ai_service.dart`

Service ini menangani pengiriman file biner (gambar) ke server Python.

```dart
import 'package:http_parser/http_parser.dart'; // Untuk MIME Type

class AIService {
  static const String styleScanUrl = 'https://mirsydfchyrnto-stylescan-api.hf.space/predict';

  Future<Map<String, dynamic>> scanImage(File image) async {
    // 1. Baca Byte File
    final imageBytes = await image.readAsBytes();
    
    // 2. Deteksi Ekstensi Manual (Robustness)
    // AI butuh tahu apakah ini JPG atau PNG
    String ext = image.path.split('.').last.toLowerCase();
    final mimeType = MediaType('image', ext == 'jpg' ? 'jpeg' : ext);

    // 3. Susun Multipart Request
    var request = http.MultipartRequest('POST', Uri.parse(styleScanUrl));
    
    // Attach file sebagai bytes dengan nama 'scan.jpg'
    request.files.add(http.MultipartFile.fromBytes(
      'file', // Field wajib API
      imageBytes,
      filename: 'scan.$ext',
      contentType: mimeType,
    ));

    // 4. Kirim & Decode Respon
    final streamedResponse = await request.send();
    final response = await http.Response.fromStream(streamedResponse);
    
    return jsonDecode(response.body);
  }
}
```

---

## 3. IMPLEMENTASI BACKEND (PYTHON YOLOv8)

**Lokasi Repo:** `@StyleScan-API`
**File:** `app.py`

Backend menggunakan model Deep Learning **YOLOv8** untuk deteksi objek.

### 3.1. Preprocessing Citra
Sebelum masuk ke neural network, gambar divalidasi dan dinormalisasi.

```python
async def validate_image(file: UploadFile) -> bytes:
    content = await file.read()
    
    # Validasi Header File (Magic Numbers) menggunakan Pillow
    # Memastikan file benar-benar gambar, bukan malware
    img = Image.open(io.BytesIO(content))
    img.verify() 
    
    return content
```

### 3.2. Inference (Deteksi Wajah)
Proses deteksi dijalankan di *Threadpool* agar tidak memblokir Main Thread (Asynchronous).

```python
@app.post("/predict")
async def predict_hairstyle(file: UploadFile):
    # Konversi ke RGB (Format standar Computer Vision)
    image = Image.open(io.BytesIO(image_bytes)).convert("RGB")
    
    # Jalankan YOLOv8
    # conf=0.05: Deteksi semua kandidat sekecil apapun
    results = await run_in_threadpool(ai_engine['yolo'], image, conf=0.05)
```

### 3.3. Post-Processing (Thresholding)
Hasil mentah dari YOLO difilter. Hanya prediksi dengan keyakinan tinggi yang diambil.

```python
    for box in r.boxes:
        conf = float(box.conf[0])
        
        # Logika Bisnis: Threshold 0.40
        # Jika model tidak yakin (< 40%), jangan tampilkan ke user
        if conf >= 0.40:
            high_candidates.append({
                "label": label, # Misal: "Oval"
                "confidence": conf
            })
```

---

## 4. KESIMPULAN ALUR

1.  **Kamera HP:** Mengambil foto resolusi tinggi.
2.  **Flutter (Preprocessing):** Resize gambar ke 1024px.
3.  **AIService:** Bungkus gambar dalam HTTP Multipart.
4.  **Backend Python:** Terima gambar -> Validasi -> YOLOv8 Inference.
5.  **Output:** Server mengembalikan JSON `{"label": "Oval", "confidence": 0.92}`.
6.  **Flutter UI:** Menampilkan label "Wajah Oval" dan menyarankan gaya rambut yang sesuai.