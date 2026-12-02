# Materi 14: ES Modules (`import` dan `export`)

> **Studi Kasus Utama:** Memecah satu file besar toko online menjadi beberapa file kecil yang rapi (`export default` vs `named export`).

---

## 1. Gambaran Besar

Saat belajar materi 1 sampai 13, semua kode kita masih muat di satu file kecil. Masalahnya, di proyek nyata seperti toko online atau aplikasi React, kodenya bisa mencapai ribuan baris—jika semua data, rumus perhitungan, pemanggilan API, dan tampilan ditumpuk di **satu file raksasa**, kamu akan pusing mencari bug dan tidak bisa bekerja bareng tim.

**ES Modules (`import` dan `export`)** menyelesaikan masalah ini dengan memecah kode menjadi banyak file kecil yang fokus pada satu tugas, lalu saling menghubungkannya. Kalau kamu tidak paham perbedaan `export default` dan `named export`, kamu akan terus-terusan kena error merah saat meng-import komponen, fungsi helper, atau fungsi API di React.

---

## 2. Analogi Dunia Nyata

Bayangkan sebuah **toko online yang makin ramai**. Awalnya pemilik toko melakukan semuanya di satu meja sempit (satu file besar): nyimpan daftar produk, menghitung ongkir, memformat harga, sampai melayani pembeli.

Agar rapi dan tidak kacau, toko itu dipecah menjadi beberapa **ruangan/departemen kecil**:
- **Ruang Gudang (`produk.js`):** Khusus menyimpan daftar produk.
- **Ruang Label Harga (`formatHarga.js`):** Punya **satu mesin utama** untuk mengubah angka `25000` jadi `"Rp25.000"` -> cocok memakai **`export default`** (1 kiriman utama).
- **Ruang Kasir (`kalkulator.js`):** Punya **beberapa alat berbeda** (hitung subtotal, hitung diskon, hitung pajak) -> cocok memakai **`named export`** (banyak kiriman berlabel).
- **Meja Utama (`app.js`):** Tidak perlu membuat ulang alat-alat itu—cukup meminjam (**`import`**) dari masing-masing ruangan sesuai kebutuhan!

Kita akan terus memakai analogi departemen toko online ini sepanjang materi.

---

## 3. Konsep Inti, Langkah demi Langkah

Sebelum melihat kode, kenali dulu 5 istilah teknis yang akan kita pakai:

- **Module (Modul):** Satu file JavaScript yang berdiri sendiri dan punya satu tanggung jawab jelas.
- **`export`:** Perintah untuk **membagikan** variabel, data, atau fungsi dari sebuah file agar bisa dipakai file lain. (Apa pun yang tidak di-`export` bersifat rahasia di dalam file itu saja.)
- **`import`:** Perintah untuk **mengambil** data atau fungsi yang sudah di-`export` dari file lain.
- **Named Export (`export const ...`):** Membagikan **banyak item** dengan namanya masing-masing. Saat meng-`import`, **WAJIB memakai kurung kurawal `{ ... }`** dan nama harus sama persis.
- **Default Export (`export default ...`):** Membagikan **SATU item utama** dari satu file (maksimal hanya boleh 1 per file). Saat meng-`import`, **TANPA kurung kurawal** dan kamu **bebas menamainya apa saja**.
- **Relative Path (`./` dan `../`):** Alamat file lokal:
  - `./namaFile.js` = file berada di **folder yang sama**.
  - `../namaFile.js` = naik **1 folder ke atas**.

---

### Langkah A: `Named Export` (Membagikan Banyak Item Sekaligus)

Cocok untuk file utilitas/kumpulan rumus seperti `kalkulator.js`.

**File: `kalkulator.js`**
```js
export const hitungSubtotal = (harga, qty) => harga * qty;

export const hitungDiskon = (total, persen) => total * (persen / 100);

export const PAJAK = 0.11;
```

