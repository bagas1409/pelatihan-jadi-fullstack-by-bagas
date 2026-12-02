# Materi 5: Array Method `reduce`

> **Studi Kasus Utama:** Menghitung total tagihan, rata-rata, dan pengelompokan pengeluaran bulanan.

---

## 1. Gambaran Besar

Sejauh ini kita sudah bisa mengubah semua isi daftar (`map`), menyaring sebagian daftar (`filter`), dan mencari satu item (`find`). Tapi bagaimana kalau kita ingin **meringkas seluruh isi daftar menjadi SATU hasil akhir**—misalnya menghitung total belanja di keranjang, mencari rata-rata pengeluaran, atau mengelompokkan transaksi berdasarkan kategori?

`reduce` menyelesaikan masalah ini dengan menggabungkan semua item di dalam array satu per satu hingga menjadi satu nilai ringkasan (bisa berupa satu angka, satu teks, atau satu object rekap). Kalau kamu tidak paham `reduce`, kamu akan kesulitan membuat fitur hitung total keranjang belanja, ringkasan dashboard keuangan, atau laporan statistik dari data API di React.

---

## 2. Analogi Dunia Nyata

Bayangkan di akhir bulan kamu duduk di meja dengan **tumpukan nota pengeluaran** (array) dan sebuah **kalkulator**.

1. Sebelum mulai menghitung, kamu menekan tombol **C (Clear)** sehingga layar kalkulator menunjukkan angka **`0`**. Angka permulaan ini di JavaScript disebut **nilai awal (`initialValue`)**.
2. Kamu ambil nota pertama (misalnya Rp25.000), lalu tambahkan ke angka di layar kalkulator -> layar sekarang menampilkan `25000`. Angka berjalan di layar kalkulator ini disebut **penampung (`accumulator` / `acc`)**.
3. Kamu ambil nota kedua (Rp15.000), lalu tambahkan ke angka di layar -> layar sekarang menampilkan `40000`.
4. Begitu terus sampai semua nota habis. Di akhir, tumpukan nota yang tadinya banyak telah **diringkas menjadi SATU angka total** di layar kalkulator.

Hal yang sama juga berlaku saat kamu **mengelompokkan nota ke dalam map kategori** (map Makan, map Transport, map Tagihan): kamu mulai dari **meja kosong (`{}`)**, lalu satu per satu nota kamu masukkan dan jumlahkan ke map kategorinya masing-masing.

Kita akan terus memakai analogi kalkulator dan map pengelompokan nota ini sepanjang materi.

---

## 3. Konsep Inti, Langkah demi Langkah

> **Bagian ini memang sering bikin bingung.** Dari semua array method (`map`, `filter`, `find`, `reduce`), `reduce` biasanya terasa paling asing di awal karena ia punya **dua** parameter dan **nilai awal**. Tenang saja—kita bedah pelan-pelan langkah demi langkah!

Sebelum masuk ke kode, kenali dulu 3 istilah wajib pada `reduce`:

- **Accumulator (`acc` / Penampung):** Nilai berjalan yang terus dibawa dan diperbarui di setiap putaran (seperti angka di layar kalkulator).
- **Current Item (`item` / Item saat ini):** Satu data dari array yang sedang diproses pada putaran tersebut (seperti satu lembar nota yang sedang kamu pegang).
- **Initial Value (Nilai Awal):** Nilai permulaan untuk `acc` sebelum putaran pertama dimulai. Biasanya `0` (jika mau menjumlahkan angka) atau `{}` (jika mau membuat object pengelompokan).

Bentuk umumnya seperti ini:
```js
const hasil = daftar.reduce((acc, item) => {
  // proses penggabungan acc dan item
  return accBaru;
}, nilaiAwal);
```

---

### Langkah A: `reduce` Paling Sederhana (Menjumlahkan Daftar Angka)

Mari jumlahkan 3 nota pengeluaran: `[10000, 20000, 15000]`.

