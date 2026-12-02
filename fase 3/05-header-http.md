# Fase 3 — Materi 5: HTTP Header (`Content-Type`, `Accept`, `Authorization: Bearer <token>`)

> **Studi Kasus Utama:** Amplop surat dan kartu identitas tamu di gedung kantor — memahami header sebagai *metadata*, peran `Content-Type`, `Accept`, `Authorization` (skema `Bearer`), dan kenapa lupa `Content-Type: application/json` membuat body tidak terbaca server.

---

## 1. Gambaran Besar

Di Materi 1–4, kita sudah mengirim data JSON di dalam *Body* request dan membaca *Status Code* balasan server. Tapi pernahkah kamu bertanya: **bagaimana server tahu bahwa teks yang kamu kirim itu formatnya JSON** (bukan teks biasa atau foto)? Dan **bagaimana server tahu bahwa kamu sudah login** saat mengakses data pribadimu?

Jawabannya ada di **HTTP Header**—informasi tambahan yang menempel di setiap request dan response. Kalau kamu lupa memasang header `Content-Type: application/json` atau salah menulis format `Authorization: Bearer <token>`, server akan mengabaikan datamu atau langsung menolakmu dengan `401 Unauthorized` padahal isi Body-mu sudah benar!

---

## 2. Analogi Dunia Nyata

Bayangkan kamu mengirim **amplop dokumen rahasia ke sebuah gedung kantor yang dijaga satpam**:

| Bagian di Gedung Kantor (Analogi) | Bagian Teknis HTTP | Contoh Nyata |
| --- | --- | --- |
| **Tulisan & stiker di LUAR amplop** | **HTTP Headers (*Metadata*)** | Pasangan `Nama: Nilai` di atas Body. |
| **Isi dokumen di DALAM amplop** | **HTTP Body** | `{ "nama": "Dina", "divisi": "IT" }` |
| **Stiker label *"Isi amplop: Format JSON"*** | **`Content-Type`** | `Content-Type: application/json` |
| **Catatan *"Tolong balas pakai format JSON"*** | **`Accept`** | `Accept: application/json` |
| **Kartu akses tamu yang dikalungkan di leher** | **`Authorization`** | `Authorization: Bearer eyJhbGci...` |

---

## 3. Konsep Inti, Langkah demi Langkah

### A. Apa itu Header (*Metadata*)?

**Metadata** artinya **"data yang menjelaskan tentang data"**. Header bukan isi datanya sendiri, melainkan petunjuk bagi pengirim dan penerima agar tahu bagaimana memproses paket tersebut. Header selalu ditulis dalam pasangan `Nama-Header: Nilai` (satu baris per header), dan ada di kedua arah: **Request Headers** (Client → Server) dan **Response Headers** (Server → Client).

---

### B. Tiga Request Header Wajib untuk Frontend

1. **`Content-Type: application/json`**
   - **Artinya:** *"Hei server, isi Body yang aku kirim di request ini berformat JSON ya!"*
   - **Kenapa lupa header ini bikin Body tidak terbaca?**
     Banyak server backend (Node/Express, Laravel, Django) hanya menyalakan "mesin pembaca JSON" (*JSON parser*) jika mereka melihat stiker `Content-Type: application/json`. Jika kamu lupa memasangnya, browser/alat sering mengirimnya sebagai `text/plain` (teks polos), sehingga server mengabaikan isi Body dan menganggap datamu **kosong**!

2. **`Accept: application/json`**
   - **Artinya:** *"Hei server, tolong kirimkan balasannya dalam format JSON ya, jangan HTML!"*
   - Sangat berguna pada backend tertentu (seperti Laravel) agar saat terjadi error validasi, server membalas JSON rapi, bukan halaman HTML redirect.

