# Materi 13: JSON (`JSON.parse` dan `JSON.stringify`)

> **Studi Kasus Utama:** Kurir mengirim paket data antar dua aplikasi, termasuk menyimpan dan membaca data di `localStorage`.

---

## 1. Gambaran Besar

Saat aplikasi web-mu (React) berkomunikasi dengan server (REST API) atau menyimpan data sementara di browser (`localStorage`), data tidak bisa dikirim dalam bentuk object atau array JavaScript mentah. Jaringan internet dan `localStorage` hanya mengerti satu hal: **teks (string)**.

**JSON** (*JavaScript Object Notation*) adalah bahasa teks universal untuk membungkus dan membongkar data tersebut. Dengan **`JSON.stringify`** (membungkus jadi teks) dan **`JSON.parse`** (membongkar kembali jadi object/array), kamu bisa mengirim data ke API (`POST`), menerima data dari API (`GET`), dan menyimpan keranjang belanja atau data login di browser agar tidak hilang saat halaman di-refresh.

---

## 2. Analogi Dunia Nyata

Bayangkan sebuah **jasa kurir ekspedisi yang mengirim paket antara Aplikasi A (Pengirim) dan Aplikasi B (Penerima)**.

- Di dalam kantor Aplikasi A (kode JavaScript-mu), datamu adalah **barang-barang siap pakai** (object dan array yang bisa langsung diambil propertinya atau di-`.map()`).
- Masalahnya, **kurir internet** dan **loker penitipan browser (`localStorage`)** punya aturan ketat: mereka **hanya mau mengangkut paket berbentuk kardus teks (string)**!
- **`JSON.stringify(...)`** adalah proses **mengepak barang ke dalam kardus teks** sebelum diserahkan ke kurir atau dimasukkan ke loker `localStorage`.
- **`JSON.parse(...)`** adalah proses **unboxing (membongkar kardus)** di Aplikasi B agar barangnya kembali menjadi object/array hidup yang bisa dipakai lagi.

Kita akan terus memakai analogi mengepak & membongkar paket kurir ini sepanjang materi.

---

## 3. Konsep Inti, Langkah demi Langkah

Sebelum menulis kode, kenali dulu 4 istilah teknis yang akan kita pakai:

- **JSON (*JavaScript Object Notation*):** Format teks standar untuk bertukar data antar aplikasi. Bentuknya mirip object/array JavaScript, tapi punya aturan lebih ketat:
  1. Semua nama key **WAJIB** dibungkus **tanda kutip ganda (`"..."`)**, bukan kutip tunggal.
  2. **Tidak boleh** ada koma berlebih (*trailing comma*) di item terakhir.
  3. Hanya boleh menyimpan data murni (string, number, boolean, null, array, object)—tidak bisa menyimpan function.
- **`JSON.stringify(data)`:** Mengubah object/array JavaScript menjadi **string JSON**.
- **`JSON.parse(teksJson)`:** Mengubah string JSON kembali menjadi **object/array JavaScript**.
- **`localStorage`:** "Loker penyimpanan mini" bawaan browser yang menyimpan data di komputer pengguna agar **tidak hilang meski halaman di-refresh**. Cara pakainya:
  - `localStorage.setItem("kunci", "nilaiTeks")` -> menyimpan
  - `localStorage.getItem("kunci")` -> membaca (mengembalikan `null` jika belum ada)
  - `localStorage.removeItem("kunci")` -> menghapus

---

### Langkah A: Mengepak Data dengan `JSON.stringify`

Mari lihat perbedaan antara object JavaScript asli dan hasil `JSON.stringify`:

```js
const paketData = {
  resi: "EXP-101",
  pengirim: "Toko Buku Kampus",
  beratKg: 2,
  fragile: true
};

const kardusJson = JSON.stringify(paketData);

console.log("Tipe data asli  :", typeof paketData);
console.log("Tipe data JSON  :", typeof kardusJson);
console.log("Isi kardus JSON :", kardusJson);
```

