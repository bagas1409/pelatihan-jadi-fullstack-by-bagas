# Fase 3 — Materi 11: Praktik Autentikasi dengan DummyJSON (+ Environment Variables)

> **Studi Kasus Utama:** Login pengguna tiruan di `https://dummyjson.com`, mengambil `accessToken` & `refreshToken`, mengakses endpoint terlindungi dengan **Bearer Token**, memicu `401`, melakukan **refresh token**, dan mengatur **Environment Variables** di Postman / Thunder Client.

---

## 1. Gambaran Besar

Di Materi 8 kamu sudah paham teori JWT, *access token*, dan *refresh token*. Sekarang saatnya mempraktikkan seluruh alur autentikasi tersebut secara nyata di Postman / Thunder Client menggunakan `https://dummyjson.com`!

Selain melatih alur login dan refresh token, kamu juga akan belajar fitur **Environment Variables** (`{{baseUrl}}`, `{{token}}`)—fitur wajib yang dipakai semua developer agar tidak perlu menyalin-tempel URL dan token panjang di puluhan request berbeda!

---

## 2. Analogi Dunia Nyata

Bayangkan kamu sedang menguji **sistem kartu akses di sebuah gedung kantor**:

| Bagian di Gedung Kantor (Analogi) | Praktik di Postman / Thunder Client | Penjelasan |
| --- | --- | --- |
| **Loket resepsionis (tukar username/password jadi kartu)** | **`POST /auth/login`** | Menghasilkan `accessToken` dan `refreshToken`. |
| **Gantungan kartu di leher** | **Tab Auth → Bearer Token** | Otomatis memasang Header `Authorization: Bearer <token>`. |
| **Pintu ruang kerja pribadi** | **`GET /auth/me`** | Hanya terbuka (`200 OK`) jika kartu akses valid; tanpa kartu → `401`. |
| **Loket perpanjangan kartu** | **`POST /auth/refresh`** | Menukar `refreshToken` menjadi `accessToken` baru. |
| **Papan catatan variabel bersama** | **Environment Variables (`{{...}}`)** | Menyimpan `baseUrl` & `token` di 1 tempat untuk dipakai di semua request. |

---

## 3. Konsep Inti, Langkah demi Langkah

### A. Alur 4 Langkah Praktik Autentikasi

```text
[1] POST {{baseUrl}}/auth/login  --->  Dapat accessToken & refreshToken (200 OK)
              |
              v (Simpan ke Environment: {{token}} & {{refreshToken}})
[2] GET  {{baseUrl}}/auth/me     --->  Tab Auth: Bearer {{token}}  --->  200 OK (Profil)
[3] GET  {{baseUrl}}/auth/me     --->  Token kosong / salah        --->  401 Unauthorized
[4] POST {{baseUrl}}/auth/refresh ---> Kirim {{refreshToken}}      --->  200 OK (Token Baru!)
```

---

### B. Apa itu *Environment Variables* (`{{baseUrl}}`, `{{token}}`)?

Bayangkan kamu punya 20 request API untuk satu proyek. Kalau URL server berubah dari `http://localhost:3000` menjadi `https://api.produksiku.com`, atau token loginmu berubah setiap 30 menit, kamu tidak perlu mengedit 20 request satu per satu!
Cukup simpan di **Environment**:
- `baseUrl` = `https://dummyjson.com`
- `token` = `eyJhbGci...`
- `refreshToken` = `eyJhbGci...`

Lalu di semua request, cukup tulis `{{baseUrl}}/auth/me` dan `{{token}}`. Begitu variabel di Environment diubah dan di-**Save**, seluruh 20 request otomatis memakai nilai baru!

---

### C. Bedah Teks Mentah Request Terlindungi & Refresh Token

**Request `GET /auth/me` (Header otomatis dibuat oleh tab Auth → Bearer):**
```http
GET /auth/me HTTP/1.1
Host: dummyjson.com
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
```

**Request `POST /auth/refresh`:**
```http
POST /auth/refresh HTTP/1.1
Host: dummyjson.com
Content-Type: application/json

{
  "refreshToken": "eyJhbGciOiJIUzI1NiIs...",
  "expiresInMins": 30
}
```

---

### D. Perjalanan Sebuah Request dengan Bearer Token