3. **`Authorization: Bearer <token>`**
   - **Artinya:** *"Ini kartu akses loginku."*
   - Kata **`Bearer`** (bahasa Inggris: *"pembawa"*) adalah skema standar di mana **siapa pun yang membawa token sah ini** diizinkan masuk.
   - **Perhatikan format wajibnya:** kata `Bearer`, diikuti **1 spasi**, lalu `<token>`-nya!

---

### C. Bedah Teks Mentah HTTP Request & Response dengan Header

**HTTP Request (Client → Server):**
```http
POST /api/notes HTTP/1.1
Host: api.kantorapp.com
Content-Type: application/json
Accept: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

{
  "judul": "Catatan Rapat Senin",
  "isi": "Rilis versi 2 hari Jumat"
}
```
Penjelasan baris per baris:
- Baris 3 (`Content-Type`): Beri tahu server bahwa Body baris 7–10 adalah JSON.
- Baris 4 (`Accept`): Minta server membalas dalam format JSON.
- Baris 5 (`Authorization`): Melampirkan token login memakai skema `Bearer`.
- Baris 6: **Baris kosong wajib** pemisah antara bagian Header dan bagian Body!

**HTTP Response (Server → Client):**
```http
HTTP/1.1 201 Created
Content-Type: application/json; charset=utf-8
Date: Wed, 02 Dec 2026 03:20:00 GMT

{
  "id": 42,
  "judul": "Catatan Rapat Senin",
  "isi": "Rilis versi 2 hari Jumat"
}
```

---

### D. Perjalanan Sebuah Request (Pengecekan Header di Server)

1. Pengguna yang sudah login menekan tombol **Simpan Catatan** di React.
2. React mengirim `POST /api/notes` dengan Header `Content-Type: application/json` dan `Authorization: Bearer <token>`.
3. Satpam server memeriksa Header `Authorization` dulu → token valid!
4. Server melihat Header `Content-Type: application/json` → menyalakan pembaca JSON → berhasil membaca `"judul"` dan `"isi"` dari Body.
5. Server menyimpan catatan ke database dan membalas `201 Created` + Header `Content-Type: application/json`.

---

## 4. Praktik Langsung di Postman / Thunder Client

Mari buktikan sendiri **apa yang terjadi jika kita lupa `Content-Type: application/json`** di `https://jsonplaceholder.typicode.com/posts`!

### Praktik 1: Sengaja Salah — Mengirim JSON Sebagai `Text` (Tanpa `Content-Type: application/json`)
1. Buat request **`POST`** ke: `https://jsonplaceholder.typicode.com/posts`
2. Klik tab **Body** → pilih **raw** → ubah dropdown format di kanan menjadi **`Text`** (BUKAN JSON!).
3. Ketik di Body:
   ```json
   { "title": "Tes Tanpa Content-Type", "userId": 1 }
   ```
4. **Tebak dulu sebelum klik Send!** Apakah `title` dan `userId` akan muncul di Response Body?
5. Klik **Send**!

**Hasil yang HARUS muncul:**
- **Status:** `201 Created`
- **Body:** Hanya **`{ "id": 101 }`**! Field `title` dan `userId` **hilang tidak terbaca oleh server** karena di tab Headers, `Content-Type` terkirim sebagai `text/plain`!

### Praktik 2: Perbaiki dengan `Content-Type: application/json`
1. Ubah dropdown di tab Body dari `Text` menjadi **`JSON`** (cek tab **Headers**: Postman/Thunder Client otomatis memasang `Content-Type: application/json`!).
2. Klik **Send** lagi!
- **Hasil yang HARUS muncul:** Status `201 Created` dengan Body lengkap: `{ "title": "Tes Tanpa Content-Type", "userId": 1, "id": 101 }`!

---

## 5. Studi Kasus Utama: Amplop & Kartu Akses di Gedung Kantor ("KantorApp")

