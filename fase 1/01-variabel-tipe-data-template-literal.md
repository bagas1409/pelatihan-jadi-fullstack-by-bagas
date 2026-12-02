# Materi 1: Variabel (`const`/`let`), Tipe Data, dan Template Literal

> **Studi Kasus Utama:** Membuat struk pembayaran digital untuk sebuah kedai kopi.

---

## 1. Gambaran Besar

Saat kamu membuat tampilan web dengan HTML, CSS, atau React statis, semua tulisan seperti nama produk, harga, dan judul masih diketik manual satu per satu. Masalahnya, di aplikasi nyata, data itu selalu berubah-ubah tergantung siapa yang membuka aplikasi atau apa yang baru saja diklik pengguna.

Variabel, tipe data, dan template literal adalah fondasi paling dasar agar JavaScript bisa **menyimpan data**, **mengenali jenis datanya**, lalu **merangkainya menjadi teks yang rapi** untuk ditampilkan ke layar. Kalau kamu belum paham bagian ini, kamu akan sering bingung saat angka malah jadi teks, nilai tidak mau berubah, atau data dari server (API) muncul sebagai error saat ingin ditampilkan di komponen React.

---

## 2. Analogi Dunia Nyata

Bayangkan kamu sedang bekerja di balik meja kasir sebuah **kedai kopi**. Di meja itu, ada banyak **toples berlabel** untuk menyimpan berbagai hal.

- **Variabel** adalah toples berlabel itu sendiri. Labelnya adalah nama variabel, dan isinya adalah data yang kamu simpan.
- **`const`** adalah toples yang **tutupnya disegel permanen** setelah diisi. Cocok untuk hal yang tidak berubah selama satu transaksi, misalnya nama kedai kopi atau nama pelanggan.
- **`let`** adalah toples yang **tutupnya bisa dibuka-tutup** kapan saja. Cocok untuk hal yang nilainya bisa berubah di tengah jalan, misalnya total tagihan saat pelanggan menambah pesanan atau status pembayaran.
- **Tipe data** adalah **jenis isi** di dalam toples. Toples bisa berisi tulisan (seperti nama menu), angka (seperti harga), jawaban ya/tidak (apakah sudah bayar), atau bahkan sengaja dibiarkan kosong.
- **Template literal** adalah **mesin cetak struk otomatis** yang punya format siap pakai. Kamu tinggal memasukkan isi toples ke slot yang disediakan, dan struk langsung tercetak rapi tanpa perlu menempel potongan kertas satu per satu.

Kita akan terus memakai analogi meja kasir dan toples berlabel ini sepanjang materi.

---

## 3. Konsep Inti, Langkah demi Langkah

Sebelum mulai menulis kode, ada satu istilah teknis yang perlu kita kenali dulu:

- **Console** adalah "layar catatan rahasia" milik programmer (ada di browser lewat *Inspect -> Console*, atau di terminal lewat Node.js). Kita memakai `console.log(...)` untuk mencetak sesuatu ke layar catatan ini supaya kita bisa mengecek apakah kode kita berjalan dengan benar.

---

### Langkah A: Variabel (`const` dan `let`)

**Variabel** adalah tempat bernama untuk menyimpan sebuah data di memori komputer. Di JavaScript modern, ada dua kata kunci utama untuk membuat variabel: `const` dan `let`.

#### 1. Membuat variabel dengan `const`

`const` adalah singkatan dari *constant* (tetap). Gunakan `const` jika nilainya **tidak akan diganti** setelah dibuat.

```js
const namaKedai = "Kopi Santai";
const namaPelanggan = "Raka";

console.log(namaKedai);
console.log(namaPelanggan);
```

Penjelasan baris per baris:
- Baris 1: Kita membuat toples berlabel `namaKedai` yang disegel (`const`), lalu mengisinya dengan tulisan `"Kopi Santai"`.
- Baris 2: Kita membuat toples `namaPelanggan` yang juga disegel, isinya `"Raka"`.
- Baris 4: Menampilkan isi toples `namaKedai` ke console.
- Baris 5: Menampilkan isi toples `namaPelanggan` ke console.

Output di console:
```text
Kopi Santai
Raka
```

#### 2. Membuat variabel dengan `let`

