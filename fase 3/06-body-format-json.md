# Fase 3 — Materi 6: HTTP Body — Format JSON

> **Studi Kasus Utama:** Formulir pendaftaran akun dan pengiriman data pesanan — kapan request punya body, aturan JSON valid vs objek JavaScript, serta struktur response sukses dan response error.

---

## 1. Gambaran Besar

Di Materi 5 kita sudah membedah "luar amplop"-nya (Header). Sekarang kita buka amplopnya dan membedah **Body**—tempat data utama (seperti isian formulir registrasi atau daftar barang keranjang belanja) dikirim ke server dan diterima kembali dari server dalam format **JSON**.

Meskipun kamu sudah mengenal `JSON.stringify` dan `JSON.parse` di Fase 1, kesalahan kecil pada format JSON (seperti lupa tanda kutip ganda atau kelebihan satu tanda koma di akhir) adalah salah satu penyebab paling sering munculnya error `400 Bad Request`. Memahami bentuk Body request serta pola response sukses/error akan membuatmu jauh lebih cepat saat menguji API di Postman dan mengolah datanya di React nanti.

---

## 2. Analogi Dunia Nyata

Bayangkan kamu mengisi **lembar formulir pesanan barang** lalu memasukkannya ke dalam amplop:

| Bagian di Dunia Nyata (Analogi) | Bagian Teknis HTTP | Penjelasan |
| --- | --- | --- |
| **Kertas formulir di dalam amplop** | **Request Body** | Data lengkap yang dikirim (misal nama, alamat, daftar barang). |
| **Aturan resmi pengisian (tinta hitam, huruf kapital)** | **Sintaks JSON Valid** | Wajib kutip ganda `"..."`, tanpa koma di akhir, tanpa komentar. |
| **Struk bukti pesanan berhasil** | **Response Body Sukses** | Berisi data hasil simpan (termasuk `id` baru dari database). |
| **Surat penolakan bertanda merah** | **Response Body Error** | Berisi `message` dan rincian `errors` kolom mana yang salah. |

---

## 3. Konsep Inti, Langkah demi Langkah

### A. Kapan Request Punya Body, Kapan Tidak?

| HTTP Method | Punya Request Body? | Penjelasan |
| --- | --- | --- |
| **`POST`**, **`PUT`**, **`PATCH`** | **YA** | Karena kamu mengirim data baru atau data perubahan ke server. |
| **`GET`** | **TIDAK** | Hanya meminta data; filter/pencarian dikirim lewat **Query String**. |
| **`DELETE`** | **Umumnya TIDAK** | Cukup taruh ID di **Path Parameter** (`/orders/5`). |

---

### B. Perbedaan JSON vs Objek JavaScript

Ingat dari Fase 1: **JSON** adalah format teks universal yang bisa dibaca oleh semua bahasa pemrograman (JS, Python, PHP, Go, Java). Meski mirip objek JS, aturannya jauh lebih ketat:

| Aturan | Objek JavaScript | JSON Valid |
| --- | --- | --- |
| Tanda kutip pada key | Boleh tanpa kutip (`{ nama: "Dina" }`) | **WAJIB kutip ganda** (`{ "nama": "Dina" }`) |
| Tanda kutip pada string | Boleh `'...'` atau `"..."` | **WAJIB kutip ganda** `"..."` |
| Koma di item terakhir (*trailing comma*) | Boleh (`{ a: 1, }`) | **DILARANG!** (Langsung `SyntaxError` / `400`) |
| Komentar (`// ...`) | Boleh | **DILARANG!** |
| `undefined` & `function` | Boleh | **DILARANG!** (Hanya string, number, boolean, null, array, object) |

---

### C. Struktur Umum Response Sukses vs Response Error

> *Catatan Jujur:* Tidak ada satu bentuk JSON balasan yang wajib di seluruh dunia—tiap tim backend punya gaya sendiri! Namun 2 pola di bawah ini adalah yang paling sering kamu temui:

