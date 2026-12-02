# Fase 3 — Materi 14: Ujian Akhir Fase 3 (Standar Lulus RESTful API)

> **Ujian Akhir (Standar Lulus):** 10 soal campuran pada kasus baru **Aplikasi Pemesanan Tiket Kereta ("KeretaCepat")** + **2 soal praktik langsung di Postman / Thunder Client**, lengkap dengan rubrik penilaian 100 poin dan kunci jawaban.

---

## 1. Gambaran Besar

Kamu sudah menuntaskan seluruh 13 materi di Fase 3—dari konsep dasar Client-Server, Method, URL, Status Code, Header, Body JSON, CORS, JWT, hingga praktik Postman/Thunder Client dan Browser DevTools Network Tab. Sebelum melangkah ke **Fase 4 (Menulis Integrasi RESTful API Lengkap di React)**, saatnya menguji apakah kamu benar-benar sudah siap "berbicara" dengan server tanpa kebingungan lagi.

Jika skormu mencapai **standar lulus (minimal 80/100)**, kamu telah memiliki modal kuat untuk membangun aplikasi full-frontend yang terhubung ke backend sungguhan!

---

## 2. Analogi Dunia Nyata

Bayangkan ujian ini seperti **uji sertifikasi petugas loket stasiun kereta ("KeretaCepat")** sebelum terjun melayani penumpang sungguhan:

| Bagian Ujian Sertifikasi (Analogi) | Bagian Ujian Akhir Fase 3 | Bobot |
| --- | --- | --- |
| **Ujian teori rambu, prosedur loket & penanganan keluhan** | **10 Soal Campuran (KeretaCepat)** | **70 poin** (7 poin/soal) |
| **Ujian praktik langsung di mesin loket** | **2 Soal Praktik Postman / Thunder Client** | **30 poin** (15 poin/soal) |

---

## 3. Aturan Pengerjaan & Rubrik Penilaian Resmi

### Aturan Main
1. Kerjakan **10 soal campuran** terlebih dahulu tanpa melihat kunci jawaban di bawah.
2. Lanjutkan dengan **2 soal praktik** langsung di Postman atau Thunder Client.
3. Cocokkan jawabanmu secara jujur memakai rubrik berikut:

### Rubrik Penilaian (Total 100 Poin)

| Rentang Skor | Predikat | Rekomendasi |
| --- | --- | --- |
| **90 – 100** | **Lulus Sangat Baik** | Pemahaman REST API & alat ujimu sangat mantap! Langsung lanjut ke **Fase 4 (Integrasi API di React)**. |
| **80 – 89** | **Lulus (Standar Lulus)** | Siap lanjut ke Fase 4! Cukup tinjau ulang 1–2 soal yang kurang tepat. |
| **60 – 79** | **Hampir Lulus** | Ulangi materi yang paling banyak salah (misal CORS, JWT, atau Status Code), lalu coba lagi. |
| **< 60** | **Perlu Penguatan** | Ulangi praktik Materi 9–12 di Postman/Thunder Client dan DevTools sebelum lanjut ke Fase 4. |

---

## 4. Dua Soal Praktik Langsung di Postman / Thunder Client (30 Poin)

### Soal Praktik 1 — Query String, Sort, & Inspeksi CORS (15 Poin)
Di Postman atau Thunder Client:
1. Kirim **`GET`** ke `https://dummyjson.com/products` dengan 4 query parameter melalui tab **Params**:
   - `limit`: `4`
   - `skip`: `2`
   - `sortBy`: `price`
   - `order`: `desc`
2. Tambahkan Request Header `Origin: http://localhost:5173`.
3. **Tebak dulu sebelum klik Send!** Apakah produk yang muncul di urutan pertama berharga **paling mahal** atau **paling murah**?
4. Klik **Send**, lalu catat: (a) Status Code, (b) jumlah item di array `products`, (c) `title` & `price` item pertama, dan (d) nilai Response Header `access-control-allow-origin`!