```js
const pengeluaran = [10000, 20000, 15000];

const total = pengeluaran.reduce((acc, item) => {
  return acc + item;
}, 0);

console.log(`Total pengeluaran: Rp${total}`);
```

Penjelasan baris per baris:
- Baris 1: Array berisi 3 angka pengeluaran (pakai `const`, Materi 1).
- Baris 3: Kita memanggil `.reduce(...)` dengan dua parameter: `acc` (angka di layar kalkulator) dan `item` (nota yang sedang dibaca).
- Baris 4: Menambahkan `acc + item`, lalu mengembalikannya (`return`) agar menjadi nilai `acc` untuk putaran berikutnya.
- Baris 5: Angka `0` setelah koma adalah **nilai awal** layar kalkulator sebelum putaran pertama.

Mari kita intip apa yang terjadi di setiap putaran:
- **Putaran 1:** `acc = 0` (nilai awal), `item = 10000` -> `return 0 + 10000` = **`10000`**
- **Putaran 2:** `acc = 10000`, `item = 20000` -> `return 10000 + 20000` = **`30000`**
- **Putaran 3:** `acc = 30000`, `item = 15000` -> `return 30000 + 15000` = **`45000`**
- Semua item habis! Nilai terakhir (`45000`) disimpan ke variabel `total`.

Output di console:
```text
Total pengeluaran: Rp45000
```

*(Versi singkat satu barisnya juga boleh: `const total = pengeluaran.reduce((acc, item) => acc + item, 0);`)*

---

### Langkah B: `reduce` pada Array Object + Menghitung Rata-Rata

Di aplikasi nyata, data dari API berbentuk array of object. Misalnya kita ingin menghitung **total** dan **rata-rata** tagihan:

```js
const tagihan = [
  { nama: "Listrik", jumlah: 150000 },
  { nama: "Air", jumlah: 50000 },
  { nama: "Internet", jumlah: 100000 }
];

const totalTagihan = tagihan.reduce((acc, item) => {
  return acc + item.jumlah;
}, 0);

const rataRata = totalTagihan / tagihan.length;

console.log(`Total tagihan : Rp${totalTagihan}`);
console.log(`Rata-rata     : Rp${rataRata}`);
```

Penjelasan baris per baris:
- Baris 1–5: Array berisi 3 object tagihan.
- Baris 7–9: Nilai awal `acc` adalah `0`. Di setiap putaran, kita mengambil angka `item.jumlah` lalu menambahkannya ke `acc`.
- Baris 11: Rata-rata = total dibagi jumlah data (`tagihan.length`, yaitu `3`).
- Baris 13–14: Mencetak hasil dengan template literal (Materi 1).

Output di console:
```text
Total tagihan : Rp300000
Rata-rata     : Rp100000
```

---

### Langkah C: `reduce` untuk Pengelompokan (Grouping) ke Dalam Object

> **Bagian ini memang sering bikin bingung.** Pelan-pelan saja, baca contoh ini sambil membayangkan analogi **map kategori nota**!

Sebelum melihat kodenya, ada 1 trik kecil yang perlu kita kenal:
- **Bracket Notation (`obj[kunci]`):** Biasanya kita mengambil isi object pakai titik, misalnya `rekap.Makan`. Tapi kalau nama kategorinya berasal dari variabel (misalnya `const kategori = item.kategori`), kita pakai kurung siku: `rekap[kategori]`.

Sekarang bayangkan kita punya daftar pengeluaran dan ingin menghitung **total per kategori** (`Makan`, `Transport`):

```js
const pengeluaran = [
  { kategori: "Makan", jumlah: 25000 },
  { kategori: "Transport", jumlah: 15000 },
  { kategori: "Makan", jumlah: 30000 }
];

const perKategori = pengeluaran.reduce((acc, item) => {
  const kat = item.kategori;

  // Kalau kategori ini belum ada di map, mulai dari 0 dulu
  if (!acc[kat]) {
    acc[kat] = 0;
  }

  // Tambahkan jumlah nota ke kategori tersebut
  acc[kat] = acc[kat] + item.jumlah;

  // WAJIB kembalikan object acc untuk putaran berikutnya!
  return acc;
}, {});

console.log(perKategori);
```

