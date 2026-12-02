# Fase 3 — Materi 13: Alur Lengkap — Dari Tombol "Simpan" sampai Data Tersimpan di Server

> **Studi Kasus Utama:** Pengguna menekan tombol **"Simpan"** pada formulir catatan di aplikasi React — menyatukan seluruh perjalanan dari klik tombol hingga layar berubah, lengkap dengan diagram alur, 5 skenario gagal di tiap titik, dan rubrik penilaian mandiri.

---

## 1. Gambaran Besar

Sampai Materi 12, kamu sudah memahami semua potongan pengetahuan dari **Fase 1 (JavaScript)**, **Fase 2 (React Interaktif)**, hingga **Fase 3 (REST API & DevTools)**. Sekarang kita menyatukan seluruh potongan puzzle itu menjadi **satu gambaran utuh dari ujung ke ujung (*end-to-end*)**.

Dengan menghafal alur lengkap ini (bukan sekadar menghafal sintaks, melainkan memahami *urutan kejadiannya*), setiap kali ada bug di aplikasi nyata nanti, kamu bisa langsung menunjuk dengan tepat: *"Oh, ini macetnya di titik 2 (validasi), titik 6 (CORS), titik 7 (`401` token), atau titik 9 (server `500`)!"*

---

## 2. Analogi Dunia Nyata

Bayangkan seorang mahasiswa menyerahkan **formulir pengajuan surat** dari meja loket sampai masuk ke **brankas arsip pusat** dan menerima **tanda terima resmi**:

| Tahap di Loket Kampus (Analogi) | Tahap Teknis Web (React + REST API) |
| --- | --- |
| **1. Menyerahkan kertas ke loket** | Event `onSubmit` + `e.preventDefault()` |
| **2. Cek kelengkapan tulisan di loket** | Validasi Frontend (Zod / manual) |
| **3. Masukkan ke amplop + tulis stiker + tempel kartu akses** | `JSON.stringify` + Header (`Content-Type`, `Authorization`) |
| **4. Satpam gedung menelepon gedung arsip dulu** | Preflight CORS (`OPTIONS`) oleh Browser |
| **5. Petugas arsip cek kartu akses & cek ulang isi surat** | Server verifikasi JWT + validasi ulang di backend |
| **6. Surat disimpan ke brankas & dibuatkan nomor resi** | Server simpan ke Database + balas `201 Created` + JSON |
| **7. Loket menempelkan resi baru ke papan pengumuman** | React update state secara immutable → Re-render layar! |

---

## 3. Konsep Inti, Langkah demi Langkah

### A. Diagram Alur Lengkap (*End-to-End*)

```text
[PENGGUNA] Klik "Simpan"
     |
     v
[REACT / CLIENT]
  1. onSubmit + e.preventDefault() (tahan reload)
  2. Validasi frontend (kosong? -> STOP di sini, 0 request!)
  3. Susun objek data -> JSON.stringify(data)
  4. Nyalakan loading = true, kirim HTTP Request (POST + URL + Headers + Body)
     |
     v
[BROWSER]
  5. Beda origin + JSON/Auth? -> Kirim Preflight OPTIONS (CORS) dulu!
     |
     v
[SERVER / BACKEND]
  6. Cek Header Authorization: Bearer <token> (salah/expired? -> balas 401!)
  7. Validasi ulang isi Body di server (salah? -> balas 422 / 400!)
  8. Simpan data ke [DATABASE] -> dapat ID baru (database mati? -> balas 500!)
  9. Kirim HTTP Response: 201 Created + Body JSON data baru
     |
     v
[REACT / CLIENT]
 10. Cek response.ok -> parse JSON (await response.json())
 11. Update state immutable: setNotes(prev => [catatanBaru, ...prev])
 12. finally: matikan loading = false -> React re-render -> LAYAR BERUBAH!
```

---

### B. Perjalanan Lengkap Sebuah Request (13 Langkah Bernomor)

