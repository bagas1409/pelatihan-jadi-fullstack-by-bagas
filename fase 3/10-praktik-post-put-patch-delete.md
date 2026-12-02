# Fase 3 — Materi 10: Praktik `POST`, `PUT`, `PATCH`, `DELETE`

> **Studi Kasus Utama:** Mengelola artikel blog di JSONPlaceholder (membuat, mengganti seluruh data, mengubah sebagian, menghapus) — termasuk cara mengisi Body `raw → JSON`, header `Content-Type` otomatis, alasan data simulasi tidak tersimpan permanen, dan skenario sengaja salah!

---

## 1. Gambaran Besar

Di Materi 9 kamu sudah lancar membaca data (`GET`) dan membedah panel Response. Sekarang saatnya mempraktikkan 4 method pengubah data—**`POST`, `PUT`, `PATCH`, dan `DELETE`**—secara langsung di Postman atau Thunder Client.

Dengan mempraktikkan keempatnya sekaligus sengaja mencoba skenario salah (JSON rusak dan URL tanpa ID), matamu akan langsung terlatih mengenali perbedaan `PUT` vs `PATCH`, status `201 Created`, dan pesan error server sebelum kamu mengintegrasikannya ke form React nanti!

---

## 2. Analogi Dunia Nyata

Bayangkan sebuah **simulator mengemudi di tempat kursus**:

| Bagian di Simulator (Analogi) | Praktik di JSONPlaceholder | Penjelasan |
| --- | --- | --- |
| **Menyalakan mesin & gas penuh** | **`POST`, `PUT`, `PATCH`, `DELETE`** | Kamu mengirim request asli dan mendapat respon (`201`/`200`) persis seperti server sungguhan. |
| **Mobil di layar kembali ke posisi awal setelah selesai** | **Sifat Simulasi (Tidak Tersimpan Permanen)** | JSONPlaceholder berpura-pura menyimpan datamu agar jutaan pelajar lain tetap melihat 100 artikel awal yang bersih! |
| **Lampu peringatan saat salah injak kopling** | **Skenario Sengaja Salah** | Melatihmu membaca status `400`/`404`/`500` saat JSON rusak atau URL salah. |

---

## 3. Konsep Inti, Langkah demi Langkah

### A. Cara Benar Mengisi Body di Postman / Thunder Client
1. Klik tab **Body** di panel Request.
2. Pilih opsi **raw** (bukan `form-data` atau `x-www-form-urlencoded`).
3. Pada dropdown format di ujung kanan, pilih **JSON**.
4. **Otomatis:** Begitu kamu memilih **JSON**, Postman/Thunder Client langsung menambahkan Header **`Content-Type: application/json`** di tab Headers!

---

### B. Bedah Teks Mentah HTTP Request & Response (`PUT` vs `PATCH`)

**Perhatikan bedanya saat kamu mengirim hanya 1 field (`title`) ke `/posts/1`:**