Penjelasan baris per baris:
- Baris 7: Memulai `reduce` dengan nilai awal **`{}`** (object kosong = meja yang belum ada map kategori apa pun).
- Baris 8: Menyimpan nama kategori saat ini ke `kat` agar lebih singkat ditulis.
- Baris 11–13: Cek apakah `acc[kat]` sudah ada. Jika belum (`!acc[kat]`), kita buatkan dulu dengan nilai awal `0`.
- Baris 16: Tambahkan `item.jumlah` ke nilai kategori tersebut.
- Baris 19: **Wajib `return acc`** supaya map yang sudah diperbarui dibawa ke putaran berikutnya.

Jejak putarannya:
- **Awal:** `acc = {}`
- **Putaran 1 (`Makan`, `25000`):** belum ada `Makan` -> dibuat `0`, lalu ditambah `25000` -> `acc = { Makan: 25000 }`
- **Putaran 2 (`Transport`, `15000`):** belum ada `Transport` -> dibuat `0`, lalu ditambah `15000` -> `acc = { Makan: 25000, Transport: 15000 }`
- **Putaran 3 (`Makan`, `30000`):** `Makan` sudah ada (`25000`), ditambah `30000` -> `acc = { Makan: 55000, Transport: 15000 }`

Output di console:
```text
{ Makan: 55000, Transport: 15000 }
```

---

## 4. Studi Kasus Utama: Laporan Pengeluaran Bulanan Mahasiswa

**Situasi:**
Kamu sedang membuat aplikasi catatan keuangan pribadi bernama **"DompetAnakKos"**. Selama seminggu terakhir, kamu sudah mencatat 8 transaksi pengeluaran harian (makan, transport, tagihan, dan hiburan). Kamu ingin programmu otomatis menghitung **total pengeluaran**, **rata-rata per transaksi**, serta **total pengeluaran untuk masing-masing kategori** agar tahu uangmu paling banyak habis di mana.

---

### Tahap 1: Versi Paling Dasar

Kita hitung total seluruh pengeluaran dulu menggunakan `reduce`.

```js
const transaksi = [
  { keterangan: "Nasi Padang", kategori: "Makan", jumlah: 25000 },
  { keterangan: "Ojek ke kampus", kategori: "Transport", jumlah: 15000 },
  { keterangan: "Listrik kos", kategori: "Tagihan", jumlah: 150000 }
];

const total = transaksi.reduce((acc, item) => acc + item.jumlah, 0);

console.log(`Total pengeluaran: Rp${total}`);
```

Output di console:
```text
Total pengeluaran: Rp190000
```

---

### Tahap 2: Versi Lebih Rapi dan Lengkap (Siap Jalan)

Sekarang kita lengkapi menjadi 8 transaksi dan hitung ketiganya: total keseluruhan, rata-rata per transaksi, dan pengelompokan total per kategori.

Kamu bisa langsung menjalankan kode ini di browser console atau Node.js:

```js
// 1. Data transaksi bulanan (seperti data dari REST API)
const transaksiBulanan = [
  { id: 1, keterangan: "Nasi Padang", kategori: "Makan", jumlah: 25000 },
  { id: 2, keterangan: "Ojek ke kampus", kategori: "Transport", jumlah: 15000 },
  { id: 3, keterangan: "Token listrik", kategori: "Tagihan", jumlah: 150000 },
  { id: 4, keterangan: "Ayam Geprek + Es Teh", kategori: "Makan", jumlah: 35000 },
  { id: 5, keterangan: "Bensin motor", kategori: "Transport", jumlah: 25000 },
  { id: 6, keterangan: "WiFi kos", kategori: "Tagihan", jumlah: 100000 },
  { id: 7, keterangan: "Nonton bioskop", kategori: "Hiburan", jumlah: 40000 },
  { id: 8, keterangan: "Bakso + Jus", kategori: "Makan", jumlah: 30000 }
];

// 2. Hitung total semua pengeluaran
const totalPengeluaran = transaksiBulanan.reduce((acc, item) => {
  return acc + item.jumlah;
}, 0);

// 3. Hitung rata-rata per transaksi (dengan pengaman jika data kosong)
const rataRataPengeluaran =
  transaksiBulanan.length > 0 ? totalPengeluaran / transaksiBulanan.length : 0;

// 4. Kelompokkan total pengeluaran per kategori
const pengeluaranPerKategori = transaksiBulanan.reduce((acc, item) => {
  const kategori = item.kategori;

  if (!acc[kategori]) {
    acc[kategori] = 0;
  }

  acc[kategori] = acc[kategori] + item.jumlah;
  return acc;
}, {});

// 5. Cetak laporan keuangan
console.log("====================================");
console.log("     LAPORAN PENGELUARAN BULANAN    ");
console.log("====================================");
console.log(`Jumlah Transaksi : ${transaksiBulanan.length} transaksi`);
console.log(`Total Pengeluaran: Rp${totalPengeluaran}`);
console.log(`Rata-rata        : Rp${rataRataPengeluaran}`);
console.log("------------------------------------");
console.log("Rincian per Kategori:");
console.log(pengeluaranPerKategori);
console.log("====================================");
```

Output di console:
```text
====================================
     LAPORAN PENGELUARAN BULANAN    
====================================
Jumlah Transaksi : 8 transaksi
Total Pengeluaran: Rp420000
Rata-rata        : Rp52500
------------------------------------
Rincian per Kategori:
{ Makan: 90000, Transport: 40000, Tagihan: 250000, Hiburan: 40000 }
====================================
```

Dengan satu method `reduce`, kamu bisa langsung mendapatkan angka total, angka rata-rata, sekaligus ringkasan per kategori!

---

## 5. Kesalahan Umum yang Sering Dialami Pemula

### Kesalahan 1: Lupa Memberi Nilai Awal (`0`) Saat Menjumlahkan Array Object

**Bagian ini memang sering bikin bingung.** Jika kamu tidak menulis nilai awal `0`, JavaScript otomatis menjadikan **item pertama (yaitu object!)** sebagai `acc`.

**Kode yang salah:**
```js
const belanja = [
  { nama: "Buku", harga: 20000 },
  { nama: "Pulpen", harga: 5000 }
];

// Lupa menulis , 0 di akhir!
const total = belanja.reduce((acc, item) => acc + item.harga);
console.log(total);
```

**Hasil yang keliru:**
```text
[object Object]5000
```

**Penyebab:**
Karena tidak ada nilai awal `0`, `acc` langsung diisi `{ nama: "Buku", harga: 20000 }`. Lalu saat ditambah `5000`, JavaScript menggabungkan object dan angka menjadi teks aneh `"[object Object]5000"`.

**Versi yang benar:**
Selalu biasakan menulis nilai awal (`, 0` atau `, {}`)!
```js
const belanja = [
  { nama: "Buku", harga: 20000 },
  { nama: "Pulpen", harga: 5000 }
];

const total = belanja.reduce((acc, item) => acc + item.harga, 0);
console.log(total); // Output: 25000
```

---

### Kesalahan 2: Lupa `return acc` di Dalam `{ ... }`

**Kode yang salah:**
```js
const angka = [10, 20, 30];

const total = angka.reduce((acc, item) => {
  acc + item;
}, 0);

console.log(total);
```

**Hasil yang keliru:**
```text
undefined
```

**Penyebab:**
Di putaran pertama tidak ada `return`, sehingga `acc` untuk putaran kedua berubah menjadi `undefined`, dan hasil akhirnya juga `undefined`.

**Versi yang benar:**
```js
const angka = [10, 20, 30];

const total = angka.reduce((acc, item) => {
  return acc + item;
}, 0);

console.log(total); // Output: 60
```

---

### Kesalahan 3: Tertukar Urutan Parameter `(item, acc)`