### Soal Praktik 2 — Siklus Penuh Autentikasi JWT di DummyJSON (15 Poin)
Gunakan **Environment Variable** (`{{baseUrl}}`, `{{token}}`, `{{refreshToken}}`) di Postman / Thunder Client:
1. Kirim **`POST {{baseUrl}}/auth/login`** dengan kredensial uji resmi `emilys` / `emilyspass` → simpan `accessToken` dan `refreshToken` ke Environment.
2. Kirim **`GET {{baseUrl}}/auth/me`** memakai tab **Auth → Bearer Token (`{{token}}`)** → pastikan dapat **`200 OK`** profil Emily.
3. Sengaja ubah 1 huruf di token → pastikan dapat **`401 Unauthorized`**.
4. Kembalikan token lalu kirim **`POST {{baseUrl}}/auth/refresh`** membawa `{{refreshToken}}` → pastikan dapat **`200 OK`** beserta `accessToken` baru!

---

## 5. Studi Kasus Utama: 10 Soal Campuran — Pemesanan Tiket Kereta ("KeretaCepat") (70 Poin)

*(Masing-masing soal bernilai **7 poin**.)*

### Soal 1 — Memilih Method & Endpoint RESTful
Tentukan **HTTP Method** dan **Endpoint RESTful** yang paling tepat (base resource: `/api/trains` dan `/api/bookings`) untuk 4 aksi ini:
- (a) Melihat semua jadwal kereta.
- (b) Membuat pemesanan tiket kereta baru.
- (c) Mengubah **hanya nomor kursi** pada pemesanan ID `42`.
- (d) Membatalkan/menghapus pemesanan ID `42`.

### Soal 2 — Path Parameter vs Query String & URL Encoding
Susun 1 URL lengkap untuk mengambil daftar jadwal kereta dari `https://api.keretacepat.id/api/trains` dengan syarat: asal `"Bandung"`, tujuan `"Surabaya Gubeng"` (perhatikan spasi!), dan halaman `2`!

### Soal 3 — Membaca Status Code
Pasangkan 4 situasi di server **KeretaCepat** dengan Status Code-nya (`201`, `204`, `404`, `500`):
- (a) Pemesanan tiket baru berhasil dibuat dan mendapat kode booking.
- (b) Pembatalan tiket berhasil dan server tidak mengirim Body balasan.
- (c) Kode booking `KC-9999` tidak ditemukan di database.
- (d) Server database kereta sedang *crash* mendadak.

### Soal 4 — `401 Unauthorized` vs `403 Forbidden`
Raka sudah berhasil login sebagai penumpang biasa (`role: "user"`), lalu ia iseng memanggil `GET /api/admin/laporan-penjualan`.
1. Status Code apa yang harus dikembalikan server (`401` atau `403`)?
2. Apakah aplikasi React sebaiknya mengarahkan Raka ke halaman `/login`? Kenapa?

### Soal 5 — Menyusun Header & Memperbaiki HTTP Request
Temukan dan perbaiki **3 kesalahan** pada teks mentah HTTP Request pembuatan tiket di bawah ini:
```http
GET /api/bookings HTTP/1.1
Host: api.keretacepat.id
Autorization: eyJhbGciOiJIUzI1NiJ9.abc.xyz

{
  "trainId": 5,
  "seat": "A1"
}
```

### Soal 6 — Memperbaiki Body JSON
Temukan dan perbaiki **3 kesalahan sintaks** pada Body JSON berikut:
```text
{
  nama: 'Dina Kartika',
  "jumlahTiket": 2,
  // catatan penumpang
}
```

### Soal 7 — Mendiagnosis Error: CORS vs `401` vs `422`
Diagnosa penyebab dan **di mana perbaikannya** untuk 3 gejala berikut:
- (a) `POST http://localhost:3000/api/bookings` sukses `201` di Postman, tetapi di React (`localhost:5173`) muncul merah `No 'Access-Control-Allow-Origin' header` di Console.
- (b) Di Network Tab muncul status `401 Unauthorized` dengan Preview `{ "message": "Token expired" }`.
- (c) Di Network Tab muncul status `422 Unprocessable Entity` dengan Preview `{ "errors": { "nik": "NIK harus 16 digit" } }`.

### Soal 8 — Safe & Idempotent
Mengapa tombol **"Bayar & Pesan Tiket"** (yang memanggil `POST /api/bookings`) **wajib** diberi `disabled={loading}` saat sedang memproses? Hubungkan jawabanmu dengan konsep **idempoten**!

### Soal 9 — Alur Login JWT & Keamanan Payload
1. Jelaskan singkat hubungan antara `accessToken` dan `refreshToken` saat pengguna memakai aplikasi **KeretaCepat** lebih dari 30 menit.
2. Mengapa tim backend **tidak boleh** memasukkan nomor kartu kredit atau password penumpang ke dalam *payload* JWT?