`let` artinya "biarkan". Gunakan `let` jika nilainya **memang perlu diubah** nanti. Proses mengganti isi variabel ini disebut **reassign** (mengisi ulang).

```js
let jumlahGelas = 1;
console.log(jumlahGelas);

jumlahGelas = 2;
console.log(jumlahGelas);
```

Penjelasan baris per baris:
- Baris 1: Kita membuat toples `jumlahGelas` yang boleh dibuka lagi (`let`), lalu mengisinya dengan angka `1`.
- Baris 2: Mencetak isi `jumlahGelas` saat ini, yaitu `1`.
- Baris 4: Pelanggan menambah pesanan! Kita mengganti isi `jumlahGelas` menjadi `2`. Perhatikan, kita **tidak menulis `let` lagi** di sini karena toplesnya sudah ada; kita hanya mengganti isinya.
- Baris 5: Mencetak isi `jumlahGelas` yang terbaru, yaitu `2`.

Output di console:
```text
1
2
```

> **Tips kebiasaan baik:** Selalu mulai dengan `const`. Baru ganti menjadi `let` kalau di tengah kode kamu sadar nilainya memang harus diubah. Ini membantu mencegah data berubah secara tidak sengaja.

---

### Langkah B: Tipe Data Dasar

Komputer tidak menebak maksud kita; ia memperlakukan data berdasarkan **tipe data** (jenis data)-nya. Ada 5 tipe data dasar yang wajib kamu kenali sekarang:

1. **String (Teks):** Tulisan apa pun yang dibungkus tanda kutip (`"..."` atau `'...'`). Contoh: `"Es Kopi Susu"`, `"A12"`.
2. **Number (Angka):** Angka murni **tanpa tanda kutip** dan **tanpa titik pemisah ribuan**. Bisa bilangan bulat (`25000`) atau desimal (`10.5`). Karena berupa angka, tipe data ini bisa dihitung (`+`, `-`, `*`, `/`).
3. **Boolean (Benar/Salah):** Hanya punya dua kemungkinan nilai: `true` (benar/ya) atau `false` (salah/tidak), ditulis tanpa tanda kutip. Biasanya dipakai untuk status, seperti "apakah sudah bayar?" atau "apakah member?".
4. **Null (Sengaja Dikosongkan):** Nilai khusus yang kita tulis sendiri untuk bilang, *"toples ini memang sengaja kosong saat ini."* Misalnya, pelanggan tidak menulis catatan tambahan.
5. **Undefined (Belum Diisi):** Nilai otomatis dari JavaScript ketika sebuah toples sudah dibuat, tapi kita lupa atau belum mengisinya dengan apa pun.

Mari lihat semuanya dalam kode:

```js
const menu = "Es Kopi Susu Gula Aren"; // String (teks)
const harga = 25000;                   // Number (angka)
const sudahBayar = true;               // Boolean (benar/salah)
const catatanTambahan = null;          // Null (sengaja dikosongkan)
let nomorMeja;                         // Undefined (belum diisi)

console.log(menu);
console.log(harga);
console.log(sudahBayar);
console.log(catatanTambahan);
console.log(nomorMeja);
```

Penjelasan baris per baris:
- Baris 1: `menu` berisi string karena dibungkus tanda kutip ganda.
- Baris 2: `harga` berisi number. Perhatikan kita menulis `25000`, bukan `25.000` (titik di JavaScript artinya koma desimal!).
- Baris 3: `sudahBayar` berisi boolean `true` yang berarti pesanan sudah dibayar.
- Baris 4: `catatanTambahan` sengaja diisi `null` karena pelanggan tidak minta catatan khusus (seperti "less sugar").
- Baris 5: `nomorMeja` dibuat dengan `let` tapi belum diberi nilai apa-apa, sehingga JavaScript otomatis memberinya nilai `undefined`.
- Baris 7–11: Mencetak kelima variabel tersebut ke console.

Output di console:
```text
Es Kopi Susu Gula Aren
25000
true
null
undefined
```

> **Bagian ini memang sering bikin bingung:** Apa bedanya `null` dan `undefined`?
> - `undefined` = toplesnya baru dibeli dan **belum sempat diisi** apa-apa.
> - `null` = toplesnya **sengaja dikosongkan** oleh programmer sebagai tanda "tidak ada isinya".
>
> Kita juga bisa mengecek tipe data sebuah variabel menggunakan kata kunci `typeof`:

```js
const harga = 25000;
const teksHarga = "25000";

console.log(typeof harga);
console.log(typeof teksHarga);
```

Penjelasan baris per baris:
- Baris 1: `harga` adalah angka murni.
- Baris 2: `teksHarga` terlihat seperti angka, tapi karena dibungkus kutip, ia sebenarnya adalah teks.
- Baris 4–5: `typeof` menanyakan ke JavaScript, "ini jenis datanya apa?".

Output di console:
```text
number
string
```

---

### Langkah C: Template Literal

Sering kali kita ingin menggabungkan teks biasa dengan isi variabel. Dulu, orang menggabungkannya dengan tanda `+` (disebut *string concatenation* / penyambungan teks). Cara itu ribet dan gampang salah spasi.

Di JavaScript modern, kita pakai **Template Literal**.
Ciri khasnya ada dua:
1. Memakai tanda **backtick** (`` ` ``) — letaknya biasanya di kiri atas keyboard, di sebelah angka `1` (bukan tanda petik tunggal `'`).
2. Memakai **`${...}`** untuk menyisipkan variabel atau perhitungan langsung di dalam teks. Proses menyisipkan ini disebut **interpolation** (penyisipan nilai).

Bandingkan cara lama vs template literal:

```js
const nama = "Raka";
const menu = "Matcha Latte";
const harga = 28000;

// Cara lama (pakai tanda +)
const pesanLama = "Halo " + nama + ", pesanan " + menu + " kamu harganya Rp" + harga + ".";

// Cara modern (Template Literal)
const pesanBaru = `Halo ${nama}, pesanan ${menu} kamu harganya Rp${harga}.`;

console.log(pesanLama);
console.log(pesanBaru);
```

Penjelasan baris per baris:
- Baris 1–3: Menyimpan data pelanggan, menu, dan harga ke dalam variabel.
- Baris 6: Menggabungkan teks dan variabel satu per satu dengan `+`. Harus hati-hati memberi spasi di dalam kutip.
- Baris 9: Menggunakan backtick `` `...` ``. Di mana pun kita butuh nilai variabel, tinggal tulis `${namaVariabel}`. Jauh lebih bersih dan mudah dibaca!
- Baris 11–12: Mencetak kedua hasilnya.

Output di console:
```text
Halo Raka, pesanan Matcha Latte kamu harganya Rp28000.
Halo Raka, pesanan Matcha Latte kamu harganya Rp28000.
```

Kelebihan lain dari template literal:
1. Kamu bisa langsung melakukan **perhitungan** di dalam `${...}`, misalnya `${harga * 2}`.
2. Kamu bisa langsung menekan **Enter** untuk membuat teks beberapa baris (multi-baris), sangat cocok untuk membuat struk!

```js
const menu = "Americano";
const harga = 20000;
const jumlah = 3;

const ringkasan = `Menu: ${menu}
Jumlah: ${jumlah} gelas
Total: Rp${harga * jumlah}`;

console.log(ringkasan);
```

Penjelasan baris per baris:
- Baris 1–3: Menyimpan data menu, harga satuan, dan jumlah gelas.
- Baris 5–7: Membuat teks 3 baris langsung di dalam backtick. Di baris 7, `${harga * jumlah}` otomatis dihitung menjadi `60000` sebelum dicetak.
- Baris 9: Menampilkan seluruh teks multi-baris tersebut ke console.

Output di console:
```text
Menu: Americano
Jumlah: 3 gelas
Total: Rp60000
```

---

## 4. Studi Kasus Utama: Struk Pembayaran Digital Kedai Kopi

**Situasi:**
Kamu baru saja diminta membantu temanmu yang membuka kedai kopi kecil bernama **"Kopi Senja"**. Saat ini kasir masih mencatat pesanan secara manual di kertas. Kamu diminta membuat program JavaScript sederhana yang bisa menyimpan data satu pesanan, menghitung total bayar termasuk pajak, lalu mencetak struk digital yang rapi di console.

---

### Tahap 1: Versi Paling Dasar

Kita mulai dari yang paling sederhana: menyimpan informasi pesanan dan mencetaknya.

```js
const namaKedai = "Kopi Senja";
const namaPelanggan = "Dina";
const namaMenu = "Es Kopi Susu";
const hargaSatuan = 22000;
const jumlah = 2;

const total = hargaSatuan * jumlah;

console.log(namaKedai);
console.log(`Pelanggan: ${namaPelanggan}`);
console.log(`Pesanan: ${namaMenu} x ${jumlah}`);
console.log(`Total: Rp${total}`);
```

Output di console:
```text
Kopi Senja
Pelanggan: Dina
Pesanan: Es Kopi Susu x 2
Total: Rp44000
```

Versi ini sudah jalan, tapi masih terlalu polos. Di kedai kopi sungguhan, biasanya ada pajak, potongan promo, status pembayaran, dan bentuk struk yang lebih enak dibaca.

---

### Tahap 2: Versi Lebih Rapi dan Lengkap (Siap Jalan)

Sekarang kita kembangkan:
- Menambahkan diskon promo jika ada.
- Menggunakan `let` untuk `totalBayar` dan `statusBayar` karena nilainya diperbarui selama proses transaksi.
- Menambahkan pajak 10%.
- Mencetak struk lengkap dalam satu template literal multi-baris.

Kamu bisa langsung menyalin kode di bawah ini ke browser console atau menjalankannya dengan Node.js:

```js
// 1. Informasi tetap kedai & pesanan (pakai const)
const namaKedai = "KOPI SENJA";
const alamatKedai = "Jl. Kampus No. 12";
const namaPelanggan = "Dina";
const namaMenu = "Es Kopi Susu Gula Aren";
const hargaSatuan = 22000;
const jumlahGelas = 2;
const diskonPromo = 5000;
const persentasePajak = 0.1; // 10% ditulis sebagai 0.1
const catatanPelanggan = "Less sugar, es normal";

// 2. Data yang akan diperbarui selama transaksi (pakai let)
let totalBayar = hargaSatuan * jumlahGelas;
let sudahLunas = false;

// 3. Proses perhitungan bertahap
const subtotal = totalBayar;
const pajak = subtotal * persentasePajak;
totalBayar = subtotal + pajak - diskonPromo;

// Anggap pelanggan baru saja scan QRIS dan berhasil bayar
sudahLunas = true;

// 4. Membuat teks struk rapi dengan Template Literal
const struk = `
====================================
            ${namaKedai}
        ${alamatKedai}
====================================
Pelanggan : ${namaPelanggan}
Menu      : ${namaMenu}
Harga     : Rp${hargaSatuan} x ${jumlahGelas}
Catatan   : ${catatanPelanggan}
------------------------------------
Subtotal  : Rp${subtotal}
Pajak 10% : Rp${pajak}
Diskon    : -Rp${diskonPromo}
------------------------------------
TOTAL     : Rp${totalBayar}
Lunas     : ${sudahLunas}
====================================
  Terima kasih, selamat menikmati!
====================================
`;

console.log(struk);
```

Output di console:
```text

====================================
            KOPI SENJA
        Jl. Kampus No. 12
====================================
Pelanggan : Dina
Menu      : Es Kopi Susu Gula Aren
Harga     : Rp22000 x 2
Catatan   : Less sugar, es normal
------------------------------------
Subtotal  : Rp44000
Pajak 10% : Rp4400
Diskon    : -Rp5000
------------------------------------
TOTAL     : Rp43400
Lunas     : true
====================================
  Terima kasih, selamat menikmati!
====================================

```

Lihat betapa rapinya kode di atas:
- Data yang tidak berubah memakai `const`.
- Data yang berubah di tengah proses (`totalBayar` dan `sudahLunas`) memakai `let`.
- Semua angka bertipe `number` sehingga bisa dihitung dengan akurat.
- Seluruh format struk cukup ditulis dalam satu template literal.

---

## 5. Kesalahan Umum yang Sering Dialami Pemula

### Kesalahan 1: Mencoba Mengubah Nilai Variabel `const`

**Kode yang salah:**
```js
const totalBelanja = 20000;
totalBelanja = 25000;
console.log(totalBelanja);
```

**Hasil error:**
```text
TypeError: Assignment to constant variable.
```

**Penyebab:**
Kamu membuat toples bersegel (`const`), lalu memaksa membuka dan mengganti isinya. JavaScript langsung menolak.

**Versi yang benar:**
Gunakan `let` kalau nilainya memang akan berubah.
```js
let totalBelanja = 20000;
totalBelanja = 25000;
console.log(totalBelanja); // Output: 25000
```

---

### Kesalahan 2: Menjumlahkan Angka yang Berupa String (Teks)

**Bagian ini memang sering bikin bingung.** Saat data datang dari input form HTML atau API, angka sering kali berbentuk string (dibungkus tanda kutip).

**Kode yang salah:**
```js
const hargaKopi = "25000";
const hargaRoti = 15000;
const total = hargaKopi + hargaRoti;

console.log(total);
```

**Hasil yang keliru (bukan error, tapi salah hitung!):**
```text
2500015000
```

**Penyebab:**
Di JavaScript, kalau tanda `+` bertemu string dan angka, JavaScript menganggap kamu ingin **menempelkan teks**, bukan menjumlahkan angka. Jadi `"25000"` ditempel dengan `15000` menjadi `"2500015000"`.

**Versi yang benar:**
Pastikan keduanya bertipe `number` (tanpa tanda kutip), atau ubah dulu dengan `Number(...)`.
```js
const hargaKopi = 25000;
const hargaRoti = 15000;
const total = hargaKopi + hargaRoti;

console.log(total); // Output: 40000
```

---

### Kesalahan 3: Pakai Tanda Kutip Biasa Saat Ingin Menggunakan `${...}`

**Kode yang salah:**
```js
const nama = "Budi";
const salam = "Halo ${nama}, selamat datang!";

console.log(salam);
```

**Hasil yang keliru:**
```text
Halo ${nama}, selamat datang!
```

**Penyebab:**
Fitur `${...}` **hanya aktif di dalam backtick** (`` ` ``). Kalau kamu pakai kutip ganda (`"..."`) atau kutip tunggal (`'...'`), JavaScript menganggap `${nama}` hanyalah tulisan biasa.

**Versi yang benar:**
```js
const nama = "Budi";
const salam = `Halo ${nama}, selamat datang!`;

console.log(salam); // Output: Halo Budi, selamat datang!
```

---

### Kesalahan 4: Menulis Ribuan Memakai Titik

**Kode yang salah:**
```js
const harga = 25.000;
console.log(harga * 2);
```

**Hasil yang keliru:**
```text
50
```

**Penyebab:**
Dalam bahasa Indonesia kita biasa menulis dua puluh lima ribu sebagai `25.000`. Tapi di JavaScript (mengikuti standar Inggris), **titik adalah koma desimal**. Jadi `25.000` dibaca sebagai angka `25` saja!

**Versi yang benar:**
Tulis angka tanpa titik pemisah ribuan (atau kalau mau mudah dibaca mata manusia, JavaScript modern membolehkan garis bawah `_` seperti `25_000`).
```js
const harga = 25000;
console.log(harga * 2); // Output: 50000
```

---

## 6. Hubungan dengan React dan API

Di React nanti, kamu akan memakai konsep materi ini hampir di setiap file. Lihat potongan kode komponen React sederhana ini:

```jsx
function KartuProduk() {
  const idProduk = 42;
  const namaProduk = "Kopi Arabika Gayo";
  const harga = 85000;
  const tersedia = true;

  // Template literal sering dipakai untuk menyusun alamat (URL) API
  const urlDetailApi = `https://api.kedaikopi.com/produk/${idProduk}`;

  return (
    <div className="p-4 border rounded">
      <h2>{namaProduk}</h2>
      <p>{`Harga: Rp${harga}`}</p>
      <p>{tersedia ? "Stok Tersedia" : "Stok Habis"}</p>
      <small>Sumber data: {urlDetailApi}</small>
    </div>
  );
}
```

Perhatikan tiga hal yang langsung terpakai:
1. **`const`** digunakan untuk menyimpan data produk dan URL API.
2. **Tipe data** (`string`, `number`, `boolean`) menentukan bagaimana data ditampilkan—misalnya `tersedia` yang bertipe boolean dipakai untuk menentukan tulisan `"Stok Tersedia"` atau `"Stok Habis"`.
3. **Template literal** dipakai untuk menyisipkan `idProduk` ke dalam URL API (`https://api.kedaikopi.com/produk/42`) secara dinamis.

---

## 7. Latihan Bertingkat

Untuk latihan ini, kita pakai kasus baru: **Aplikasi Nota "Laundry Kilat"** milik mahasiswa di dekat kampus.

Coba kerjakan dulu sendiri di console browser atau file `.js` sebelum membuka petunjuk dan kunci jawaban di bawah!

### Level 1 (Mudah — Meniru Contoh)
Buat 3 variabel menggunakan `const`:
- `namaPelanggan`: `"Siti"`
- `beratKg`: `4`
- `hargaPerKg`: `7000`

Lalu cetak satu kalimat ke console menggunakan **template literal** sehingga muncul:
```text
Pelanggan Siti mencuci 4 kg dengan tarif Rp7000/kg.
```

<details>
<summary>Klik untuk melihat petunjuk Level 1</summary>

Ingat untuk memakai tanda backtick (`` ` ``) dan sisipkan nama variabel dengan `${...}`.

</details>

---

### Level 2 (Sedang — Mengubah dan Menggabungkan)
Melanjutkan kasus Laundry Kilat:
1. Buat variabel `beratKg` bernilai `5` dan `hargaPerKg` bernilai `7000`.
2. Buat variabel `totalBiaya` menggunakan `let`, isi awalnya adalah `beratKg * hargaPerKg`.
3. Ternyata pelanggan minta layanan antar-jemput, ada biaya tambahan `5000`. Perbarui nilai `totalBiaya` dengan menambahkan `5000`.
4. Buat variabel `sudahDiambil` menggunakan `let` dengan nilai awal `false`, lalu ubah menjadi `true`.
5. Cetak hasilnya dengan template literal:
```text
Total biaya laundry: Rp40000 | Status diambil: true
```

<details>
<summary>Klik untuk melihat petunjuk Level 2</summary>

Untuk menambahkan `5000` ke nilai lama `totalBiaya`, kamu bisa menulis `totalBiaya = totalBiaya + 5000;`. Pastikan variabel yang berubah dideklarasikan dengan `let`, bukan `const`.

</details>

---

### Level 3 (Menantang — Memecahkan Masalah Sendiri)
Buat nota digital multi-baris untuk **Laundry Kilat** dengan ketentuan:
- Nama pelanggan: `"Budi"`
- Berat cucian: `6` kg
- Harga per kg: `7000`
- Diskon member: `5000`
- Catatan khusus: sengaja dikosongkan (`null`)
- Hitung `subtotal` (`berat * hargaPerKg`) dan `totalAkhir` (`subtotal - diskon`).
- Cetak nota multi-baris menggunakan satu template literal yang menampilkan nama pelanggan, berat, subtotal, diskon, total akhir, dan catatan.

<details>
<summary>Klik untuk melihat petunjuk Level 3</summary>

- Gunakan `const catatan = null;` untuk catatan yang sengaja dikosongkan.
- Gunakan backtick dan tekan Enter di dalam backtick untuk membuat baris baru, persis seperti studi kasus kedai kopi.

</details>

---

## 8. Cek Pemahaman

Jawablah 5 pertanyaan ini di kepalamu (atau tulis di catatan) tanpa menjalankan kodenya terlebih dahulu:

1. **Apa yang akan tercetak? Kenapa?**
   ```js
   const a = "10";
   const b = 5;
   console.log(a + b);
   ```

2. **Apakah kode ini akan jalan atau error? Kenapa?**
   ```js
   const skor = 80;
   skor = 90;
   console.log(skor);
   ```

3. **Apa yang akan tercetak dari kode ini? Kenapa?**
   ```js
   let alamat;
   console.log(alamat);
   ```

4. **Apa yang akan tercetak dari kode ini? Kenapa?**
   ```js
   const menu = "Teh Tarik";
   console.log('Pesanan kamu: ${menu}');
   ```

5. **Jelaskan dengan kata-katamu sendiri:**
   Kalau teman sekelasmu bertanya, *"Kapan sih aku harus pakai `const`, dan kapan harus pakai `let`? Terus apa bedanya `null` sama `undefined`?"*, bagaimana kamu menjelaskannya dalam 2–3 kalimat sederhana?

---

## 9. Ringkasan Cepat (Cheat Sheet)

1. **Variabel** adalah wadah berlabel untuk menyimpan data.
2. Pakai **`const`** secara default (nilai tetap, tidak bisa diganti). Pakai **`let`** hanya jika nilainya memang akan diubah nanti.
3. **5 Tipe Data Dasar:** `string` (teks dalam kutip), `number` (angka tanpa kutip dan tanpa titik ribuan), `boolean` (`true`/`false`), `null` (sengaja dikosongkan), `undefined` (belum diisi).
4. Hati-hati menjumlahkan `string` dan `number` dengan `+` — hasilnya teks ditempel, bukan dijumlahkan (`"10" + 5` = `"105"`).
5. Gunakan **Template Literal** dengan backtick (`` `...` ``) dan `${...}` untuk menyisipkan variabel atau perhitungan ke dalam teks.
6. Template literal mendukung teks **multi-baris** hanya dengan menekan Enter.
7. Gunakan `console.log(...)` untuk mengecek isi variabel dan `typeof` untuk mengecek tipe datanya.

---

## Kunci Jawaban & Penjelasan Latihan

> Usahakan cek bagian ini **setelah** kamu mencoba mengerjakan sendiri ya!

### Kunci Jawaban Level 1
```js
const namaPelanggan = "Siti";
const beratKg = 4;
const hargaPerKg = 7000;

console.log(`Pelanggan ${namaPelanggan} mencuci ${beratKg} kg dengan tarif Rp${hargaPerKg}/kg.`);
```
**Penjelasan:** Semua data tidak berubah, jadi kita pakai `const`. Di dalam `console.log`, kita memakai backtick `` `...` `` agar `${namaPelanggan}`, `${beratKg}`, dan `${hargaPerKg}` otomatis diganti dengan isinya.

---

### Kunci Jawaban Level 2
```js
const beratKg = 5;
const hargaPerKg = 7000;

let totalBiaya = beratKg * hargaPerKg; // 35000
totalBiaya = totalBiaya + 5000;        // 40000

let sudahDiambil = false;
sudahDiambil = true;

console.log(`Total biaya laundry: Rp${totalBiaya} | Status diambil: ${sudahDiambil}`);
```
**Penjelasan:** `beratKg` dan `hargaPerKg` tetap, jadi pakai `const`. Sebaliknya, `totalBiaya` dan `sudahDiambil` diubah nilainya di baris berikutnya, sehingga wajib memakai `let`. Saat memperbarui nilai, kata `let` tidak ditulis ulang.

---

### Kunci Jawaban Level 3
```js
const namaPelanggan = "Budi";
const beratKg = 6;
const hargaPerKg = 7000;
const diskonMember = 5000;
const catatan = null;

const subtotal = beratKg * hargaPerKg;
const totalAkhir = subtotal - diskonMember;

const nota = `
====== LAUNDRY KILAT ======
Pelanggan : ${namaPelanggan}
Berat     : ${beratKg} kg
Subtotal  : Rp${subtotal}
Diskon    : -Rp${diskonMember}
Total     : Rp${totalAkhir}
Catatan   : ${catatan}
===========================
`;

console.log(nota);
```
**Penjelasan:** `subtotal` bernilai `42000`, lalu dikurangi `diskonMember` (`5000`) sehingga `totalAkhir` menjadi `37000`. Variabel `catatan` diisi `null` untuk menandakan tidak ada catatan khusus. Semua dirangkai dalam satu template literal multi-baris agar rapi saat dicetak.

---

### Kunci Jawaban Cek Pemahaman (Nomor 1–4)
1. **`"105"`** — karena `"10"` adalah string, tanda `+` menggabungkan teks, bukan menjumlahkan angka.
2. **Error (`TypeError: Assignment to constant variable`)** — karena `skor` dideklarasikan dengan `const`, sehingga tidak boleh diubah nilainya.
3. **`undefined`** — karena variabel `alamat` sudah dibuat, tetapi belum diisi nilai apa pun.
4. **`Pesanan kamu: ${menu}`** — karena memakai tanda kutip tunggal (`'...'`), bukan backtick (`` `...` ``), sehingga `${menu}` tidak diproses sebagai variabel.