1. Kamu memilih tab **Auth → Bearer** lalu memasukkan `{{token}}`.
2. Postman/Thunder Client otomatis mengganti `{{token}}` dengan nilai dari Environment dan menempelkan Header `Authorization: Bearer eyJ...`.
3. Server DummyJSON memeriksa tanda tangan & masa berlaku JWT.
4. Karena sah, server membaca `id: 1` dari payload JWT, mengambil profil Emily Johnson, dan membalas **`200 OK`**.

---

## 4. Praktik Langsung di Postman / Thunder Client

Kita memakai akun uji resmi dari dokumentasi DummyJSON (`https://dummyjson.com/docs/auth`): username **`emilys`**, password **`emilyspass`**.

### Langkah 0: Buat & Aktifkan Environment
1. Buka menu **Environments** (di Postman: sidebar kiri *Environments*; di Thunder Client: tab *Env* → *New Env*).
2. Beri nama **`DummyJSON Latihan`**, lalu tambahkan 3 variabel:
   - `baseUrl` → `https://dummyjson.com`
   - `token` → *(biarkan kosong dulu)*
   - `refreshToken` → *(biarkan kosong dulu)*
3. Klik **Save**, lalu **pastikan Environment `DummyJSON Latihan` dipilih/aktif**!

### Langkah 1: Login (`POST {{baseUrl}}/auth/login`)
1. Buat request **`POST`**, URL: `{{baseUrl}}/auth/login`
2. Tab **Body → raw → JSON**:
   ```json
   {
     "username": "emilys",
     "password": "emilyspass",
     "expiresInMins": 30
   }
   ```
3. Klik **Send** → **Hasil:** **`200 OK`** berisi `accessToken` dan `refreshToken`.
4. **Salin isi `accessToken`** (TANPA tanda kutip `"..."`!) ke variabel `token` di Environment, dan salin `refreshToken` ke variabel `refreshToken`, lalu **Save** Environment!

### Langkah 2: Akses Endpoint Terlindungi (`GET {{baseUrl}}/auth/me`)
1. Buat request **`GET`**, URL: `{{baseUrl}}/auth/me`
2. Klik tab **Auth** → pilih tipe **Bearer** (atau **Bearer Token**) → di kotak Token, ketik **`{{token}}`** *(JANGAN ketik kata `Bearer` lagi di kotak ini!)*.
3. **Tebak dulu sebelum klik Send!** Siapa nama pengguna yang akan muncul di Response Body?
4. Klik **Send**!
- **Hasil yang HARUS muncul:** Status **`200 OK`**, Body berisi data lengkap **`firstName: "Emily"`, `lastName: "Johnson"`**!

### Langkah 3: Sengaja Pakai Token Salah / Kosong → Lihat `401`
1. Di tab **Auth**, ganti isi kotak Token menjadi kosong atau tambahkan huruf `"X"` di akhir `{{token}}X`.
2. Klik **Send**!
- **Hasil yang HARUS muncul:** Status **`401 Unauthorized`** dengan pesan `"Invalid/Expired Token!"` atau `"Access Token is required"`.
*(Setelah tes selesai, kembalikan kotak Token menjadi `{{token}}`.)*

### Langkah 4: Praktik Refresh Token (`POST {{baseUrl}}/auth/refresh`)
1. Buat request **`POST`**, URL: `{{baseUrl}}/auth/refresh`
2. Tab **Body → raw → JSON**:
   ```json
   {
     "refreshToken": "{{refreshToken}}",
     "expiresInMins": 30
   }
   ```
3. Klik **Send**!
- **Hasil yang HARUS muncul:** Status **`200 OK`** berisi **`accessToken`** dan **`refreshToken`** yang baru! Kamu bisa menyalin `accessToken` baru tersebut ke variabel `token` untuk memperpanjang sesi tanpa login ulang!

---

## 5. Studi Kasus Utama: Siklus Penuh Sesi Login di DummyJSON

**Situasi:**
Kamu sedang memverifikasi seluruh alur autentikasi sebelum membuat halaman Login di React:
1. Login valid (`emilys`) → `200 OK` + sepasang token.
2. Cek profil aktif (`/auth/me`) memakai `accessToken` → `200 OK`.
3. Cek keamanan dengan token palsu → `401 Unauthorized`.
4. Perpanjang sesi lewat `/auth/refresh` memakai `refreshToken` → `200 OK` + token baru.
- **Skenario Gagal:** Mengirim `refreshToken` yang salah ke `POST /auth/refresh` → server menolak dengan **`401 Unauthorized`** / **`403 Forbidden`** (artinya user benar-benar harus login ulang!).

