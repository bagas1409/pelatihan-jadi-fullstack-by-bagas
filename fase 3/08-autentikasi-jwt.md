# Fase 3 — Materi 8: Autentikasi — JWT, Access Token vs Refresh Token (Konsep)

> **Studi Kasus Utama:** Aplikasi kampus yang mengharuskan login sebelum melihat jadwal dan nilai — membedakan autentikasi vs otorisasi, alur token JWT (`header.payload.signature`), *access token* vs *refresh token*, dan keamanan penyimpanan token.

---

## 1. Gambaran Besar

Ingat sifat **stateless** REST API dari Materi 1: server tidak mengingat siapa yang baru saja login 2 menit lalu! Lalu bagaimana caranya agar mahasiswa bisa login sekali saja, lalu bebas membuka halaman Jadwal Kuliah, Nilai UTS, dan Profil tanpa harus mengetik username & password di setiap halaman?

Jawabannya adalah **Token**—khususnya **JWT (*JSON Web Token*)**. Setelah login berhasil, server memberimu "kartu akses digital" bertanda tangan yang otomatis kamu bawa di setiap request berikutnya. Memahami konsep JWT, *access token* vs *refresh token*, dan tempat menyimpannya adalah kunci utama agar kamu siap membangun fitur login di React nanti!

---

## 2. Analogi Dunia Nyata

Bayangkan sistem **gelang tiket masuk sebuah acara kampus**:

| Bagian di Acara Kampus (Analogi) | Istilah Teknis Aslinya | Penjelasan |
| --- | --- | --- |
| **Menunjukkan KTM + Password di loket awal** | **Autentikasi (*Authentication*)** | Membuktikan **siapa kamu** (gagal = `401`). |
| **Satpam mengecek warna gelang (Panitia vs Peserta)** | **Otorisasi (*Authorization*)** | Mengecek **kamu boleh masuk ruang mana** (gagal = `403`). |
| **Gelang kertas harian (berlaku 15 menit/1 sesi)** | **Access Token (JWT)** | Dipakai di setiap request API (`Authorization: Bearer ...`). |
| **Kuitansi resmi untuk menukar gelang baru** | **Refresh Token** | Berumur panjang; dipakai meminta *access token* baru tanpa login ulang. |
| **Hologram segel anti-palsu di gelang** | **Signature JWT** | Bukti asli buatan server; rusak jika ada 1 huruf diubah. |

---

## 3. Konsep Inti, Langkah demi Langkah

### A. Autentikasi vs Otorisasi
- **Autentikasi (*Authentication*):** *"Siapa kamu?"* → Dicek saat login (`username` + `password`) atau saat mengecek validitas token. Jika gagal → **`401 Unauthorized`**.
- **Otorisasi (*Authorization*):** *"Apa yang boleh kamu lakukan?"* → Dicek berdasarkan peran (*role*), misalnya mahasiswa boleh melihat nilai (`GET /nilai`), tetapi hanya dosen yang boleh mengubah nilai (`PUT /nilai/1`). Jika gagal → **`403 Forbidden`**.

---

### B. Alur Lengkap Login → Access Token → Refresh Token

```text
1. Client ---[ POST /auth/login (username, password) ]---> Server
   Client <---[ 200 OK { accessToken (15m), refreshToken (7h) } ]--- Server

2. Client ---[ GET /api/nilai + Header: Bearer <accessToken> ]---> Server
   Client <---[ 200 OK { nilai: [...] } ]------------------------- Server

3. (Setelah 15 menit, accessToken kedaluwarsa!)
   Client ---[ GET /api/nilai + Header: Bearer <tokenLama> ]-----> Server
   Client <---[ 401 Unauthorized (Token Expired) ]---------------- Server

4. Client ---[ POST /auth/refresh (kirim refreshToken) ]---------> Server
   Client <---[ 200 OK { accessToken: <tokenBaru> } ]------------- Server
```

**Kenapa *Access Token* berumur pendek dan perlu *Refresh Token*?**
- Jika *access token* sampai dicuri orang, pencuri hanya bisa memakainya sebentar (misal 15 menit) sebelum otomatis mati.
- Agar pengguna tidak kesal harus mengetik password setiap 15 menit, aplikasi diam-diam memakai *refresh token* (yang lebih terlindungi dan berumur lebih panjang, misal 7 hari) untuk meminta *access token* baru!

