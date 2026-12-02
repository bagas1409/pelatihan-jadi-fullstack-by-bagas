# Fase 3 — Materi 4: HTTP Status Code (`200`, `201`, `204`, `400`, `401`, `403`, `404`, `422`, `500`)

> **Studi Kasus Utama:** Kantor pos dan loket pelayanan (paket diterima, paket dibuat, formulir salah, belum login, tidak punya izin, alamat tidak ada, loket rusak) — mengelompokkan `2xx`/`3xx`/`4xx`/`5xx`, membedakan `401` vs `403` dan `400` vs `422`, serta menentukan pesan yang tampil ke pengguna.

---

## 1. Gambaran Besar

Setiap kali server membalas request-mu, hal paling pertama yang dikirim server bukanlah data JSON, melainkan **3 digit angka** bernama **HTTP Status Code** (seperti `200`, `201`, `401`, `404`, atau `500`). Angka ini adalah "kode hasil singkat" yang langsung memberi tahu apakah permintaanmu berhasil, gagal karena kesalahan di pihakmu (*client*), atau gagal karena server sedang rusak.

Kalau kamu belum paham arti kode-kode ini, kamu akan sering membuang waktu berjam-jam memperbaiki kode React padahal error-nya `500` (server yang rusak), atau malah membuat aplikasi crash saat mencoba membaca JSON dari balasan `204 No Content` yang memang kosong!

---

## 2. Analogi Dunia Nyata

Bayangkan kamu sedang mengurus pengiriman paket di **loket kantor pos**:

| Kejadian di Loket Kantor Pos (Analogi) | Status Code | Arti Teknis |
| --- | --- | --- |
| *"Siap, ini data paket yang kamu minta!"* | **`200 OK`** | Permintaan berhasil dan membawa data balasan. |
| *"Paket baru berhasil didaftarkan, ini nomor resinya!"* | **`201 Created`** | Data baru berhasil dibuat (biasanya dari `POST`). |
| *"Paket sudah dihapus, tidak ada kertas balasan lagi."* | **`204 No Content`** | Berhasil (biasanya `DELETE`), tapi **Body kosong**. |
| *"Formulirnya robek / tulisannya tidak bisa dibaca!"* | **`400 Bad Request`** | Request tidak valid (misal JSON rusak/kurang). |
| *"Maaf, tunjukkan KTP dulu — kamu belum login!"* | **`401 Unauthorized`** | Belum terautentikasi (tidak ada / token kadaluwarsa). |
| *"KTP-mu asli, tapi ini ruang khusus Kepala Pos!"* | **`403 Forbidden`** | Sudah login, tapi **tidak punya hak akses** (*role*). |
| *"Nomor resi / alamat tujuan itu tidak ada di sistem."* | **`404 Not Found`** | Endpoint atau ID data tidak ditemukan. |
| *"Formulir rapi, tapi kode pos harus 5 digit!"* | **`422 Unprocessable Entity`** | Format JSON benar, tapi **validasi isi gagal**. |
| *"Maaf, komputer loket kami mati mendadak!"* | **`500 Internal Server Error`** | Kesalahan internal di sisi **server** (bukan salahmu). |

---

## 3. Konsep Inti, Langkah demi Langkah

### A. Empat Keluarga Besar Status Code

Kamu tidak perlu menghafal 60+ status code HTTP—cukup pahami **digit pertamanya**:

```text
2xx (200–299) -> SUKSES         (Permintaan berhasil diproses!)
3xx (300–399) -> REDIRECT       (Alamat pindah, ikuti alamat baru)
4xx (400–499) -> SALAH CLIENT   (Kesalahan di request/input/login dari frontend)
5xx (500–599) -> SALAH SERVER   (Bug/crash di backend atau database server)
```

---

### B. Dua Pasangan yang Paling Sering Tertukar!

1. **`401 Unauthorized` vs `403 Forbidden`:**
   - **`401` (Siapa kamu?):** Kamu **belum login**, atau token loginmu sudah kedaluwarsa/salah. → Tindakan di React: **arahkan pengguna ke halaman `/login`!**
   - **`403` (Kamu boleh masuk gedung, tapi bukan ke ruangan ini!):** Kamu **sudah login** (identitas sah), tapi peranmu cuma `"user"` biasa lalu mencoba menghapus data milik `"admin"`. → Tindakan di React: **tampilkan pesan *"Kamu tidak memiliki izin"*** (jangan suruh login ulang!).