### Soal 10 — Membaca Network Tab DevTools
Seorang penumpang mengeluh pesanannya gagal tersimpan di website. Setelah kamu menekan `F12` → Network → klik filter **`Fetch/XHR`**, sebutkan **3 sub-tab** (`Headers`, `Payload`, `Preview`) dan apa yang kamu cek di masing-masing sub-tab!

---

## 6. Kesalahan Umum Saat Mengerjakan Ujian Fase 3

1. Menulis kata kerja di endpoint (misal `POST /api/createBooking`) padahal kaidah REST memakai kata benda jamak (`POST /api/bookings`).
2. Tertukar `401` dan `403` pada Soal 4.
3. Lupa bahwa pada Soal 5 ada 3 kesalahan sekaligus (Method `GET` padahal punya Body, typo `Autorization` + lupa `Bearer `, dan lupa `Content-Type: application/json`!).
4. Lupa meng-encode spasi (`%20`) pada `"Surabaya Gubeng"` di Soal 2.

---

## 7. Hubungan dengan React (Jembatan ke Fase 4)

Selamat! Semua yang baru kamu uji di Fase 3 ini adalah fondasi yang langsung terpakai di **Fase 4 (Integrasi RESTful API di React)**:

```jsx
// Pratinjau gerbang Fase 4: seluruh ilmu Fase 1 + 2 + 3 menyatu!
const pesanTiket = async (payload, token) => {
  const res = await fetch(`${import.meta.env.VITE_API_URL}/api/bookings`, {
    method: "POST",
    headers: { "Content-Type": "application/json", Authorization: `Bearer ${token}` },
    body: JSON.stringify(payload)
  });
  if (res.status === 401) throw new Error("Sesi habis, silakan login ulang.");
  if (!res.ok) throw new Error("Gagal memesan tiket.");
  return await res.json();
};
```

---

## 8. Latihan Bertingkat (Tantangan Ekstra — Sistem Absensi "HadirYuk")

- **Level 1 (Mudah):** Rancang 4 endpoint RESTful untuk resource `/api/attendances` (lihat semua absensi, catat absensi baru, ubah status izin/sakit pada ID 8, hapus ID 8).
- **Level 2 (Sedang):** Tulis teks mentah HTTP Request `POST /api/attendances` lengkap dengan Header `Content-Type`, `Authorization: Bearer <token>`, dan Body JSON valid (`nim`, `mataKuliah`, `status`).
- **Level 3 (Menantang):** Jelaskan perbedaan cara menangani error `401`, `403`, `422`, dan `CORS` di aplikasi **HadirYuk**.

---

## 9. Cek Pemahaman (Refleksi Akhir Fase 3)

1. **Apa 4 komponen utama dari sebuah HTTP Request?**
2. **Kenapa Postman bisa sukses sementara browser diblokir oleh CORS?**
3. **Apa bedanya `PUT` dan `PATCH`, serta `401` dan `403`?**
4. **Kenapa JSONPlaceholder dan DummyJSON tidak menyimpan perubahan `POST`/`DELETE` secara permanen?**
5. **Jelaskan dengan kata-katamu sendiri:**
   Apa hal paling berguna yang kamu pelajari di Fase 3 yang membuatmu merasa jauh lebih percaya diri sebelum mulai menulis kode `fetch`/API di React pada Fase 4?

---

## 10. Ringkasan Cepat (Peta Besar RESTful API — Fase 3)

1. **Client-Server & Stateless:** Client mengirim Request, Server membalas Response; tiap request harus berdiri sendiri membawa info lengkap.
2. **HTTP Method (CRUD):** `GET` (baca/safe), `POST` (buat/tidak idempoten), `PUT` (ganti penuh), `PATCH` (ubah sebagian), `DELETE` (hapus).
3. **URL:** Path Parameter (`/items/5`) untuk 1 resource spesifik; Query String (`?page=2&q=a%20b`) untuk filter/search/sort/pagination (wajib URL encoding).
4. **Status Code:** `2xx` sukses (`200`, `201`, `204`), `4xx` salah client (`400`, `401` belum login, `403` dilarang, `404` tidak ada, `422` validasi gagal), `5xx` salah server (`500`).
5. **Header & Body:** Wajib `Content-Type: application/json` + `Authorization: Bearer <token>` + JSON valid (kutip ganda, tanpa trailing comma).
6. **CORS & JWT:** CORS diblokir browser (solusi di **backend** / Vite proxy); JWT (`header.payload.signature`) payload-nya bisa dibaca siapa saja (jangan taruh rahasia!).
7. **Alat Wajib:** Kuasai **Postman/Thunder Client** (Collection + Environment) dan **DevTools Network Tab (`Fetch/XHR`)** untuk debugging cepat!

