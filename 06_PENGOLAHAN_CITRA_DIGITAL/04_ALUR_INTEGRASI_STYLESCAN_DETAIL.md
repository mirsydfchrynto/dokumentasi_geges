# BEDAH KODE & ALUR INTEGRASI: STYLESCAN AI (COMPUTER VISION)
**Dokumen Teknis Detail untuk Mata Kuliah Pengolahan Citra Digital & Machine Learning**
**Topik:** Implementasi Object Detection (YOLOv8) via REST API

---

## BAB 1: FRONTEND (FLUTTER) - KAMERA & UPLOAD

Fitur ini memungkinkan user mengambil selfie dan mengirimkannya ke server untuk dianalisis bentuk wajahnya.

### 1.1. User Interface (StyleScanScreen.dart)
Menggunakan library `image_picker` untuk akses kamera.

```dart
// Lokasi: lib/screens/style_scan_screen.dart
import 'package:image_picker/image_picker.dart';

File? _selectedImage;

// 1. Fungsi Buka Kamera
Future<void> _pickImage() async {
  final picker = ImagePicker();
  // Mengambil gambar dari kamera, user juga bisa pilih galeri
  final pickedFile = await picker.pickImage(
    source: ImageSource.camera, 
    maxWidth: 800, // Resize awal di HP biar upload cepat
    imageQuality: 85
  );

  if (pickedFile != null) {
    setState(() {
      _selectedImage = File(pickedFile.path);
    });
    // Otomatis upload setelah foto diambil
    _uploadAndAnalyze();
  }
}

// 2. Fungsi Upload ke Server
Future<void> _uploadAndAnalyze() async {
  if (_selectedImage == null) return;

  setState(() => isLoading = true);

  try {
    // Panggil Service Scan
    final result = await ScanService.analyzeFace(_selectedImage!);
    
    // Tampilkan Hasil (Bentuk Wajah & Rekomendasi)
    _showResultDialog(result); 
  } catch (e) {
    _showError(e.toString());
  } finally {
    setState(() => isLoading = false);
  }
}
```

### 1.2. Service Logic (ScanService.dart)
Mengirim file gambar (Binary) menggunakan `MultipartRequest` (bukan JSON biasa).

```dart
// Lokasi: lib/services/scan_service.dart
import 'package:http/http.dart' as http;

class ScanService {
  // Endpoint API StyleScan (Sesuai referensi @StyleScan-API)
  static const String _url = "https://mirsydfchyrnto-stylescan-api.hf.space/predict";

  static Future<ScanResult> analyzeFace(File imageFile) async {
    // 1. Setup Request Multipart
    var request = http.MultipartRequest('POST', Uri.parse(_url));
    
    // 2. Attach File
    // 'file' adalah nama field yang diminta oleh FastAPI (UploadFile = File(...))
    request.files.add(await http.MultipartFile.fromPath(
      'file', 
      imageFile.path
    ));

    // 3. Kirim & Tunggu Stream
    var streamedResponse = await request.send();
    var response = await http.Response.fromStream(streamedResponse);

    if (response.statusCode == 200) {
      final json = jsonDecode(response.body);
      return ScanResult.fromJson(json); // Mapping ke Model Dart
    } else {
      throw Exception("Gagal Analisis Wajah: ${response.statusCode}");
    }
  }
}
```

---

## BAB 2: BACKEND (PYTHON FASTAPI) - COMPUTER VISION ENGINE

Server `@StyleScan-API/app.py` menerima file gambar mentah. Di sinilah **Pengolahan Citra Digital (PCD)** terjadi.

### 2.1. Validasi & Preprocessing (Keamanan & PCD)
Server tidak langsung percaya file yang dikirim. Ada validasi ketat.

```python
# File: app.py

async def validate_image(file: UploadFile) -> bytes:
    # Baca byte file
    content = await file.read()
    
    # Cek Ukuran (Maksimal 5MB) agar server tidak memory overflow
    if len(content) > MAX_FILE_SIZE:
        raise HTTPException(status_code=413, detail="File terlalu besar")
    
    try:
        # Validasi Struktur Gambar pakai Pillow (PIL)
        # Ini memastikan file benar-benar gambar, bukan script virus .exe yang di-rename .jpg
        img = Image.open(io.BytesIO(content))
        img.verify() 
        return content
    except:
        raise HTTPException(status_code=400, detail="File corrupt")
```

### 2.2. Inference (Deteksi Cerdas dengan YOLOv8)
Setelah gambar valid, gambar dimasukkan ke Model AI.

```python
# Endpoint /predict

@app.post("/predict")
async def predict_hairstyle(file: UploadFile = File(...)):
    
    # 1. Konversi Byte ke Gambar RGB (Penting untuk Konsistensi Warna)
    image_bytes = await validate_image(file)
    image = Image.open(io.BytesIO(image_bytes)).convert("RGB")
    
    # 2. Jalankan Inferensi (Deteksi)
    # run_in_threadpool digunakan karena YOLO adalah operasi CPU-bound yang berat
    # conf=0.05 artinya kita minta model mendeteksi apapun sekecil apapun kemungkinannya
    results = await run_in_threadpool(
        ai_engine['yolo'], 
        image, 
        conf=0.05 
    )
    
    # 3. Post-Processing (Filter Hasil)
    high_candidates = []
    
    for r in results:
        for box in r.boxes:
            conf = float(box.conf[0])
            
            # Label bentuk wajah (Misal: 'Oval', 'Square')
            label = ai_engine['yolo'].names[int(box.cls[0])]
            
            # Thresholding Logic (Logika Bisnis)
            # Hanya simpan jika keyakinan model >= 40% (CONFIDENCE_HIGH)
            if conf >= 0.40:
                high_candidates.append({
                    "label": label,
                    "confidence": round(conf, 2),
                    "box": box.xyxy[0].tolist() # Koordinat kotak wajah
                })
```

### 2.3. Logika Keputusan (Decision Making)
Server menentukan apakah hasil scan layak dikirim balik atau minta foto ulang.

```python
    # Jika ada hasil High Confidence -> Sukses
    if high_candidates:
        high_candidates.sort(key=lambda x: x['confidence'], reverse=True)
        return ApiResponse(
            status="success",
            message="Wajah terdeteksi jelas.",
            data=DataPayload(best_match=high_candidates[0])
        )
    
    # Jika tidak ada -> Warning
    else:
        return ApiResponse(
            status="empty",
            message="Wajah tidak terdeteksi. Pastikan pencahayaan cukup.",
            data=None
        )
```

---

## KESIMPULAN ALUR (SUMMARY)
1.  **Flutter (ImagePicker)** ambil foto -> Resize ke 800px.
2.  **ScanService** bungkus foto jadi `Multipart/Form-Data`.
3.  **FastAPI** terima -> Validasi Header & Byte (Pillow Verify).
4.  **YOLOv8** melakukan scanning (Inference) di Threadpool.
5.  **Logic** memfilter hasil berdasarkan *Confidence Score*.
6.  **JSON** dikirim balik berisi label bentuk wajah ("Oval").
