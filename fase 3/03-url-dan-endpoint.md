# Fase 3 — Materi 3: URL dan Endpoint (Path, Path Parameter, Query String)

> **Studi Kasus Utama:** Toko pakaian online (`/api/products`, `/api/products/5`, `?page=2&search=baju&sort=price`) — membedah anatomi URL, perbedaan *path parameter* vs *query string*, aturan penamaan RESTful, dan *URL encoding*.

---

## 1. Gambaran Besar

Setelah mengenal 5 "kata kerja" HTTP di Materi 2 (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`), sekarang kita perlu tahu cara menuliskan **alamat tujuannya (URL & Endpoint)** dengan tepat. Di toko online sungguhan, kamu tidak selalu ingin mengambil semua 10.000 produk sekaligus—kadang kamu cuma mau 1 produk nomor `5`, atau halaman ke-2 dari produk yang mengandung kata `"baju"` diurutkan dari harga termurah.

Memahami struktur **path**, **path parameter**, dan **query string** membuatmu bisa membaca dokumentasi API mana pun dalam hitungan detik dan menyusun URL dinamis di React (misalnya untuk halaman detail `/produk/:id` dan kotak pencarian) tanpa bingung atau terkena bug karakter aneh seperti spasi dan `&`.

---

## 2. Analogi Dunia Nyata

Bayangkan kamu mengirim kurir ke sebuah **gedung toko pakaian besar** untuk mengambil barang:

| Bagian di Dunia Nyata (Analogi) | Bagian Teknis URL | Contoh di URL |
| --- | --- | --- |
| **Jalur kurir aman terenkripsi** | **Protokol (*Protocol*)** | `https://` |
| **Nama gedung / alamat bangunan** | **Host / Domain** | `api.tokobaju.com` |
| **Lantai & nama ruangan** | **Path** | `/api/products` |
| **Nomor rak / kode barang spesifik** | **Path Parameter** | `/5` (di `/api/products/5`) |
| **Catatan syarat tambahan ke petugas** | **Query String** | `?page=2&search=baju&sort=price` |

---

## 3. Konsep Inti, Langkah demi Langkah

### A. Bedah Anatomi Lengkap Sebuah URL

```text
https://api.tokobaju.com/api/products?page=2&search=baju%20hitam&sort=price
\_____/ \______________/ \__________/ \___________________________________/
Protokol   Host/Domain       Path                Query String
                                       (? = mulai query, & = pemisah antar parameter)
```

Penjelasan tiap bagian:
- **Protokol (`https://`):** Aturan pengiriman data (`https` = versi aman terenkripsi; di komputer lokal saat development biasanya `http://localhost:3000`).
- **Host / Domain (`api.tokobaju.com`):** Alamat server tujuan (kadang diikuti nomor **port** seperti `:5173` atau `:3000`).
- **Path (`/api/products`):** Lokasi sumber daya (*resource*) di dalam server.
- **Endpoint:** Gabungan **Method + Path** (misalnya `GET /api/products/5`).

---

### B. Path Parameter vs Query String

| Aspek | Path Parameter (`/products/5`) | Query String (`?page=2&sort=price`) |
| --- | --- | --- |
| Posisi | Menempel di dalam **path** | Setelah tanda tanya **`?`**, dipisah **`&`** |
| Sifat | **Wajib** (bagian dari identitas alamat) | **Opsional** (boleh dikosongkan) |
| Kegunaan utama | Mengidentifikasi **1 resource spesifik** (biasanya ID) | **Filter, Search, Sort, Pagination** (`page`, `limit`) |
| Contoh | `/api/products/5` (ambil produk ID 5) | `/api/products?category=baju&sort=price` |

---

### C. Aturan Penamaan Endpoint RESTful (Konvensi)

Dalam gaya REST yang baik, **kata kerjanya sudah ada di HTTP Method**, sehingga URL cukup memakai **kata benda jamak** (huruf kecil):
- ✅ **Benar (RESTful):** `GET /api/products`, `POST /api/products`, `DELETE /api/products/5`
- ❌ **Kurang tepat:** `GET /api/getAllProducts`, `POST /api/createProduct`, `GET /api/deleteProduct/5`

> *Catatan Jujur:* Ini adalah **konvensi (kebiasaan baik)**, bukan aturan kaku yang membuat kode error. Di dunia nyata, kamu tetap akan menemui API yang sedikit menyimpang (seperti `dummyjson.com/products/add` di Materi 2). Jadi selalu pahami konvensinya, lalu ikuti dokumentasi API yang sedang kamu pakai!

---

### D. Kenapa Karakter Khusus Perlu Di-Encode (*URL Encoding*)?

URL tidak boleh mengandung spasi mentah atau simbol yang punya arti khusus di URL (seperti `&`, `?`, `#`, `+`).
- Bayangkan pengguna mencari produk bernama **`"kaos & topi"`**.
- Jika langsung ditempel jadi `?search=kaos & topi`, server mengira `&` adalah **pemisah parameter baru**, sehingga `search` cuma terbaca `"kaos "` saja!
- Solusinya adalah **URL Encoding**: mengubah karakter khusus menjadi kode aman:
  - Spasi → **`%20`** (atau `+`)
  - `&` → **`%26`**
  - `#` → **`%23`**
- Hasil aman: `?search=kaos%20%26%20topi`! (Di JavaScript nanti kita cukup pakai fungsi bawaan `encodeURIComponent("kaos & topi")` atau `URLSearchParams`.)

---

### E. Bedah Teks Mentah HTTP Request & Response

**HTTP Request:**
```http
GET /products/search?q=phone&limit=2 HTTP/1.1
Host: dummyjson.com
Accept: application/json
```
- Baris 1: Method `GET`, path `/products/search`, query string `q=phone` dan `limit=2` (minta maksimal 2 hasil saja).

**HTTP Response:**
```http
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "products": [
    { "id": 121, "title": "iPhone 5s", "price": 199.99 },
    { "id": 122, "title": "iPhone 6", "price": 299.99 }
  ],
  "total": 23,
  "skip": 0,
  "limit": 2
}
```
*(Perhatikan: DummyJSON tidak hanya mengirim array `products`, tapi juga metadata pagination `total`, `skip`, dan `limit`!)*

---

### F. Perjalanan Sebuah Request

1. Pengguna mengetik `"baju hitam"` di kotak pencarian halaman ke-2 toko pakaian.
2. Aplikasi React menyusun URL dengan query string ter-encode: `/api/products?page=2&search=baju%20hitam&sort=price`.
3. Server membaca parameter `page`, `search`, dan `sort` dari query string.
4. Server menanyakan ke database: ambil data produk yang cocok `"baju hitam"`, urutkan sesuai `price`, ambil potongan halaman 2.
5. Server membalas `200 OK` berisi JSON produk halaman 2 + info total halaman.
6. React memperbarui tampilan katalog di layar!

---

## 4. Praktik Langsung di Postman / Thunder Client

Mari praktikkan **Path Parameter** dan **Query String** lewat tab **Params** di Postman / Thunder Client pada `https://dummyjson.com`:

### Praktik 1: Mengisi Query String Lewat Tab **Params** (Pagination)
1. Buat request **`GET`** ke: `https://dummyjson.com/products`
2. Klik tab **Params** (di bawah kotak URL).
3. Tambahkan 2 baris Key–Value:
   - Key: `limit` | Value: `3`
   - Key: `skip` | Value: `3`
4. Lihat kotak URL di atas — Postman/Thunder Client **otomatis** menyusunnya menjadi:
   `https://dummyjson.com/products?limit=3&skip=3`
5. **Tebak dulu sebelum klik Send!** Ada berapa produk di dalam array `products`, dan dimulai dari `id` berapa?
6. Klik **Send**!

**Hasil yang HARUS muncul:**
- **Status:** `200 OK`
- **Body:** Array `products` berisi **3 item**, dimulai dari **`id: 4`** (karena `skip=3` melewati ID 1, 2, 3)!

### Praktik 2: Search dengan Spasi (Auto-Encode)
1. Buat request **`GET`** ke: `https://dummyjson.com/products/search`
2. Di tab **Params**, isi: Key `q` | Value `apple watch` (pakai spasi!).
3. Perhatikan URL-nya otomatis menjadi `...search?q=apple%20watch` → klik **Send**!
- **Hasil yang HARUS muncul:** Status `200 OK` berisi produk yang cocok dengan `"apple watch"`.

---

## 5. Studi Kasus Utama: Toko Pakaian Online ("BajuKampus")

**Situasi:**
Tim backend toko pakaian **"BajuKampus"** menyediakan 3 endpoint utama untuk katalog pakaian:
1. `GET /api/products` → mengambil semua pakaian (halaman 1).
2. `GET /api/products/5` → mengambil detail 1 pakaian spesifik (ID `5`).
3. `GET /api/products?page=2&search=baju&sort=price` → mengambil halaman 2 dari pakaian bertuliskan `"baju"`, urut dari harga termurah.

### Skenario Gagal:
1. **Lupa `&` atau Salah Pakai `?` Dua Kali:** Mengirim `/api/products?page=2?sort=price` → server membaca `page` sebagai teks aneh `"2?sort=price"` dan mengembalikan **`400 Bad Request`** (atau mengabaikan `sort`).
2. **Karakter `&` Tidak Di-Encode:** Pengguna mencari merek `"H&M"` tanpa encode → URL menjadi `?search=H&M` → server hanya mencari `"H"` dan menganggap `M` adalah parameter baru yang tidak dikenal!

---

## 6. Kesalahan Umum yang Sering Dialami Pemula

### Kesalahan 1: Memakai Tanda `?` Lebih dari Satu Kali di URL
- **Salah:** `/api/products?page=2?limit=10`
- **Benar:** `/api/products?page=2&limit=10` (`?` hanya sekali di awal query string, selanjutnya selalu `&`).

### Kesalahan 2: Menempelkan Input User Langsung ke URL Tanpa `encodeURIComponent`
- **Gejala:** Pencarian berisi `&`, `#`, atau `+` hasilnya kacau/terpotong.
- **Perbaikan:** Di kode JS/React nanti, bungkus dengan `encodeURIComponent(kataKunci)` atau `new URLSearchParams({ ... })`.

### Kesalahan 3: Salah Nama Key Query Parameter
- **Gejala:** Filter/search tidak berpengaruh (server tetap mengembalikan semua data tanpa error!).
- **Penyebab:** Dokumentasi server meminta `?q=phone`, tapi kamu menulis `?search=phone`.
- **Perbaikan:** Selalu cocokkan nama key query parameter persis dengan dokumentasi API!

### Kesalahan 4: Menaruh Slash `/` Berlebih atau Salah Urutan Path
- **Gejala:** `404 Not Found` (contoh: `/api/products//5`).

---

## 7. Hubungan dengan React

Ini pratinjau singkat bagaimana kamu akan menyusun URL dengan `URLSearchParams` (otomatis menangani `?`, `&`, dan encoding!) di kode React nanti:

```jsx
const cariProduk = async (kataKunci, halaman) => {
  // URLSearchParams otomatis membuat "?q=...&limit=10&skip=..." & auto-encode!
  const params = new URLSearchParams({
    q: kataKunci,
    limit: 10,
    skip: (halaman - 1) * 10
  });

  const response = await fetch(`https://dummyjson.com/products/search?${params}`);
  const data = await response.json();
  return data.products;
};
```

---

## 8. Latihan Bertingkat (Di Postman / Thunder Client)

Untuk latihan ini, kita pakai kasus baru: **Menjelajahi Data Artikel & Komentar Blog di JSONPlaceholder + Sort di DummyJSON**.

### Level 1 (Mudah — Meniru Contoh)
Gunakan tab **Params** di Postman/Thunder Client untuk mengirim `GET` ke `https://jsonplaceholder.typicode.com/posts` dengan query `userId=2`. Berapa jumlah artikel yang dikembalikan untuk `userId` 2?