**Situasi:**
Kamu mengirim laporan harian ke sistem kantor **"KantorApp"** melalui `POST /api/reports`.
- **Skenario Sukses:** Kamu melampirkan `Content-Type: application/json` dan `Authorization: Bearer token_sah_123` → satpam kantor mengenali kartu aksesmu dan staf kantor membaca isi laporan JSON-mu → balasan **`201 Created`**.
- **Skenario Gagal 1 (Lupa kata `Bearer `):** Kamu menulis `Authorization: token_sah_123` (tanpa `Bearer `) → satpam tidak mengenali format kartu akses → balasan **`401 Unauthorized`**.
- **Skenario Gagal 2 (Lupa `Content-Type: application/json`):** Satpam mengizinkan masuk, tapi staf mengira amplopmu berisi teks polos bukan JSON → field `judul` dianggap kosong → balasan **`400 Bad Request`** / **`422 Unprocessable Entity`**.

---

## 6. Kesalahan Umum yang Sering Dialami Pemula

### Kesalahan 1: Lupa `Content-Type: application/json` di `fetch`
- **Gejala:** Server mengembalikan `400`/`422` ("Field wajib kosong") padahal kamu sudah menulis `body: JSON.stringify(data)`.
- **Perbaikan:** Selalu sertakan `headers: { "Content-Type": "application/json" }` pada `POST`, `PUT`, dan `PATCH`.

### Kesalahan 2: Lupa Kata `Bearer` + Spasi pada Header `Authorization`
- **Salah:** `Authorization: eyJhbGci...`
- **Benar:** `Authorization: Bearer eyJhbGci...`

### Kesalahan 3: Salah Ketik Nama Header (*Typo*)
- **Salah:** `ContentType: application/json` atau `Autorization: ...`
- **Benar:** `Content-Type` (pakai tanda hubung) dan `Authorization` (pakai huruf `h`).

### Kesalahan 4: Menaruh API Key Rahasia Secara Langsung di Kode Frontend
- **Risiko:** Semua orang bisa membuka DevTools → Network tab dan menyalin API key pribadimu! Jangan pernah menyimpan rahasia (secret key / password) langsung di kode React.

---

## 7. Hubungan dengan React

Ini pratinjau singkat cara memasang `Content-Type` dan `Authorization` pada `fetch` di React nanti *(pembahasan mendalam di fase berikutnya)*:

```jsx
const kirimLaporan = async (laporan, token) => {
  const response = await fetch("https://api.kantorapp.com/api/reports", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      Accept: "application/json",
      Authorization: `Bearer ${token}`
    },
    body: JSON.stringify(laporan)
  });

  return await response.json();
};
```

---

## 8. Latihan Bertingkat (Di Postman / Thunder Client)

Untuk latihan ini, kita pakai kasus baru: **Inspeksi Header & Autentikasi Tiruan di DummyJSON**.

### Level 1 (Mudah — Meniru Contoh)
Kirim `GET` ke `https://dummyjson.com/products/1`. Setelah mendapat response `200 OK`, buka tab **Headers** di panel Response dan catat isi dari header `content-type` serta `date`!

<details>
<summary>Klik untuk melihat petunjuk Level 1</summary>

Tab **Headers** berada di sebelah tab **Body** pada panel hasil (Response).

</details>

---

### Level 2 (Sedang — Eksperimen `Content-Type` di DummyJSON)
Kirim `POST` ke `https://dummyjson.com/products/add` dengan Body `{ "title": "Pulpen Gel" }`:
1. Pertama kirim dengan format **`Text`** (`text/plain`). Apa yang dikembalikan server?
2. Kedua kirim dengan format **`JSON`** (`application/json`). Bandingkan hasilnya!

<details>
<summary>Klik untuk melihat petunjuk Level 2</summary>

Pada percobaan 1 (`Text`), `title` tidak akan terbaca di response; pada percobaan 2 (`JSON`), `"title": "Pulpen Gel"` muncul lengkap!

</details>

---

### Level 3 (Menantang — Mengirim Header `Authorization` Manual)
Kirim `GET` ke `https://dummyjson.com/auth/me` sambil menambahkan Header manual di tab **Headers**:
- Key: `Authorization` | Value: `Bearer token_asal_asalan_123`
Amati Status Code dan pesan error yang dikembalikan server!

