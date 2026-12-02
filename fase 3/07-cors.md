# Fase 3 — Materi 7: CORS (Kenapa Browser Memblokir Request?)

> **Studi Kasus Utama:** Aplikasi React di `http://localhost:5173` memanggil API di domain/port lain — memahami *origin*, *same-origin policy*, *preflight request (`OPTIONS`)*, header `Access-Control-Allow-Origin`, dan kenapa Postman tidak terkena CORS.

---

## 1. Gambaran Besar

Hampir setiap mahasiswa yang pertama kali menyambungkan React (`http://localhost:5173`) ke REST API pasti pernah mengalami momen frustrasi ini: **request-nya 100% sukses (`200 OK`) di Postman, tetapi begitu dipanggil dari React, muncul tulisan merah seram `"blocked by CORS policy"` di Console browser!**

**CORS** (*Cross-Origin Resource Sharing*) sebenarnya bukan bug, melainkan mekanisme keamanan milik **browser** untuk melindungi pengguna dari situs web jahat. Jika kamu paham bagaimana CORS bekerja—dan sadar bahwa **solusi aslinya ada di backend (atau proxy saat development), BUKAN di kode `fetch` React**—kamu akan hemat berjam-jam waktu debugging di fase berikutnya!

---

## 2. Analogi Dunia Nyata

Bayangkan **satpam gedung yang sangat ketat (= Browser)** menjaga gedung tempat aplikasimu tinggal (`http://localhost:5173`):

| Bagian di Dunia Nyata (Analogi) | Istilah Teknis Aslinya | Penjelasan |
| --- | --- | --- |
| **Alamat lengkap gedung asal (jalan + nama + nomor pintu)** | **Origin** | Gabungan **Protokol + Host + Port** (`http://localhost:5173`). |
| **Satpam gedung yang hanya menjaga browser** | **Browser (*Same-Origin Policy*)** | Aturan keamanan yang memblokir akses ke gedung lain tanpa izin. |
| **Satpam menelepon gedung tujuan dulu sebelum paket besar dikirim** | **Preflight Request (`OPTIONS`)** | Request izin otomatis sebelum `POST`/`PUT`/`DELETE` JSON dikirim. |
| **Surat izin resmi dari gedung tujuan** | **`Access-Control-Allow-Origin`** | Header balasan dari server yang mengizinkan origin kita. |
| **Kurir pribadi di luar gedung yang tidak lewat satpam** | **Postman / Thunder Client** | Alat uji bukan browser → **TIDAK terkena blokir CORS!** |

---

## 3. Konsep Inti, Langkah demi Langkah

### A. Apa itu *Origin*? (Protokol + Host + Port)

Dua alamat disebut **Same-Origin** hanya jika **KETIGANYA persis sama**. Beda 1 saja = **Cross-Origin**!

| Alamat Asal (React) | Alamat Tujuan (API) | Sama Origin? | Alasan |
| --- | --- | --- | --- |
| `http://localhost:5173` | `http://localhost:5173/api` | **YA (Same)** | Protokol, host, dan port sama persis. |
| `http://localhost:5173` | `http://localhost:3000/api` | **TIDAK (Cross)** | **Port berbeda** (`5173` vs `3000`). |
| `http://tokoku.com` | `https://tokoku.com/api` | **TIDAK (Cross)** | **Protokol berbeda** (`http` vs `https`). |
| `https://tokoku.com` | `https://api.tokoku.com` | **TIDAK (Cross)** | **Host/subdomain berbeda**. |

---

### B. Siapa yang Memblokir? BROWSER, Bukan Server!

> **Catatan Jujur yang Wajib Diingat:**
> 1. **Yang memblokir CORS adalah BROWSER** (Chrome, Edge, Firefox), **bukan server**! Kadang request-nya bahkan tetap sampai ke server, tapi saat balasannya kembali ke browser tanpa surat izin `Access-Control-Allow-Origin`, browser langsung **menahan dan membuang balasannya** agar tidak bisa dibaca oleh kode JavaScript-mu!
> 2. **Postman dan Thunder Client BUKAN browser**, sehingga **tidak menerapkan CORS**. Itulah sebabnya endpoint yang sukses di Postman bisa tiba-tiba kena error CORS di React!