---

### C. Membedah Struktur JWT (`header.payload.signature`)

Sebuah JWT terlihat seperti teks panjang yang selalu dipisahkan oleh **2 tanda titik (`.`)**:

```text
eyJhbGciOiJIUzI1NiJ9 . eyJpZCI6MSwicm9sZSI6Im1haGFzaXN3YSJ9 . SflKxwRJSMeKKF2QT4fwpMeJf36POk6y
\__________________/   \____________________________________/   \______________________________/
       HEADER                        PAYLOAD                               SIGNATURE
```

1. **Header:** Info bahwa ini JWT dan algoritma segelnya.
2. **Payload:** Data identitas ringan seperti `{ "id": 1, "username": "dina", "role": "mahasiswa", "exp": 1733120000 }`.
   > **PERINGATAN PENTING:** Payload JWT hanya diubah menjadi teks Base64, **BUKAN dienkripsi rahasia!** Siapa pun bisa membaca isi payload JWT dalam 1 detik. Oleh karena itu, **JANGAN PERNAH menaruh password, PIN, atau data sensitif di dalam payload JWT!**
3. **Signature:** Segel kriptografi yang dibuat memakai kunci rahasia milik server. Jika seseorang iseng mengubah payload dari `"role": "mahasiswa"` jadi `"role": "admin"`, signature-nya tidak akan cocok lagi dan server langsung menolak dengan **`401 Unauthorized`**!

---

### D. Tempat Penyimpanan Token (Konsep): `localStorage` vs Cookie `httpOnly`

| Tempat Simpan | Kelebihan | Risiko / Catatan (Konsep) |
| --- | --- | --- |
| **`localStorage`** | Sangat mudah dibaca/tulis dari JavaScript (sering dipakai di latihan & proyek awal). | Bisa diakses JavaScript jika situs terkena serangan injeksi skrip berbahaya (**XSS**). |
| **Cookie `httpOnly`** | **Tidak bisa dibaca oleh JavaScript** di browser (lebih aman dari pencurian via XSS), dikirim otomatis oleh browser. | Harus diatur oleh backend (via `Set-Cookie`) dan perlu konfigurasi keamanan tambahan terhadap **CSRF**. |

---

### E. Bedah Teks Mentah HTTP Request & Response Login

**HTTP Request Login:**
```http
POST /auth/login HTTP/1.1
Host: dummyjson.com
Content-Type: application/json

{
  "username": "emilys",
  "password": "emilyspass",
  "expiresInMins": 30
}
```

**HTTP Response Login:**
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id": 1,
  "username": "emilys",
  "firstName": "Emily",
  "accessToken": "eyJhbGciOiJIUzI1NiIs...",
  "refreshToken": "eyJhbGciOiJIUzI1NiIs..."
}
```

---

### F. Perjalanan Sebuah Request Terautentikasi

1. Mahasiswa mengisi username & password di form login React → mengirim `POST /auth/login`.
2. Server mencocokkan password di database → cocok! Server membuat JWT bertanda tangan lalu mengirim `{ accessToken, refreshToken }`.
3. Aplikasi menyimpan token tersebut.
4. Mahasiswa membuka halaman **Nilai** → React mengirim `GET /api/nilai` disertai Header `Authorization: Bearer <accessToken>`.
5. Server memverifikasi tanda tangan (*signature*) dan waktu kedaluwarsa (`exp`) JWT → sah!
6. Server mengambil nilai milik `userId` dari payload JWT dan membalas `200 OK` + JSON nilai!

---

## 4. Praktik Langsung di Postman / Thunder Client

Mari coba login pertama kali di DummyJSON menggunakan akun uji resmi dari dokumentasi DummyJSON (`https://dummyjson.com/docs/auth`):

1. Buat request **`POST`** ke: `https://dummyjson.com/auth/login`
2. Klik tab **Body** → **raw** → **JSON**, isi:
   ```json
   {
     "username": "emilys",
     "password": "emilyspass",
     "expiresInMins": 30
   }
   ```
3. **Tebak dulu sebelum klik Send!** Status code apa yang muncul, dan 2 field token apa yang akan kamu temukan di Response Body?
4. Klik **Send**!