---

## 6. Kesalahan Umum yang Sering Dialami Pemula

### Kesalahan 1: Menulis `"Bearer "` Lagi di Dalam Kotak Tab Auth → Bearer Token
- **Gejala:** Status **`401 Unauthorized`** padahal token baru saja didapat!
- **Penyebab:** Tab Auth → Bearer **sudah otomatis menambahkan** kata `"Bearer "` di depan tokenmu. Jika kamu mengetik `"Bearer {{token}}"`, header yang terkirim malah menjadi `Authorization: Bearer Bearer eyJ...`!
- **Perbaikan:** Di kotak Token pada tab Auth → Bearer, cukup masukkan `{{token}}` saja (tanpa kata `Bearer`).

### Kesalahan 2: Lupa Mengaktifkan Environment
- **Gejala:** Error URL tidak valid karena `{{baseUrl}}` tidak terganti menjadi `https://dummyjson.com`.
- **Perbaikan:** Pastikan dropdown Environment di pojok atas sudah memilih **`DummyJSON Latihan`** (bukan *No Environment*).

### Kesalahan 3: Ikut Menyalin Tanda Kutip Ganda `"..."` Saat Copy Token
- **Gejala:** `401 Unauthorized` (`Invalid Token`).
- **Perbaikan:** Salin hanya huruf-huruf token di dalam tanda kutip, tanpa tanda `"` di awal dan akhir.

### Kesalahan 4: Lupa Klik Save Setelah Mengedit Variabel Environment
- **Gejala:** Request masih memakai token lama atau kosong.

---

## 7. Hubungan dengan React

Di proyek Vite + React nanti, konsep **Environment Variable** juga ada melalui file `.env` (dengan awalan `VITE_`), dan token dipakai di Header `Authorization`:

```jsx
// Di file .env: VITE_API_URL=https://dummyjson.com
const BASE_URL = import.meta.env.VITE_API_URL;

const ambilProfilSaya = async (token) => {
  const res = await fetch(`${BASE_URL}/auth/me`, {
    headers: { Authorization: `Bearer ${token}` }
  });
  if (res.status === 401) throw new Error("Token tidak valid / kedaluwarsa");
  return await res.json();
};
```

---

## 8. Latihan Bertingkat (Di Postman / Thunder Client)

Untuk latihan ini, kita pakai kasus baru: **Login dengan Akun Uji Lain di DummyJSON**.

### Level 1 (Mudah — Mencari Akun Uji Lain)
Kirim `GET {{baseUrl}}/users?limit=3` di Postman/Thunder Client. Temukan `username` dan `password` milik user nomor `2` (`Michael Williams`) di Response Body!

<details>
<summary>Klik untuk melihat petunjuk Level 1</summary>

Lihat field `username` (`"michaelw"`) dan `password` (`"michaelwpass"`) pada item kedua di array `users`.

</details>

---

### Level 2 (Sedang — Ganti Sesi ke Akun Kedua)
1. Login ke `POST {{baseUrl}}/auth/login` memakai `username` dan `password` milik user nomor `2` dari Level 1.
2. Perbarui variabel `token` di Environment dengan `accessToken` baru tersebut (jangan lupa Save!).
3. Kirim `GET {{baseUrl}}/auth/me` dan pastikan yang tampil sekarang adalah profil **Michael Williams**!

<details>
<summary>Klik untuk melihat petunjuk Level 2</summary>

Cukup ganti nilai `token` di Environment tanpa perlu menyentuh request `GET {{baseUrl}}/auth/me` sama sekali!

</details>

---

### Level 3 (Menantang — Menguji Token Hasil Refresh)
1. Simpan `refreshToken` milik Michael ke Environment, lalu panggil `POST {{baseUrl}}/auth/refresh`.
2. Salin `accessToken` baru hasil refresh ke variabel `token` di Environment.
3. Panggil lagi `GET {{baseUrl}}/auth/me` untuk membuktikan bahwa token baru hasil refresh benar-benar sah dan tetap mengembalikan profil Michael!