**File: `app.js`** (di folder yang sama)
```js
// WAJIB pakai { ... } dan nama harus persis sama dengan yang di-export!
import { hitungSubtotal, hitungDiskon, PAJAK } from "./kalkulator.js";

const subtotal = hitungSubtotal(50000, 2);
const diskon = hitungDiskon(subtotal, 10);
const pajak = subtotal * PAJAK;

console.log(`Subtotal: Rp${subtotal}`);
console.log(`Diskon  : Rp${diskon}`);
console.log(`Pajak   : Rp${pajak}`);
```

Penjelasan baris per baris:
- Di `kalkulator.js`: Kata `export` di depan `const` menandakan ketiga item tersebut boleh diambil oleh file lain.
- Di `app.js` Baris 2: Kita mengambil `hitungSubtotal`, `hitungDiskon`, dan `PAJAK` dari `"./kalkulator.js"` memakai `{ ... }`.
- Kalau ingin mengganti nama saat import (agar tidak bentrok), pakai kata kunci `as`:
  `import { PAJAK as TARIF_PPN } from "./kalkulator.js";`

Output di console:
```text
Subtotal: Rp100000
Diskon  : Rp10000
Pajak   : Rp11000
```

---

### Langkah B: `Default Export` (Membagikan Satu Item Utama)

Cocok untuk file yang memang cuma punya **1 tugas utama** (seperti 1 komponen React atau 1 fungsi pemformat harga).

**File: `formatRupiah.js`**
```js
const formatRupiah = (angka) => {
  return `Rp${angka.toLocaleString("id-ID")}`;
};

// Hanya boleh ada SATU export default per file!
export default formatRupiah;
```

**File: `app.js`**
```js
// TANPA kurung kurawal { }, dan namanya bebas (boleh formatRupiah, boleh keRupiah)
import formatRupiah from "./formatRupiah.js";

console.log(formatRupiah(150000));
```

Penjelasan baris per baris:
- `angka.toLocaleString("id-ID")` adalah fitur bawaan number di JavaScript untuk memformat angka dengan titik ribuan Indonesia (`150000` -> `"150.000"`).
- Di `formatRupiah.js` Baris 6: `export default formatRupiah` menjadikannya ekspor utama.
- Di `app.js` Baris 2: Meng-import langsung tanpa `{ }`.

Output di console:
```text
Rp150.000
```

---

### Langkah C: Ringkasan Perbedaan `Default` vs `Named Export`

| Ciri-ciri | `export default` | `named export` (`export const`) |
| --- | --- | --- |
| Jumlah per file | Maksimal **1** | **Bebas** (boleh banyak) |
| Cara `import` | **Tanpa `{ }`**: `import x from "./file.js"` | **Pakai `{ }`**: `import { x, y } from "./file.js"` |
| Nama saat `import` | **Bebas** ganti nama | **Harus persis** (atau pakai `as`) |
| Paling sering dipakai untuk | Komponen React (`KartuProduk.jsx`), 1 fungsi utama | Kumpulan fungsi helper, konstanta, fungsi API |

---

## 4. Studi Kasus Utama: Memecah File Besar Toko Online

**Situasi:**
Toko online **"BelanjaKampus"** awalnya menumpuk daftar produk, fungsi hitung keranjang, format mata uang, dan kode utama di **satu file `toko.js` yang panjang**. Sekarang kamu diminta memecahnya menjadi 4 file kecil yang rapi agar mudah dirawat dan siap dikembangkan bersama tim.

---

### Tahap 1: Sebelum Dipecah (1 File Menumpuk)

```js
// toko-lama.js (semua dicampur jadi satu — makin lama makin berantakan!)
const produk = [
  { id: 1, nama: "Kaos Kampus", harga: 85000 },
  { id: 2, nama: "Tumbler", harga: 65000 }
];
const formatRupiah = (n) => `Rp${n.toLocaleString("id-ID")}`;
const hitungTotal = (items) => items.reduce((acc, i) => acc + i.harga, 0);

console.log("Total:", formatRupiah(hitungTotal(produk)));
```

---

### Tahap 2: Sesudah Dipecah Menjadi ES Modules yang Rapi (Siap Jalan)