**Kode yang salah:**
```js
const tagihan = [
  { nama: "Listrik", jumlah: 100000 },
  { nama: "Air", jumlah: 50000 }
];

// Salah urutan! Harusnya (acc, item), bukan (item, acc)
const total = tagihan.reduce((item, acc) => acc + item.jumlah, 0);
console.log(total);
```

**Hasil yang keliru:**
```text
[object Object]undefined
```

**Penyebab:**
Di JavaScript, parameter **pertama** pada `reduce` **selalu** penampung (`acc`), dan parameter **kedua** **selalu** item saat ini (`item`). Menukar namanya tidak mengubah urutan kerjanya!

**Versi yang benar:**
```js
const tagihan = [
  { nama: "Listrik", jumlah: 100000 },
  { nama: "Air", jumlah: 50000 }
];

const total = tagihan.reduce((acc, item) => acc + item.jumlah, 0);
console.log(total); // Output: 150000
```

---

### Kesalahan 4: Lupa Mengantisipasi Array Kosong Saat Menghitung Rata-Rata

**Kode yang salah:**
```js
const transaksi = [];
const total = transaksi.reduce((acc, item) => acc + item.jumlah, 0);
const rataRata = total / transaksi.length;

console.log(rataRata);
```

**Hasil yang keliru:**
```text
NaN
```
*(Catatan: `NaN` adalah singkatan dari **Not a Number** — artinya "bukan angka", hasil dari perhitungan matematika yang mustahil seperti `0 / 0`.)*

**Versi yang benar:**
Cek dulu apakah panjang array lebih dari `0`.
```js
const transaksi = [];
const total = transaksi.reduce((acc, item) => acc + item.jumlah, 0);
const rataRata = transaksi.length > 0 ? total / transaksi.length : 0;

console.log(rataRata); // Output: 0
```

---

## 6. Hubungan dengan React dan API

Di React, `reduce` adalah cara standar untuk menampilkan **ringkasan angka** (seperti total harga keranjang belanja atau total pengeluaran di dashboard) dari data array yang datang dari API:

```jsx
function RingkasanKeranjang() {
  // Anggap daftar keranjang ini diambil dari API atau state
  const keranjang = [
    { id: 1, nama: "Kaos Polos", harga: 75000, qty: 2 },
    { id: 2, nama: "Topi Kanvas", harga: 50000, qty: 1 },
    { id: 3, nama: "Kaus Kaki", harga: 20000, qty: 3 }
  ];

  // Hitung total belanja (harga * qty) menggunakan reduce
  const totalBelanja = keranjang.reduce((acc, item) => {
    return acc + item.harga * item.qty;
  }, 0);

  // Hitung total jumlah barang
  const totalBarang = keranjang.reduce((acc, item) => acc + item.qty, 0);

  return (
    <div className="p-4 border rounded">
      <h2>Ringkasan Belanja</h2>
      <p>{`Total Barang: ${totalBarang} pcs`}</p>
      <p className="font-bold">{`Total Bayar: Rp${totalBelanja}`}</p>
    </div>
  );
}
```

Perhatikan betapa bersihnya: setiap kali isi `keranjang` berubah nanti di React, `totalBelanja` dan `totalBarang` otomatis terhitung ulang dengan akurat!

---

## 7. Latihan Bertingkat

Untuk latihan ini, kita pakai kasus baru: **Aplikasi Pelacak Olahraga Mingguan ("GerakYuk")**.

Coba kerjakan sendiri dulu di console browser atau Node.js sebelum membuka petunjuk dan kunci jawaban di bawah!

### Level 1 (Mudah — Meniru Contoh)
Diberikan catatan jarak lari (dalam km) selama 4 hari:
```js
const jarakLari = [3, 5, 4, 8];
```
Gunakan `reduce` untuk menghitung **total jarak lari** selama 4 hari tersebut. Simpan ke variabel `totalJarak`, lalu cetak dengan template literal: `"Total jarak lari: 20 km"`.

<details>
<summary>Klik untuk melihat petunjuk Level 1</summary>

