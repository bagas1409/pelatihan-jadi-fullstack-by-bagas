# Fase 3 — Materi 12: Membaca Network Tab di Browser (DevTools)

> **Studi Kasus Utama:** Membuka situs nyata yang memuat data dari API dan menginspeksi lalu lintas request di **DevTools Network Tab** (filter `Fetch/XHR`, `Headers`, `Payload`, `Preview`/`Response`, `Timing`, serta melacak error CORS di `Console`).

---

## 1. Gambaran Besar

Postman dan Thunder Client luar biasa untuk menguji API secara terpisah. Tapi begitu kode `fetch` nanti sudah berjalan di dalam aplikasi React-mu, kamu butuh cara untuk **mengintip secara langsung apa yang benar-benar dikirim dan diterima oleh browser**!

Di sinilah **Network Tab di Browser DevTools** menjadi senjata debugging nomor satu bagi setiap developer frontend. Dengan menguasai Network Tab, dalam 10 detik saja kamu bisa langsung membuktikan apakah sebuah bug berasal dari URL yang salah, Payload yang keliru, token yang lupa terpasang, error CORS, atau server backend yang sedang mengembalikan `500`!

---

## 2. Analogi Dunia Nyata

Bayangkan **ruang kendali CCTV di bandara** yang memantau setiap pesawat (request) yang lepas landas dan mendarat:

| Bagian di Ruang Kendali (Analogi) | Bagian di Browser DevTools | Kegunaan |
| --- | --- | --- |
| **Layar CCTV lalu lintas data** | **Tab Network** | Merekam setiap request yang dikirim browser secara *real-time*. |
| **Filter khusus pesawat kargo API** | **Filter `Fetch/XHR`** | Menyaring agar hanya menampilkan request API (menyembunyikan gambar/CSS/font). |
| **Manifes penerbangan (tujuan, status, izin)** | **Sub-tab `Headers`** | Melihat Request URL, Method, Status Code, Request & Response Headers. |
| **Daftar isi kargo yang dikirim keluar** | **Sub-tab `Payload`** | Melihat Query String dan Body JSON yang **kamu kirim** ke server. |
| **Isi paket yang datang (rapi / mentah)** | **Sub-tab `Preview` & `Response`** | Melihat JSON balasan server dalam bentuk pohon rapi (`Preview`) atau teks mentah (`Response`). |
| **Stopwatch durasi perjalanan** | **Sub-tab `Timing`** | Melihat berapa lama server memproses dan mengirim balasan. |
| **Alarm pengeras suara saat ada blokir** | **Tab `Console`** | Menampilkan pesan merah detail, termasuk penyebab pasti error **CORS**! |

---

## 3. Konsep Inti, Langkah demi Langkah

### A. Peta Tampilan Network Tab di Chrome / Edge DevTools

Tekan **`F12`** (atau klik kanan halaman → **Inspect**) → klik tab **Network** → klik tombol filter **`Fetch/XHR`**:

```text
+------------------------------------------------------------------------------+
| [● Record] [🚫 Clear] [✓ Preserve log]  Filter: [All] [Fetch/XHR*] [JS] [CSS]|
+-----------------------------+------------------------------------------------+
| Name         Status  Time   | [Headers] [Payload] [Preview] [Response] [Timing]
|-----------------------------+------------------------------------------------|
| posts?user.. 200     180ms  | General:                                       |
| auth/me      401     120ms  |   Request URL: https://dummyjson.com/auth/me   |
| products/add 201     210ms  |   Request Method: GET                          |
|                             |   Status Code: 401 Unauthorized                |
+-----------------------------+------------------------------------------------+
```