Penjelasan baris per baris:
- Baris 1–6: Object JavaScript biasa.
- Baris 8: `JSON.stringify(paketData)` mengubah seluruh object tersebut menjadi **satu buah string panjang**.
- Baris 10–12: Mengecek tipe datanya pakai `typeof` (Materi 1) dan mencetak hasilnya.

Output di console:
```text
Tipe data asli  : object
Tipe data JSON  : string
Isi kardus JSON : {"resi":"EXP-101","pengirim":"Toko Buku Kampus","beratKg":2,"fragile":true}
```

Perhatikan bahwa di dalam string JSON, semua nama key (`"resi"`, `"pengirim"`, dst.) otomatis dibungkus tanda kutip ganda!

---

### Langkah B: Membongkar Data dengan `JSON.parse`

Sekarang bayangkan Aplikasi B menerima string `kardusJson` tersebut dari kurir. Sebelum bisa mengakses `.resi` atau `.pengirim`, kita **harus membongkarnya dulu** dengan `JSON.parse`:

```js
const teksDariKurir = '{"resi":"EXP-101","pengirim":"Toko Buku Kampus","beratKg":2,"fragile":true}';

// Unboxing: ubah string JSON kembali menjadi object JS
const dataTerbuka = JSON.parse(teksDariKurir);

console.log("Tipe setelah parse:", typeof dataTerbuka);
console.log(`Resi: ${dataTerbuka.resi} | Pengirim: ${dataTerbuka.pengirim}`);
```

Penjelasan baris per baris:
- Baris 1: Data mentah yang diterima berupa string JSON.
- Baris 4: `JSON.parse(...)` mengubah string tersebut kembali menjadi object JavaScript.
- Baris 7: Sekarang kita bisa langsung mengambil `dataTerbuka.resi` dan `dataTerbuka.pengirim`!

Output di console:
```text
Tipe setelah parse: object
Resi: EXP-101 | Pengirim: Toko Buku Kampus
```

---

### Langkah C: Menyimpan & Membaca Array/Object di `localStorage` (Browser)

Karena `localStorage` hanya bisa menyimpan **string**, polanya selalu pasangan dua langkah:
- **Simpan:** `localStorage.setItem("kunci", JSON.stringify(data))`
- **Baca:** `JSON.parse(localStorage.getItem("kunci"))`

```js
// (Jalankan potongan ini di Browser Console / Inspect -> Console)
const daftarPaket = [
  { resi: "EXP-101", tujuan: "Bandung" },
  { resi: "EXP-102", tujuan: "Surabaya" }
];

// 1. SIMPAN ke localStorage (wajib stringify dulu!)
localStorage.setItem("riwayat_paket", JSON.stringify(daftarPaket));

// 2. BACA kembali dari localStorage (wajib parse dulu!)
const teksTersimpan = localStorage.getItem("riwayat_paket");
const paketDariStorage = teksTersimpan ? JSON.parse(teksTersimpan) : [];

console.log("Jumlah paket tersimpan:", paketDariStorage.length);
console.log("Tujuan paket pertama  :", paketDariStorage[0].tujuan);
```

Output di browser console:
```text
Jumlah paket tersimpan: 2
Tujuan paket pertama  : Bandung
```

---

## 4. Studi Kasus Utama: Kurir Data Antar Dua Aplikasi & `localStorage`

**Situasi:**
Kamu sedang membangun dua bagian aplikasi ekspedisi: **Aplikasi Gudang** (pengirim data) dan **Aplikasi Pelacakan** (penerima data). Aplikasi Gudang harus mengepak daftar paket menjadi JSON untuk dikirim, lalu Aplikasi Pelacakan membongkarnya, mengolahnya, dan menyimpannya ke penyimpanan agar riwayat paket tidak hilang saat aplikasi ditutup.

---

### Tahap 1: Versi Paling Dasar (Kirim & Terima Antar Dua Aplikasi)