2. **`400 Bad Request` vs `422 Unprocessable Entity`:**
   - **`400`:** Request-nya secara struktur rusak (JSON salah ketik, parameter wajib tidak dikirim).
   - **`422`:** Struktur JSON-nya rapi dan bisa dibaca server, tetapi **aturan bisnis/validasinya gagal** (misal format email salah, password < 6 huruf, stok tidak cukup).
   - > *Catatan Jujur (Standar vs Kebiasaan):* Di lapangan, banyak backend (termasuk DummyJSON) tetap memakai **`400`** untuk error validasi, sedangkan framework seperti Laravel/FastAPI memakai **`422`**. Jadi selalu periksa dokumentasi API yang kamu gunakan!

---

### C. Salah di Client (`4xx`) vs Salah di Server (`5xx`) — Pesan ke Pengguna

Status code langsung menentukan **pesan ramah** yang harus kamu tampilkan di UI React:

| Status | Siapa Salah? | Contoh Pesan Ramah ke Pengguna (UI) |
| --- | --- | --- |
| `401` | Client (belum login) | *"Sesi login habis. Silakan masuk kembali."* (+ redirect `/login`) |
| `403` | Client (izin kurang) | *"Maaf, akunmu tidak punya akses untuk fitur ini."* |
| `404` | Client (ID/URL salah) | *"Data yang kamu cari tidak ditemukan."* |
| `400` / `422` | Client (input salah) | Tampilkan pesan error validasi spesifik dari server di bawah input. |
| `500` | **Server** | *"Terjadi gangguan di server kami. Coba beberapa saat lagi ya."* |

---

### D. Bedah Teks Mentah HTTP Response (`204` vs `422`)

**Contoh Response `204 No Content` (Body KOSONG!):**
```http
HTTP/1.1 204 No Content
Date: Wed, 02 Dec 2026 03:00:00 GMT
```
*(Tidak ada body JSON sama sekali di bawah header!)*

**Contoh Response `422 Unprocessable Entity`:**
```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json

{
  "message": "Validasi gagal",
  "errors": {
    "email": "Email sudah terdaftar",
    "password": "Password minimal 6 karakter"
  }
}
```

---

### E. Perjalanan Sebuah Request (Saat Terjadi `401 Unauthorized`)

1. Pengguna mencoba membuka halaman *"Riwayat Pengiriman"* di React.
2. React mengirim `GET /api/orders` ke server **tanpa token** (atau token sudah kedaluwarsa).
3. Server mengecek Header `Authorization` → kosong/tidak valid!
4. Server tidak membuka database, melainkan langsung membalas **`401 Unauthorized`** dengan JSON `{ "message": "Token tidak valid" }`.
5. React membaca `response.status === 401`, menampilkan pesan *"Silakan login kembali"*, lalu memindahkan pengguna ke `/login`!

---

## 4. Praktik Langsung di Postman / Thunder Client

DummyJSON menyediakan endpoint khusus `/http/:statusCode` sekaligus endpoint autentikasi nyata untuk mempraktikkan status code!

### Praktik 1: Mencoba Berbagai Status Code di DummyJSON
1. Buat request **`GET`** ke `https://dummyjson.com/http/200` → klik **Send** → Status **`200 OK`**.
2. Ubah ke `https://dummyjson.com/http/500` → klik **Send** → Status **`500 Internal Server Error`** (warna merah!).

### Praktik 2: Melihat `401 Unauthorized` Nyata
1. Buat request **`GET`** ke:
   ```text
   https://dummyjson.com/auth/me
   ```
2. Biarkan tab Auth dan Headers **kosong**.
3. **Tebak dulu sebelum klik Send!** Karena `/auth/me` adalah endpoint khusus pengguna yang sudah login, status code apa yang akan muncul (`401`, `403`, atau `404`)?
4. Klik **Send**!

**Hasil yang HARUS muncul:**
- **Status:** **`401 Unauthorized`**
- **Body:** `{ "message": "Access Token is required" }` (atau pesan serupa bahwa token dibutuhkan!).

---

## 5. Studi Kasus Utama: Loket Kantor Pos Digital ("PosCepat")

