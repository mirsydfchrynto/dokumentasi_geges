# BEDAH KODE & IMPLEMENTASI: PENGOLAHAN CITRA DIGITAL (PCD)
**Mata Kuliah:** Pengolahan Citra Digital (Soal No. 6) & Machine Learning (CV)
**Topik:** StyleScan AI (Face Shape Detection)
**Metode:** Deep Learning (YOLOv8) & Asynchronous Inference
**Kode Sumber:** `style_scan_screen.dart`, `ai_service.dart`, `app.py`

---

## BAB 1: ALUR IMPLEMENTASI (FRONTEND FLUTTER)

Fitur ini memungkinkan pengguna mengambil foto selfie untuk mendapatkan rekomendasi gaya rambut yang cocok berdasarkan bentuk wajah.

### 1.1. User Interface (Kamera & Preview)
**File:** `lib/screens/customer/style_scan_screen.dart`

Kami menggunakan library `image_picker` untuk mengakses kamera HP dengan konfigurasi resolusi yang dioptimalkan agar proses upload cepat.

```dart
// 1. Inisialisasi Service
final AIService _service = AIService(); // Menggunakan AIService, bukan StyleScanService

// 2. Fungsi Ambil Gambar
Future<void> _pickImage(ImageSource source) async {
  final XFile? picked = await _picker.pickImage(
    source: source,
    maxWidth: 1024, // Resize otomatis (Preprocessing Client-Side)
    imageQuality: 80, // Kompresi JPEG
  );
  
  if (picked != null) {
    // Simpan ke state dan mulai proses scan
    setState(() => _image = File(picked.path));
    _scan();
  }
}

// 3. Fungsi Eksekusi Scan
Future<void> _scan() async {
  setState(() => _loading = true); // Tampilkan spinner

  // Memanggil Service AI
  final resp = await _service.scanImage(_image!);
  
  // Menampilkan hasil jika sukses
  if (resp['success'] == true) {
    _showResult(resp['data']); // Tampilkan bentuk wajah (misal: "Oval")
  }
}
```

### 1.2. Logic Pengiriman Gambar (Service Layer)
**File:** `lib/services/ai_service.dart`

Fungsi ini mengubah file gambar menjadi *Multipart Request* (Stream Binary) agar bisa diterima oleh server Python.

```dart
class AIService {
  // Endpoint YOLOv8 di Hugging Face
  static const String styleScanUrl = 'https://mirsydfchyrnto-stylescan-api.hf.space/predict';

  Future<Map<String, dynamic>> scanImage(File image) async {
    // 1. Baca Byte Gambar
    final imageBytes = await image.readAsBytes();
    
    // 2. Deteksi Ekstensi (MIME Type)
    // Penting agar server tahu ini JPG/PNG
    String ext = image.path.split('.').last.toLowerCase();
    final mimeType = MediaType('image', ext == 'jpg' ? 'jpeg' : ext);

    // 3. Susun Request Multipart
    var request = http.MultipartRequest('POST', Uri.parse(styleScanUrl));
    
    request.files.add(http.MultipartFile.fromBytes(
      'file', // Field ini harus sama dengan 'file' di FastAPI
      imageBytes,
      filename: 'scan.$ext',
      contentType: mimeType,
    ));

    // 4. Kirim & Tunggu Jawaban
    final streamedResponse = await request.send();
    final response = await http.Response.fromStream(streamedResponse);

    return jsonDecode(response.body);
  }
}
```

---

## BAB 2: PENGOLAHAN DI BACKEND (COMPUTER VISION)

**File:** `StyleScan-API/app.py`

Backend ini tidak sekadar menerima gambar, tapi melakukan serangkaian proses PCD (Pengolahan Citra Digital) modern.

### 2.1. Validasi & Preprocessing (Server-Side)
Sebelum gambar diproses AI, gambar divalidasi integritasnya.

```python
async def validate_image(file: UploadFile) -> bytes:
    content = await file.read()
    
    # 1. Cek Ukuran File (Maksimal 5MB)
    if len(content) > MAX_FILE_SIZE:
        raise HTTPException(detail="File terlalu besar")
    
    # 2. Validasi Header & Struktur (Pillow Verify)
    # Mencegah file corrupt atau virus
    try:
        img = Image.open(io.BytesIO(content))
        img.verify() 
        return content
    except:
        raise HTTPException(detail="Bukan gambar valid")
```

### 2.2. Inference Engine (YOLOv8)
Kami menggunakan model **YOLO (You Only Look Once)** versi 8 yang sudah di-finetune untuk mendeteksi bentuk wajah.

```python
@app.post("/predict")
async def predict_hairstyle(file: UploadFile):
    # 1. Konversi ke RGB
    # OpenCV/YOLO butuh format warna standar (Red-Green-Blue)
    image = Image.open(io.BytesIO(image_bytes)).convert("RGB")
    
    # 2. Jalankan Model di Thread Terpisah
    # 'run_in_threadpool' agar server tidak nge-lag saat AI mikir
    results = await run_in_threadpool(
        ai_engine['yolo'], 
        image, 
        conf=0.05 # Threshold sensitivitas
    )
```

### 2.3. Post-Processing & Filtering
Hasil deteksi mentah (Raw Bounding Box) disaring berdasarkan tingkat keyakinan (Confidence Score).

```python
    high_candidates = []
    
    for r in results:
        for box in r.boxes:
            # Ambil Confidence Score (0.0 - 1.0)
            conf = float(box.conf[0])
            label = ai_engine['yolo'].names[int(box.cls[0])] # Label Kelas
            
            # Logika Bisnis: Hanya terima jika yakin > 40%
            if conf >= 0.40:
                high_candidates.append({
                    "label": label,
                    "confidence": conf,
                    "box": box.xyxy[0].tolist() # Koordinat Wajah
                })
```

---

## BAB 3: HASIL AKHIR (OUTPUT)

Server mengembalikan JSON yang berisi:
1.  **Label:** Bentuk wajah (misal: "Diamond", "Round").
2.  **Confidence:** Seberapa yakin AI (misal: 0.85 atau 85%).
3.  **Bounding Box:** Koordinat lokasi wajah di foto [x1, y1, x2, y2].

Data ini kemudian ditampilkan di layar HP user beserta rekomendasi potongan rambut yang cocok (misal: "Wajah Anda Oval, cocok dengan gaya Undercut").

---
*Dokumen ini disusun berdasarkan analisis kode sumber asli proyek Geges Smart Barber.*