```js
// === APLIKASI A (GUDANG) ===
const paketDariGudang = {
  id: 501,
  barang: "Laptop Mahasiswa",
  penerima: "Dina",
  asuransi: true
};

const paketSiapKirim = JSON.stringify(paketDariGudang);
console.log("[Gudang] Mengirim teks JSON:", paketSiapKirim);

// === APLIKASI B (PELACAKAN) ===
const paketDiterima = JSON.parse(paketSiapKirim);
console.log(`[Pelacakan] Paket #${paketDiterima.id} (${paketDiterima.barang}) untuk ${paketDiterima.penerima} diterima!`);
```

Output di console:
```text
[Gudang] Mengirim teks JSON: {"id":501,"barang":"Laptop Mahasiswa","penerima":"Dina","asuransi":true}
[Pelacakan] Paket #501 (Laptop Mahasiswa) untuk Dina diterima!
```

---

### Tahap 2: Versi Lebih Rapi & Lengkap (Siap Jalan di Browser Console maupun Node.js!)

*(Catatan: Karena `localStorage` hanya tersedia di browser, di bawah ini kita tambahkan simulasi `storage` sederhana jika kamu menjalankannya di Node.js, tapi jika kamu jalankan di Browser Console, ia otomatis memakai `localStorage` asli!)*

```js
// Pengaman agar kode bisa langsung dicoba di Browser Console MAUPUN Node.js
const penyimpanan =
  typeof localStorage !== "undefined"
    ? localStorage
    : (() => {
        const memori = {};
        return {
          setItem: (k, v) => { memori[k] = String(v); },
          getItem: (k) => memori[k] ?? null,
          removeItem: (k) => { delete memori[k]; }
        };
      })();

// 1. APLIKASI GUDANG: Data awal berupa array of object
const kirimanHariIni = [
  { resi: "KR-01", penerima: "Raka", kota: "Bandung", ongkir: 18000 },
  { resi: "KR-02", penerima: "Siti", kota: "Yogyakarta", ongkir: 22000 }
];

// 2. Mengepak menjadi JSON (ditambah argumen null, 2 agar formatnya rapi untuk dibaca)
const paketJson = JSON.stringify(kirimanHariIni);
console.log("=== 1. PAKET JSON DIKIRIM KURIR ===");
console.log(paketJson);

// 3. Menyimpan ke localStorage
penyimpanan.setItem("data_kiriman", paketJson);

// 4. Fungsi pembantu untuk membaca JSON secara aman dengan try/catch (Materi 12!)
const bacaDariStorage = (kunci, nilaiCadangan = []) => {
  const teksMentah = penyimpanan.getItem(kunci);
  if (!teksMentah) {
    return nilaiCadangan;
  }

  try {
    return JSON.parse(teksMentah);
  } catch (error) {
    console.log("[ERROR] Data JSON rusak, memakai nilai cadangan.");
    return nilaiCadangan;
  }
};

// 5. APLIKASI PELACAKAN: Membaca & membongkar kembali data dari storage
const dataTerbuka = bacaDariStorage("data_kiriman", []);

// 6. Setelah di-parse, kita bisa pakai map & reduce lagi seperti biasa!
const totalOngkir = dataTerbuka.reduce((acc, item) => acc + item.ongkir, 0);
const daftarResi = dataTerbuka.map((item) => `${item.resi} (${item.penerima} - ${item.kota})`);

console.log("\n=== 2. DATA DIBONGKAR DI APLIKASI PENERIMA ===");
console.log("Daftar Resi :", daftarResi);
console.log(`Total Ongkir: Rp${totalOngkir}`);
```

Output di console:
```text
=== 1. PAKET JSON DIKIRIM KURIR ===
[{"resi":"KR-01","penerima":"Raka","kota":"Bandung","ongkir":18000},{"resi":"KR-02","penerima":"Siti","kota":"Yogyakarta","ongkir":22000}]