Penjelasan fitur-fitur penting:
1. **Filter `Fetch/XHR`:** Wajib diklik! Tanpa ini, tab Network akan penuh dengan ratusan file `.png`, `.css`, dan `.js` sehingga request API-mu tenggelam.
2. **Centang `Preserve log`:** Jika dicentang, daftar request **tidak terhapus** ketika halaman berpindah atau me-reload (sangat berguna saat melacak form yang tidak sengaja reload!).
3. **Sub-tab `Headers`:** Menampilkan 3 bagian: *General* (URL, Method, Status), *Response Headers* (termasuk `access-control-allow-origin`), dan *Request Headers* (termasuk `authorization` dan `content-type`).
4. **Sub-tab `Payload`:** Menampilkan apa yang kamu kirim (Query String Parameters & Request Payload JSON).
5. **Sub-tab `Preview` vs `Response`:** `Preview` menampilkan JSON sebagai pohon yang bisa dibuka-tutup (`▸ products: [...]`), sedangkan `Response` menampilkan teks JSON mentah.
6. **Sub-tab `Timing`:** Menampilkan grafik waktu tunggu (*Waiting for server response* = seberapa cepat backend bekerja).

---

### B. Membedah Contoh Isi Sub-tab `Headers` dan `Payload`

Saat kamu mengklik 1 baris request `POST` di Network Tab:
```text
--- SUB-TAB: Headers ---
Request URL: https://dummyjson.com/products/add
Request Method: POST
Status Code: 201 Created
Response Headers:
  access-control-allow-origin: *
  content-type: application/json; charset=utf-8
Request Headers:
  content-type: application/json

--- SUB-TAB: Payload ---
Request Payload:
  { "title": "Mouse Kampus" }
```

---

### C. Perjalanan Debugging Bug API Lewat Network Tab

1. Pengguna mengeluh: *"Tombol Simpan tidak jalan!"*
2. Kamu buka **`F12` → Network → `Fetch/XHR`**, lalu klik ulang tombol **Simpan**.
3. Lihat kolom **Status**: apakah `200/201` (hijau/hitam), `400/401/404/422` (merah), `500` (merah), atau `(failed) CORS error`?
4. Jika `400`/`422`: buka **Payload** (cek apakah data yang dikirim sudah sesuai) lalu buka **Preview** (baca pesan error spesifik dari server!).
5. Jika `401`: buka **Headers → Request Headers** (cek apakah `Authorization: Bearer ...` sudah terpasang!).
6. Jika `CORS error`: buka tab **Console** untuk membaca pesan lengkap origin mana yang ditolak!

---

## 4. Praktik Langsung di Browser DevTools

Mari praktikkan langsung di browser Chrome / Edge tanpa perlu menulis proyek React dulu!

### Praktik 1: Melihat Request `GET` di Situs Nyata JSONPlaceholder
1. Buka tab browser baru menuju: **`https://jsonplaceholder.typicode.com`**
2. Tekan **`F12`** → klik tab **Network** → klik tombol filter **`Fetch/XHR`**.
3. Gulir sedikit halaman JSONPlaceholder sampai ketemu kotak **"Try it"** yang ada tombol hijau **"Run script"**.
4. **Tebak dulu sebelum klik!** Request ke endpoint apa yang akan muncul di tab Network, dan berapa Status Code-nya?
5. Klik tombol **"Run script"**!

**Hasil yang HARUS muncul:**
- Di daftar Network langsung muncul baris baru bernama **`1`** (URL lengkapnya `https://jsonplaceholder.typicode.com/todos/1`) dengan Status **`200`**!
- Klik baris **`1`** tersebut:
  - Buka **Headers** → lihat `Request Method: GET` dan `Status Code: 200`.
  - Buka **Preview** → lihat object `{ completed: false, id: 1, title: "delectus aut autem", userId: 1 }`.
  - Buka **Timing** → lihat berapa milidetik total waktu request-nya.

### Praktik 2: Melihat Request Error `401` di Network Tab
1. Masih di DevTools yang sama, klik tab **Console** (biarkan tab Network tetap merekam), ketik perintah ini lalu tekan **Enter**:
   ```js
   fetch("https://dummyjson.com/auth/me")
   ```
2. Kembali ke tab **Network** → kamu akan langsung melihat baris merah **`me`** dengan Status **`401`**!
3. Klik baris **`me`** → buka **Preview** → terbaca jelas `{ message: "Access Token is required" }`!

---

## 5. Studi Kasus Utama: Mendiagnosis 3 Bug API Nyata di DevTools

**Situasi:**
Kamu sedang menguji situs demo/aplikasi React yang mengambil data produk, lalu menemukan 3 masalah berbeda. Begini cara mendiagnosisnya dalam hitungan detik memakai Network Tab:

1. **Kasus 1 — Layar Kosong Padahal Status `200 OK`:**
   Buka **Preview** di Network Tab → ternyata bentuk response DummyJSON adalah `{ products: [...], total: 194 }`, bukan langsung array `[...]`! Jadi di React harus akses `data.products`, bukan `data`!
2. **Kasus 2 — Submit Form Gagal (`400 Bad Request`):**
   Buka **Payload** → ternyata kamu mengirim `{ "user": "emilys" }`, padahal di **Preview** server membalas `{ "message": "Username and password required" }` (nama field-nya harus `"username"`, bukan `"user"`!).
3. **Kasus 3 — Request Merah `(failed) / CORS error`:**
   Buka tab **Console** → terbaca jelas `blocked by CORS policy: No 'Access-Control-Allow-Origin' header` → kamu langsung tahu ini urusan konfigurasi CORS di backend (Materi 7)!

---

## 6. Kesalahan Umum yang Sering Dialami Pemula

1. **Membuka tab Network *setelah* request terjadi lalu bingung kenapa kosong:** Network Tab **hanya merekam saat tab-nya terbuka**! Solusi: klik ulang tombolnya atau **Refresh halaman (`F5`)** setelah Network Tab dibuka.
2. **Lupa klik filter `Fetch/XHR`:** Pusing mencari 1 request API di tengah 200 file gambar/CSS/font.
3. **Tidak mengecek tab `Payload` dan `Preview`:** Cuma melihat tulisan merah di Console tanpa melihat apa yang sebenarnya dikirim ke server dan apa jawaban persis dari server.
4. **Lupa tombol Clear (`🚫`) sebelum mengetes aksi baru:** Daftar penuh request lama sehingga salah mengklik baris request!

---

## 7. Hubungan dengan React

Saat kamu mulai menulis kode `fetch` di React nanti, kebiasaan terbaik adalah selalu membuka DevTools → Network → `Fetch/XHR` di samping layar browsermu:

```jsx
// Setiap kali fungsi ini dipanggil di React, baris request-nya LANGSUNG
// muncul di Network Tab -> Fetch/XHR lengkap dengan Headers, Payload, & Preview!
const cekProduk = async () => {
  const res = await fetch("https://dummyjson.com/products/1");
  const data = await res.json();
  console.log(data.title);
};
```

---

## 8. Latihan Bertingkat (Di Browser DevTools)

Untuk latihan ini, buka `https://jsonplaceholder.typicode.com` (atau halaman kosong mana pun) dengan **`F12` → Network → `Fetch/XHR`** terbuka!

### Level 1 (Mudah — Meniru Contoh)
Dari tab **Console**, jalankan `fetch("https://jsonplaceholder.typicode.com/users/1")`. Pindah ke tab **Network**, klik baris **`1`**, lalu catat:
1. `Status Code` di tab **Headers**.
2. Isi `email` dan `address.city` di tab **Preview**.

<details>
<summary>Klik untuk melihat petunjuk Level 1</summary>

Di tab **Preview**, klik panah kecil `▸` di samping `address` untuk membuka object bersarangnya!

</details>

---

### Level 2 (Sedang — Inspeksi `Payload` Query String)
Dari tab **Console**, jalankan:
```js
fetch("https://dummyjson.com/products/search?q=laptop&limit=2")
```
Klik baris request-nya di tab **Network**, lalu periksa:
1. Di tab **Payload**, parameter apa saja yang terdeteksi di bagian *Query String Parameters*?
2. Di tab **Preview**, berapa jumlah item di dalam array `products`?

<details>
<summary>Klik untuk melihat petunjuk Level 2</summary>

Tab **Payload** akan menampilkan `q: laptop` dan `limit: 2` secara rapi.

</details>

---

### Level 3 (Menantang — Mengamati Preflight `OPTIONS` + `POST` di Network Tab!)
Dari tab **Console**, jalankan request `POST` berikut:
```js
fetch("https://dummyjson.com/products/add", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ title: "Uji Network Tab", price: 50000 })
})
```
Amati tab **Network** (`Fetch/XHR`):
1. Apakah muncul request **`OPTIONS` (Preflight)** sebelum `POST`?
2. Klik baris **`POST` (`add`)** → periksa isi **Payload** dan **Response**!

