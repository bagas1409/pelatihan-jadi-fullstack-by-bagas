# Fase 3 — Materi 9: Persiapan dan Praktik `GET` (Postman / Thunder Client)

> **Studi Kasus Utama:** Menampilkan daftar artikel blog dari `https://jsonplaceholder.typicode.com/posts` — mulai dari instalasi alat uji, `GET` daftar, `GET` 1 data, query string, data bersarang, hingga membaca 5 indikator tab Response (*Body, Headers, Status, Time, Size*).

---

## 1. Gambaran Besar

Sebelum seorang developer frontend menulis satu baris pun kode `fetch` di React, kebiasaan profesional pertama yang selalu dilakukan adalah **menguji endpoint-nya dulu di alat uji API (Postman atau Thunder Client)**. Tujuannya sederhana: memastikan alamat URL benar, melihat persis nama-nama field JSON (`title` atau `judul`? array atau object?), dan mengecek seberapa cepat respons server.

Dengan membiasakan diri memakai Postman atau Thunder Client di materi ini, kamu tidak akan pernah lagi "menebak-nebak" struktur data API saat ngoding React nanti!

---

## 2. Analogi Dunia Nyata

Bayangkan **meja uji mesin di bengkel sebelum mesin dipasang ke bodi mobil**:

| Bagian di Bengkel (Analogi) | Bagian di Postman / Thunder Client | Kegunaan |
| --- | --- | --- |
| **Meja uji diagnostik** | **Postman / Thunder Client** | Tempat menguji API terpisah dari kode React. |
| **Map arsip per mobil** | **Collection (Folder)** | Mengelompokkan semua request milik 1 proyek agar tidak hilang. |
| **Lampu indikator hijau/merah** | **Status** (`200 OK` / `404`) | Langsung tahu sukses atau gagal. |
| **Stopwatch kecepatan respon** | **Time** (misal `145 ms`) | Mengukur seberapa cepat server membalas. |
| **Timbangan berat paket** | **Size** (misal `27.5 KB`) | Mengukur besar data yang dikirim server. |
| **Hasil bacaan sensor utama** | **Tab Body** | Isi data JSON yang dikirim server. |
| **Catatan teknis tambahan** | **Tab Headers** | Metadata dari server (`content-type`, `date`, CORS). |

---

## 3. Konsep Inti, Langkah demi Langkah

### A. Persiapan Instalasi (Pilih Salah Satu — Keduanya Gratis!)
- **Thunder Client (Paling praktis untuk pengguna VS Code):** Buka VS Code → klik ikon **Extensions** (`Ctrl+Shift+X`) → cari **"Thunder Client"** → klik **Install** → ikon petir ⚡ muncul di sidebar kiri VS Code!
- **Postman (Aplikasi desktop lengkap):** Unduh gratis di `postman.com`, instal, lalu buat workspace baru.

---

### B. Peta Antarmuka Postman / Thunder Client

```text
+------------------------------------------------------------------------+
| [ GET v ] | https://jsonplaceholder.typicode.com/posts      | [ SEND ] |
+------------------------------------------------------------------------+
| Request Tabs:  [ Params ]  [ Auth ]  [ Headers ]  [ Body ]             |
+------------------------------------------------------------------------+
| Response Info: Status: 200 OK   Time: 185 ms   Size: 27.5 KB           |
| Response Tabs: [ Body (JSON/Pretty) ]  [ Headers ]                     |
| {                                                                      |
|   "userId": 1,                                                         |
|   "id": 1,                                                             |
|   "title": "sunt aut facere..."                                        |
| }                                                                      |
+------------------------------------------------------------------------+
```

---

### C. Bedah Teks Mentah HTTP Request & Response (Data Bersarang `/posts/1/comments`)

**HTTP Request:**
```http
GET /posts/1/comments HTTP/1.1
Host: jsonplaceholder.typicode.com
Accept: application/json
```

**HTTP Response:**
```http
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

[
  {
    "postId": 1,
    "id": 1,
    "name": "id labore ex et quam laborum",
    "email": "Eliseo@gardner.biz",
    "body": "laudantium enim quasi est quidem magnam..."
  }
]
```
- Perhatikan: tanda kurung siku `[` di awal Body berarti balasannya berbentuk **Array** (bisa di-`.map()` di React nanti!).

---

### D. Perjalanan Sebuah Request di Postman / Thunder Client

1. Kamu memilih method `GET`, menempelkan URL `/posts/1/comments`, lalu klik **Send**.
2. Alat uji menyusun HTTP Request lengkap dan mengirimkannya ke `jsonplaceholder.typicode.com`.
3. Server mencari seluruh komentar dengan `postId = 1` di databasenya.
4. Server membalas `200 OK` + JSON array berisi 5 komentar.
5. Postman/Thunder Client menampilkan lampu hijau **`200 OK`**, mengukur **Time** & **Size**, lalu merapikan JSON-nya di tab **Body**.

---

## 4. Praktik Langsung di Postman / Thunder Client