**Hasil yang HARUS muncul:**
- **Status:** `200 OK`
- **Body:** Data profil `Emily Johnson` beserta **`accessToken`** dan **`refreshToken`** yang masing-masing berbentuk string panjang berpemisah **2 tanda titik (`.`)** (`header.payload.signature`)!
*(Di Materi 11 nanti, kita akan memakai `accessToken` dan `refreshToken` ini secara penuh untuk mengakses endpoint terlindungi dan melakukan refresh!)*

---

## 5. Studi Kasus Utama: Portal Akademik Kampus ("SIAKAD Auth")

**Situasi:**
Dina login ke aplikasi kampus **"SIAKAD Auth"** untuk melihat jadwal dan nilai semester 7.
- **Sukses:** `POST /auth/login` → dapat `accessToken` → `GET /api/jadwal` + `Authorization: Bearer <token>` → **`200 OK`**.
- **Gagal 1 (Belum login / token kosong):** Akses `GET /api/jadwal` tanpa header `Authorization` → **`401 Unauthorized`**.
- **Gagal 2 (Bukan haknya):** Dina (role `mahasiswa`) mencoba mengirim `PUT /api/nilai/10` → tokennya valid, tapi bukan `dosen` → **`403 Forbidden`**.
- **Gagal 3 (Token kedaluwarsa):** Setelah 30 menit, `GET /api/jadwal` dibalas **`401 Unauthorized`**, lalu aplikasi memanggil `POST /auth/refresh` dengan `refreshToken` untuk mendapat `accessToken` baru!

---

## 6. Kesalahan Umum yang Sering Dialami Pemula

1. **Mengira payload JWT terenkripsi rahasia:** Lalu menyimpan data sensitif (seperti password atau nomor kartu kredit) di dalamnya — padahal siapa pun bisa men-decode Base64 payload JWT!
2. **Lupa menghapus token saat tombol Logout diklik:** Pengguna mengira sudah logout, tapi request berikutnya tetap membawa token lama yang masih aktif.
3. **Tertukar Autentikasi (`401`) dan Otorisasi (`403`).**
4. **Mengirim `refreshToken` di setiap request biasa:** `refreshToken` hanya dikirim ke endpoint `/auth/refresh` ketika `accessToken` habis!

---

## 7. Hubungan dengan React

Pratinjau singkat membawa `accessToken` pada `fetch` di React nanti *(pembahasan mendalam di fase berikutnya)*:

```jsx
const ambilNilaiMahasiswa = async (accessToken) => {
  const response = await fetch("https://api.kampus.ac.id/api/nilai", {
    headers: {
      Authorization: `Bearer ${accessToken}`
    }
  });

  if (response.status === 401) {
    throw new Error("Sesi habis, silakan login ulang.");
  }
  return await response.json();
};
```

---

## 8. Latihan Bertingkat

### Level 1 (Mudah — Membedakan Autentikasi vs Otorisasi)
Tentukan apakah kasus berikut masalah **Autentikasi (`401`)** atau **Otorisasi (`403`)**:
1. Pengguna mengetik password salah saat login.
2. Pengguna berstatus `"tamu"` mencoba menghapus artikel milik `"admin"`.
3. `accessToken` milik pengguna sudah kedaluwarsa 1 jam yang lalu.

<details>
<summary>Klik untuk melihat petunjuk Level 1</summary>

Ingat: salah identitas / belum login / token mati = **Autentikasi (`401`)**; identitas sah tapi izin kurang = **Otorisasi (`403`)**.

</details>

---

### Level 2 (Sedang — Uji Login Gagal di DummyJSON)
Di Postman/Thunder Client, kirim `POST` ke `https://dummyjson.com/auth/login` dengan username `"emilys"` tetapi password sengaja salah (`"passwordsalah"`). Catat Status Code dan pesan error di Response Body!

<details>
<summary>Klik untuk melihat petunjuk Level 2</summary>

DummyJSON akan mengembalikan `400 Bad Request` dengan pesan `"Invalid credentials"`.

</details>

---