> **Cara menjalankan di Node.js:** Simpan 4 file berikut di satu folder yang sama, lalu tambahkan file `package.json` berisi `{ "type": "module" }` (atau beri akhiran `.mjs` pada nama filenya), kemudian jalankan `node main.js`.

**1. File `dataProduk.js` (Named Export — khusus data):**
```js
export const daftarProduk = [
  { id: 1, nama: "Kaos Kampus", kategori: "Pakaian", harga: 85000 },
  { id: 2, nama: "Tumbler Stainless", kategori: "Aksesoris", harga: 65000 },
  { id: 3, nama: "Totebag Kanvas", kategori: "Aksesoris", harga: 45000 }
];
```

**2. File `formatRupiah.js` (Default Export — 1 fungsi utama):**
```js
const formatRupiah = (angka) => `Rp${angka.toLocaleString("id-ID")}`;

export default formatRupiah;
```

**3. File `keranjangUtils.js` (Named Export — kumpulan fungsi bantu):**
```js
export const hitungTotalHarga = (daftar) => {
  return daftar.reduce((acc, item) => acc + item.harga, 0);
};

export const filterKategori = (daftar, kategori) => {
  return daftar.filter(
    (item) => item.kategori.toLowerCase() === kategori.toLowerCase()
  );
};
```

**4. File `main.js` (File Utama — tinggal `import` dan pakai!):**
```js
import { daftarProduk } from "./dataProduk.js";
import formatRupiah from "./formatRupiah.js";
import { hitungTotalHarga, filterKategori } from "./keranjangUtils.js";

// 1. Ambil produk kategori Aksesoris
const aksesoris = filterKategori(daftarProduk, "Aksesoris");

// 2. Hitung total harga semua produk & total khusus aksesoris
const totalSemua = hitungTotalHarga(daftarProduk);
const totalAksesoris = hitungTotalHarga(aksesoris);

// 3. Cetak laporan dengan formatRupiah
console.log("=== RINGKASAN BELANJAKAMPUS ===");
console.log(`Jumlah semua produk : ${daftarProduk.length} item`);
console.log(`Total semua produk  : ${formatRupiah(totalSemua)}`);
console.log(`Produk Aksesoris    : ${aksesoris.map((p) => p.nama).join(", ")}`);
console.log(`Total Aksesoris     : ${formatRupiah(totalAksesoris)}`);
```

Output di console saat menjalankan `node main.js`:
```text
=== RINGKASAN BELANJAKAMPUS ===
Jumlah semua produk : 3 item
Total semua produk  : Rp195.000
Produk Aksesoris    : Tumbler Stainless, Totebag Kanvas
Total Aksesoris     : Rp110.000
```

Lihat betapa rapinya `main.js`! Setiap file punya satu tugas jelas: kalau mau ubah format mata uang tinggal buka `formatRupiah.js`, kalau mau tambah produk tinggal buka `dataProduk.js`.

---

## 5. Kesalahan Umum yang Sering Dialami Pemula

### Kesalahan 1: Tertukar Kurung Kurawal `{ }` Antara Default dan Named Export

**Bagian ini memang sering bikin bingung.** Ini error import nomor 1 paling sering muncul di React!

**Kode yang salah:**
```js
// Di formatRupiah.js tertulis: export default formatRupiah;
// Tapi di main.js malah pakai kurung kurawal:
import { formatRupiah } from "./formatRupiah.js";
```

**Hasil error:**
```text
SyntaxError: The requested module './formatRupiah.js' does not provide an export named 'formatRupiah'
```

**Penyebab:**
`formatRupiah` diekspor sebagai `default`, jadi tidak boleh memakai `{ }`. Sebaliknya, jika diekspor sebagai `export const ...`, wajib memakai `{ }`.

**Versi yang benar:**
```js
import formatRupiah from "./formatRupiah.js";
```

---

### Kesalahan 2: Lupa Menulis `./` di Depan File Lokal

**Kode yang salah:**
```js
import formatRupiah from "formatRupiah.js"; // Tidak ada ./
```