<details>
<summary>Klik untuk melihat petunjuk Level 1</summary>

URL akhirnya harus `https://jsonplaceholder.typicode.com/posts?userId=2`.

</details>

---

### Level 2 (Sedang — Nested Path Parameter)
Kirim `GET` ke `https://jsonplaceholder.typicode.com/posts/3/comments`.
1. Bagian mana yang merupakan **path parameter**?
2. Berapa jumlah komentar yang ada pada artikel nomor `3`?

<details>
<summary>Klik untuk melihat petunjuk Level 2</summary>

Angka `3` di antara `/posts/` dan `/comments` adalah path parameter yang merujuk pada ID artikel.

</details>

---

### Level 3 (Menantang — Tanpa Panduan Langkah)
Gunakan dokumentasi DummyJSON (`https://dummyjson.com/products`) untuk menyusun 1 request `GET` dengan 3 query parameter sekaligus:
- `limit`: `3`
- `sortBy`: `price`
- `order`: `asc`
Kirim request tersebut dan catat nama & harga 3 produk termurah yang dikembalikan!

<details>
<summary>Klik untuk melihat petunjuk Level 3</summary>

URL akhirnya: `https://dummyjson.com/products?limit=3&sortBy=price&order=asc`.

</details>

---

## 9. Cek Pemahaman