---

### C. Diagram Alur *Preflight Request* (`OPTIONS`)

Untuk request yang memakai `Content-Type: application/json`, header `Authorization`, atau method `PUT`/`PATCH`/`DELETE`, browser diam-diam mengirim **ketukan izin (`OPTIONS`)** dulu sebelum mengirim request aslinya:

```text
React (localhost:5173)                    Server (api.tokoku.com)
        |                                            |
        |-- 1. OPTIONS /api/orders (Preflight) ----->|  "Boleh kirim POST + JSON?"
        |<-- 2. 204 + Access-Control-Allow-Origin ---|  "Boleh! Ini surat izinnya."
        |                                            |
        |-- 3. POST /api/orders (Request Asli) ----->|  Kirim data JSON sebenarnya
        |<-- 4. 201 Created + JSON Response ---------|  Data diterima React!
```

---

### D. Bedah Teks Mentah Preflight `OPTIONS` dan Balasannya

**Request Preflight (Dikirim Otomatis oleh Browser):**
```http
OPTIONS /api/orders HTTP/1.1
Host: api.tokoku.com
Origin: http://localhost:5173
Access-Control-Request-Method: POST
Access-Control-Request-Headers: content-type, authorization
```

**Response Izin dari Server (Agar CORS Lolos):**
```http
HTTP/1.1 204 No Content
Access-Control-Allow-Origin: http://localhost:5173
Access-Control-Allow-Methods: GET, POST, PUT, PATCH, DELETE
Access-Control-Allow-Headers: Content-Type, Authorization
```
*(Jika server ingin mengizinkan semua website publik seperti JSONPlaceholder/DummyJSON, server mengirim `Access-Control-Allow-Origin: *`.)*

---

### E. Di Mana Solusi CORS yang Sebenarnya?

- **Solusi permanen (Produksi):** **Di sisi BACKEND!** Tim backend harus menambahkan domain frontend (misal `http://localhost:5173` atau `https://tokoku.com`) ke daftar izin header `Access-Control-Allow-Origin` di server.
- **Solusi sementara saat development lokal:** Jika backend bukan buatanmu dan belum mengizinkan `localhost:5173`, kamu bisa memakai **Proxy di Vite (`vite.config.js`)** agar browser mengira request dikirim ke origin yang sama!

---

### F. Perjalanan Sebuah Request Lintas Origin

1. React di `http://localhost:5173` memanggil `POST https://api.tokoku.com/orders` dengan JSON + token.
2. Browser sadar origin berbeda → otomatis mengirim `OPTIONS` (preflight) dulu.
3. Server membalas `204` dengan header `Access-Control-Allow-Origin: http://localhost:5173`.
4. Satpam browser menyetujui → browser langsung mengirim `POST` aslinya.
5. Server memproses pesanan dan membalas `201 Created` + header `Access-Control-Allow-Origin`.
6. Browser menyerahkan data JSON tersebut ke React!

---

## 4. Praktik Langsung di Postman / Thunder Client

Meski Postman tidak memblokir CORS, kita tetap bisa **mengintip surat izin header CORS** yang dikirim oleh DummyJSON dan JSONPlaceholder!

1. Buat request **`OPTIONS`** ke: `https://dummyjson.com/products/add`
2. Klik tab **Headers**, tambahkan 2 baris:
   - Key: `Origin` | Value: `http://localhost:5173`
   - Key: `Access-Control-Request-Method` | Value: `POST`
3. **Tebak dulu sebelum klik Send!** Di panel Response → tab **Headers**, header izin apa yang akan dikirim kembali oleh DummyJSON?
4. Klik **Send**!

**Hasil yang HARUS muncul:**
- **Status:** `204 No Content` (atau `200 OK`)
- Di tab **Response Headers**, kamu akan melihat:
  - `access-control-allow-origin: http://localhost:5173` (atau `*`)
  - `access-control-allow-methods: ...`
*(Inilah alasan mengapa DummyJSON dan JSONPlaceholder bisa langsung dipanggil dari React `localhost:5173` tanpa error CORS!)*

---

## 5. Studi Kasus Utama: React (`localhost:5173`) Memanggil API di Port/Domain Lain