**Hasil error:**
```text
Error: Cannot find package 'formatRupiah.js'
```

**Penyebab:**
Tanpa `./` atau `../`, JavaScript mengira kamu mau meng-import library eksternal yang diinstal lewat `npm` (seperti `import { useState } from "react"`).

**Versi yang benar:**
```js
import formatRupiah from "./formatRupiah.js";
```

---

### Kesalahan 3: Menulis Lebih dari Satu `export default` di Satu File

**Kode yang salah:**
```js
// utils.js
export default const tambah = (a, b) => a + b;
export default const kurang = (a, b) => a - b; // Error!
```

**Hasil error:**
```text
SyntaxError: Identifier '.default' has already been declared
```

**Versi yang benar:**
Jika ada lebih dari satu fungsi dalam satu file, gunakan **named export**:
```js
export const tambah = (a, b) => a + b;
export const kurang = (a, b) => a - b;
```

---

### Kesalahan 4: Lupa Menulis `export` di File Sumber

Jika kamu membuat `const diskon = 10;` di `aturan.js` tanpa kata `export`, file lain **tidak bisa** meng-import `diskon`. Selalu pastikan item yang mau dibagikan sudah diberi `export` atau `export default`.

---

## 6. Hubungan dengan React dan API

Setiap proyek React modern (seperti yang dibuat dengan Vite) sepenuhnya dibangun di atas ES Modules. Inilah gambaran nyata struktur folder & cara import/export di React:

```text
src/
├── services/
│   └── produkApi.js      <-- named export: ambilSemuaProduk, tambahProduk
├── utils/
│   └── formatRupiah.js   <-- default export: formatRupiah
├── components/
│   └── KartuProduk.jsx   <-- default export: KartuProduk
└── App.jsx               <-- meng-import semuanya!
```

Di dalam `src/App.jsx`:
```jsx
import { useState } from "react";                  // Library npm (tanpa ./)
import KartuProduk from "./components/KartuProduk"; // Default export (tanpa { })
import formatRupiah from "./utils/formatRupiah";    // Default export (tanpa { })
import { ambilSemuaProduk } from "./services/produkApi"; // Named export (pakai { })

export default function App() {
  const [produk, setProduk] = useState([]);
  // ... pakai ambilSemuaProduk, KartuProduk, dan formatRupiah di sini!
}
```

Sekarang setiap kali kamu membuka proyek React dan melihat deretan `import` di bagian atas file, semuanya sudah 100% masuk akal!

---

## 7. Latihan Bertingkat

Untuk latihan ini, kita pakai kasus baru: **Aplikasi Penghitung Kalori Harian ("SehatYuk")**.

*(Kamu bisa menuliskan jawaban sebagai potongan kode untuk masing-masing nama file, atau langsung mempraktikkannya di foldermu dengan Node.js!)*

### Level 1 (Mudah — Meniru Contoh)
Buat 2 file:
1. `kalori.js`: ekspor sebuah **default export** berupa arrow function `hitungTotalKalori(daftarMakanan)` yang menjumlahkan `item.kalori` memakai `reduce` (Materi 5).
2. `index.js`: import fungsi tersebut dan jalankan pada:
   ```js
   const sarapan = [
     { nama: "Nasi Putih", kalori: 200 },
     { nama: "Telur Rebus", kalori: 80 }
   ];
   ```
   Cetak hasilnya: `"Total kalori sarapan: 280 kkal"`.

<details>
<summary>Klik untuk melihat petunjuk Level 1</summary>

Di `kalori.js`, akhiri dengan `export default hitungTotalKalori;`. Di `index.js`, import tanpa kurung kurawal: `import hitungTotalKalori from "./kalori.js";`.

</details>

---

### Level 2 (Sedang — Mengubah dan Menggabungkan)
Buat file `aturanGizi.js` yang mengekspor 2 hal menggunakan **named export**:
- `TARGET_KALORI_HARIAN = 2000`
- fungsi `cekStatusKalori(totalKalori)`: jika `totalKalori <= TARGET_KALORI_HARIAN`, kembalikan `"Masih dalam batas aman"`, selain itu kembalikan `"Melebihi target harian"`.