Kerjakan **4 langkah berurutan** berikut pada `https://jsonplaceholder.typicode.com`:

### Langkah 1: `GET` Daftar Semua Artikel
1. Method **`GET`**, URL: `https://jsonplaceholder.typicode.com/posts`
2. Klik **Send**.
- **Hasil yang HARUS muncul:** Status **`200 OK`**, Body berupa **Array `[...]`** berisi **100 artikel**, **Size** sekitar `~27 KB`, **Time** biasanya `100–500 ms`.

### Langkah 2: `GET` Satu Artikel Spesifik (Path Parameter)
1. Ubah URL menjadi: `https://jsonplaceholder.typicode.com/posts/1`
2. **Tebak dulu sebelum klik Send!** Apakah Body-nya tetap diawali kurung siku `[` (Array) atau kurung kurawal `{` (Object)?
3. Klik **Send**!
- **Hasil yang HARUS muncul:** Status **`200 OK`**, Body berupa **1 Object `{...}`** (bukan array!) dengan `"id": 1`, `"userId": 1`, `"title"`, dan `"body"`. Perhatikan **Size**-nya jauh lebih kecil (`< 1 KB`)!

### Langkah 3: `GET` dengan Query String (`?userId=1`)
1. Ubah URL kembali ke: `https://jsonplaceholder.typicode.com/posts`
2. Buka tab **Params** → masukkan Key: `userId` | Value: `1` (URL otomatis jadi `/posts?userId=1`).
3. Klik **Send**!
- **Hasil yang HARUS muncul:** Status **`200 OK`**, Body berupa **Array** berisi hanya **10 artikel** (ID 1–10) yang semuanya memiliki `"userId": 1`!

### Langkah 4: `GET` Data Bersarang (*Nested Resource*)
1. Hapus isi tab Params, lalu ubah URL menjadi: `https://jsonplaceholder.typicode.com/posts/1/comments`
2. Klik **Send**!
- **Hasil yang HARUS muncul:** Status **`200 OK`**, Body berupa **Array** berisi **5 komentar** milik artikel nomor 1 (`postId: 1`, `id`, `name`, `email`, `body`).
3. Klik tab **Headers** di panel Response → pastikan kamu melihat `content-type: application/json; charset=utf-8`.

---

## 5. Studi Kasus Utama: Riset Endpoint untuk "BlogKampus"

**Situasi:**
Kamu ditugaskan membuat aplikasi **"BlogKampus"** yang memiliki halaman Beranda (daftar artikel), filter per penulis, dan halaman Detail Artikel beserta komentarnya. Sebelum menyentuh React, kamu menguji 4 endpoint di atas di Postman/Thunder Client lalu mencatat kontrak datanya:
- Daftar artikel (`/posts`) → Array of Object `{ userId, id, title, body }`.
- Detail artikel (`/posts/1`) → 1 Object `{ userId, id, title, body }`.
- Komentar artikel (`/posts/1/comments`) → Array of Object `{ postId, id, name, email, body }`.

### Skenario Gagal:
- Mengirim `GET /posts/999` → Status **`404 Not Found`**, Body `{}`. Dari sini kamu langsung tahu nanti di React halaman detail wajib menangani `404` dengan pesan *"Artikel tidak ditemukan"*!

---

## 6. Kesalahan Umum yang Sering Dialami Pemula

1. **Tidak membedakan bentuk Array `[...]` vs Object `{...}` di Response Body:** Akibatnya nanti di React mencoba menjalankan `.map()` pada hasil `/posts/1` (Object) → error `data.map is not a function`!
2. **Lupa menghapus Query Parameter lama di tab Params** saat mengganti URL ke endpoint lain (misal `/posts/1?userId=1` ikut terbawa!).
3. **Tidak menyimpan request ke Collection** sehingga besok harus mengetik ulang semua URL dari nol.
4. **Mengabaikan ukuran paket (*Size*) & waktu (*Time*):** Tidak sadar sebuah endpoint mengembalikan 5 MB data padahal bisa dipangkas memakai pagination (`?limit=10`).

---

## 7. Hubungan dengan React

Setelah memastikan nama field (`id`, `title`, `body`) lewat Postman di atas, kode React nanti jadi bebas tebak-tebakan:

```jsx
// Pratinjau singkat: memakai hasil riset endpoint GET /posts?userId=1
const ambilArtikelUser = async (userId) => {
  const response = await fetch(
    `https://jsonplaceholder.typicode.com/posts?userId=${userId}`
  );
  if (!response.ok) throw new Error("Gagal memuat artikel");
  const daftarArtikel = await response.json(); // Kita sudah yakin ini Array!
  return daftarArtikel;
};
```

---

## 8. Latihan Bertingkat (Di Postman / Thunder Client)

Untuk latihan ini, kita pakai kasus baru: **Mengeksplorasi Endpoint Album & Foto di JSONPlaceholder**.

### Level 1 (Mudah — Meniru Contoh)
Kirim `GET` ke `https://jsonplaceholder.typicode.com/albums`. Catat:
1. Status Code, Time, dan Size-nya.
2. Bentuk Body-nya (Array atau Object?) dan nama 3 properti yang dimiliki setiap item album!