**Situasi:**
Kamu menggunakan aplikasi kantor pos **"PosCepat"** untuk mengirim paket.
- Saat kamu melihat detail resi valid (`GET /packages/PC-01`) → server membalas **`200 OK`**.
- Saat kamu membuat pengiriman baru (`POST /packages`) → server membalas **`201 Created`** + nomor resi baru.
- Saat kamu membatalkan pengiriman (`DELETE /packages/PC-01`) → server membalas **`204 No Content`** (berhasil, body kosong).

### Skenario Gagal:
- Lupa mengisi kode pos saat `POST /packages` → **`422 Unprocessable Entity`** (atau `400`).
- Mencoba mengakses halaman laporan omzet cabang memakai akun pelanggan biasa → **`403 Forbidden`**.
- Database kantor pos sedang mati mendadak → **`500 Internal Server Error`** (tim frontend langsung tahu: lapor ke tim backend!).

---

## 6. Kesalahan Umum yang Sering Dialami Pemula

### Kesalahan 1: Mengira `fetch()` Otomatis Masuk `catch` Saat `404` atau `500`
- **Gejala:** Server membalas `404` atau `500`, tapi kode di blok `try` tetap jalan terus dan tidak masuk `catch`!
- **Penyebab:** `fetch()` hanya melempar error ke `catch` jika **jaringan putus**. Status `404`/`500` tetap dianggap "berhasil mendapat jawaban dari server".
- **Perbaikan:** Selalu cek **`if (!response.ok)`**!

### Kesalahan 2: Memanggil `response.json()` pada Status `204 No Content`
- **Gejala:** Error `SyntaxError: Unexpected end of JSON input` padahal `DELETE` berhasil!
- **Perbaikan:** Cek `if (response.status === 204) return null;` sebelum memanggil `response.json()`.

### Kesalahan 3: Menampilkan Pesan Teknis Mentah ke Pengguna
- **Gejala:** Di layar user muncul teks menakutkan `"500 Internal Server Error: ECONNREFUSED"`.
- **Perbaikan:** Terjemahkan status code menjadi pesan bahasa manusia yang sopan dan jelas.

### Kesalahan 4: Menyuruh User Login Ulang Saat Mendapat `403 Forbidden`
- **Penyebab:** Tertukar `401` dan `403`. Pada `403`, user **sudah login**—login ulang 10 kali pun role-nya tetap bukan admin!

---

## 7. Hubungan dengan React

Ini pratinjau singkat bagaimana kamu akan memeriksa `response.status` dan `response.ok` di React nanti *(pembahasan mendalam di fase berikutnya)*:

```jsx
const ambilDataAman = async (url) => {
  const response = await fetch(url);

  if (response.status === 401) throw new Error("Silakan login kembali.");
  if (response.status === 403) throw new Error("Kamu tidak punya izin mengakses ini.");
  if (response.status === 404) throw new Error("Data tidak ditemukan.");
  if (response.status >= 500) throw new Error("Server sedang gangguan, coba lagi nanti.");
  if (!response.ok) throw new Error(`Terjadi kesalahan (${response.status}).`);

  // Aman dari crash jika balasan 204 No Content!
  if (response.status === 204) return null;
  return await response.json();
};
```

---

## 8. Latihan Bertingkat (Di Postman / Thunder Client)

Untuk latihan ini, kita pakai kasus baru: **Menguji Berbagai Respon Error di DummyJSON**.

### Level 1 (Mudah — Meniru Contoh)
Kirim `GET` ke `https://dummyjson.com/http/201` dan `https://dummyjson.com/http/403`. Amati warna dan teks status code yang tampil di Postman/Thunder Client!

<details>
<summary>Klik untuk melihat petunjuk Level 1</summary>

`201` akan berwarna hijau (`Created`), sedangkan `403` berwarna merah/oranye (`Forbidden`).

</details>

---

### Level 2 (Sedang — Memicu Error Validasi Nyata)
Kirim **`POST`** ke `https://dummyjson.com/auth/login` dengan Body raw JSON kosong `{}`.
1. Status code apa yang dikembalikan server?
2. Pesan apa yang muncul di Body response?

<details>
<summary>Klik untuk melihat petunjuk Level 2</summary>

Pastikan method `POST`, tab Body → raw → JSON berisi `{}`, lalu klik Send.

</details>

---