**1. Contoh Response Sukses (`201 Created`):**
```json
{
  "success": true,
  "message": "Pesanan berhasil dibuat",
  "data": {
    "id": 88,
    "status": "Menunggu Pembayaran",
    "total": 185000
  }
}
```
*(Beberapa API seperti JSONPlaceholder dan DummyJSON langsung mengembalikan object datanya tanpa pembungkus `"data": { ... }`.)*

**2. Contoh Response Error Validasi (`422 Unprocessable Entity` / `400 Bad Request`):**
```json
{
  "success": false,
  "message": "Data pendaftaran tidak valid",
  "errors": {
    "email": "Email sudah terdaftar",
    "password": "Password minimal 6 karakter"
  }
}
```

---

### D. Bedah Teks Mentah HTTP Request & Response (Pesanan Bersarang)

**HTTP Request:**
```http
POST /carts/add HTTP/1.1
Host: dummyjson.com
Content-Type: application/json

{
  "userId": 1,
  "products": [
    { "id": 1, "quantity": 2 },
    { "id": 5, "quantity": 1 }
  ]
}
```
- Baris 5–11: Request Body berbentuk JSON yang berisi angka (`userId`) dan **array of object** (`products`).

**HTTP Response:**
```http
HTTP/1.1 201 Created
Content-Type: application/json; charset=utf-8

{
  "id": 51,
  "products": [ ... ],
  "total": 32.97,
  "userId": 1,
  "totalProducts": 2,
  "totalQuantity": 3
}
```

---

### E. Perjalanan Sebuah Request (Mengirim Pesanan)

1. Pengguna menekan tombol **Checkout** di aplikasi React.
2. React menggabungkan data alamat dan array keranjang menjadi satu object JavaScript, lalu mengubahnya menjadi teks JSON lewat `JSON.stringify(payload)`.
3. Request `POST /api/orders` dikirim dengan Header `Content-Type: application/json` dan teks JSON di Body.
4. Server memvalidasi sintaks JSON (jika rusak → langsung `400 Bad Request`), lalu memvalidasi isi data (jika salah → `422`), lalu menghitung total dan menyimpannya ke database.
5. Server membalas `201 Created` dengan Body JSON struk pesanan baru.
6. React mem-parse JSON tersebut dan menampilkan nomor pesanan ke layar!

---

## 4. Praktik Langsung di Postman / Thunder Client

### Praktik 1: Mengirim JSON Bersarang (Array di Dalam Object) ke DummyJSON
1. Buat request **`POST`** ke: `https://dummyjson.com/carts/add`
2. Klik tab **Body** → **raw** → **JSON**.
3. Isi Body berikut:
   ```json
   {
     "userId": 1,
     "products": [
       { "id": 1, "quantity": 2 },
       { "id": 5, "quantity": 1 }
     ]
   }
   ```
4. **Tebak dulu sebelum klik Send!** Selain `id` keranjang baru, kira-kira angka apa yang akan muncul di field `totalProducts` dan `totalQuantity`?
5. Klik **Send**!

**Hasil yang HARUS muncul:**
- **Status:** `201 Created` (atau `200 OK`)
- **Body:** Object keranjang baru dengan `"totalProducts": 2`, `"totalQuantity": 3` (2 + 1), lengkap dengan rincian harga masing-masing produk yang otomatis dihitung oleh server DummyJSON!

### Praktik 2: Sengaja Merusak JSON (*Trailing Comma*)
1. Di Body yang sama, tambahkan koma berlebih di belakang `"quantity": 1,` atau ganti `"userId"` menjadi `'userId'`.
2. Klik **Send**!
- **Hasil yang HARUS muncul:** Status **`400 Bad Request`** (atau `500` tergantung server) dengan pesan bahwa JSON tidak valid (*Unexpected token* / *Invalid JSON*).

---

## 5. Studi Kasus Utama: Pendaftaran Akun & Pengiriman Pesanan ("OrderCepat")

**Situasi:**
Pada aplikasi **"OrderCepat"**, pengguna melakukan 2 transaksi utama berbasis Body JSON:
1. **Pendaftaran Akun (`POST /api/register`):** Mengirim `{ "nama": "Dina", "email": "dina@kampus.ac.id", "password": "rahasia123" }`.
2. **Buat Pesanan (`POST /api/orders`):** Mengirim `{ "alamat": "Jl. Kaliurang Km 5", "metodeBayar": "QRIS", "items": [{ "productId": 1, "qty": 2 }] }`.