1. **Event `onSubmit`:** Pengguna menekan tombol *"Simpan"* → React memanggil `handleSubmit(e)` dan baris pertama menjalankan `e.preventDefault()` agar browser tidak me-reload halaman.
2. **Validasi di Frontend:** React (atau Zod) memeriksa apakah judul dan isi catatan sudah terisi. Jika gagal, tampilkan pesan error merah dan **berhenti** (tidak mengirim request apa pun ke server).
3. **Bentuk Objek Data:** Data dari form dirangkai menjadi objek JavaScript: `{ judul: "Belajar API", isi: "Alur lengkap!" }`.
4. **Serialisasi (`JSON.stringify`):** Objek JavaScript diubah menjadi teks string JSON agar bisa dikirim lewat jaringan internet.
5. **Menyusun HTTP Request:** Method `POST`, URL `https://api.catatancloud.com/api/notes`, Header `Content-Type: application/json` + `Authorization: Bearer <accessToken>`, dan Body teks JSON. (Tombol *Simpan* diberi `disabled` / `loading = true` agar tidak diklik dua kali.)
6. **Preflight CORS (Jika Lintas Origin):** Browser mengirim request `OPTIONS` dulu untuk meminta izin `Access-Control-Allow-Origin` & `Access-Control-Allow-Headers` dari server.
7. **Server Memeriksa Token (Autentikasi):** Server membaca Header `Authorization`, memverifikasi tanda tangan (*signature*) dan waktu kedaluwarsa (`exp`) JWT.
8. **Validasi di Server:** Server **tetap memvalidasi ulang** isi Body JSON (karena siapa pun bisa menembak API langsung lewat Postman tanpa melewati validasi frontend!).
9. **Simpan ke Database:** Server menyimpan catatan baru ke tabel database dan menghasilkan `id` unik serta waktu pembuatan (`createdAt`).
10. **Server Mengirim Response:** Server membalas dengan Status Code **`201 Created`**, Header `Content-Type: application/json`, dan Body JSON berisi catatan yang baru disimpan.
11. **React Menangani Sukses/Gagal:** React mengecek `if (!response.ok)` (menangani `401`, `422`, `500`), lalu membongkar balasan dengan `await response.json()`.
12. **State Diperbarui (Immutable):** React menambahkan catatan baru ke state array secara immutable: `setNotes((prev) => [catatanBaru, ...prev])`, lalu di `finally` mematikan `setLoading(false)`.
13. **Layar Berubah:** React melakukan *re-render* sehingga catatan baru langsung muncul di daftar layar dan form kembali bersih!

---

### C. Bedah Teks Mentah HTTP Request & Response (`POST /api/notes`)

```http
POST /api/notes HTTP/1.1
Host: api.catatancloud.com
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...

{
  "judul": "Ringkasan Fase 3",
  "isi": "Paham alur end-to-end dari klik sampai database!"
}
```
Balasan Server:
```http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "id": 105,
  "judul": "Ringkasan Fase 3",
  "isi": "Paham alur end-to-end dari klik sampai database!",
  "createdAt": "2026-12-02T03:30:00Z"
}
```

---

## 4. Praktik Langsung di Postman / Thunder Client

Mari simulasikan bagian server (Langkah 5 → 10) menggunakan `https://dummyjson.com/todos/add`:

1. Buat request **`POST`** ke `https://dummyjson.com/todos/add`.
2. Tab **Body → raw → JSON**, isi:
   ```json
   {
     "todo": "Simpan catatan dari alur lengkap Materi 13",
     "completed": false,
     "userId": 1
   }
   ```
3. **Tebak dulu sebelum klik Send!** Jika di aplikasi React sesungguhnya validasi frontend gagal pada Langkah 2 (kolom kosong), apakah request di atas pernah sampai ke server?
4. Klik **Send** → **Hasil:** **`201 Created`** (atau `200 OK`) beserta `"id"` baru dari server!
*(Jawaban tebakan: **Tidak pernah!** Jika validasi frontend gagal, alur berhenti di Langkah 2 sehingga 0 request dikirim ke server.)*

---

## 5. Studi Kasus Utama: Skenario Gagal di Setiap Titik ("CatatanCloud")

**Situasi:**
Pengguna menekan tombol **"Simpan"** pada formulir catatan di aplikasi **"CatatanCloud"**. Berikut 5 hal berbeda yang terjadi jika kegagalan muncul di titik yang berbeda:

| Titik Gagal | Penyebab | Apa yang Terlihat di DevTools / Layar? | Tindakan yang Tepat di React |
| --- | --- | --- | --- |
| **Titik 2 (Validasi Frontend)** | Judul kosong | **0 request** di Network Tab! | Tampilkan teks error merah langsung di bawah input. |
| **Titik 6 (CORS)** | Backend lupa `Access-Control-Allow-Origin` | Merah `CORS error` di Network & Console. | Perbaiki konfigurasi CORS di **backend** (atau Vite proxy saat dev). |
| **Titik 7 (Token Kedaluwarsa)** | `accessToken` sudah lewat 30 menit | Status **`401 Unauthorized`** di Network Tab. | Coba perbarui lewat `refreshToken`, atau arahkan ke `/login`. |
| **Titik 8 (Validasi Server)** | Judul > 200 karakter atau data tidak sah | Status **`422`** / **`400`** + JSON `errors`. | Tampilkan pesan error dari server ke pengguna. |
| **Titik 9 (Server Mati / Internet Putus)** | Database *down* atau WiFi terputus | **`500 Internal Server Error`** atau **`Failed to fetch`** (tanpa status code). | Tampilkan pesan ramah *"Koneksi/server bermasalah, coba lagi"* & matikan `loading` di `finally`. |

