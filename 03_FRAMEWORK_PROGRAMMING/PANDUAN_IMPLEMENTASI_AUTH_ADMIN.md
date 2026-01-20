# Panduan Implementasi: Authentication Admin (Web Portal)

Dokumen ini menjelaskan cara kerja sistem login pada Web Super Admin Geges Smart Barber. Sistem ini dirancang dengan **Keamanan Lapis Ganda (Dual-Layer Security)**.

---

## BAGIAN 1: Konsep Keamanan Lapis Ganda

Kita tidak hanya mengandalkan "Email & Password Benar", tapi juga "Siapa Kamu?".

1.  **Layer 1 (Identitas):** Apakah email dan password ini terdaftar di Firebase? (Dijawab oleh Firebase Auth).
2.  **Layer 2 (Otorisasi):** Apakah pemilik email ini punya jabatan 'Super Admin'? (Dijawab oleh Firestore Database).

*Jika Layer 1 lolos tapi Layer 2 gagal, user tetap ditendang keluar.*

---

## BAGIAN 2: Konfigurasi Database (Persiapan)

Sebelum admin bisa login, kita harus "menobatkan" satu user sebagai Super Admin di database.

**Struktur Data di Firestore:**
Koleksi: `users`
Dokumen ID: `(UID dari Firebase Auth)`

Isi Field Dokumen:
```json
{
  "name": "Irsyad Admin",
  "email": "admin@geges.com",
  "role": "super_admin"  // <--- KUNCI UTAMA
}
```
*Catatan: Field `role` ini yang akan menjadi kunci pemeriksaan.*

---

## BAGIAN 3: Bedah Kode Implementasi (React)

### 1. Logika Halaman Login (`LoginPage.tsx`)

Ini adalah kode yang berjalan saat tombol "Masuk Portal" ditekan.

```typescript
// src/pages/LoginPage.tsx

const onSubmit = async (data) => {
    try {
      // LANGKAH 1: Tanya Firebase Auth (Layer 1)
      const userCredential = await auth.signInWithEmailAndPassword(data.email, data.password);
      const user = userCredential.user;

      // LANGKAH 2: Cek Hardcoded (Whitelist Email)
      // Hanya email tertentu yang boleh lewat tahap ini
      if (user.email !== 'admin@geges.com') {
        await auth.signOut(); // Tendang
        throw new Error("Akses Ditolak: Email tidak terdaftar sebagai admin.");
      }

      // LANGKAH 3: Tanya Database (Layer 2)
      // Ambil dokumen profil user berdasarkan UID
      const userDocRef = doc(db, 'users', user.uid);
      const userDocSnap = await getDoc(userDocRef);

      // LANGKAH 4: Validasi Role
      const userData = userDocSnap.data();
      if (userData.role !== 'super_admin') {
        await auth.signOut(); // Tendang lagi
        throw new Error("Akses Ditolak: Anda bukan Super Admin!");
      }

      // LANGKAH 5: Login Sukses
      // Simpan data ke Redux dan masuk dashboard
      dispatch(setAuthUser({ user: userData, uid: user.uid }));
      navigate('/'); 

    } catch (error) {
      toast.error(error.message); // Tampilkan pesan merah
    }
};
```

### 2. Komponen Penjaga Pintu (`PrivateRoute`)

Kita tidak hanya menjaga pintu depan (Login), tapi juga setiap ruangan (Halaman Dashboard, Inbox, dll). Kita bungkus halaman-halaman rahasia dengan komponen `PrivateRoute`.

**Lokasi:** `src/App.tsx`

```typescript
const PrivateRoute = ({ children }) => {
  // Ambil status login dari Global State (Redux)
  const { isAuthenticated, loading } = useSelector((state) => state.auth);

  if (loading) return <LoadingSpinner />;

  // LOGIKA PENJAGAAN:
  // Jika sudah login --> Tampilkan Halaman (children)
  // Jika belum login --> Lempar balik ke /login
  return isAuthenticated ? <>{children}</> : <Navigate to="/login" />;
};
```

**Cara Pakai:**
```typescript
<Route 
  path="/dashboard" 
  element={
    <PrivateRoute>
      <DashboardPage />  <-- Halaman ini aman
    </PrivateRoute>
  } 
/>
```

---

## BAGIAN 4: Alur Kerja (Untuk Presentasi)

Jika dosen bertanya: **"Coba jelaskan alur login admin-nya!"**

Jawablah:

1.  **Input:** Admin memasukkan email `admin@geges.com` dan password.
2.  **Autentikasi:** Sistem mengirim data ke server Firebase. Jika salah, langsung muncul error "Password Salah".
3.  **Verifikasi Email:** Jika password benar, sistem mengecek di kode: *"Apakah emailnya admin@geges.com?"*.
4.  **Verifikasi Database:** Sistem mengambil data profil user dari Firestore dan melihat kolom `role`.
5.  **Keputusan Akhir:**
    *   Jika role == `super_admin`: **Masuk Dashboard**.
    *   Jika role == `customer`: **Logout Otomatis & Tampilkan Error**.

---

## Kesimpulan

Sistem autentikasi ini sangat aman karena menggabungkan keamanan standar industri (Firebase Auth) dengan validasi logika bisnis spesifik (Role-based Access Control). Tidak ada cara bagi user biasa untuk masuk ke dashboard admin meskipun mereka tahu passwordnya, karena `role` mereka di database berbeda.