Gunakan nilai awal `0`: `const totalJarak = jarakLari.reduce((acc, km) => ..., 0);`.

</details>

---

### Level 2 (Sedang — Mengubah dan Menggabungkan)
Diberikan catatan sesi lari dalam bentuk array object:
```js
const sesiLari = [
  { hari: "Senin", jarakKm: 4 },
  { hari: "Rabu", jarakKm: 6 },
  { hari: "Jumat", jarakKm: 5 },
  { hari: "Minggu", jarakKm: 5 }
];
```
1. Gunakan `reduce` untuk menghitung `totalKm`.
2. Hitung `rataRataKm` (`totalKm / sesiLari.length`).
3. Cetak ke console:
```text
Total: 20 km | Rata-rata per sesi: 5 km
```

<details>
<summary>Klik untuk melihat petunjuk Level 2</summary>

Di dalam `reduce`, tambahkan `acc + item.jarakKm` dengan nilai awal `0`. Jangan lupa `item.jarakKm`, bukan `item` saja!

</details>

---

### Level 3 (Menantang — Memecahkan Masalah Sendiri)
Sekarang pengguna melakukan beberapa jenis olahraga berbeda dalam seminggu:
```js
const catatanOlahraga = [
  { jenis: "Lari", jarakKm: 5 },
  { jenis: "Sepeda", jarakKm: 12 },
  { jenis: "Lari", jarakKm: 3 },
  { jenis: "Renang", jarakKm: 1 },
  { jenis: "Sepeda", jarakKm: 8 }
];
```
Gunakan `reduce` dengan nilai awal `{}` untuk mengelompokkan **total jarak (km) per jenis olahraga**. Simpan hasilnya di variabel `rekapOlahraga` dan cetak ke console.

Output yang diharapkan:
```text
{ Lari: 8, Sepeda: 20, Renang: 1 }
```

<details>
<summary>Klik untuk melihat petunjuk Level 3</summary>

Ikuti pola pengelompokan di Langkah C:
1. Ambil `const jenis = item.jenis;`.
2. Cek `if (!acc[jenis]) { acc[jenis] = 0; }`.
3. Tambahkan `acc[jenis] = acc[jenis] + item.jarakKm;`.
4. Jangan lupa `return acc;` di akhir!

</details>

---

## 8. Cek Pemahaman

Jawablah 5 pertanyaan berikut tanpa menjalankan kodenya terlebih dahulu:

1. **Apa yang akan tercetak? Kenapa?**
   ```js
   const angka = [5, 10, 15];
   const hasil = angka.reduce((acc, item) => acc + item, 100);
   console.log(hasil);
   ```

2. **Apa yang akan tercetak jika kita lupa menulis `return` di dalam `reduce`?**
   ```js
   const angka = [2, 4, 6];
   const hasil = angka.reduce((acc, item) => {
     acc + item;
   }, 0);
   console.log(hasil);
   ```

3. **Mengapa kita wajib menulis nilai awal `0` pada kode di bawah ini?**
   ```js
   const daftar = [{ nilai: 10 }, { nilai: 20 }];
   const total = daftar.reduce((acc, item) => acc + item.nilai, 0);
   ```

4. **Pada kode berikut, apa isi `acc` dan `item` di Putaran 1?**
   ```js
   const harga = [5000, 10000];
   const total = harga.reduce((acc, item) => acc + item, 0);
   ```

5. **Jelaskan dengan kata-katamu sendiri:**
   Apa bedanya tujuan penggunaan `map`, `filter`, `find`, dan `reduce`? (Cukup 1 kalimat singkat untuk masing-masing!)

---

## 9. Ringkasan Cepat (Cheat Sheet)