=== 2. DATA DIBONGKAR DI APLIKASI PENERIMA ===
Daftar Resi : [ 'KR-01 (Raka - Bandung)', 'KR-02 (Siti - Yogyakarta)' ]
Total Ongkir: Rp40000
```

---

## 5. Kesalahan Umum yang Sering Dialami Pemula

### Kesalahan 1: Menyimpan Object Langsung ke `localStorage` Tanpa `JSON.stringify`

**Bagian ini memang sering bikin bingung.**

**Kode yang salah:**
```js
const user = { nama: "Raka", role: "admin" };
localStorage.setItem("user", user); // Lupa JSON.stringify!

console.log(localStorage.getItem("user"));
```

**Hasil yang keliru:**
```text
[object Object]
```

**Penyebab:**
`localStorage` memaksa mengubah apa pun menjadi string. Object biasa yang dipaksa menjadi string berubah menjadi tulisan `"[object Object]"`—datanya hilang!

**Versi yang benar:**
```js
localStorage.setItem("user", JSON.stringify(user));
```

---

### Kesalahan 2: Lupa `JSON.parse` Saat Membaca dari `localStorage`

**Kode yang salah:**
```js
// Anggap di localStorage tersimpan '[{"nama":"Kopi"}]'
const data = localStorage.getItem("keranjang");
console.log(data.map((item) => item.nama)); // Crash!
```

**Hasil error:**
```text
TypeError: data.map is not a function
```

**Penyebab:**
`data` masih berbentuk **string** (kardus belum dibongkar), sedangkan `.map()` hanya dimiliki oleh **array**!

**Versi yang benar:**
```js
const teks = localStorage.getItem("keranjang");
const data = teks ? JSON.parse(teks) : [];
console.log(data.map((item) => item.nama)); // Output: [ 'Kopi' ]
```

---

### Kesalahan 3: Format Teks JSON Salah Saat Dipanggil `JSON.parse`

**Kode yang salah:**
```js
// Salah: key pakai kutip tunggal & ada koma berlebih di belakang!
const jsonRusak = "{'nama': 'Dina',}";
const hasil = JSON.parse(jsonRusak);
```

**Hasil error:**
```text
SyntaxError: Expected property name or '}' in JSON
```

**Penyebab:**
Aturan JSON wajib memakai **kutip ganda (`"..."`)** dan **tanpa koma berlebih** di akhir.

**Versi yang benar:**
```js
const jsonBenar = '{"nama": "Dina"}';
const hasil = JSON.parse(jsonBenar);
console.log(hasil.nama); // Output: Dina
```

---

### Kesalahan 4: Tidak Membungkus `JSON.parse` dengan `try / catch`

Jika suatu saat data di `localStorage` rusak atau terpotong, `JSON.parse` akan melempar `SyntaxError` yang membuat seluruh halaman React crash (layar putih). Selalu bungkus `JSON.parse` dengan `try / catch` (Materi 12) seperti pada fungsi `bacaDariStorage` di Studi Kasus Utama!

---

## 6. Hubungan dengan React dan API

Ada **dua tempat** di mana JSON muncul terus-menerus saat kamu membangun aplikasi React + REST API:

```js
// 1. MENGIRIM DATA BARU KE REST API (POST) — pakai JSON.stringify!
const tambahProdukKeApi = async (produkBaru) => {
  const response = await fetch("https://api.tokoku.com/produk", {
    method: "POST",
    headers: {
      "Content-Type": "application/json" // Beri tahu server bahwa kita kirim JSON
    },
    body: JSON.stringify(produkBaru) // Bungkus object JS menjadi teks JSON!
  });

  // 2. MENERIMA BALASAN DARI API — response.json() otomatis melakukan JSON.parse!
  const hasil = await response.json();
  return hasil;
};
```

Dan di React, `localStorage` + `JSON.stringify` / `JSON.parse` sering dipakai untuk menyimpan **keranjang belanja**, **tema gelap/terang**, atau **daftar tugas** agar tetap ada setelah pengguna menekan tombol *Refresh*!

---

## 7. Latihan Bertingkat

Untuk latihan ini, kita pakai kasus baru: **Aplikasi Catatan Harian ("CatatanKu")** yang menyimpan pengaturan tema dan daftar catatan mahasiswa.

Coba kerjakan sendiri dulu di console browser atau Node.js sebelum membuka petunjuk dan kunci jawaban di bawah!

### Level 1 (Mudah — Meniru Contoh)
Diberikan object pengaturan aplikasi:
```js
const pengaturan = {
  tema: "gelap",
  ukuranFont: 16,
  notifikasiAktif: true
};
```
1. Ubah `pengaturan` menjadi teks JSON menggunakan `JSON.stringify` dan simpan ke variabel `teksPengaturan`.
2. Cetak `teksPengaturan` dan `typeof teksPengaturan` ke console.

<details>
<summary>Klik untuk melihat petunjuk Level 1</summary>

Gunakan `const teksPengaturan = JSON.stringify(pengaturan);`.

</details>

---

### Level 2 (Sedang — Mengubah dan Menggabungkan)
Diberikan string JSON yang diterima dari server/storage:
```js
const jsonCatatan = '[{"id":1,"judul":"Belajar JS","selesai":true},{"id":2,"judul":"Kerjakan Skripsi","selesai":false}]';
```
1. Bongkar `jsonCatatan` menjadi array JavaScript menggunakan `JSON.parse` dan simpan di `daftarCatatan`.
2. Gunakan `filter` (Materi 3) untuk mengambil catatan yang `selesai === false`.
3. Cetak judul catatan yang belum selesai tersebut ke console!

Output yang diharapkan:
```text
Belum selesai: [ 'Kerjakan Skripsi' ]
```

<details>
<summary>Klik untuk melihat petunjuk Level 2</summary>

Setelah `const daftarCatatan = JSON.parse(jsonCatatan);`, sambungkan `.filter((c) => !c.selesai).map((c) => c.judul)`.

</details>

---

### Level 3 (Menantang — Memecahkan Masalah Sendiri)
Buat fungsi `parseAman(teksJson, cadangan)` yang:
1. Mencoba mem-parse `teksJson` dengan `JSON.parse` di dalam `try`.
2. Jika gagal (masuk `catch`), cetak pesan `"JSON tidak valid!"` dan kembalikan nilai `cadangan`.
3. Uji fungsi tersebut dengan 2 input:
   - Input valid: `'{"judul":"Rapat Himpunan","penting":true}'` dengan cadangan `{}`
   - Input rusak: `'{judul: Rapat}'` dengan cadangan `{ judul: "Kosong", penting: false }`

<details>
<summary>Klik untuk melihat petunjuk Level 3</summary>

```js
const parseAman = (teksJson, cadangan) => {
  try {
    return JSON.parse(teksJson);
  } catch (err) {
    console.log("JSON tidak valid!");
    return cadangan;
  }
};
```

</details>

---

## 8. Cek Pemahaman

Jawablah 5 pertanyaan berikut tanpa menjalankan kodenya terlebih dahulu:

1. **Apa hasil `typeof` dari baris terakhir kode ini?**
   ```js
   const teks = JSON.stringify({ nama: "Budi" });
   console.log(typeof teks);
   ```

2. **Mengapa kode di bawah ini menghasilkan error `SyntaxError`?**
   ```js
   const data = JSON.parse("{ nama: 'Budi' }");
   ```

3. **Apa yang akan tersimpan di `localStorage` jika kamu langsung menjalankan `localStorage.setItem("profil", { nama: "Dina" })` tanpa `JSON.stringify`?**

4. **Mengapa kita perlu memakai `JSON.parse` setelah membaca array dari `localStorage.getItem(...)`?**

5. **Jelaskan dengan kata-katamu sendiri:**
   Apa perbedaan `JSON.stringify` dan `JSON.parse`, dan kapan masing-masing dipakai saat bekerja dengan REST API atau `localStorage`?

---

## 9. Ringkasan Cepat (Cheat Sheet)

1. **JSON** adalah format teks standar untuk mengirim data lewat API dan menyimpannya di `localStorage`.
2. **`JSON.stringify(data)`**: mengubah object/array JS -> **string JSON** (mengepak paket).
3. **`JSON.parse(teks)`**: mengubah string JSON -> **object/array JS** (membongkar paket).
4. Aturan ketat JSON: semua key wajib memakai **kutip ganda (`"..."`)** dan tidak boleh ada koma berlebih di akhir.
5. `localStorage` hanya menyimpan string: simpan pakai `JSON.stringify`, baca pakai `JSON.parse`.
6. Selalu bungkus `JSON.parse` dengan **`try / catch`** dan beri nilai cadangan jika datanya `null` atau rusak.
7. Saat mengirim data `POST` ke API dengan `fetch`, bungkus `body` dengan `JSON.stringify(data)`.

---

## Kunci Jawaban & Penjelasan Latihan

> Pastikan kamu sudah mencoba mengerjakan sendiri sebelum melihat bagian ini ya!

### Kunci Jawaban Level 1
```js
const pengaturan = {
  tema: "gelap",
  ukuranFont: 16,
  notifikasiAktif: true
};