<details>
<summary>Klik untuk melihat petunjuk Level 3</summary>

Server akan membalas `401 Unauthorized` dengan pesan seperti `"Invalid/Expired Token!"` — berbeda dengan pesan `"Access Token is required"` di Materi 4 saat Header kosong!

</details>

---

## 9. Cek Pemahaman

1. **Apa arti Header sebagai *metadata* dalam sebuah HTTP Request/Response?**
2. **Kenapa lupa memasang `Content-Type: application/json` sering membuat data di Body tidak terbaca oleh server?**
3. **Apa perbedaan fungsi antara Header `Content-Type` dan Header `Accept`?**
4. **Ada kesalahan di baris header ini: `Authorization: eyJhbGciOiJIUzI1NiJ9`. Di mana salahnya?**
5. **Jelaskan dengan kata-katamu sendiri:**
   Mengapa kita tidak boleh menyimpan secret API key atau password secara langsung (*hardcode*) di dalam kode frontend React?

---

## 10. Ringkasan Cepat (Cheat Sheet)

1. **Header** adalah *metadata* ("tulisan di luar amplop") pada setiap Request dan Response.
2. **`Content-Type: application/json`** wajib dipasang pada `POST`/`PUT`/`PATCH` agar server tahu Body berisi JSON.
3. **`Accept: application/json`** meminta server agar selalu membalas dalam format JSON.
4. **`Authorization: Bearer <token>`** dipakai untuk mengirim token login (wajib ada kata `Bearer` + 1 spasi!).
5. Di Postman/Thunder Client, memilih `Body → raw → JSON` otomatis memasang `Content-Type: application/json`.
6. Selalu periksa tab **Headers** di panel Response untuk melihat informasi tambahan dari server.
7. Jangan pernah menaruh API key rahasia atau password di kode frontend.

---

### Materi Berikutnya
Di **Materi 6**, kita akan belajar **Body: Format JSON**. Kenapa urutannya begini? Setelah kamu memahami "luar amplop"-nya (Header), sekarang kita buka dan bedah **"isi di dalam amplop"-nya (Body JSON)**—kapan request boleh punya body, aturan ketat JSON vs object JS, serta bagaimana bentuk umum response sukses dan response error dari server!

---

## Kunci Jawaban & Penjelasan Latihan

### Kunci Jawaban Level 1
- `content-type`: `application/json; charset=utf-8`
- `date`: tanggal dan waktu GMT saat server memproses request tersebut.

### Kunci Jawaban Level 2
- Dengan `Text` (`text/plain`): DummyJSON tidak mem-parse body JSON sehingga hanya mengembalikan `{ "id": 195 }` (tanpa `title`).
- Dengan `JSON` (`application/json`): DummyJSON membaca body dan mengembalikan `{ "id": 195, "title": "Pulpen Gel" }`.

### Kunci Jawaban Level 3
- Status Code: **`401 Unauthorized`**
- Body: `{ "message": "Invalid/Expired Token!" }` (server melihat header `Authorization` ada, tetapi tokennya tidak sah!).

### Kunci Jawaban Cek Pemahaman (Nomor 1–4)
1. Header adalah informasi tambahan yang menjelaskan tentang paket request/response (seperti format isi, identitas pengirim, tanggal), bukan isi data utamanya sendiri.
2. Karena banyak server hanya menjalankan parser JSON jika melihat header `Content-Type: application/json`; tanpa itu body dianggap teks polos dan diabaikan.
3. **`Content-Type`** memberi tahu format data yang **sedang kamu kirim** di Body; **`Accept`** memberi tahu format data yang **kamu minta sebagai balasan** dari server.
4. Kurang kata **`Bearer `** (plus 1 spasi) di depan token. Seharusnya: `Authorization: Bearer eyJhbGciOiJIUzI1NiJ9`.