### Level 3 (Menantang — Mengamati Struktur JWT)
Dari `accessToken` yang kamu dapat di Praktik Langsung (username `emilys`, password `emilyspass`):
1. Hitung ada berapa tanda titik (`.`) di dalam `accessToken` tersebut.
2. Jelaskan: jika seseorang mengambil bagian tengah (*payload*), mengubah `"username": "emilys"` menjadi `"username": "admin"`, lalu mengirimkannya kembali ke server, mengapa server tetap bisa mendeteksi kecurangan itu?

<details>
<summary>Klik untuk melihat petunjuk Level 3</summary>

Ada 2 tanda titik (membagi 3 bagian: header, payload, signature). Mengubah payload membuat hasil verifikasi **Signature** tidak cocok lagi dengan kunci rahasia server!

</details>

---

## 9. Cek Pemahaman

1. **Apa perbedaan mendasar antara Autentikasi dan Otorisasi?**
2. **Sebutkan 3 bagian struktur JWT yang dipisahkan oleh tanda titik (`.`)!**
3. **Kenapa kita DILARANG menaruh password atau data rahasia di dalam *payload* JWT?**
4. **Kenapa sistem login modern memakai dua token (*access token* berumur pendek + *refresh token* berumur panjang), bukan 1 token yang berlaku selamanya?**
5. **Jelaskan dengan kata-katamu sendiri:**
   Apa kelebihan dan risiko menyimpan token di `localStorage` dibandingkan Cookie `httpOnly`?

---

## 10. Ringkasan Cepat (Cheat Sheet)

1. **Autentikasi** = siapa kamu (`401`); **Otorisasi** = kamu boleh apa (`403`).
2. **JWT** terdiri dari 3 bagian: **`header.payload.signature`**.
3. **Payload JWT bisa dibaca siapa saja** (Base64, bukan enkripsi) → **jangan simpan rahasia** di dalamnya!
4. **Signature** mencegah token dipalsukan atau diubah isinya oleh pihak luar.
5. **Access token** berumur pendek (dipakai di tiap request via `Authorization: Bearer <token>`); **refresh token** berumur lebih panjang untuk memperbarui *access token*.
6. `localStorage` mudah dipakai tapi rentan terhadap XSS; **Cookie `httpOnly`** tidak bisa dibaca JavaScript (lebih aman dari XSS).
7. Selalu hapus token saat pengguna menekan **Logout**.

---

### Materi Berikutnya
Selamat—seluruh **Bagian A (8 Materi Konsep REST API)** sudah selesai! Sekarang kita masuk ke **Bagian B: Praktik Alat**, dimulai dari **Materi 9: Persiapan dan Praktik `GET`** di Postman / Thunder Client untuk membiasakan diri membaca seluruh tab Response (*Body*, *Headers*, *Status*, *Time*, *Size*)!

---

## Kunci Jawaban & Penjelasan Latihan

### Kunci Jawaban Level 1
1. **Autentikasi** (password salah — identitas belum terverifikasi).
2. **Otorisasi (`403`)** (sudah login, tapi role tamu tidak diizinkan menghapus).
3. **Autentikasi (`401`)** (token sudah kedaluwarsa, tidak lagi sah).

### Kunci Jawaban Level 2
- Status Code: **`400 Bad Request`**
- Body: `{ "message": "Invalid credentials" }`

### Kunci Jawaban Level 3
1. Ada **2 tanda titik (`.`)**, membagi JWT menjadi `header`, `payload`, dan `signature`.
2. Karena **Signature** dihitung dari gabungan `header + payload + kunci rahasia server`. Jika 1 huruf saja di payload diubah, signature tidak lagi cocok saat dicek server → langsung ditolak (`401 Unauthorized`)!

### Kunci Jawaban Cek Pemahaman (Nomor 1–4)
1. **Autentikasi** memverifikasi *identitas* pengguna ("siapa kamu?"), sedangkan **Otorisasi** memverifikasi *hak akses* ("boleh melakukan apa?").
2. **`header`**, **`payload`**, dan **`signature`**.
3. Karena payload JWT hanya di-encode Base64 (bukan dienkripsi), sehingga siapa pun yang memegang token bisa membacanya dengan mudah.
4. Untuk membatasi kerusakan jika *access token* bocor (cepat kedaluwarsa), sambil tetap menjaga kenyamanan pengguna agar tidak perlu login ulang terus-menerus (diperbarui lewat *refresh token*).