<details>
<summary>Klik untuk melihat petunjuk Level 3</summary>

Perhatikan bahwa di `POST {{baseUrl}}/auth/refresh`, tab Auth boleh `None`, karena `refreshToken` dikirim melalui Body JSON.

</details>

---

## 9. Cek Pemahaman

1. **Mengapa kita tidak perlu mengetik kata `"Bearer "` lagi saat menempel token di tab `Auth → Bearer Token` di Postman/Thunder Client?**
2. **Apa kegunaan utama *Environment Variables* (`{{baseUrl}}`, `{{token}}`) di Postman / Thunder Client?**
3. **Jika kamu mengirim `GET {{baseUrl}}/auth/me` dengan token yang kamu ubah 1 huruf saja di bagian akhirnya, Status Code apa yang muncul?**
4. **Data apa yang harus dikirim di Body saat memanggil `POST {{baseUrl}}/auth/refresh`?**
5. **Jelaskan dengan kata-katamu sendiri:**
   Jelaskan urutan 4 langkah praktik autentikasi yang baru saja kamu lakukan di DummyJSON, dari login sampai memperbarui token!

---

## 10. Ringkasan Cepat (Cheat Sheet)

1. Gunakan **Environment Variables** (`{{baseUrl}}`, `{{token}}`, `{{refreshToken}}`) agar tidak mengulang URL & token di banyak request.
2. Selalu pastikan Environment **sudah dipilih/aktif** dan di-**Save** setelah diubah.
3. Di tab **Auth → Bearer Token**, masukkan **hanya `{{token}}`** (jangan ketik `"Bearer "` lagi dan jangan ikutkan tanda kutip `"..."`!).
4. Alur login DummyJSON: `POST /auth/login` → dapat `accessToken` & `refreshToken`.
5. Alur akses terlindungi: `GET /auth/me` + Bearer `{{token}}` → `200 OK` (atau `401` jika token kosong/salah).
6. Alur perpanjang sesi: `POST /auth/refresh` dengan `{ "refreshToken": "{{refreshToken}}" }` → dapat pasangan token baru.
7. Di proyek Vite + React nanti, base URL juga disimpan di variabel lingkungan (`.env` dengan awalan `VITE_`).

---

### Materi Berikutnya
Di **Materi 12**, kita akan belajar **Membaca Network Tab di Browser (DevTools)**. Kenapa urutannya begini? Setelah lancar menguji API di Postman/Thunder Client, kamu butuh keterampilan yang tak kalah krusial: **mengintip langsung request & response yang dikirim oleh browser sungguhan** (filter Fetch/XHR, Headers, Payload, Preview, Timing, dan melacak error CORS di Console)!

---

## Kunci Jawaban & Penjelasan Latihan

### Kunci Jawaban Level 1
- User nomor 2 di DummyJSON: **`firstName: "Michael"`**, **`lastName: "Williams"`**, **`username: "michaelw"`**, **`password: "michaelwpass"`**.

### Kunci Jawaban Level 2
- Setelah mengganti `token` di Environment dengan `accessToken` milik `michaelw`, `GET {{baseUrl}}/auth/me` langsung membalas **`200 OK`** dengan profil **Michael Williams** tanpa mengubah isi request `/auth/me` sedikit pun!

### Kunci Jawaban Level 3
- `POST {{baseUrl}}/auth/refresh` mengembalikan `200 OK` dengan `accessToken` baru, dan ketika dipasang ke `{{token}}`, `GET {{baseUrl}}/auth/me` kembali sukses **`200 OK`** menampilkan profil Michael Williams.

### Kunci Jawaban Cek Pemahaman (Nomor 1–4)
1. Karena tab **Auth → Bearer Token** sudah otomatis menambahkan awalan `"Bearer "` ke Header `Authorization`; mengetiknya lagi akan membuat header ganda `"Bearer Bearer ..."` (`401`).
2. Menyimpan nilai yang sering dipakai berulang (seperti `baseUrl` dan `token`) di satu tempat agar mudah diganti sekaligus untuk seluruh request di dalam proyek.
3. **`401 Unauthorized`** (karena tanda tangan/signature JWT menjadi tidak valid).
4. `{ "refreshToken": "{{refreshToken}}" }` (dan opsional `expiresInMins`).