<details>
<summary>Klik untuk melihat petunjuk Level 3</summary>

Karena lintas origin + `Content-Type: application/json`, browser otomatis mengirim preflight `OPTIONS` dulu (`204`), baru mengirim `POST` (`201`) dengan Payload `{ title: "Uji Network Tab", price: 50000 }`!

</details>

---

## 9. Cek Pemahaman

1. **Kenapa kita wajib menyalakan filter `Fetch/XHR` saat melacak bug API di Network Tab?**
2. **Kamu membuka Network Tab setelah halaman selesai loading, tapi daftarnya kosong. Apa yang harus kamu lakukan?**
3. **Di sub-tab mana kamu melihat data yang KAMU KIRIM ke server, dan di sub-tab mana kamu melihat JSON balasan DARI server?**
4. **Apa fungsi centang `Preserve log` di Network Tab?**
5. **Jelaskan dengan kata-katamu sendiri:**
   Jika suatu hari di proyek React-mu tombol "Simpan" diklik tapi data tidak tersimpan, sebutkan 3 langkah urutan pengecekan yang akan kamu lakukan di Browser DevTools!

---

## 10. Ringkasan Cepat (Cheat Sheet)

1. Buka DevTools dengan **`F12`** → tab **Network** → klik filter **`Fetch/XHR`**.
2. Network Tab **hanya merekam saat terbuka** — klik ulang tombol atau Refresh (`F5`) jika kosong.
3. **`Headers`**: cek URL, Method, Status Code, `Authorization`, `Content-Type`, dan `Access-Control-Allow-Origin`.
4. **`Payload`**: cek Query String & Body JSON yang **kamu kirim** ke server.
5. **`Preview` / `Response`**: cek isi JSON balasan **dari server** (cocok untuk memastikan struktur & pesan error).
6. **`Timing`**: cek apakah server lambat merespons.
7. Cek tab **`Console`** jika di Network muncul status merah **`CORS error`** untuk melihat detail penyebabnya!

---

### Materi Berikutnya
Selamat—seluruh **Bagian B (Praktik Alat: Postman, Thunder Client, & DevTools)** sudah tuntas! Sekarang kita masuk ke **Bagian C: Pengujian Standar Lulus**, dimulai dari **Materi 13: Alur Lengkap — Dari Tombol "Simpan" sampai Data Tersimpan di Server** (menyatukan seluruh pengetahuan Fase 1, 2, dan 3 menjadi satu peta utuh!).

---

## Kunci Jawaban & Penjelasan Latihan

### Kunci Jawaban Level 1
1. Status Code: **`200`**
2. `email`: `"Sincere@april.biz"`, `address.city`: `"Gwenborough"`

### Kunci Jawaban Level 2
1. *Query String Parameters* di tab **Payload**: `q: laptop` dan `limit: 2`.
2. Di tab **Preview**: array `products` berisi **2 item** (sesuai `limit=2`).

### Kunci Jawaban Level 3
1. Ya, browser mengirim request **`OPTIONS`** (*preflight*) terlebih dahulu (status `204`), diikuti request **`POST`** (status `201`).
2. Di tab **Payload** terlihat `{ title: "Uji Network Tab", price: 50000 }`, dan di tab **Response** terlihat balasan DummyJSON lengkap dengan `"id": 195`.

### Kunci Jawaban Cek Pemahaman (Nomor 1–4)
1. Agar daftar hanya menampilkan request API (`fetch`/XHR) dan menyembunyikan ratusan file statis seperti gambar, CSS, dan font.
2. **Refresh halaman (`F5`)** atau klik ulang tombol pemicu request saat tab Network sudah terbuka.
3. Data yang kita kirim dilihat di sub-tab **`Payload`**; JSON balasan dari server dilihat di sub-tab **`Preview`** (pohon rapi) atau **`Response`** (teks mentah).
4. Menjaga agar log daftar request tidak ikut terhapus ketika halaman berpindah atau me-reload.