const teksPengaturan = JSON.stringify(pengaturan);

console.log(teksPengaturan);
console.log("Tipe data:", typeof teksPengaturan);
// Output:
// {"tema":"gelap","ukuranFont":16,"notifikasiAktif":true}
// Tipe data: string
```
**Penjelasan:** `JSON.stringify` mengubah seluruh object menjadi satu string JSON yang siap disimpan atau dikirim.

---

### Kunci Jawaban Level 2
```js
const jsonCatatan = '[{"id":1,"judul":"Belajar JS","selesai":true},{"id":2,"judul":"Kerjakan Skripsi","selesai":false}]';

const daftarCatatan = JSON.parse(jsonCatatan);

const belumSelesai = daftarCatatan
  .filter((c) => c.selesai === false)
  .map((c) => c.judul);

console.log("Belum selesai:", belumSelesai);
// Output: Belum selesai: [ 'Kerjakan Skripsi' ]
```
**Penjelasan:** Setelah `JSON.parse` mengubah string menjadi array asli, barulah method `filter` dan `map` bisa dijalankan.

---

### Kunci Jawaban Level 3
```js
const parseAman = (teksJson, cadangan) => {
  try {
    return JSON.parse(teksJson);
  } catch (error) {
    console.log("JSON tidak valid!");
    return cadangan;
  }
};

