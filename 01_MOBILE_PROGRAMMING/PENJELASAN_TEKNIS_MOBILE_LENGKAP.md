# BUKU SAKU TEKNIS & ALUR LOGIKA GEGES SMART BARBER
**Dokumen Penjelasan untuk Tim Pengembang & Persiapan Sidang**
**Target:** Mobile Programming (Flutter)
**Tujuan:** Memahami "Jeroan" Aplikasi dari A-Z

---

## BAB 1: PONDASI APLIKASI (The Basics)

### 1.1. Dari mana aplikasi dimulai?
Setiap aplikasi Flutter dimulai dari file `lib/main.dart`.
*   **Apa yang terjadi di sini?**
    1.  **Inisialisasi Firebase:** Kita menghubungkan aplikasi ke otak utamanya (Firebase) agar bisa login dan tarik data.
    2.  **App Check:** Kita memasang "Satpam" (Firebase App Check) agar API kita tidak ditembak oleh bot/hacker.
    3.  **Localization:** Menyiapkan bahasa (Indonesia) agar format tanggal dan uang sesuai.
    4.  **Routing:** Menentukan peta jalan (jika user buka halaman `/login`, arahkan ke `LoginScreen`).

### 1.2. Struktur Folder (Kenapa dipisah-pisah?)
Kita tidak menumpuk kodingan di satu file. Kita menggunakan konsep **Separation of Concerns** (Pemisahan Tanggung Jawab).

*   `lib/screens/`: **Wajah Aplikasi**. Hanya berisi tampilan (UI), tombol, gambar. Tidak boleh ada logika bisnis berat di sini.
*   `lib/services/`: **Tukang Pukul/Kurir**. Bertugas mengambil data dari Firebase, mengirim data, atau menghitung rumus rumit. Contoh: `AuthService`, `BarbermanService`.
*   `lib/models/`: **Cetakan Data**. Memastikan data yang kita ambil punya bentuk yang pasti (misal: User pasti punya `uid`, `email`, `role`).
*   `lib/widgets/`: **Komponen Lego**. Potongan tampilan kecil yang dipakai berulang-ulang (contoh: `CustomButton`, `InputField`).

---

## BAB 2: BEDAH FITUR UTAMA (Core Logic)

Bagian ini adalah **kunci jawaban** jika dosen bertanya: *"Bagaimana alur logikanya?"*

### 2.1. Autentikasi (Login & Register)
**File Kunci:** `AuthService` & `LoginScreen`

1.  **User Input:** User mengetik email & password.
2.  **Validasi Awal:** Kode mengecek apakah email formatnya benar (`@gmail.com`) dan password tidak kosong.
3.  **Request ke Firebase:** `AuthService` mengirim kredensial ke Firebase Auth.
4.  **Role Checking (PENTING):**
    *   Setelah login berhasil, aplikasi **TIDAK LANGSUNG** masuk home.
    *   Aplikasi mengecek ke Firestore koleksi `users`: *"Orang ini role-nya apa? Customer, Admin, atau Mitra?"*
    *   Jika `role == 'admin'`, lempar ke Dashboard Admin.
    *   Jika `role == 'customer'`, lempar ke Home Customer.

### 2.2. Sistem Booking & Antrian (JANTUNG APLIKASI)
**File Kunci:** `QueueService.dart` (Ini adalah file paling cerdas di aplikasi).

Dosen sering tanya: *"Gimana cara kamu nentuin slot itu kosong atau nggak?"* atau *"Gimana kalau kapster libur?"*

**Jawabannya (Logika `isSlotAvailable`):**
1.  **Cek Hari Libur (Off-Day):**
    *   Sistem melihat data Barberman. Apakah hari ini dia set `isOff: true`?
    *   Sistem mengecek `specificOffDays` (tanggal merah spesifik).
    *   Sistem mengecek `weeklyOffDays` (misal: tiap Selasa libur).
    *   *Inovasi:* Pengecekan ini bersifat **Case-Insensitive** (Huruf besar/kecil tidak masalah) dan **Timezone Aware**.
    
2.  **Cek Slot Waktu:**
    *   Sistem mengambil semua antrian (`queues`) yang statusnya `waiting` atau `processing` pada tanggal tersebut.
    *   Sistem menghitung durasi layanan yang diminta user saat ini.
    *   Jika ada antrian lain yang jam-nya bentrok dengan estimasi durasi layanan baru, maka **SLOT DITUTUP**.