---

## 6. Kesalahan Umum yang Sering Dialami Pemula

1. **Mengira validasi frontend sudah cukup tanpa validasi server:** Tidak! Siapa pun bisa melewati frontend menggunakan Postman—server tetap wajib memvalidasi ulang.
2. **Lupa mematikan tombol saat `loading === true`:** Karena `POST` tidak idempoten, klik ganda membuat catatan tersimpan 2 kali di database!
3. **Tidak memakai `finally` untuk mematikan `loading`:** Ketika internet putus di Titik 9, tombol stuck di `"Menyimpan..."` selamanya.
4. **Menebak-nebak letak bug tanpa melihat Network Tab:** Padahal 1 lirikan ke kolom Status di Network Tab langsung memberi tahu di titik mana alur terhenti!

---

## 7. Hubungan dengan React

Pratinjau singkat bagaimana seluruh alur 13 langkah tersebut terwujud rapi dalam 1 fungsi `handleSubmit` di React nanti *(pembahasan mendalam di fase berikutnya)*:

```jsx
const handleSubmit = async (e) => {
  e.preventDefault();                                  // 1. Tahan reload
  if (!judul.trim()) return setError("Judul wajib!");  // 2. Validasi frontend
  setLoading(true);
  setError(null);
  try {
    const res = await fetch("https://api.catatancloud.com/api/notes", {
      method: "POST",                                  // 5. Susun Request
      headers: { "Content-Type": "application/json", Authorization: `Bearer ${token}` },
      body: JSON.stringify({ judul, isi })             // 3-4. Objek -> JSON
    });
    if (res.status === 401) throw new Error("Sesi habis, silakan login ulang.");
    if (!res.ok) throw new Error("Gagal menyimpan catatan.");
    const catatanBaru = await res.json();              // 10-11. Baca Response
    setNotes((prev) => [catatanBaru, ...prev]);        // 12-13. Update state -> Re-render!
  } catch (err) {
    setError(err.message);
  } finally {
    setLoading(false);
  }
};
```

---

## 8. Latihan Bertingkat (+ Latihan Wajib Menjelaskan dengan Kata-Kata Sendiri)

### Level 1 (Mudah — Mengurutkan Alur)
Urutkan 5 langkah acak berikut dari awal sampai akhir yang benar:
- (A) Server menyimpan data ke database dan membalas `201 Created`.
- (B) React memanggil `setNotes` secara immutable sehingga layar diperbarui.
- (C) Pengguna menekan tombol "Simpan" → `onSubmit` + `e.preventDefault()`.
- (D) Server memeriksa Header `Authorization: Bearer <token>`.
- (E) React mengubah objek menjadi teks lewat `JSON.stringify` lalu mengirim `POST`.

<details>
<summary>Klik untuk melihat petunjuk Level 1</summary>

Mulai dari aksi pengguna di browser `(C)`, kirim request `(E)`, lalu proses di server `(D)` → `(A)`, lalu kembali ke React `(B)`.

</details>

---

### Level 2 (Sedang — Diagnosis Titik Kegagalan)
Untuk 3 kasus berikut, sebutkan **di titik nomor berapa** alur berhenti dan apakah data sempat masuk ke database:
1. Pengguna klik Simpan saat WiFi laptopnya mati total.
2. Pengguna mengirim judul `"A"` (validasi frontend lolos), tetapi server mewajibkan minimal 5 karakter dan membalas `422`.
3. Pengguna mengirim request dengan `accessToken` yang sudah kedaluwarsa 2 jam lalu (`401`).

<details>
<summary>Klik untuk melihat petunjuk Level 2</summary>

Pada ketiga kasus tersebut, **tidak ada satu pun** yang sempat masuk ke database!

</details>

---

### Level 3 (Latihan Wajib — Jelaskan Alur Ini dengan Kata-Katamu Sendiri!)
Tutup catatanmu sejenak, lalu tulis (atau ucapkan lantang seolah mengajar teman) penjelasan lengkap: **"Apa yang terjadi dari detik pengguna menekan tombol 'Simpan' di React sampai catatan baru muncul di layar?"**

Nilai penjelasanmu sendiri menggunakan **Rubrik Penilaian Mandiri (Total 100 Poin)** berikut:

| Kriteria Rubrik | Bobot | Ceklis Mandiri |
| --- | --- | --- |
| **1. Sisi Awal React** | 20 poin | Menyebut `onSubmit` + `e.preventDefault()`, validasi frontend, dan `JSON.stringify`. |
| **2. Anatomi HTTP Request** | 20 poin | Menyebut `POST`, URL, Header (`Content-Type`, `Authorization: Bearer`), dan Body JSON. |
| **3. Browser & Keamanan** | 20 poin | Menyebut Preflight CORS (`OPTIONS`) jika lintas origin dan pengecekan token JWT di server. |
| **4. Sisi Server & Response** | 20 poin | Menyebut validasi ulang di server, simpan ke database, dan balasan `201 Created` + JSON. |
| **5. Kembali ke React & Skenario Gagal** | 20 poin | Menyebut `response.ok`, `response.json()`, update state immutable → re-render, plus minimal 2 skenario gagal (`401`/`422`/`500`/jaringan putus). |

*(Target lulus latihan ini: **≥ 80 poin**!)*

---

## 9. Cek Pemahaman

1. **Mengapa di Langkah 8 server tetap harus memvalidasi ulang data padahal frontend sudah memvalidasinya dengan Zod di Langkah 2?**
2. **Jika validasi frontend di Langkah 2 gagal, apakah muncul request baru di tab Network DevTools?**
3. **Apa bedanya error jaringan putus (`Failed to fetch`) dengan error server mati (`500 Internal Server Error`)?**
4. **Di langkah mana Preflight `OPTIONS` dikirim, dan siapa yang mengirimkannya?**
5. **Jelaskan dengan kata-katamu sendiri:**
   Mengapa memahami seluruh alur 13 langkah ini membuat proses debugging aplikasi React + API menjadi jauh lebih cepat?

---

## 10. Ringkasan Cepat (Cheat Sheet)

1. Alur simpan data berjalan dalam **4 zona:** React (persiapan) → Browser (CORS) → Server (auth, validasi, DB) → React (update state & layar).
2. `e.preventDefault()` dan validasi frontend mencegah reload dan menghemat request sia-sia.
3. `JSON.stringify` + `Content-Type: application/json` + `Authorization: Bearer <token>` adalah 3 kunci paket request `POST`.
4. Browser otomatis mengirim Preflight `OPTIONS` jika request lintas origin dengan JSON/Auth.
5. Server selalu mengecek **Token (`401`) → Validasi (`422`/`400`) → Database (`500` jika error) → Balas `201 Created`**.
6. Di React, cek `response.ok`, parse dengan `await response.json()`, update state secara **immutable**, dan matikan `loading` di **`finally`**.
7. Setiap titik gagal punya "sidik jari" jelas di DevTools Network Tab & Console!

---

### Materi Berikutnya
Tinggal 1 materi terakhir di Fase 3: **Materi 14 — Ujian Akhir Fase 3 (Standar Lulus)**! Berisi **10 soal campuran** (memilih method & endpoint, membaca status code, menyusun header & body, mendiagnosis CORS vs `401` vs `422`, alur JWT) + **2 soal praktik langsung di Postman/Thunder Client**, lengkap dengan rubrik penilaian dan kunci jawaban!

---

## Kunci Jawaban & Penjelasan Latihan

### Kunci Jawaban Level 1
Urutan yang benar: **`(C) → (E) → (D) → (A) → (B)`**.

### Kunci Jawaban Level 2
1. Berhenti di **Titik 5/6 (Jaringan Putus)** — `Failed to fetch` tanpa status code; **tidak** masuk database.
2. Berhenti di **Titik 8 (Validasi Server — `422`)** — request sampai server tapi ditolak sebelum simpan; **tidak** masuk database.
3. Berhenti di **Titik 7 (Autentikasi Server — `401`)** — ditolak sebelum masuk ke validasi & database; **tidak** masuk database.

### Kunci Jawaban Cek Pemahaman (Nomor 1–4)
1. Karena validasi frontend hanya berjalan di browser dan bisa dilewati dengan mudah (misalnya mengirim request langsung lewat Postman/Thunder Client); server adalah benteng keamanan terakhir bagi database.
2. **Tidak!** Karena kode langsung berhenti (`return`) sebelum memanggil `fetch(...)`.
3. `Failed to fetch` berarti request **gagal mencapai server** (tidak ada status code sama sekali); `500 Internal Server Error` berarti request **sampai ke server**, tetapi terjadi bug/crash di sisi backend atau database.
4. Di **Langkah 6** (tepat sebelum request `POST` asli), dan dikirimkan secara otomatis oleh **Browser**.