1. **Dengan `PUT /posts/1`** (Mengganti SELURUH artikel #1):
```http
PUT /posts/1 HTTP/1.1
Host: jsonplaceholder.typicode.com
Content-Type: application/json

{ "title": "Hanya Judul Baru" }
```
Response JSONPlaceholder:
```json
{
  "title": "Hanya Judul Baru",
  "id": 1
}
```
*(Lihat! Field `body` dan `userId` lama **hilang** karena `PUT` mengganti seluruh data!)*

2. **Dengan `PATCH /posts/1`** (Mengubah SEBAGIAN artikel #1):
```http
PATCH /posts/1 HTTP/1.1
Host: jsonplaceholder.typicode.com
Content-Type: application/json

{ "title": "Hanya Judul Baru" }
```
Response JSONPlaceholder:
```json
{
  "userId": 1,
  "id": 1,
  "title": "Hanya Judul Baru",
  "body": "quia et suscipit\nsuscipit recusandae..."
}
```
*(Field `userId` dan `body` lama **tetap utuh**!)*

---

### C. Perjalanan Sebuah Request (`POST` Membuat Artikel)

1. Kamu memilih `POST`, mengisi URL `/posts`, dan mengetik JSON di `Body → raw → JSON`.
2. Postman otomatis menempelkan `Content-Type: application/json` dan mengirim request.
3. Server JSONPlaceholder mem-parse JSON, mensimulasikan pembuatan baris baru (`id: 101`), dan membalas **`201 Created`** + data artikel baru.
4. Kamu mengecek status hijau `201 Created` dan memastikan semua field yang kamu kirim muncul utuh di Response Body.

---

## 4. Praktik Langsung di Postman / Thunder Client

Simpan 4 request berikut ke dalam Collection **`Latihan Fase 3`** yang kamu buat di Materi 9!

### Langkah 1: `POST` (Membuat Artikel Baru)
1. Method **`POST`**, URL: `https://jsonplaceholder.typicode.com/posts`
2. Tab **Body → raw → JSON**, isi:
   ```json
   {
     "title": "Pengalaman Belajar REST API",
     "body": "Ternyata Postman sangat membantu sebelum ngoding React.",
     "userId": 1
   }
   ```
3. **Tebak dulu sebelum klik Send!** Status code apa yang muncul? Dan jika setelah ini kamu `GET /posts/101`, apakah artikel ini akan ditemukan?
4. Klik **Send**!
- **Hasil yang HARUS muncul:** Status **`201 Created`**, Body mengembalikan datamu lengkap dengan `"id": 101`.
- *(Jawaban tebakan kedua: Jika kamu `GET /posts/101`, hasilnya **`404 Not Found`**—100% normal karena JSONPlaceholder bersifat simulasi!)*

### Langkah 2: `PUT` (Mengganti Seluruh Data Artikel #1)
1. Method **`PUT`**, URL: `https://jsonplaceholder.typicode.com/posts/1`
2. Body raw JSON (kirim lengkap semua field):
   ```json
   {
     "id": 1,
     "title": "Artikel Revisi Total",
     "body": "Seluruh isi artikel diganti baru.",
     "userId": 1
   }
   ```
3. Klik **Send** → **Hasil:** Status **`200 OK`**, Body menampilkan seluruh data barumu.

### Langkah 3: `PATCH` (Mengubah Judul Saja pada Artikel #1)
1. Method **`PATCH`**, URL: `https://jsonplaceholder.typicode.com/posts/1`
2. Body raw JSON (hanya 1 field):
   ```json
   { "title": "Cuma Perbaiki Typo Judul" }
   ```
3. Klik **Send** → **Hasil:** Status **`200 OK`**, hanya `title` yang berubah, `body` dan `userId` asli tetap ada!

### Langkah 4: `DELETE` (Menghapus Artikel #1)
1. Method **`DELETE`**, URL: `https://jsonplaceholder.typicode.com/posts/1` (Body boleh dikosongkan / `none`).
2. Klik **Send** → **Hasil:** Status **`200 OK`**, Body `{}`.

### Langkah 5: Skenario Sengaja Salah (Latihan Membaca Error!)
- **Error A (JSON Rusak):** Pada `POST /posts`, tambahkan koma berlebih di belakang `"userId": 1,` lalu klik **Send** → Amati status merah (**`500`** di JSONPlaceholder atau **`400`** di sebagian besar API lain) dan teks `SyntaxError` di Body!
- **Error B (URL Tanpa ID pada DELETE):** Kirim `DELETE https://jsonplaceholder.typicode.com/posts` (tanpa `/1`) → Hasil: **`404 Not Found`**!

---

## 5. Studi Kasus Utama: Editor Artikel Blog ("EditorBlog")

**Situasi:**
Kamu mengelola artikel blog di JSONPlaceholder untuk 4 skenario harian seorang editor:
1. Menulis artikel baru → `POST /posts` (`201 Created`).
2. Menulis ulang seluruh artikel #1 → `PUT /posts/1` (`200 OK`).
3. Mengoreksi typo di judul artikel #1 saja → `PATCH /posts/1` (`200 OK`).
4. Menghapus artikel #1 → `DELETE /posts/1` (`200 OK`).
- **Skenario Gagal:** Lupa menghapus koma di belakang JSON (Error parsing) atau lupa menambahkan `/1` saat `DELETE` (`404 Not Found`).

---

## 6. Kesalahan Umum yang Sering Dialami Pemula

1. **Memilih `Body → form-data` alih-alih `raw → JSON`:** `form-data` dipakai untuk upload file/gambar, bukan untuk payload JSON standar!
2. **Panik karena data `POST` tidak muncul saat di-`GET` ulang di JSONPlaceholder/DummyJSON:** Ingat selalu sifat simulasi kedua API publik ini.
3. **Lupa menaruh ID (`/1`) di URL saat `PUT`, `PATCH`, atau `DELETE`:** Menyebabkan `404 Not Found` atau `405 Method Not Allowed`.
4. **Menyisakan teks Body lama di tab Body saat pindah ke `GET`:** Selalu bersihkan atau pilih `Body → none` untuk `GET`.

---

## 7. Hubungan dengan React

Pratinjau singkat memanggil `PATCH` untuk mengubah sebagian data di React nanti *(pembahasan lengkap di fase berikutnya)*:

```jsx
const ubahJudulArtikel = async (id, judulBaru) => {
  const response = await fetch(`https://jsonplaceholder.typicode.com/posts/${id}`, {
    method: "PATCH",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ title: judulBaru })
  });

  if (!response.ok) throw new Error(`Gagal mengubah artikel (${response.status})`);
  return await response.json();
};
```

---

## 8. Latihan Bertingkat (Di Postman / Thunder Client)

Untuk latihan ini, kita pakai kasus baru: **Mengelola Data Pengguna (*Users*) di DummyJSON (`https://dummyjson.com/users`)**.

### Level 1 (Mudah — Meniru Contoh)
Kirim **`POST`** ke `https://dummyjson.com/users/add` dengan Body `raw → JSON`:
```json
{
  "firstName": "Dina",
  "lastName": "Kartika",
  "age": 21
}
```
Catat Status Code dan `id` baru yang dikembalikan!