### Level 3 (Menantang — Diagnosis Kasus Nyata)
Untuk setiap kejadian berikut, tentukan **Status Code** paling tepat, **siapa yang salah (Client/Server)**, dan **tindakan di UI React**:
1. Pengguna yang sudah login sebagai `mahasiswa` mencoba mengklik tombol `DELETE /api/dosen/10`.
2. Pengguna mengklik link produk `/api/products/88888` yang ternyata sudah dihapus kemarin.
3. Pengguna mengisi form pendaftaran dengan benar, tetapi saat klik Daftar, database backend sedang *down*.

<details>
<summary>Klik untuk melihat petunjuk Level 3</summary>

Ingat pemetaan: sudah login tapi bukan haknya (`403`), data tidak ada (`404`), server/database down (`500`).

</details>

---

## 9. Cek Pemahaman

1. **Server mengembalikan status `401`. Siapa yang salah dan apa yang harus dicek/dilakukan?**
2. **Apa perbedaan nyata antara `401 Unauthorized` dan `403 Forbidden`?**
3. **Apa perbedaan `200 OK`, `201 Created`, dan `204 No Content`?**
4. **Mengapa kita tidak boleh langsung memanggil `await response.json()` jika server membalas `204`?**
5. **Jelaskan dengan kata-katamu sendiri:**
   Apa arti kelompok `4xx` vs `5xx`, dan kenapa membedakan keduanya sangat penting saat kamu sedang mencari penyebab bug (*debugging*)?

---

## 10. Ringkasan Cepat (Cheat Sheet)

1. **`2xx` (Sukses):** `200 OK` (sukses umum), `201 Created` (data baru dibuat), `204 No Content` (sukses tapi body kosong!).
2. **`3xx`:** Redirect (dialihkan ke alamat baru).
3. **`4xx` (Salah di Client):** cek URL, input, header, atau login dari frontend.
4. **`401` vs `403`:** `401` = **belum login/token salah**; `403` = **sudah login tapi tidak punya izin**.
5. **`400` vs `422`:** `400` = format request rusak; `422` = format rapi tapi **validasi isi gagal** (beberapa API pakai `400` untuk keduanya).
6. **`404 Not Found`:** endpoint atau ID data tidak ditemukan.
7. **`500 Internal Server Error` (`5xx`):** kesalahan di pihak **server/backend** — tampilkan pesan ramah ke pengguna dan laporkan ke tim backend.

---

### Materi Berikutnya
Di **Materi 5**, kita akan belajar **Header (`Content-Type`, `Authorization: Bearer <token>`)**. Kenapa urutannya begini? Di praktik barusan kamu mendapat **`401 Unauthorized`** saat memanggil `/auth/me` karena tidak melampirkan kartu identitas! Di Materi 5, kamu akan belajar bagaimana cara menempelkan **Header** di "amplop" request agar server mengenali jenis isi paketmu (`Content-Type`) dan identitas loginmu (`Authorization`)!

---

## Kunci Jawaban & Penjelasan Latihan

### Kunci Jawaban Level 1
- `/http/201` → **`201 Created`** (hijau)
- `/http/403` → **`403 Forbidden`** (merah/oranye)

### Kunci Jawaban Level 2
- **Status Code:** **`400 Bad Request`**
- **Body:** `{ "message": "Username and password required" }` (DummyJSON memakai `400` untuk validasi input kosong).

### Kunci Jawaban Level 3
1. **`403 Forbidden`** — salah di Client (izin tidak cukup) → tampilkan *"Maaf, hanya admin yang dapat menghapus data dosen."*
2. **`404 Not Found`** — salah di Client (ID tidak ada) → tampilkan *"Produk tidak ditemukan atau sudah dihapus."*
3. **`500 Internal Server Error`** — salah di **Server** → tampilkan *"Server sedang mengalami gangguan, silakan coba beberapa saat lagi."*

### Kunci Jawaban Cek Pemahaman (Nomor 1–4)
1. **Salah di Client** (belum login atau token salah/kedaluwarsa). Yang harus dicek: apakah Header `Authorization` sudah dikirim dan tokennya masih berlaku; di UI arahkan pengguna ke halaman login.
2. **`401`** = server belum tahu *siapa kamu* (belum login / token invalid); **`403`** = server tahu siapa kamu, tapi kamu *tidak diizinkan* mengakses resource itu.
3. **`200`** = sukses umum dengan data balasan; **`201`** = sukses membuat data baru; **`204`** = sukses tanpa body balasan sama sekali.
4. Karena body balasan `204` kosong melompong, sehingga `response.json()` akan gagal dan melempar `SyntaxError`.