<details>
<summary>Klik untuk melihat petunjuk Level 1</summary>

Setiap album memiliki `userId`, `id`, dan `title`.

</details>

---

### Level 2 (Sedang — Data Bersarang)
Kirim `GET` ke `https://jsonplaceholder.typicode.com/albums/1/photos`.
1. Berapa jumlah foto di dalam album `1`?
2. Apa nama field yang menyimpan link gambar ukuran kecil (*thumbnail*)?

<details>
<summary>Klik untuk melihat petunjuk Level 2</summary>

Amati properti `url` dan `thumbnailUrl` pada item pertama!

</details>

---

### Level 3 (Menantang — Organisasi Collection)
Buat sebuah **Collection** (folder) baru di Postman/Thunder Client bernama **`Latihan Fase 3`**, lalu simpan 3 request berikut di dalamnya dengan nama yang rapi:
1. `GET Semua Album User 3` (`https://jsonplaceholder.typicode.com/albums?userId=3`)
2. `GET Detail Album 5` (`https://jsonplaceholder.typicode.com/albums/5`)
3. `GET Foto Album 5` (`https://jsonplaceholder.typicode.com/albums/5/photos`)

<details>
<summary>Klik untuk melihat petunjuk Level 3</summary>

Di Thunder Client: tab **Collections** → klik tombol menu `New Collection` → klik kanan folder → `New Request`.

</details>

---

## 9. Cek Pemahaman

1. **Apa perbedaan bentuk Response Body antara `GET /posts` dan `GET /posts/1`?**
2. **Apa arti indikator `Time: 240 ms` dan `Size: 27.5 KB` pada panel Response?**
3. **Kenapa kita dianjurkan selalu mengetes endpoint di Postman/Thunder Client DULU sebelum menulis kode `fetch` di React?**
4. **Apa kegunaan fitur *Collection* di Postman / Thunder Client?**
5. **Jelaskan dengan kata-katamu sendiri:**
   Jika kamu melihat Response Body diawali tanda `{` dan bukan `[`, apa artinya bagi cara kamu mengolah data tersebut di React nanti?

---

## 10. Ringkasan Cepat (Cheat Sheet)

1. Gunakan **Thunder Client** (di VS Code) atau **Postman** untuk menguji API sebelum menulis kode React.
2. **Collection** berguna untuk menyimpan dan mengelompokkan seluruh request per proyek.
3. 5 hal wajib dibaca di panel Response: **Status**, **Time**, **Size**, **Body**, dan **Headers**.
4. `GET /posts` mengembalikan **Array `[...]`**; `GET /posts/1` mengembalikan **1 Object `{...}`**.
5. Gunakan tab **Params** untuk menyusun query string (`?userId=1`) dengan rapi.
6. Endpoint bersarang (`/posts/1/comments`) mengambil data anak milik ID tertentu.
7. Selalu cek nama-nama field JSON asli di tab Body agar tidak salah ketik properti di React!

---

### Materi Berikutnya
Di **Materi 10**, kita akan langsung mempraktikkan **`POST`, `PUT`, `PATCH`, dan `DELETE`** di Postman/Thunder Client pada JSONPlaceholder—termasuk mengisi Body raw JSON, melihat header `Content-Type` otomatis, dan sengaja membuat error (JSON rusak & URL salah) untuk melatih mata membacanya!

---

## Kunci Jawaban & Penjelasan Latihan

### Kunci Jawaban Level 1
1. Status: **`200 OK`** (Time & Size tergantung koneksi, Size sekitar ~8 KB).
2. Bentuk Body: **Array `[...]`** berisi 100 album; 3 properti tiap item: `userId`, `id`, `title`.

### Kunci Jawaban Level 2
1. Ada **50 foto** di dalam album nomor `1`.
2. Field gambar kecil bernama **`thumbnailUrl`** (sedangkan gambar penuh bernama `url`).

### Kunci Jawaban Level 3
- Ketiga request tersimpan rapi di Collection `Latihan Fase 3` dan semuanya mengembalikan **`200 OK`** (Album User 3 = 10 item; Detail Album 5 = 1 object; Foto Album 5 = 50 item).

### Kunci Jawaban Cek Pemahaman (Nomor 1–4)
1. `GET /posts` mengembalikan **Array of Object `[...]`** (banyak data), sedangkan `GET /posts/1` mengembalikan **1 Object `{...}`**.
2. `Time` adalah total waktu tunggu request sampai response diterima (dalam milidetik); `Size` adalah total ukuran data response yang diunduh.
3. Untuk memastikan endpoint hidup, mengetahui status code-nya, dan melihat persis struktur serta nama-nama field JSON sebelum dipakai di React.
4. Menyimpan dan mengelompokkan seluruh request API milik satu proyek agar mudah dibuka dan diuji ulang kapan saja.