<details>
<summary>Klik untuk melihat petunjuk Level 1</summary>

DummyJSON memakai endpoint `/users/add` untuk simulasi penambahan user.

</details>

---

### Level 2 (Sedang — Mengubah Sebagian Data)
Kirim **`PATCH`** ke `https://dummyjson.com/users/1` dengan Body `raw → JSON` untuk mengubah `age` saja menjadi `25`. Cek apakah `firstName` (`Emily`) dan `email` milik user #1 tetap utuh!

<details>
<summary>Klik untuk melihat petunjuk Level 2</summary>

Body cukup berisi `{ "age": 25 }`.

</details>

---

### Level 3 (Menantang — Hapus & Sengaja Salah)
1. Kirim **`DELETE`** ke `https://dummyjson.com/users/1` dan catat nilai `isDeleted` di Response.
2. Sengaja kirim **`POST`** ke `https://dummyjson.com/users/add` dengan JSON rusak `{ "firstName": 'Dina', }` (kutip tunggal + koma berlebih) dan catat Status Code serta pesan error yang dikembalikan DummyJSON!

<details>
<summary>Klik untuk melihat petunjuk Level 3</summary>

DummyJSON akan mengembalikan `400 Bad Request` pada JSON yang rusak sintaksnya.

</details>

---

## 9. Cek Pemahaman

1. **Tab dan opsi apa yang wajib dipilih di Postman/Thunder Client sebelum mengetik Body JSON?**
2. **Saat kamu memilih format `JSON` di tab Body, Header apa yang otomatis ditambahkan oleh Postman/Thunder Client?**
3. **Kenapa pada `PUT /posts/1` di JSONPlaceholder dengan Body `{ "title": "Baru" }`, field `body` dan `userId` ikut hilang, sedangkan pada `PATCH /posts/1` keduanya tetap ada?**
4. **Mengapa `GET /posts/101` mengembalikan `404` padahal 5 detik sebelumnya `POST /posts` mengembalikan `201 Created` dengan `"id": 101`?**
5. **Jelaskan dengan kata-katamu sendiri:**
   Apa yang harus kamu cek pertama kali jika request `POST` atau `PUT`-mu di Postman tiba-tiba mengembalikan error `400` atau `404`?

---

## 10. Ringkasan Cepat (Cheat Sheet)

1. Untuk mengirim JSON di Postman/Thunder Client: pilih **`Body → raw → JSON`**.
2. Memilih `JSON` otomatis memasang Header **`Content-Type: application/json`**.
3. `POST` ke koleksi (`/posts`) biasanya dibalas **`201 Created`** beserta `id` baru.
4. `PUT` mengganti seluruh data; `PATCH` hanya mengubah field yang dikirim; `DELETE` menghapus data berdasarkan ID di URL (`/posts/1`).
5. JSONPlaceholder dan DummyJSON bersifat **simulasi** (perubahan tidak disimpan permanen di database mereka).
6. JSON yang rusak (*trailing comma*, kutip tunggal) akan ditolak dengan error parsing (`400` / `500`).
7. Simpan semua request latihanmu ke dalam **Collection** agar rapi dan bisa dipakai ulang!

---

### Materi Berikutnya
Di **Materi 11**, kita akan mempraktikkan **Autentikasi Lengkap dengan DummyJSON** (`POST /auth/login` → simpan `accessToken` & `refreshToken` → pasang di tab **Auth (Bearer Token)** → akses `/auth/me` → uji error `401` → praktik **Refresh Token** → plus fitur super berguna: **Environment Variables** di Postman/Thunder Client!).

---

## Kunci Jawaban & Penjelasan Latihan

### Kunci Jawaban Level 1
- Status: **`201 Created`** (atau `200 OK`), mengembalikan object user baru dengan `firstName: "Dina"`, `lastName: "Kartika"`, `age: 21`, dan `id` baru (`209`).

### Kunci Jawaban Level 2
- Status: **`200 OK`**, `age` berubah menjadi `25`, sementara `firstName`, `lastName`, `email`, dan properti lainnya tetap utuh!

### Kunci Jawaban Level 3
1. `DELETE /users/1` → **`200 OK`** dengan `"isDeleted": true` dan `"deletedOn"`.
2. JSON rusak pada `POST /users/add` → **`400 Bad Request`** (pesan error parsing JSON).

### Kunci Jawaban Cek Pemahaman (Nomor 1–4)
1. Tab **Body** → **raw** → dropdown **JSON**.
2. **`Content-Type: application/json`**.
3. Karena sesuai standar HTTP, `PUT` mengganti seluruh resource dengan data baru yang dikirim, sedangkan `PATCH` hanya menimpa field tertentu tanpa menghapus field lainnya.
4. Karena JSONPlaceholder adalah API simulasi untuk latihan—ia berpura-pura menyimpan data baru agar database latihannya tidak rusak/penuh oleh jutaan pengguna.