1. **Pada URL `https://api.tokobaju.com/api/products/12?color=blue&size=L`, sebutkan mana protokol, host, path parameter, dan query string-nya!**
2. **Apa yang salah dengan URL `/api/products?page=1?limit=10`?**
3. **Kenapa endpoint `DELETE /api/products/5` lebih sesuai kaidah REST daripada `GET /api/deleteProduct?id=5`?**
4. **Apa yang terjadi jika kata pencarian `"Hitam & Putih"` ditempelkan mentah ke `?search=Hitam & Putih` tanpa URL encoding?**
5. **Jelaskan dengan kata-katamu sendiri:**
   Kapan kita memakai **Path Parameter** dan kapan kita memakai **Query String**?

---

## 10. Ringkasan Cepat (Cheat Sheet)

1. Anatomi URL: **`protokol://host/path?query1=nilai1&query2=nilai2`**.
2. **Path Parameter** (`/products/5`): wajib, untuk memilih **1 resource spesifik** (biasanya ID).
3. **Query String** (`?page=2&sort=price`): opsional, untuk **filter, search, sort, dan pagination**.
4. Query string selalu diawali satu tanda **`?`**, dan tiap pasangan parameter dipisah **`&`**.
5. Konvensi RESTful: pakai **kata benda jamak** (`/products`), bukan kata kerja (`/getProducts`).
6. Karakter khusus (spasi → `%20`, `&` → `%26`, `#` → `%23`) wajib di-encode memakai `encodeURIComponent` atau `URLSearchParams`.
7. Di Postman/Thunder Client, gunakan tab **Params** agar `?`, `&`, dan encoding otomatis ditangani dengan rapi!

