# Bukti Pemenuhan Rubrik: Implementasi Mobile Testing (Flutter)

Dokumen ini berisi panduan jawaban dan bukti teknis untuk menjawab poin penilaian: **"Mahasiswa mampu menyusun dan mengimplementasikan mobile testing (Unit, Widget, Integration)."**

---

## 1. UNIT TESTING (Pengujian Logika Bisnis)

**Permintaan Rubrik:**
> *"Memuat kelengkapan testcase fungsi logis, keterbacaan struktur, implementasi `test()`, deskripsi detail hasil uji."*

### 🗣️ Jawaban Anda ke Dosen:
"Untuk Unit Testing, saya fokus menguji **Otak Aplikasi (Logic)** tanpa melibatkan tampilan (UI). Saya memastikan algoritma perhitungan waktu dan antrean berjalan 100% akurat sebelum ditampilkan ke pengguna."

### 📂 Bukti File & Kode:
*   **File Utama:** `test/unit/booking/queue_service_test.dart`
*   **Apa yang diuji:** Fungsi `isBookingLeadTimeSufficient` (Validasi waktu booking).

**Contoh Kode (Tunjukkan ini):**
```dart
// Menggunakan fungsi standar 'test()' dari Flutter
test('Booking harus ditolak jika kurang dari 30 menit dari sekarang', () {
  // 1. ARRANGE (Siapkan Waktu)
  final now = DateTime.now();
  final bookingTime = now.add(const Duration(minutes: 10)); // Cuma beda 10 menit

  // 2. ACT (Panggil Fungsi Logika)
  final result = QueueService.isBookingLeadTimeSufficient(bookingTime);

  // 3. ASSERT (Pastikan Hasilnya False)
  expect(result, false); 
});
```
**Poin Plus:** Jelaskan bahwa test ini menjaga agar pelanggan tidak bisa booking dadakan yang tidak masuk akal.

---

## 2. WIDGET TESTING (Pengujian Komponen UI)

**Permintaan Rubrik:**
> *"Pengujian widget seperti button, input field, navigasi, perubahan UI, penggunaan `WidgetTester` secara efektif."*

### 🗣️ Jawaban Anda ke Dosen:
"Di Widget Testing, saya menggunakan robot `WidgetTester` untuk mensimulasikan interaksi manusia. Saya memverifikasi bahwa **Input Field** bisa diketik, **Tombol** bisa ditekan, dan **Navigasi** halaman berpindah sesuai respon sistem."

### 📂 Bukti File & Kode:
*   **File Utama:** `test/widget/auth/login_widget_test.dart`
*   **Apa yang diuji:** Form Login, Input Email/Pass, Tombol Masuk.

**Contoh Kode (Tunjukkan ini):**
```dart
testWidgets('Flow Login UI', (WidgetTester tester) async {
  // 1. Render Halaman Login
  await tester.pumpWidget(wrapWithLocalization(LoginScreen()));

  // 2. Cari Widget (Input Field & Button)
  final emailField = find.byKey(Key('email_field'));
  final btnMasuk = find.text('Masuk');

  // 3. Simulasi Ketik & Klik (WidgetTester)
  await tester.enterText(emailField, 'user@test.com'); // Robot mengetik
  await tester.tap(btnMasuk); // Robot klik tombol
  await tester.pumpAndSettle(); // Robot menunggu animasi selesai

  // 4. Validasi Perubahan UI (Navigasi Berhasil)
  expect(find.text('Masuk'), findsNothing); // Tombol login hilang = Pindah halaman
});
```
**Poin Plus:** Jelaskan penggunaan `pumpAndSettle()` untuk menangani animasi UI secara otomatis.

---

## 3. INTEGRATION TESTING (Pengujian Alur Menyeluruh)

**Permintaan Rubrik:**
> *"Skenario uji alur kerja pengguna, interaksi antar widget, API call/penyimpanan data, hasil integrasi antar komponen."*

### 🗣️ Jawaban Anda ke Dosen:
"Untuk Integration Testing, saya menguji **End-to-End User Journey**. Saya menggabungkan modul Booking, Payment, dan Admin Panel untuk memastikan data mengalir dengan benar dari satu fitur ke fitur lain tanpa terputus."

### 📂 Bukti File & Kode:
*   **File Utama:** `test/integration/booking_payment_integration_test.dart`
*   **Skenario:** User Booking -> Upload Bukti -> Admin Verifikasi -> Status Berubah.

**Contoh Kode (Tunjukkan ini):**
```dart
test('Siklus Penuh: Booking sampai Selesai Layanan', () async {
  // STEP 1: User melakukan Upload Bukti Pembayaran
  await paymentService.submitPaymentProof(bookingId: '123', url: 'bukti.jpg');
  
  // STEP 2: Verifikasi Integrasi Data (Cek di sisi Admin)
  // Admin harus melihat status 'awaiting_approval'
  var queue = await queueService.getQueue('123');
  expect(queue.status, 'awaiting_payment_verification');

  // STEP 3: Admin Menyetujui (Interaksi antar komponen)
  await adminService.verifyPayment('123');

  // STEP 4: Validasi Akhir (Data tersimpan & Status update)
  queue = await queueService.getQueue('123');
  expect(queue.status, 'booked'); // Status resmi berubah jadi Booked
});
```
**Poin Plus:** Tekankan bahwa test ini membuktikan **Konsistensi Data** antara aplikasi Customer dan Dashboard Admin.

---

## Ringkasan Total Coverage

Jika dosen bertanya: *"Seberapa yakin kamu dengan kualitas aplikasi ini?"*

Jawab:
*"Sangat yakin, Pak/Bu. Aplikasi ini dilindungi oleh **187 Automated Tests** yang mencakup:*
1.  *Logika perhitungan (Unit)*
2.  *Tampilan antarmuka (Widget)*
3.  *Alur proses bisnis (Integration)*

*Semuanya berjalan 'Pass' (Sukses) dalam pengujian terakhir."*