1. **`reduce`** digunakan untuk **meringkas seluruh isi array menjadi SATU hasil akhir** (bisa berupa 1 angka, 1 teks, atau 1 object rekap).
2. Urutan parameter selalu **`(acc, item)`**: `acc` adalah penampung berjalan, `item` adalah data yang sedang diproses.
3. **Selalu tuliskan nilai awal (`initialValue`)** di akhir: `0` untuk menjumlahkan angka, `{}` untuk mengelompokkan ke dalam object.
4. Jika memakai kurung kurawal `{ ... }`, **wajib menulis `return`** untuk mengirim `acc` terbaru ke putaran berikutnya.
5. Untuk **rata-rata**, bagi hasil total dengan `array.length` (dan pastikan `array.length > 0` agar tidak `NaN`).
6. Untuk **pengelompokan (grouping)**, gunakan bracket notation `acc[kategori]` dengan nilai awal `{}`.
7. Di React, `reduce` sangat berguna untuk menghitung total harga keranjang belanja dan statistik dashboard dari data API.

---

## Kunci Jawaban & Penjelasan Latihan

> Pastikan kamu sudah mencoba mengerjakan sendiri sebelum melihat bagian ini ya!

### Kunci Jawaban Level 1
```js
const jarakLari = [3, 5, 4, 8];

const totalJarak = jarakLari.reduce((acc, km) => acc + km, 0);

console.log(`Total jarak lari: ${totalJarak} km`);
// Output: Total jarak lari: 20 km
```
**Penjelasan:** Mulai dari `0`, angka `3`, `5`, `4`, dan `8` dijumlahkan satu per satu hingga menghasilkan `20`.

---

### Kunci Jawaban Level 2
```js
const sesiLari = [
  { hari: "Senin", jarakKm: 4 },
  { hari: "Rabu", jarakKm: 6 },
  { hari: "Jumat", jarakKm: 5 },
  { hari: "Minggu", jarakKm: 5 }
];

const totalKm = sesiLari.reduce((acc, item) => acc + item.jarakKm, 0);
const rataRataKm = sesiLari.length > 0 ? totalKm / sesiLari.length : 0;

console.log(`Total: ${totalKm} km | Rata-rata per sesi: ${rataRataKm} km`);
// Output: Total: 20 km | Rata-rata per sesi: 5 km
```
**Penjelasan:** `reduce` menjumlahkan `item.jarakKm` dari setiap object sehingga menghasilkan `20`, lalu dibagi `sesiLari.length` (`4`) untuk mendapatkan rata-rata `5`.

---

### Kunci Jawaban Level 3
```js
const catatanOlahraga = [
  { jenis: "Lari", jarakKm: 5 },
  { jenis: "Sepeda", jarakKm: 12 },
  { jenis: "Lari", jarakKm: 3 },
  { jenis: "Renang", jarakKm: 1 },
  { jenis: "Sepeda", jarakKm: 8 }
];

const rekapOlahraga = catatanOlahraga.reduce((acc, item) => {
  const jenis = item.jenis;

  if (!acc[jenis]) {
    acc[jenis] = 0;
  }

  acc[jenis] = acc[jenis] + item.jarakKm;
  return acc;
}, {});

console.log(rekapOlahraga);
// Output: { Lari: 8, Sepeda: 20, Renang: 1 }
```
**Penjelasan:** Dimulai dari object kosong `{}`, setiap jenis olahraga yang belum ada dibuatkan kunci baru bernilai `0`, lalu ditambah dengan `item.jarakKm`. `return acc` memastikan object rekap terus dibawa hingga seluruh catatan selesai diproses.

---

### Kunci Jawaban Cek Pemahaman (Nomor 1–4)
1. **`130`** — karena nilai awalnya `100` (bukan `0`), sehingga `100 + 5 + 10 + 15 = 130`.
2. **`undefined`** — karena lupa menulis `return`, sehingga penampung `acc` tidak dikembalikan ke putaran berikutnya.
3. Karena item di dalam array berbentuk **object**. Jika nilai awal `0` tidak ditulis, `acc` akan diisi object pertama `{ nilai: 10 }`, sehingga penjumlahan angka menjadi kacau (`"[object Object]20"`).
4. Di Putaran 1: **`acc = 0`** (dari nilai awal) dan **`item = 5000`** (item pertama di array).
