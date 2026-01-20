# Panduan Implementasi Lengkap: Google Login (Flutter & Firebase)

Dokumen ini adalah panduan teknis langkah-demi-langkah mengimplementasikan fitur Google Sign-In pada aplikasi Flutter, mulai dari konfigurasi konsol hingga penulisan kode.

---

## BAGIAN 1: Konfigurasi Firebase (Dapur Belakang)

Sebelum menulis satu baris kode pun, kita harus "mendaftarkan" aplikasi kita ke Google.

### Langkah 1: Aktifkan Provider
1.  Buka **Firebase Console** -> Pilih Project Anda.
2.  Masuk ke menu **Authentication** -> Tab **Sign-in method**.
3.  Klik **Google** -> Geser tombol **Enable**.
4.  Masukkan nama aplikasi dan email support -> Simpan.

### Langkah 2: Mendapatkan SHA-1 Fingerprint (Krusial!)
Google butuh "Sidik Jari" laptop Anda agar yakin bahwa aplikasi yang mencoba login adalah asli buatan Anda.

**Cara Mendapatkan SHA-1 (Di Terminal):**
Masuk ke folder `android` di project Flutter Anda, lalu jalankan:

*   **Windows:**
    ```cmd
    gradlew signingReport
    ```
*   **Mac/Linux:**
    ```bash
    ./gradlew signingReport
    ```

Tunggu proses selesai. Cari tulisan:
```text
Task :app:signingReport
Variant: debug
Config: debug
Store: /home/user/.android/debug.keystore
Alias: AndroidDebugKey
SHA1: 7E:26:92:EF:82:DE:61:58:7B:1A:1A:B5:70:05:C0:74:19:2E:B1:BF
```
**Copy kode SHA1 tersebut.**

*(Note: Kode di atas adalah SHA-1 asli dari laptop Anda yang baru saja kita cek).*

### Langkah 3: Daftarkan SHA-1 ke Firebase
1.  Di Firebase Console, klik icon **Gear (Settings)** -> **Project settings**.
2.  Scroll ke bawah ke bagian **Your apps**.
3.  Pilih aplikasi Android Anda (icon robot).
4.  Klik **Add fingerprint** -> Paste kode SHA-1 tadi.
5.  Simpan.
6.  **Download ulang `google-services.json`** dan timpa file lama di folder `android/app/`.

---

## BAGIAN 2: Implementasi Kode Flutter (Coding)

### Langkah 1: Tambah Package
Buka `pubspec.yaml` dan tambahkan:
```yaml
dependencies:
  firebase_auth: ^latest_version
  google_sign_in: ^latest_version
```

### Langkah 2: Kode Logika Login (`auth_service.dart`)

Ini adalah fungsi ajaib yang menangani semuanya.

```dart
import 'package:firebase_auth/firebase_auth.dart';
import 'package:google_sign_in/google_sign_in.dart';
import 'package:cloud_firestore/cloud_firestore.dart';

class AuthService {
  final FirebaseAuth _auth = FirebaseAuth.instance;
  final GoogleSignIn _googleSignIn = GoogleSignIn();
  final FirebaseFirestore _firestore = FirebaseFirestore.instance;

  // Fungsi Utama
  Future<User?> signInWithGoogle() async {
    try {
      // 1. MEMBUKA POPUP GOOGLE
      // Meminta user memilih akun Google di HP mereka
      final GoogleSignInAccount? googleUser = await _googleSignIn.signIn();
      
      // Jika user menekan tombol 'Back' (Batal), stop proses
      if (googleUser == null) return null;

      // 2. MENGAMBIL TOKEN KEAMANAN
      // Minta "Surat Jalan" (Token) dari Google
      final GoogleSignInAuthentication googleAuth = await googleUser.authentication;

      // 3. MEMBUAT KREDENSIAL FIREBASE
      // Tukar token Google tadi menjadi tiket masuk Firebase
      final AuthCredential credential = GoogleAuthProvider.credential(
        accessToken: googleAuth.accessToken,
        idToken: googleAuth.idToken,
      );

      // 4. LOGIN KE FIREBASE
      // Proses login sesungguhnya terjadi di sini
      final UserCredential userCredential = 
          await _auth.signInWithCredential(credential);
      final User? user = userCredential.user;

      // 5. SIMPAN DATA KE DATABASE (Opsional tapi Penting)
      // Jika login sukses, kita simpan data user ke Firestore
      if (user != null) {
        await _saveUserToFirestore(user);
      }

      return user;
    } catch (e) {
      print("Error Login Google: $e");
      return null;
    }
  }

  // Helper: Simpan data user jika belum ada
  Future<void> _saveUserToFirestore(User user) async {
    final userRef = _firestore.collection('users').doc(user.uid);
    final docSnapshot = await userRef.get();

    // Hanya simpan jika ini user baru (belum punya data)
    if (!docSnapshot.exists) {
      await userRef.set({
        'uid': user.uid,
        'email': user.email,
        'name': user.displayName,
        'photo_url': user.photoURL,
        'role': 'customer', // Otomatis jadi customer
        'created_at': FieldValue.serverTimestamp(),
      });
    }
  }
}
```

### Langkah 3: Kode Tampilan UI (`login_screen.dart`)

Cara memanggil fungsi di atas dari tombol.

```dart
// Di dalam widget tombol (misal: GestureDetector atau ElevatedButton)
onTap: () async {
  // 1. Tampilkan Loading
  setState(() => _isLoading = true);

  // 2. Panggil Fungsi Login
  User? user = await AuthService().signInWithGoogle();

  // 3. Cek Hasil
  if (user != null) {
    // Login Sukses -> Pindah ke Home
    Navigator.pushReplacementNamed(context, '/home');
  } else {
    // Login Gagal / Batal -> Tampilkan Pesan
    ScaffoldMessenger.of(context).showSnackBar(
      SnackBar(content: Text("Login Dibatalkan")),
    );
  }
  
  // 4. Matikan Loading
  setState(() => _isLoading = false);
}
```

---

## BAGIAN 3: Ringkasan Alur Kerja (Untuk Dijelaskan)

Jika dosen bertanya: **"Bagaimana prosesnya dari awal sampai akhir?"**

Jawablah dengan alur ini:

1.  **User Trigger:** User klik tombol "Google".
2.  **Google Native UI:** Aplikasi memanggil native API Android untuk menampilkan dialog pilih akun.
3.  **Token Exchange:** Setelah user memilih akun, Google memberi **Access Token** & **ID Token**.
4.  **Firebase Handshake:** Aplikasi mengirim token tersebut ke Firebase Auth. Firebase memverifikasi ke Google: *"Apakah token ini valid?"*.
5.  **Session Created:** Jika valid, Firebase membuatkan sesi login.
6.  **Data Sync:** Aplikasi mengecek database, jika ini login pertama, data nama & email disimpan ke Firestore.

---

**Kunci Sukses:** Pastikan SHA-1 Fingerprint di Firebase Console sama persis dengan SHA-1 di laptop tempat Anda mem-build aplikasi (`debug.keystore`). Jika beda, Google Login akan gagal dengan pesan `ApiException: 10`.