**Situasi:**
Kamu menjalankan React di `http://localhost:5173` dan memanggil API buatan teman backend-mu di `http://localhost:3000/api/products`.

- **Skenario Gagal (Backend Lupa Atur CORS):**
  - Di Postman: `GET http://localhost:3000/api/products` → **`200 OK`** lancar!
  - Di React (Chrome): Console langsung merah:
    `Access to fetch at 'http://localhost:3000/api/products' from origin 'http://localhost:5173' has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present on the requested resource.`
  - **Penyebab:** Port berbeda (`5173` vs `3000`) dan backend temanmu belum mengirim header `Access-Control-Allow-Origin: http://localhost:5173`.
- **Skenario Sukses:** Teman backend menambahkan middleware CORS untuk mengizinkan `http://localhost:5173` → seketika itu juga request di React langsung sukses!

---

## 6. Kesalahan Umum yang Sering Dialami Pemula

### Kesalahan 1: Menambahkan `mode: "no-cors"` di `fetch()`
- **Gejala:** Error merah di Console memang hilang, **tapi `response.json()` gagal / kosong (*opaque response*)**!
- **Penyebab:** `no-cors` melarang JavaScript membaca isi balasan server. Jangan pernah pakai `no-cors` untuk mengambil JSON API!

### Kesalahan 2: Mengira Solusinya Ada di Kode Frontend `fetch()`
- **Penyebab:** Menambahkan `Access-Control-Allow-Origin` di **Request Header** frontend **tidak ada gunanya**—header izin itu harus datang dari **Response Header server**!

### Kesalahan 3: Mengandalkan Ekstensi Chrome "Allow CORS"
- **Bahaya:** Aplikasi cuma jalan di laptopmu sendiri, tapi tetap rusak di HP/laptop dosen atau pengguna lain!

### Kesalahan 4: Lupa Mengizinkan Header `Authorization` di Backend
- **Gejala:** `GET` biasa lolos CORS, tapi begitu tambah header `Authorization: Bearer ...` langsung diblokir preflight!
- **Penyebab:** Backend lupa memasukkan `Authorization` di `Access-Control-Allow-Headers`.

---

## 7. Hubungan dengan React

Ini pratinjau singkat **Vite Proxy** di `vite.config.js` (solusi resmi saat development lokal jika backend belum mengatur CORS):

```js
// vite.config.js (hanya untuk development lokal!)
export default {
  server: {
    proxy: {
      // Request dari React ke "/api/products" otomatis diteruskan oleh server Vite
      // ke "http://localhost:3000/api/products" (tanpa lewat blokir CORS browser!)
      "/api": "http://localhost:3000"
    }
  }
};
```

---

## 8. Latihan Bertingkat

### Level 1 (Mudah — Menentukan Same-Origin vs Cross-Origin)
Tentukan apakah pasangan URL berikut **Same-Origin** atau **Cross-Origin** terhadap `http://localhost:5173`:
1. `http://localhost:5173/dashboard`
2. `https://localhost:5173/dashboard`
3. `http://localhost:8000/api/users`
4. `http://127.0.0.1:5173/dashboard`

<details>
<summary>Klik untuk melihat petunjuk Level 1</summary>

Bandingkan ketiganya: protokol, host (teks `localhost` vs `127.0.0.1` dianggap host berbeda!), dan port.

</details>

---

### Level 2 (Sedang — Mengintip Header CORS di Postman/Thunder Client)
Kirim **`GET`** ke `https://jsonplaceholder.typicode.com/users/1` dengan menambahkan Request Header `Origin: http://localhost:5173`. Buka tab **Response Headers** dan catat nilai `access-control-allow-origin`!

<details>
<summary>Klik untuk melihat petunjuk Level 2</summary>

JSONPlaceholder mengizinkan semua origin, sehingga `access-control-allow-origin` akan bernilai `http://localhost:5173` atau `*`.

</details>

---

### Level 3 (Menantang — Mendiagnosis Kasus Nyata)
Temanmu mengeluh: *"Aneh banget! Aku tes `POST http://localhost:4000/api/login` di Thunder Client dapat `200 OK`, tapi pas aku panggil dari React `http://localhost:5173`, muncul error CORS di console!"*
Tuliskan 2 hal yang harus kamu jelaskan ke temanmu:
1. Kenapa bisa sukses di Thunder Client tapi gagal di browser?
2. Di mana perbaikan yang benar harus dilakukan?

