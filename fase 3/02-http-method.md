# Fase 3 — Materi 2: HTTP Method (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`)

> **Studi Kasus Utama:** Sistem perpustakaan online (melihat buku, menambah buku, mengubah seluruh data buku, mengubah sebagian data, menghapus buku) — lengkap dengan konsep CRUD, `PUT` vs `PATCH`, *safe*, dan *idempotent*.

---

## 1. Gambaran Besar

Di Materi 1, kamu sudah tahu bahwa Client mengirim request ke alamat URL milik Server. Masalahnya, satu alamat yang sama—misalnya `/books/5`—bisa dipakai untuk banyak tujuan berbeda: bisa untuk *melihat* detail buku nomor 5, *mengubah* judulnya, atau *menghapusnya* dari sistem!

**HTTP Method** (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`) adalah "kata perintah" yang ditempelkan di baris paling awal request agar server langsung paham aksi apa yang kamu inginkan. Kalau kamu salah memilih method saat bekerja dengan API di React nanti, request-mu akan ditolak server (`405 Method Not Allowed`), data penting bisa tidak sengaja terhapus sebagian, atau muncul data duplikat saat tombol diklik dua kali.

---

## 2. Analogi Dunia Nyata

Bayangkan kamu sedang berurusan dengan **petugas arsip kartu buku di perpustakaan kampus**:

| Aksi di Perpustakaan (Analogi) | HTTP Method | Operasi CRUD |
| --- | --- | --- |
| **Membaca** daftar buku atau mengintip 1 kartu buku (tanpa mengubah apa pun) | **`GET`** | **R**ead (Baca) |
| **Mendaftarkan** buku baru yang belum pernah ada sebelumnya | **`POST`** | **C**reate (Buat) |
| **Mengganti seluruh kartu katalog lama** dengan kartu baru yang ditulis ulang lengkap | **`PUT`** | **U**pdate (Ganti Penuh) |
| **Memperbaiki 1 baris saja** di kartu lama (misal cuma ubah lokasi rak, judul & penulis tetap) | **`PATCH`** | **U**pdate (Ubah Sebagian) |
| **Membuang** kartu buku yang rusak/hilang dari lemari arsip | **`DELETE`** | **D**elete (Hapus) |

---

## 3. Konsep Inti, Langkah demi Langkah

### A. Hubungan CRUD dan 5 HTTP Method

**CRUD** adalah singkatan dari 4 operasi dasar data di hampir semua aplikasi web: **C**reate (buat), **R**ead (baca), **U**pdate (ubah), dan **D**elete (hapus).

| Method | Kegunaan Utama | Butuh Body JSON? | Safe (Aman)? | Idempoten? |
| --- | --- | --- | --- | --- |
| **`GET`** | Mengambil / membaca data | Tidak | **Ya** | **Ya** |
| **`POST`** | Membuat data baru | **Ya** | Tidak | **Tidak** |
| **`PUT`** | Mengganti **seluruh** data | **Ya** | Tidak | **Ya** |
| **`PATCH`** | Mengubah **sebagian** field | **Ya** | Tidak | Umumnya Ya* |
| **`DELETE`** | Menghapus data | Umumnya Tidak | Tidak | **Ya** |

> *Catatan Jujur (Standar vs Kebiasaan Lapangan):* Di spesifikasi resmi HTTP, `PUT` mengganti seluruh data dan `PATCH` mengubah sebagian. Namun di dunia nyata, beberapa API backend kadang tetap memperlakukan `PUT` seperti `PATCH` (hanya mengubah field yang dikirim). Jadi selalu jadikan standar di atas sebagai pegangan, lalu pastikan lagi di dokumentasi API yang kamu pakai!

---

### B. Apa Arti "Aman" (*Safe*) dan "Idempoten" (*Idempotent*)?

Dua istilah ini terdengar akademis, tapi artinya sebenarnya sangat sederhana:

1. **Safe (Aman):** Request tersebut **hanya membaca** dan **tidak mengubah data apa pun** di database server. Hanya **`GET`** yang *safe*. Mau kamu refresh 100 kali, isi database tetap sama.
2. **Idempoten (*Idempotent*):** Kalau request yang sama persis dikirim **1 kali** atau **5 kali berturut-turut**, kondisi akhir di server tetap **sama persis**:
   - **`PUT`** (set judul buku #5 jadi `"React Dasar"`): dikirim 5 kali -> judul buku #5 ya tetap `"React Dasar"`. (**Idempoten!**)
   - **`DELETE`** (hapus buku #5): dikirim 5 kali -> buku #5 tetap dalam kondisi terhapus. (**Idempoten!**)
   - **`POST`** (buat buku baru `"React Dasar"`): dikirim 5 kali -> tercipta **5 buku duplikat**! (**TIDAK idempoten!** Itulah sebabnya tombol submit form di React wajib di-`disabled` saat sedang loading!)

---

### C. Bedah Teks Mentah HTTP Request & Response (`POST` dan `PATCH`)

**Contoh HTTP Request `POST` (Menambah Data Baru):**
```http
POST /posts HTTP/1.1
Host: jsonplaceholder.typicode.com
Content-Type: application/json

{
  "title": "Belajar REST API",
  "body": "Materi HTTP Method sangat jelas!",
  "userId": 1
}
```
Penjelasan baris per baris:
- Baris 1: Method **`POST`** menuju endpoint `/posts`.
- Baris 3: Header `Content-Type: application/json` memberi tahu server bahwa isi paket (*Body*) berupa JSON.
- Baris 5–9: Data baru yang ingin dibuat.

**Contoh HTTP Response dari Server:**
```http
HTTP/1.1 201 Created
Content-Type: application/json; charset=utf-8

{
  "title": "Belajar REST API",
  "body": "Materi HTTP Method sangat jelas!",
  "userId": 1,
  "id": 101
}
```
Penjelasan: Server membalas **`201 Created`** (berhasil dibuat!) dan otomatis menambahkan `"id": 101`.

---

### D. Perjalanan Sebuah Request (`PATCH` Ubah Lokasi Rak Buku)

1. Pustakawan di aplikasi React mengedit kolom `rak` pada buku #5 dari `"A-1"` menjadi `"B-3"`, lalu klik **Simpan**.
2. Aplikasi menyusun request **`PATCH /books/5`** dengan body `{ "rak": "B-3" }`.
3. Server menerima request, mencari buku #5 di database, lalu **hanya memperbarui kolom `rak`** tanpa menyentuh `judul` atau `penulis`.
4. Server mengirim response **`200 OK`** berisi data buku #5 terbaru.
5. Aplikasi React memperbarui state daftar buku, dan layar langsung menampilkan `Rak: B-3`!

---

## 4. Praktik Langsung di Postman / Thunder Client

Mari praktikkan **`POST`**, **`PATCH`**, dan **`DELETE`** pada `https://jsonplaceholder.typicode.com`:

### Praktik 1: `POST` (Membuat Data Baru)
1. Buat New Request → pilih method **`POST`**.
2. Isi URL: `https://jsonplaceholder.typicode.com/posts`
3. Klik tab **Body** → pilih **raw** → di dropdown format pilih **JSON**.
4. Ketik isi Body:
   ```json
   {
     "title": "Buku Pemrograman Web",
     "body": "Panduan lengkap HTTP Method",
     "userId": 1
   }
   ```
5. **Tebak dulu sebelum klik Send!** Status code apa yang akan muncul (`200` atau `201`)? Dan ID berapa yang akan diberikan server?
6. Klik **Send**!

**Hasil yang HARUS muncul:**
- **Status:** `201 Created`
- **Body:** Data JSON yang kamu kirim tadi, ditambah `"id": 101`!
*(Ingat catatan jujur Materi 1: JSONPlaceholder bersifat simulasi, jadi jika kamu coba `GET /posts/101` setelah ini, hasilnya tetap `404` karena tidak disimpan permanen di server mereka.)*

### Praktik 2: `PATCH` (Mengubah Sebagian Field)
1. Ubah method menjadi **`PATCH`**.
2. Ubah URL menjadi: `https://jsonplaceholder.typicode.com/posts/1`
3. Di tab **Body → raw → JSON**, isi hanya 1 field saja:
   ```json
   {
     "title": "Judul Baru Hasil PATCH"
   }
   ```
4. Klik **Send**!

**Hasil yang HARUS muncul:**
- **Status:** `200 OK`
- **Body:** Field `title` berubah menjadi `"Judul Baru Hasil PATCH"`, sementara `body` dan `userId` milik post #1 **tetap utuh**!

### Praktik 3: `DELETE` (Menghapus Data)
1. Ubah method menjadi **`DELETE`**, URL tetap `https://jsonplaceholder.typicode.com/posts/1`.
2. Klik **Send**!
- **Hasil yang HARUS muncul:** Status **`200 OK`** dengan body `{}`.

---

## 5. Studi Kasus Utama: Sistem Perpustakaan Online ("PerpusDigital")

**Situasi:**
Admin perpustakaan kampus mengelola koleksi buku melalui aplikasi **"PerpusDigital"**. Semua operasi pada buku menggunakan 5 method HTTP pada resource `/books`:

| Kebutuhan Admin | Method & Endpoint | Body yang Dikirim | Balasan Server |
| --- | --- | --- | --- |
| Lihat semua buku | `GET /books` | *(kosong)* | `200 OK` + array buku |
| Tambah buku baru | `POST /books` | `{ "judul": "React", "penulis": "Dina", "rak": "A1" }` | `201 Created` + buku baru (ada `id`) |
| Ganti seluruh data buku #5 | `PUT /books/5` | `{ "judul": "React v2", "penulis": "Dina", "rak": "A2" }` | `200 OK` + buku #5 baru |
| Ubah cuma rak buku #5 | `PATCH /books/5` | `{ "rak": "B4" }` | `200 OK` + buku #5 terbarui |
| Hapus buku #5 | `DELETE /books/5` | *(kosong)* | `200 OK` atau `204 No Content` |

### Skenario Gagal yang Sering Terjadi:
1. **Salah Method pada Endpoint yang Sama:** Admin mengirim `POST /books/5` (padahal `/books/5` tidak menerima `POST`, karena `POST` untuk koleksi `/books`) → server membalas **`405 Method Not Allowed`** (atau `404`).
2. **Salah Pakai `PUT` Saat Hanya Mengirim 1 Field:** Admin mengirim `PUT /books/5` dengan body `{ "rak": "B4" }` saja → pada server yang ketat mengikuti standar `PUT`, field `judul` dan `penulis` **bisa tertimpa jadi kosong/`null`**!

---

## 6. Kesalahan Umum yang Sering Dialami Pemula

### Kesalahan 1: Mengirim `PUT` atau `DELETE` Tanpa ID di URL
- **Gejala:** Status `404 Not Found` atau `405 Method Not Allowed`.
- **Penyebab:** Menulis `DELETE /posts` bukannya `DELETE /posts/1` (server bingung post mana yang mau dihapus!).
- **Perbaikan:** `PUT`, `PATCH`, dan `DELETE` hampir selalu membutuhkan ID spesifik di akhir URL (`/posts/1`).

### Kesalahan 2: Lupa Mematikan Tombol Saat `POST` Sedang Berjalan
- **Gejala:** Pengguna tidak sabar lalu mengklik tombol "Simpan" 3 kali → tercipta **3 data kembar** di database!
- **Penyebab:** `POST` **tidak idempoten**.
- **Perbaikan:** Di React nanti, selalu pasang `disabled={loading}` pada tombol submit.

### Kesalahan 3: Menggunakan `PUT` Padahal Cuma Mau Mengubah 1 Field
- **Gejala:** Field lain ikut hilang atau server menolak dengan `400 Bad Request` karena field wajib tidak lengkap.
- **Perbaikan:** Gunakan `PATCH` jika hanya mengubah sebagian field; gunakan `PUT` hanya jika kamu mengirim seluruh field secara lengkap.

### Kesalahan 4: Memasang Body JSON pada Request `GET`
- **Gejala:** Body diabaikan oleh server atau ditolak browser (`TypeError: Request with GET/HEAD method cannot have body`).
- **Perbaikan:** Untuk mengirim filter/pencarian pada `GET`, gunakan **Query String** (`?search=...`), yang akan kita pelajari di Materi 3!

---

## 7. Hubungan dengan React

Ini pratinjau singkat bagaimana `method: "POST"` dan `method: "DELETE"` akan terlihat di kode React nanti *(pembahasan lengkapnya di fase berikutnya)*:

```jsx
// Pratinjau singkat: menambah data baru dengan POST
const tambahPost = async (dataBaru) => {
  const response = await fetch("https://jsonplaceholder.typicode.com/posts", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(dataBaru)
  });

  if (response.status === 201) {
    const hasil = await response.json();
    console.log("Berhasil dibuat dengan ID:", hasil.id);
  }
};
```

---

## 8. Latihan Bertingkat (Di Postman / Thunder Client)

Untuk latihan ini, kita pakai kasus baru: **Mengelola Katalog Produk di DummyJSON (`https://dummyjson.com`)**.

### Level 1 (Mudah — Meniru Contoh)
Kirim **`POST`** ke `https://dummyjson.com/products/add` dengan Body raw JSON:
```json
{
  "title": "Tumbler Kampus 500ml",
  "price": 75000
}
```
Catat Status Code yang muncul dan ID baru yang dikembalikan server!

<details>
<summary>Klik untuk melihat petunjuk Level 1</summary>

Pilih `POST`, masukkan URL `https://dummyjson.com/products/add`, isi tab Body → raw → JSON, lalu klik Send.

</details>

---

### Level 2 (Sedang — Membandingkan `PATCH` vs `PUT`)
Kirim **`PATCH`** ke `https://dummyjson.com/products/1` dengan Body:
```json
{
  "title": "Produk Hasil Edit PATCH"
}
```
Amati response-nya: apakah properti lain seperti `price`, `brand`, dan `category` milik produk #1 masih ikut tampil utuh?

<details>
<summary>Klik untuk melihat petunjuk Level 2</summary>

Pilih method `PATCH`, URL `https://dummyjson.com/products/1`, lalu bandingkan field `title` dan field lainnya di response JSON.

</details>

---

### Level 3 (Menantang — Tanpa Panduan Langkah)
1. Kirim **`DELETE`** ke `https://dummyjson.com/products/1`. Amati 2 field khusus yang ditambahkan oleh DummyJSON di dalam response body (`isDeleted` dan `deletedOn`).
2. Lalu coba sengaja kirim **`DELETE`** ke `https://dummyjson.com/products` (tanpa `/1`) dan catat status code apa yang muncul!

<details>
<summary>Klik untuk melihat petunjuk Level 3</summary>

DummyJSON menyimulasikan *soft delete* pada `DELETE /products/1` dengan mengembalikan `"isDeleted": true` beserta timestamp `deletedOn`.

</details>

---

## 9. Cek Pemahaman

1. **Apa perbedaan mendasar antara `PUT` dan `PATCH`?**
2. **Kenapa `POST` disebut TIDAK idempoten, sedangkan `DELETE` disebut idempoten?**
3. **Jika kamu ingin membuat tombol "Ubah Nama Profil Saja" tanpa mengirim ulang alamat, foto, dan bio, method HTTP mana yang paling tepat?**
4. **Mengapa kita tidak boleh membuat fitur "Hapus Akun" menggunakan method `GET`?**
5. **Jelaskan dengan kata-katamu sendiri:**
   Apa yang dimaksud dengan konsep **CRUD**, dan pasangkan masing-masing huruf C-R-U-D dengan HTTP Method-nya!

---

## 10. Ringkasan Cepat (Cheat Sheet)

1. **`GET`** = baca data (**Read**) — bersifat *safe* dan *idempotent*, tanpa Body.
2. **`POST`** = buat data baru (**Create**) — **tidak idempoten**, butuh Body JSON, biasanya dibalas `201 Created`.
3. **`PUT`** = ganti **seluruh** data (**Update penuh**) — *idempotent*, butuh Body lengkap.
4. **`PATCH`** = ubah **sebagian** field (**Update parsial**) — cukup kirim field yang berubah.
5. **`DELETE`** = hapus data (**Delete**) — *idempotent*, biasanya butuh ID di URL (`/items/5`).
6. Selalu nonaktifkan tombol submit saat `POST` sedang berjalan agar tidak tercipta data duplikat.
7. Selalu periksa dokumentasi API karena konvensi `PUT` vs `PATCH` dan bentuk response bisa sedikit berbeda antar backend.

---

### Materi Berikutnya
Di **Materi 3**, kita akan belajar **URL dan Endpoint: Path, Path Parameter, dan Query String**. Kenapa urutannya begini? Sekarang kamu sudah tahu 5 "kata kerja" HTTP (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`); langkah berikutnya adalah belajar cara menyusun **alamat tujuan (URL)** yang benar—kapan pakai `/products/5` dan kapan pakai `?page=2&search=baju&sort=price`!

---

## Kunci Jawaban & Penjelasan Latihan

### Kunci Jawaban Level 1
- **Status Code:** `201 Created` (atau `200 OK` tergantung versi DummyJSON).
- **Body:** Mengembalikan object dengan `"id": 195` (atau ID baru berikutnya), `"title": "Tumbler Kampus 500ml"`, `"price": 75000`.

### Kunci Jawaban Level 2
- **Status Code:** `200 OK`.
- Field `title` berubah menjadi `"Produk Hasil Edit PATCH"`, sedangkan properti lain (`price`, `category`, `rating`, dll.) tetap utuh seperti semula.

### Kunci Jawaban Level 3
1. `DELETE /products/1` mengembalikan `200 OK` beserta field **`"isDeleted": true`** dan **`"deletedOn": "2026-..."`**.
2. `DELETE /products` tanpa ID mengembalikan **`404 Not Found`** karena DummyJSON tidak mengizinkan menghapus seluruh koleksi produk tanpa ID spesifik.

### Kunci Jawaban Cek Pemahaman (Nomor 1–4)
1. **`PUT`** mengganti **seluruh** data resource dengan data baru yang lengkap, sedangkan **`PATCH`** hanya memperbarui **sebagian** field yang dikirim.
2. Karena mengirim `POST` 3 kali akan membuat **3 data baru duplikat**, sedangkan mengirim `DELETE` pada ID yang sama 3 kali hasil akhirnya di database tetap sama (data itu tetap terhapus).
3. **`PATCH`**.
4. Karena `GET` seharusnya bersifat **safe** (hanya membaca, tidak mengubah/menghapus data); selain itu browser/mesin pencari bisa melakukan *prefetch* pada link `GET` sehingga data bisa terhapus tanpa sengaja!