Lalu di `index.js`, import keduanya dari `./aturanGizi.js`, dan uji dengan angka `1850` serta `2300`.

<details>
<summary>Klik untuk melihat petunjuk Level 2</summary>

Gunakan `export const TARGET_KALORI_HARIAN = 2000;` dan `export const cekStatusKalori = (totalKalori) => ...;`, lalu import dengan `{ TARGET_KALORI_HARIAN, cekStatusKalori }`.

</details>

---

### Level 3 (Menantang — Memecahkan Masalah Sendiri)
Pecah aplikasi **SehatYuk** menjadi 3 file rapi:
1. `menuHarian.js`: named export `daftarMakan` berisi 3 makanan (`{ nama, kategori, kalori }`).
2. `analisis.js`:
   - named export `filterKategori(daftar, kategori)`
   - default export `buatRingkasan(daftar)` yang mengembalikan string template literal berisi jumlah menu dan total kalorinya.
3. `app.js`: meng-import semuanya (perhatikan cara menggabungkan default + named export dari satu file yang sama: `import buatRingkasan, { filterKategori } from "./analisis.js";`), lalu cetak ringkasan semua makanan dan ringkasan khusus kategori `"Camilan"`.

<details>
<summary>Klik untuk melihat petunjuk Level 3</summary>

Di satu file, kamu BOLEH mencampur 1 `export default` dan beberapa `export const`. Cara meng-import keduanya sekaligus dalam 1 baris adalah:
`import namaDefault, { namaNamed } from "./file.js";`

</details>

---

## 8. Cek Pemahaman

Jawablah 5 pertanyaan berikut tanpa menjalankan kodenya terlebih dahulu:

1. **Apa yang salah dengan baris `import` di bawah ini?**
   ```js
   // file: diskon.js
   export const hitungDiskon = (harga) => harga * 0.1;

   // file: main.js
   import hitungDiskon from "./diskon.js";
   ```

2. **Apa bedanya `import React from "react"` (tanpa `./`) dengan `import Header from "./Header"` (pakai `./`)?**

3. **Bolehkah kita menulis 2 `export default` di dalam satu file yang sama? Kenapa?**

4. **Jika sebuah file berada di `src/components/Tombol.js` dan ingin meng-import `src/utils/format.js`, apakah path-nya `"./utils/format.js"` atau `"../utils/format.js"`?**

5. **Jelaskan dengan kata-katamu sendiri:**
   Kapan kamu memilih `export default` dan kapan kamu memilih `named export` saat menyusun file di proyek JavaScript atau React?

---

## 9. Ringkasan Cepat (Cheat Sheet)

1. **ES Modules (`import`/`export`)** memecah kode besar menjadi file-file kecil yang rapi dan mudah dirawat.
2. **`named export` (`export const ...`)**: boleh banyak per file -> import **wajib pakai `{ ... }`** dengan nama persis (atau ganti nama pakai `as`).
3. **`export default`**: maksimal **1 per file** -> import **tanpa `{ }`** dan bebas memberi nama.
4. File lokal **wajib diawali `./`** (folder sama) atau **`../`** (naik 1 folder); tanpa titik artinya library `npm`.
5. Satu file boleh memiliki 1 `export default` sekaligus beberapa `named export` -> di-import sebagai `import utama, { bantu1, bantu2 } from "./file.js"`.
6. Di Node.js, aktifkan ES Modules dengan `"type": "module"` di `package.json` (atau akhiran `.mjs`).
7. Di React, semua komponen, fungsi API, dan helper dihubungkan menggunakan ES Modules.

---

## Kunci Jawaban & Penjelasan Latihan

> Pastikan kamu sudah mencoba mengerjakan sendiri sebelum melihat bagian ini ya!

### Kunci Jawaban Level 1