**Fitur "Fair Assignment" (Pembagian Adil):**
*   Saat user memilih "Pilih Kapster Acak" (Any Barber), sistem tidak asal pilih.
*   Sistem menghitung siapa kapster yang antriannya paling sedikit hari itu.
*   Ini memastikan tidak ada kapster yang overload sementara yang lain nganggur.

### 2.3. Manajemen Tenant & Barber (CRUD Enterprise)
**File Kunci:** `BarbermanService`, `BarberManagementScreen`

Dosen tanya: *"Kalau data dihapus, ilang beneran gak?"*

**Jawabannya (Soft Delete vs Hard Delete):**
*   **Soft Delete (Default):** Saat Admin menghapus kapster, data di database **TIDAK HILANG**. Kita hanya mengubah status `isDeleted = true`.
    *   *Kenapa?* Agar riwayat transaksi kapster tersebut di masa lalu tidak error/hilang. Data sejarah tetap aman.
*   **Hard Delete:** Hanya dilakukan di level Super Admin Web untuk pembersihan total (sesuai update terakhir).

### 2.4. Pembayaran (Payment)
**File Kunci:** `PaymentScreen`, `TransactionService`

1.  **Kalkulasi:** Total harga dihitung real-time dari server (bukan dari HP user, biar gak dicurangi).
2.  **Unique Code:** (Jika transfer manual) Sistem menambahkan 3 digit unik untuk verifikasi otomatis.
3.  **Bukti Bayar:** Gambar diupload ke Firestore (Base64/Blob) karena kita hemat kuota Storage (Project Requirement: No Firebase Storage).
4.  **Countdown:** Ada timer mundur. Jika waktu habis belum bayar -> Status transaksi jadi `cancelled` otomatis.

---

## BAB 3: TESTING (Poin Plus 20%)

Kenapa kita punya 180 Test?
1.  **Unit Test:** Menguji logika matematika (misal: hitung total harga, hitung jam selesai) tanpa menyalakan aplikasi. Cepat & Tepat.
2.  **Widget Test:** Menguji apakah tombol muncul? Apakah kalau diklik loading bar berputar? Memastikan UI tidak hancur.
3.  **Integration Test:** Simulasi robot. Robot login -> Robot pilih barber -> Robot booking. Memastikan alur dari awal sampai akhir jalan.

**Jika dosen tanya:** *"Apa buktinya aplikasi ini sudah diuji?"*
**Jawab:** "Kami memiliki coverage 180 skenario testing otomatis yang mencakup Unit, Widget, dan Integration Test. Semua fitur kritis sudah terverifikasi hijau (passed)."

---

## BAB 4: TIPS DEMO DI DEPAN DOSEN

1.  **Jangan Panik Kalau Loading:**
    *   Jelaskan: *"Ini sedang mengambil data real-time dari Cloud Firestore, Pak/Bu."*
2.  **Fokus ke Fitur AI/Cerdas:**
    *   Saat demo booking, tekankan: *"Sistem ini otomatis menolak jika Kapster sedang libur atau jamnya bentrok."*
3.  **Tunjukkan Validasi:**
    *   Coba input form kosong, tunjukkan pesan error merah. Dosen suka validasi.
4.  **Jelaskan Data:**
    *   Jangan bilang "Datanya masuk ke database". Bilang "Data tersimpan di NoSQL Database Firestore dengan struktur Collection dan Document yang teroptimasi."

---

## RINGKASAN ALUR CODING (BACA INI SAJA KALAU BURU-BURU)

1.  **Buka App** -> `main.dart` jalan.
2.  **User Login** -> `AuthService` cek Firebase -> Dapat Token.
3.  **Home** -> `BarbershopService` tarik daftar toko.
4.  **Pilih Toko** -> `BarbermanService` tarik daftar kapster di toko itu.
5.  **Booking** -> `QueueService` hitung slot & validasi tanggal.
6.  **Bayar** -> `TransactionService` catat transaksi -> Admin dapat notifikasi (Stream).
7.  **Selesai Cukur** -> Admin ubah status -> User dapat riwayat.

---
*Dokumen ini dibuat oleh Asisten AI Tim Geges Smart Barber untuk persiapan UAS.*