### Skenario Gagal:
- Mengirim koma berlebih di akhir JSON → **`400 Bad Request`** (`"Invalid JSON syntax"`).
- Mengirim JSON rapi, tapi `items` kosong `[]` → **`422 Unprocessable Entity`** dengan body `{ "message": "Validasi gagal", "errors": { "items": "Minimal pilih 1 produk" } }`.

---

## 6. Kesalahan Umum yang Sering Dialami Pemula

### Kesalahan 1: Koma Berlebih (*Trailing Comma*) di Akhir Object/Array
- **Salah:** `{ "nama": "Dina", "umur": 21, }`
- **Benar:** `{ "nama": "Dina", "umur": 21 }`

### Kesalahan 2: Pakai Kutip Tunggal `'...'` atau Tanpa Kutip pada Key
- **Salah:** `{ nama: 'Dina' }`
- **Benar:** `{ "nama": "Dina" }`

### Kesalahan 3: Menulis Komentar `//` di Dalam Body JSON
- **Gejala:** Postman menampilkan garis merah dan server membalas `400 Bad Request`.
- **Perbaikan:** Hapus semua komentar `//` atau `/* */` sebelum mengirim JSON.

### Kesalahan 4: Lupa `JSON.stringify()` Saat Mengirim Body di `fetch`
- **Salah:** `body: dataPesanan` (mengirim object JS mentah → terkirim sebagai teks `"[object Object]"`!)
- **Benar:** `body: JSON.stringify(dataPesanan)`.

---

## 7. Hubungan dengan React

Pratinjau singkat mengirim Body JSON dan membaca response sukses vs error di React nanti:

```jsx
const kirimPesanan = async (payload) => {
  const response = await fetch("https://dummyjson.com/carts/add", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(payload) // Wajib ubah object JS -> string JSON!
  });

  const data = await response.json();
  if (!response.ok) {
    throw new Error(data.message || "Gagal membuat pesanan");
  }
  return data;
};
```

---

## 8. Latihan Bertingkat (Di Postman / Thunder Client)

Untuk latihan ini, kita pakai kasus baru: **Membuat Tugas (*Todo*) di DummyJSON & Memperbaiki JSON Rusak**.

### Level 1 (Mudah — Meniru Contoh)
Kirim **`POST`** ke `https://dummyjson.com/todos/add` dengan Body JSON:
```json
{
  "todo": "Menyelesaikan Materi 6 Fase 3",
  "completed": false,
  "userId": 5
}
```
Catat Status Code dan `id` baru yang dikembalikan!

<details>
<summary>Klik untuk melihat petunjuk Level 1</summary>

Pastikan Body → raw → JSON dan semua key memakai kutip ganda.

</details>

---

### Level 2 (Sedang — Memperbaiki JSON Rusak)
Potongan teks di bawah ini memiliki **4 kesalahan sintaks JSON**. Perbaiki semuanya agar valid, lalu kirim lewat `POST` ke `https://jsonplaceholder.typicode.com/posts`:
```text
{
  title: 'Belajar API',
  "body": "Sangat seru",
  // user pembuat artikel
  "userId": 1,
}
```

<details>
<summary>Klik untuk melihat petunjuk Level 2</summary>

Cek: (1) key `title` kurang kutip ganda, (2) nilai `'Belajar API'` pakai kutip tunggal, (3) ada komentar `//`, (4) ada koma berlebih setelah `1`.

</details>

---

### Level 3 (Menantang — Tanpa Panduan Langkah)
Rancang sebuah Body JSON valid untuk request `POST` pendaftaran tim lomba yang berisi:
- `namaTim` (string)
- `ketua` (object berisi `nama` dan `email`)
- `anggota` (array berisi 2 nama string)
- `sudahBayar` (boolean `true`)
Kirimkan JSON buatanmu ke `POST https://jsonplaceholder.typicode.com/posts` dan pastikan mendapat `201 Created` serta seluruh datamu tercetak utuh kembali di Response!