**File: `kalori.js`**
```js
const hitungTotalKalori = (daftarMakanan) => {
  return daftarMakanan.reduce((acc, item) => acc + item.kalori, 0);
};

export default hitungTotalKalori;
```

**File: `index.js`**
```js
import hitungTotalKalori from "./kalori.js";

const sarapan = [
  { nama: "Nasi Putih", kalori: 200 },
  { nama: "Telur Rebus", kalori: 80 }
];

const total = hitungTotalKalori(sarapan);
console.log(`Total kalori sarapan: ${total} kkal`);
// Output: Total kalori sarapan: 280 kkal
```
**Penjelasan:** Karena `hitungTotalKalori` adalah satu-satunya fungsi utama di `kalori.js`, kita memakai `export default` dan meng-importnya tanpa `{ }`.

---

### Kunci Jawaban Level 2

**File: `aturanGizi.js`**
```js
export const TARGET_KALORI_HARIAN = 2000;

export const cekStatusKalori = (totalKalori) => {
  return totalKalori <= TARGET_KALORI_HARIAN
    ? "Masih dalam batas aman"
    : "Melebihi target harian";
};
```

**File: `index.js`**
```js
import { TARGET_KALORI_HARIAN, cekStatusKalori } from "./aturanGizi.js";

console.log(`Target harian: ${TARGET_KALORI_HARIAN} kkal`);
console.log(`1850 kkal -> ${cekStatusKalori(1850)}`);
console.log(`2300 kkal -> ${cekStatusKalori(2300)}`);
// Output:
// Target harian: 2000 kkal
// 1850 kkal -> Masih dalam batas aman
// 2300 kkal -> Melebihi target harian
```
**Penjelasan:** Kedua item diekspor menggunakan named export (`export const`), sehingga di `index.js` wajib di-import di dalam `{ ... }`.

---

### Kunci Jawaban Level 3

**File: `menuHarian.js`**
```js
export const daftarMakan = [
  { nama: "Oatmeal Pisang", kategori: "Utama", kalori: 350 },
  { nama: "Keripik Kentang", kategori: "Camilan", kalori: 250 },
  { nama: "Biskuit Coklat", kategori: "Camilan", kalori: 180 }
];
```

**File: `analisis.js`**
```js
export const filterKategori = (daftar, kategori) => {
  return daftar.filter(
    (item) => item.kategori.toLowerCase() === kategori.toLowerCase()
  );
};

const buatRingkasan = (daftar) => {
  const total = daftar.reduce((acc, item) => acc + item.kalori, 0);
  return `${daftar.length} menu — Total ${total} kkal`;
};

export default buatRingkasan;
```

**File: `app.js`**
```js
import { daftarMakan } from "./menuHarian.js";
import buatRingkasan, { filterKategori } from "./analisis.js";

const camilan = filterKategori(daftarMakan, "Camilan");

console.log("Semua makanan :", buatRingkasan(daftarMakan));
console.log("Khusus Camilan:", buatRingkasan(camilan));
// Output:
// Semua makanan : 3 menu — Total 780 kkal
// Khusus Camilan: 2 menu — Total 430 kkal
```
**Penjelasan:** `analisis.js` menggabungkan 1 `export default` dan 1 `named export`, yang keduanya di-import dalam satu baris rapi di `app.js`.

---

### Kunci Jawaban Cek Pemahaman (Nomor 1–4)
1. `hitungDiskon` diekspor menggunakan **named export** (`export const`), tetapi di `main.js` di-import tanpa kurung kurawal. Seharusnya: `import { hitungDiskon } from "./diskon.js";`.
2. Tanpa `./` berarti meng-import **library eksternal** dari `node_modules` (hasil `npm install`), sedangkan memakai `./` berarti meng-import **file lokal** buatanmu sendiri di folder yang sama.
3. **Tidak boleh** — satu file maksimal hanya boleh punya 1 `export default`, karena sesuai namanya ia adalah ekspor utama/tunggal file tersebut.
4. **`"../utils/format.js"`** — karena harus naik 1 folder dulu dari `components` ke `src`, baru masuk ke folder `utils`.