<details>
<summary>Klik untuk melihat petunjuk Level 3</summary>

Ingat: Thunder Client bukan browser (tidak terkena CORS), dan solusi aslinya ada di backend (`localhost:4000`) untuk mengizinkan origin `http://localhost:5173` (atau pakai Vite proxy saat development).

</details>

---

## 9. Cek Pemahaman

1. **Tiga bagian apa saja yang membentuk sebuah *Origin*?**
2. **Siapa yang sebenarnya memblokir request saat terjadi error CORS: Browser atau Server?**
3. **Kenapa Postman dan Thunder Client TIDAK pernah terkena error CORS?**
4. **Apa itu *Preflight Request* (`OPTIONS`), dan kapan browser mengirimkannya?**
5. **Jelaskan dengan kata-katamu sendiri:**
   Jika kamu terkena error CORS saat memanggil API di React, kenapa menambahkan `mode: "no-cors"` bukan solusi yang benar, dan di mana solusi sebenarnya berada?

---

## 10. Ringkasan Cepat (Cheat Sheet)

1. **Origin** = **Protokol + Host + Port** (beda salah satu saja = *Cross-Origin*).
2. **CORS** adalah mekanisme keamanan milik **browser**, bukan server.
3. **Postman / Thunder Client bukan browser**, sehingga tidak terkena blokir CORS.
4. **Preflight (`OPTIONS`)** adalah request izin otomatis dari browser sebelum mengirim request seperti `POST` JSON atau yang membawa `Authorization`.
5. Server memberi izin lewat Response Header **`Access-Control-Allow-Origin`**, **`Access-Control-Allow-Methods`**, dan **`Access-Control-Allow-Headers`**.
6. **Solusi CORS ada di BACKEND** (atau **Vite Proxy** khusus saat development lokal)—bukan `mode: "no-cors"`!
7. Jangan pernah mengandalkan ekstensi browser pematikan CORS untuk aplikasi produksi.

---

### Materi Berikutnya
Di **Materi 8** (materi teori terakhir di Bagian A!), kita akan belajar **Autentikasi: JWT, Access Token vs Refresh Token (Konsep Saja)**. Kenapa urutannya begini? Setelah paham keamanan lintas-origin (CORS), sekarang kita melengkapi pemahaman keamanan **identitas pengguna** di REST API—bagaimana alur login menghasilkan token JWT, bedanya *access token* vs *refresh token*, dan kenapa payload JWT tidak boleh berisi data rahasia!

---

## Kunci Jawaban & Penjelasan Latihan

### Kunci Jawaban Level 1
1. **Same-Origin** (protokol, host, port sama persis).
2. **Cross-Origin** (protokol beda: `http` vs `https`).
3. **Cross-Origin** (port beda: `5173` vs `8000`).
4. **Cross-Origin** (host beda: `localhost` vs `127.0.0.1`).

### Kunci Jawaban Level 2
- Response Header `access-control-allow-origin` bernilai **`http://localhost:5173`** (atau `*`), yang berarti JSONPlaceholder mengizinkan request dari aplikasi React lokalmu.

### Kunci Jawaban Level 3
1. Thunder Client bukan browser sehingga tidak menerapkan aturan *Same-Origin Policy* / CORS.
2. Perbaikan permanen dilakukan di **backend (`localhost:4000`)** dengan mengirim header `Access-Control-Allow-Origin: http://localhost:5173` (atau sementara menggunakan Vite proxy saat development).

### Kunci Jawaban Cek Pemahaman (Nomor 1–4)
1. **Protokol**, **Host**, dan **Port**.
2. **Browser** (Chrome, Firefox, Edge, Safari).
3. Karena CORS hanya diterapkan oleh browser untuk melindungi sesi pengguna web; Postman/Thunder Client adalah alat uji mandiri, bukan browser.
4. Request pendahuluan otomatis dari browser untuk meminta izin ke server sebelum mengirim request non-sederhana (seperti `POST` dengan `Content-Type: application/json`, header `Authorization`, atau method `PUT`/`PATCH`/`DELETE`).