<details>
<summary>Klik untuk melihat petunjuk Level 3</summary>

Pastikan tipe data `sudahBayar` ditulis `true` (tanpa kutip) dan tidak ada koma di properti paling akhir.

</details>

---

## 9. Cek Pemahaman

1. **Method HTTP mana saja yang umumnya memiliki Request Body, dan mana yang tidak?**
2. **Temukan 2 kesalahan di JSON ini: `{ "produk": 'Kopi', "harga": 25000, }`**
3. **Kenapa kita tidak boleh menulis komentar `// catatan` di dalam Body JSON?**
4. **Apa perbedaan mendasar antara Body JSON `201 Created` dan Body JSON `422 Unprocessable Entity`?**
5. **Jelaskan dengan kata-katamu sendiri:**
   Apa perbedaan utama antara **Objek JavaScript** dan **JSON**?

---

## 10. Ringkasan Cepat (Cheat Sheet)

1. **Body** membawa data utama pada `POST`, `PUT`, dan `PATCH` (sedangkan `GET` tidak boleh punya Body).
2. **Aturan ketat JSON:** wajib **kutip ganda (`"..."`)** untuk semua key & string, **tanpa koma di akhir**, dan **tanpa komentar**.
3. JSON hanya mendukung 6 tipe nilai: `string`, `number`, `boolean`, `null`, `array`, dan `object` (tanpa `undefined` atau `function`).
4. Selalu periksa struktur response sukses & error di Postman karena tiap backend bisa punya format pembungkus berbeda (`data`, `message`, `errors`).
5. Di kode React (`fetch`), selalu bungkus Body dengan **`JSON.stringify(obj)`** dan pasang Header **`Content-Type: application/json`**.
6. JSON yang rusak sintaksnya akan langsung ditolak server dengan **`400 Bad Request`**.
7. Gunakan format **JSON** di tab Body Postman/Thunder Client agar kesalahan sintaks langsung ditandai garis merah sebelum dikirim!

---

### Materi Berikutnya
Di **Materi 7**, kita akan belajar **CORS (Kenapa Browser Memblokir Request)**. Kenapa urutannya begini? Sekarang kamu sudah menguasai seluruh komponen HTTP Request & Response; saatnya membongkar misteri paling sering bikin stres pemula: **kenapa request yang 100% sukses di Postman tiba-tiba diblokir merah oleh browser saat dipanggil dari React `localhost:5173`!**

---

## Kunci Jawaban & Penjelasan Latihan

### Kunci Jawaban Level 1
- Status: **`201 Created`** (atau `200 OK`), Body mengembalikan object todo dengan `"id": 255` (atau ID baru berikutnya).

### Kunci Jawaban Level 2
```json
{
  "title": "Belajar API",
  "body": "Sangat seru",
  "userId": 1
}
```
4 perbaikan: key `"title"` diberi kutip ganda, `'Belajar API'` jadi `"Belajar API"`, baris komentar `//` dihapus, koma setelah `1` dihapus.

### Kunci Jawaban Level 3 (Contoh Valid)
```json
{
  "namaTim": "Garuda Kode",
  "ketua": {
    "nama": "Dina Kartika",
    "email": "dina@kampus.ac.id"
  },
  "anggota": ["Raka Pratama", "Budi Santoso"],
  "sudahBayar": true
}
```

### Kunci Jawaban Cek Pemahaman (Nomor 1–4)
1. **Punya Body:** `POST`, `PUT`, `PATCH`. **Tidak punya Body:** `GET` (dan umumnya `DELETE`).
2. (1) `'Kopi'` memakai kutip tunggal (harus `"Kopi"`), dan (2) ada koma berlebih (*trailing comma*) setelah `25000`.
3. Karena spesifikasi standar JSON tidak mendukung komentar; adanya `//` membuat parser JSON server gagal membacanya (`400 Bad Request`).
4. `201 Created` berisi data baru yang berhasil dibuat (termasuk `id` dari database), sedangkan `422 Unprocessable Entity` berisi pesan kegagalan (`message`) dan rincian kesalahan validasi per kolom (`errors`).