const hasil1 = parseAman('{"judul":"Rapat Himpunan","penting":true}', {});
const hasil2 = parseAman('{judul: Rapat}', { judul: "Kosong", penting: false });

console.log("Hasil 1:", hasil1);
console.log("Hasil 2:", hasil2);
// Output:
// JSON tidak valid!
// Hasil 1: { judul: 'Rapat Himpunan', penting: true }
// Hasil 2: { judul: 'Kosong', penting: false }
```
**Penjelasan:** Input pertama valid sehingga langsung dikembalikan sebagai object. Input kedua rusak (tidak memakai kutip ganda), sehingga ditangkap oleh `catch` dan mengembalikan nilai cadangan tanpa membuat aplikasi crash.

---

### Kunci Jawaban Cek Pemahaman (Nomor 1–4)
1. **`string`** — karena `JSON.stringify` selalu menghasilkan teks (string).
2. Karena tidak memenuhi aturan JSON: key `nama` tidak dibungkus kutip ganda (`"nama"`), dan nilainya memakai kutip tunggal (`'Budi'`) bukannya kutip ganda (`"Budi"`).
3. Teks **`"[object Object]"`**, sehingga data aslinya hilang.
4. Karena `localStorage.getItem` mengembalikan **string**, bukan array. Tanpa `JSON.parse`, kita tidak bisa memakai method array seperti `.map()` atau `.filter()`.