---

### Langkah Berikutnya
Selamat atas kelulusanmu menyelesaikan seluruh **14 Materi Fase 3 (Memahami RESTful API & Praktik Alat)**! Kamu kini siap 100% masuk ke **Fase 4: Integrasi RESTful API di React** (`fetch`, Axios, TanStack Query, autentikasi lengkap, dan proyek penuh terhubung ke API nyata)!

---

## Kunci Jawaban Lengkap & Penjelasan Ujian Akhir

### Kunci Jawaban 2 Soal Praktik
- **Praktik 1:** URL akhir `https://dummyjson.com/products?limit=4&skip=2&sortBy=price&order=desc`. Status **`200 OK`**, array `products` berisi **4 item**, urutan pertama adalah yang **paling mahal** (`order=desc`), dan Response Header `access-control-allow-origin` bernilai **`http://localhost:5173`** (atau `*`).
- **Praktik 2:** `POST /auth/login` → `200 OK`; `GET /auth/me` dengan Bearer `{{token}}` → `200 OK` (Emily Johnson); token diubah 1 huruf → **`401 Unauthorized`**; `POST /auth/refresh` → **`200 OK`** + pasangan token baru.

### Kunci Jawaban 10 Soal Campuran (KeretaCepat)
1. **(a)** `GET /api/trains`, **(b)** `POST /api/bookings`, **(c)** `PATCH /api/bookings/42`, **(d)** `DELETE /api/bookings/42`.
2. `https://api.keretacepat.id/api/trains?origin=Bandung&destination=Surabaya%20Gubeng&page=2` *(spasi di-encode menjadi `%20`!)*.
3. **(a)** `201 Created`, **(b)** `204 No Content`, **(c)** `404 Not Found`, **(d)** `500 Internal Server Error`.
4. (1) **`403 Forbidden`** (sudah login/identitas sah, tapi bukan admin). (2) **Tidak** — login ulang tidak akan mengubah role-nya; cukup tampilkan pesan *"Kamu tidak memiliki izin mengakses halaman ini"*.
5. 3 kesalahan diperbaiki:
   - Method `GET` → **`POST`** (karena mengirim Body untuk membuat booking).
   - Typo `Autorization:` + lupa `Bearer ` → **`Authorization: Bearer eyJhbGci...`**.
   - Tambahkan Header **`Content-Type: application/json`** agar Body JSON terbaca server!
6. 3 kesalahan diperbaiki:
   ```json
   {
     "nama": "Dina Kartika",
     "jumlahTiket": 2
   }
   ```
   (Key `"nama"` diberi kutip ganda, `'Dina Kartika'` jadi kutip ganda, koma berlebih & baris komentar `//` dihapus.)
7. **(a) CORS:** Browser memblokir karena backend `localhost:3000` belum mengirim header `Access-Control-Allow-Origin` → perbaiki di **backend** (atau Vite proxy saat dev). **(b) `401`:** Token kedaluwarsa → perbarui lewat `refreshToken` atau arahkan ke `/login`. **(c) `422`:** Validasi input gagal → tampilkan pesan `"NIK harus 16 digit"` di bawah kolom NIK pada form.
8. Karena **`POST` tidak bersifat idempoten** — jika pengguna menekan tombol 3 kali berturut-turut saat loading, server bisa membuat **3 tiket duplikat** sekaligus!
9. (1) `accessToken` berumur pendek (misal 30 menit) untuk keamanan; saat kedaluwarsa (`401`), aplikasi mengirim `refreshToken` ke endpoint `/auth/refresh` untuk mendapat `accessToken` baru tanpa menyuruh user login ulang. (2) Karena payload JWT hanya di-encode Base64 (bukan enkripsi) sehingga bisa dibaca siapa saja!
10. **`Headers`** (cek URL, Method, Status Code, `Authorization`, `Content-Type`), **`Payload`** (cek data yang dikirim ke server), dan **`Preview`** (cek isi JSON balasan dan pesan error dari server).