---

### Materi Berikutnya
Di **Materi 4**, kita akan belajar **HTTP Status Code (`200`, `201`, `204`, `400`, `401`, `403`, `404`, `422`, `500`)**. Kenapa urutannya begini? Setelah kamu bisa menyusun Method dan URL dengan benar, kamu wajib bisa membaca "bahasa kode angka" balasan server agar langsung tahu siapa yang salah (client atau server) dan pesan apa yang harus ditampilkan ke pengguna di React!

---

## Kunci Jawaban & Penjelasan Latihan

### Kunci Jawaban Level 1
- Status `200 OK`, mengembalikan **10 artikel** (ID 11 sampai 20) yang semuanya memiliki `"userId": 2`.

### Kunci Jawaban Level 2
1. Path parameter-nya adalah **`3`** (ID artikel).
2. Status `200 OK`, mengembalikan **5 komentar** yang semuanya memiliki `"postId": 3`.

### Kunci Jawaban Level 3
- URL: `https://dummyjson.com/products?limit=3&sortBy=price&order=asc`
- Status `200 OK`, mengembalikan 3 produk termurah yang tersusun dari harga paling kecil ke besar (periksa field `title` dan `price` langsung di response Postman/Thunder Client-mu).

### Kunci Jawaban Cek Pemahaman (Nomor 1–4)
1. **Protokol:** `https://`, **Host:** `api.tokobaju.com`, **Path Parameter:** `12`, **Query String:** `color=blue&size=L`.
2. Memakai tanda `?` dua kali! Seharusnya `/api/products?page=1&limit=10`.
3. Karena kaidah REST menggunakan **HTTP Method** sebagai kata kerja (`DELETE`) dan **URL** sebagai kata benda jamak (`/products/5`), serta tidak boleh memakai `GET` untuk menghapus data.
4. Server mengira tanda `&` adalah pemisah parameter baru, sehingga `search` terpotong hanya menjadi `"Hitam "` dan `"Putih"` dianggap parameter terpisah!
