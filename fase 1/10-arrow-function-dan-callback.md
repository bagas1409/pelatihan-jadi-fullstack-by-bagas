# Materi 10: Arrow Function dan Callback

> **Studi Kasus Utama:** Mesin kasir minimarket yang menjalankan aksi tertentu setelah barang dipindai.

---

## 1. Gambaran Besar

Selama ini, saat kamu belajar `map`, `filter`, `find`, dan `sort`, kamu sebenarnya sudah berkali-kali menulis kode seperti `(item) => item.harga`. Kode itulah yang disebut **arrow function**, dan saat ia dimasukkan ke dalam `map(...)`, ia berperan sebagai **callback**.

Masalahnya, banyak pemula cuma menghafal bentuknya tanpa benar-benar paham *cara kerja* fungsi dan callback. Kalau kamu tidak paham konsep callback, kamu akan sangat sering terjebak bug saat membuat tombol klik (`onClick`), input form (`onChange`), atau saat menangani data yang baru datang dari API di React.

---

## 2. Analogi Dunia Nyata

Bayangkan sebuah **mesin kasir minimarket dengan scanner barcode**.

- **Function (Fungsi)** adalah **tombol aksi** yang punya satu tugas jelas—misalnya fungsi *"Hitung Total Harga"* atau fungsi *"Cetak ke Layar Kasir"*.
- **Arrow Function (`=>`)** adalah cara menulis tombol aksi tersebut dengan gaya yang lebih pendek dan modern.
- **Callback ("Fungsi Titipan")** adalah **instruksi tambahan yang kamu titipkan ke mesin kasir** untuk dijalankan **setelah** barang selesai dipindai (*"Bip!"*).
  - Mesin kasir punya satu proses utama: memindai barcode barang.
  - Tapi aksi setelah bunyi *"Bip!"* bisa berbeda-beda tergantung kebutuhan:
    - Untuk pelanggan biasa, titipkan aksi **"tampilkan harga di layar"**.
    - Untuk pelanggan member, titipkan aksi **"hitung dan tambahkan poin member"**.
    - Untuk mode cek stok, titipkan aksi **"tampilkan sisa stok di gudang"**.
  - Mesin pemindainya tetap satu, tapi jadi super fleksibel karena bisa menerima berbagai **fungsi titipan (callback)**!

Kita akan terus memakai analogi mesin kasir minimarket ini sepanjang materi.

---

## 3. Konsep Inti, Langkah demi Langkah

Sebelum menulis kode, mari kenali dulu 4 istilah teknis yang akan kita pakai:

- **Function (Fungsi):** Paket instruksi bernama yang bisa dipanggil berkali-kali agar kita tidak menulis kode yang sama berulang-ulang.
- **Parameter & Argumen:** **Parameter** adalah nama kotak input saat membuat fungsi (contoh: `(harga, qty)`), sedangkan **argumen** adalah nilai aslinya saat memanggil fungsi (contoh: `(5000, 3)`).
- **Arrow Function:** Cara modern menulis fungsi menggunakan panah `=>`: `const hitung = (a, b) => a + b;`.
- **Callback:** Sebuah **fungsi yang dikirim sebagai argumen ke dalam fungsi lain**, agar fungsi penerima bisa menjalankannya di waktu yang tepat.

---

### Langkah A: Dari Function Biasa ke Arrow Function

Mari lihat cara membuat fungsi untuk menghitung subtotal belanja:

```js
// Cara klasik (function declaration)
function hitungSubtotalLama(harga, jumlah) {
  return harga * jumlah;
}

// Cara modern (Arrow Function - multi-baris)
const hitungSubtotal = (harga, jumlah) => {
  return harga * jumlah;
};

// Cara modern super singkat (Arrow Function - 1 baris, otomatis return!)
const hitungSubtotalSingkat = (harga, jumlah) => harga * jumlah;

console.log(hitungSubtotalLama(12000, 2));
console.log(hitungSubtotal(12000, 2));
console.log(hitungSubtotalSingkat(12000, 2));
```

Penjelasan baris per baris:
- Baris 2–4: Cara lama menulis fungsi dengan kata kunci `function`.
- Baris 7–9: Arrow function yang disimpan di variabel `const`. Karena memakai `{ ... }`, kita tetap wajib menulis `return`.
- Baris 12: Jika isi fungsinya cuma 1 baris yang langsung mengembalikan nilai, kurung kurawal `{ }` dan `return` boleh dihilangkan!
- Baris 14–16: Memanggil ketiga fungsi dengan argumen `(12000, 2)`. Semuanya menghasilkan angka yang sama.

Output di console:
```text
24000
24000
24000
```

---

### Langkah B: Mengenal Callback ("Fungsi Titipan")

Di JavaScript, **fungsi itu dianggap seperti data biasa**—artinya fungsi bisa disimpan ke variabel, dan **bisa dikirim masuk ke fungsi lain**!

Lihat contoh mesin kasir sederhana berikut:

```js
// Fungsi utama: memindai barang, lalu menjalankan 'aksiSetelahPindai' (callback)
const pindaiBarang = (namaBarang, harga, aksiSetelahPindai) => {
  console.log(`*Bip!* Memindai: ${namaBarang}...`);
  aksiSetelahPindai(namaBarang, harga);
};

// Fungsi titipan 1: hanya tampilkan di layar
const tampilkanDiLayar = (nama, harga) => {
  console.log(`[Layar Kasir] ${nama} — Rp${harga}`);
};

// Fungsi titipan 2: cek apakah dapat poin member
const hitungPoinMember = (nama, harga) => {
  const poin = Math.floor(harga / 10000); // tiap Rp10.000 dapat 1 poin
  console.log(`[Member] Beli ${nama} dapat +${poin} poin!`);
};

// Memanggil fungsi utama sambil menitipkan callback berbeda-beda!
pindaiBarang("Susu Kotak", 12000, tampilkanDiLayar);
pindaiBarang("Minyak Goreng", 35000, hitungPoinMember);
```

Penjelasan baris per baris:
- Baris 2–5: `pindaiBarang` menerima 3 parameter: `namaBarang`, `harga`, dan sebuah fungsi bernama `aksiSetelahPindai`. Setelah mencetak `*Bip!*`, ia **memanggil** fungsi titipan tersebut di Baris 4.
- Baris 8–10 & 13–16: Dua arrow function terpisah yang bisa kita titipkan sebagai callback. (`Math.floor(...)` artinya membulatkan angka desimal ke bawah, misalnya `3.5` menjadi `3`.)
- Baris 19: Kita mengirim `tampilkanDiLayar` **TANPA tanda kurung `()`**! Artinya kita menitipkan fungsinya, bukan langsung menjalankannya sekarang.
- Baris 20: Kita memakai mesin kasir yang sama, tapi menitipkan `hitungPoinMember`.

Output di console:
```text
*Bip!* Memindai: Susu Kotak...
[Layar Kasir] Susu Kotak — Rp12000
*Bip!* Memindai: Minyak Goreng...
[Member] Beli Minyak Goreng dapat +3 poin!
```

---

### Langkah C: Callback Langsung Ditulis di Tempat (*Inline Callback*)

Kamu tidak harus selalu membuat variabel fungsi terpisah dulu. Kamu boleh menulis arrow function-nya **langsung di dalam tanda kurung** (persis seperti yang kamu lakukan di `map` dan `filter`!):

```js
const pindaiBarang = (namaBarang, harga, aksiSetelahPindai) => {
  console.log(`*Bip!* Memindai: ${namaBarang}...`);
  aksiSetelahPindai(namaBarang, harga);
};

// Menulis callback langsung di tempat (inline arrow function)
pindaiBarang("Roti Tawar", 18000, (nama, harga) => {
  console.log(`[Cetak Struk] ${nama} = Rp${harga}`);
});
```

Output di console:
```text
*Bip!* Memindai: Roti Tawar...
[Cetak Struk] Roti Tawar = Rp18000
```

> **Aha moment!** Sekarang kamu tahu kan kenapa di Materi 2–7 kita menulis `daftar.map((item) => item * 2)`? Karena `(item) => item * 2` itu adalah **inline callback** yang kamu titipkan ke method `map`, agar `map` menjalankannya untuk setiap item di dalam array!

---

## 4. Studi Kasus Utama: Mesin Kasir Minimarket

**Situasi:**
Kamu diminta membuat sistem perangkat lunak untuk mesin kasir minimarket **"MartKampus"**. Setiap kali kasir memindai satu barang, mesin perlu mengecek data barang tersebut (menggunakan `find` dari Materi 4), lalu menjalankan **aksi lanjutan (callback)** sesuai mode yang dipilih kasir: mode **Transaksi Normal** (tambah ke keranjang & cetak harga), mode **Promo Member** (beri diskon 10%), atau mode **Cek Stok** (tampilkan sisa stok).

---

### Tahap 1: Versi Paling Dasar

Kita buat satu fungsi pemindai yang menerima object barang dan satu callback aksi.

```js
const prosesScan = (barang, callback) => {
  console.log(`*Bip!* Barcode ${barang.kode} terbaca.`);
  callback(barang);
};

const barang1 = { kode: "BRG-01", nama: "Air Mineral", harga: 4000, stok: 25 };

prosesScan(barang1, (item) => {
  console.log(`Harga ${item.nama}: Rp${item.harga}`);
});
```

Output di console:
```text
*Bip!* Barcode BRG-01 terbaca.
Harga Air Mineral: Rp4000
```

---

### Tahap 2: Versi Lebih Rapi dan Lengkap (Siap Jalan)

Sekarang kita gabungkan dengan materi-materi sebelumnya (`find`, destructuring, template literal) dan menambahkan pengecekan aman kalau kode barcode tidak ditemukan atau callback tidak diisi.

Kamu bisa langsung menjalankan kode ini di browser console atau Node.js:

```js
// 1. Database barang minimarket
const katalogBarang = [
  { kode: "M01", nama: "Mie Instan", harga: 3500, stok: 40 },
  { kode: "M02", nama: "Kopi Botol", harga: 8000, stok: 15 },
  { kode: "M03", nama: "Snack Keripik", harga: 12000, stok: 4 }
];

// 2. Fungsi utama mesin kasir: cari barang berdasarkan kode, lalu jalankan callback
const pindaiBarcode = (kodeBarang, aksiSetelahPindai) => {
  const barang = katalogBarang.find((item) => item.kode === kodeBarang);

  if (!barang) {
    console.log(`[ERROR] Barcode "${kodeBarang}" tidak terdaftar di sistem!`);
    return; // Berhenti lebih awal agar tidak lanjut ke bawah
  }

  console.log(`*Bip!* [${barang.kode}] ${barang.nama} berhasil dipindai.`);

  // Jalankan callback hanya jika memang diberikan (pengaman!)
  if (aksiSetelahPindai) {
    aksiSetelahPindai(barang);
  }
};

// 3. Kumpulan aksi (callback) yang bisa dipilih mesin kasir
const aksiNormal = ({ nama, harga }) => {
  console.log(`  -> Mode Normal : ${nama} ditambahkan (Rp${harga})`);
};

const aksiDiskonMember = ({ nama, harga }) => {
  const hargaMember = harga * 0.9;
  console.log(`  -> Mode Member : ${nama} diskon 10% menjadi Rp${hargaMember}`);
};

const aksiCekStok = ({ nama, stok }) => {
  const statusStok = stok < 5 ? "Hampir Habis!" : "Aman";
  console.log(`  -> Mode Gudang : Sisa stok ${nama} = ${stok} pcs (${statusStok})`);
};

// 4. Simulasi kasir memindai beberapa barang dengan aksi berbeda
console.log("=== SIMULASI MESIN KASIR MARTKAMPUS ===");
pindaiBarcode("M01", aksiNormal);
pindaiBarcode("M02", aksiDiskonMember);
pindaiBarcode("M03", aksiCekStok);
pindaiBarcode("M99", aksiNormal); // Contoh barcode tidak ada
```

Output di console:
```text
=== SIMULASI MESIN KASIR MARTKAMPUS ===
*Bip!* [M01] Mie Instan berhasil dipindai.
  -> Mode Normal : Mie Instan ditambahkan (Rp3500)
*Bip!* [M02] Kopi Botol berhasil dipindai.
  -> Mode Member : Kopi Botol diskon 10% menjadi Rp7200
*Bip!* [M03] Snack Keripik berhasil dipindai.
  -> Mode Gudang : Sisa stok Snack Keripik = 4 pcs (Hampir Habis!)
[ERROR] Barcode "M99" tidak terdaftar di sistem!
```

Lihat betapa rapinya kode di atas:
- Fungsi `pindaiBarcode` tidak perlu diubah-ubah lagi walaupun nanti minimarket menambah 10 mode baru.
- Kita bahkan langsung memakai **object destructuring** (`({ nama, harga }) => ...`, Materi 9!) di dalam parameter callback!

---

## 5. Kesalahan Umum yang Sering Dialami Pemula

### Kesalahan 1: Memasang Tanda Kurung `()` Saat Menitipkan Callback!

**Bagian ini memang sering bikin bingung.** Ini adalah kesalahan paling terkenal saat mahasiswa mulai belajar event di React!

**Kode yang salah:**
```js
const jalankanAksi = (callback) => {
  console.log("1. Menyiapkan mesin...");
  callback();
};

const cetakSelesai = () => {
  console.log("2. Mesin selesai!");
};

// SALAH: pakai () di cetakSelesai()!
jalankanAksi(cetakSelesai());
```

**Hasil error:**
```text
2. Mesin selesai!
1. Menyiapkan mesin...
TypeError: callback is not a function
```

**Penyebab:**
Menulis `cetakSelesai()` berarti kamu **langsung menjalankan fungsinya sekarang** sebelum masuk ke `jalankanAksi`, lalu yang dikirim ke `jalankanAksi` hanyalah hasil kembaliannya (`undefined`). Akibatnya saat `jalankanAksi` memanggil `callback()`, ia memanggil `undefined()` -> error!

**Versi yang benar:**
Kirim **nama fungsinya saja tanpa `()`** (atau bungkus dalam arrow function `() => ...` jika butuh argumen):
```js
jalankanAksi(cetakSelesai);
// Output:
// 1. Menyiapkan mesin...
// 2. Mesin selesai!
```

---

### Kesalahan 2: Lupa `return` di Arrow Function Multi-Baris

**Kode yang salah:**
```js
const hitungDiskon = (harga) => {
  const potongan = harga * 0.1;
  harga - potongan; // Lupa return!
};

console.log(hitungDiskon(50000));
```

**Hasil yang keliru:**
```text
undefined
```

**Versi yang benar:**
```js
const hitungDiskon = (harga) => {
  const potongan = harga * 0.1;
  return harga - potongan;
};

console.log(hitungDiskon(50000)); // Output: 45000
```

---

### Kesalahan 3: Tidak Mengecek Apakah Callback Diberikan atau Tidak

**Kode yang salah:**
```js
const sapaUser = (nama, setelahSapa) => {
  console.log(`Halo ${nama}!`);
  setelahSapa(); // Crash jika pemanggil tidak mengirim callback!
};

sapaUser("Raka");
```

**Hasil error:**
```text
Halo Raka!
TypeError: setelahSapa is not a function
```

**Versi yang benar:**
Cek dulu dengan `if (setelahSapa)` (atau pakai optional chaining fungsi `setelahSapa?.()`):
```js
const sapaUser = (nama, setelahSapa) => {
  console.log(`Halo ${nama}!`);
  if (setelahSapa) {
    setelahSapa();
  }
};

sapaUser("Raka"); // Output: Halo Raka! (aman, tidak crash)
```

---

### Kesalahan 4: Lupa Membungkus Callback yang Punya Argumen di Event React

Di React:
- **SALAH:** `<button onClick={hapusBarang(id)}>Hapus</button>` -> fungsi `hapusBarang` **langsung jalan sendiri** saat halaman baru dibuka, padahal tombol belum diklik!
- **BENAR:** `<button onClick={() => hapusBarang(id)}>Hapus</button>` -> kita menitipkan arrow function agar `hapusBarang(id)` baru berjalan **ketika tombol diklik**.

---

## 6. Hubungan dengan React dan API

Di React, hampir semua interaksi pengguna (klik tombol, mengetik di kotak pencarian, submit form) adalah **callback** yang dititipkan ke atribut `onClick`, `onChange`, atau `onSubmit`:

```jsx
function TombolKasir({ namaBarang, harga, onTambahKeKeranjang }) {
  // Arrow function sebagai event handler (callback saat tombol diklik)
  const handleKlik = () => {
    console.log(`Menambahkan ${namaBarang} seharga Rp${harga}`);
    // Memanggil callback yang dititipkan dari komponen induk!
    onTambahKeKeranjang({ namaBarang, harga });
  };

  return (
    <div className="p-4 border rounded flex justify-between items-center">
      <span>{`${namaBarang} — Rp${harga}`}</span>

      {/* Perhatikan: onClick={handleKlik}, BUKAN onClick={handleKlik()} */}
      <button
        onClick={handleKlik}
        className="px-3 py-1 bg-green-600 text-white rounded"
      >
        + Tambah
      </button>
    </div>
  );
}
```

Lihat dua pola penting di atas:
1. `onClick={handleKlik}` (tanpa `()`), agar baru berjalan saat tombol benar-benar diklik.
2. Komponen anak bisa menerima callback lewat props (`onTambahKeKeranjang`) untuk memberi tahu komponen induk bahwa sebuah tombol baru saja diklik!

---

## 7. Latihan Bertingkat

Untuk latihan ini, kita pakai kasus baru: **Aplikasi Timer Belajar Pomodoro ("FokusYuk")** yang menjalankan aksi tertentu setiap kali satu sesi belajar selesai.

Coba kerjakan sendiri dulu di console browser atau Node.js sebelum membuka petunjuk dan kunci jawaban di bawah!

### Level 1 (Mudah — Meniru Contoh)
Ubah fungsi klasik di bawah ini menjadi **Arrow Function 1 baris** (tanpa `{ }` dan tanpa `return`):
```js
function hitungMenitBelajar(jumlahSesi, durasiPerSesi) {
  return jumlahSesi * durasiPerSesi;
}
```
Lalu panggil fungsinya dengan `(3, 25)` dan cetak hasilnya (`75`) ke console.

<details>
<summary>Klik untuk melihat petunjuk Level 1</summary>

Bentuknya: `const hitungMenitBelajar = (jumlahSesi, durasiPerSesi) => ...;`

</details>

---

### Level 2 (Sedang — Mengubah dan Menggabungkan)
Buat fungsi utama `selesaikanSesi(namaMataKuliah, durasiMenit, aksiSelesai)`:
1. Fungsi ini mencetak: `"Sesi belajar [namaMataKuliah] ([durasiMenit] menit) selesai!"`
2. Setelah itu, ia memanggil callback `aksiSelesai` sambil mengirimkan `namaMataKuliah` dan `durasiMenit`.
3. Panggil `selesaikanSesi("JavaScript", 25, ...)` dengan **inline arrow function** yang mencetak:
   `"Waktunya istirahat 5 menit setelah belajar JavaScript!"`

<details>
<summary>Klik untuk melihat petunjuk Level 2</summary>

Di dalam `selesaikanSesi`, tulis `if (aksiSelesai) { aksiSelesai(namaMataKuliah, durasiMenit); }`. Saat memanggilnya, berikan `(matkul, durasi) => { console.log(...); }` sebagai argumen ketiga.

</details>

---

### Level 3 (Menantang — Memecahkan Masalah Sendiri)
Kembangkan aplikasi **FokusYuk**:
1. Buat fungsi `prosesTargetBelajar(daftarSesi, aksiLaporan)` di mana `daftarSesi` adalah array of object:
   ```js
   const sesiHariIni = [
     { matkul: "JavaScript", menit: 25 },
     { matkul: "Basis Data", menit: 30 },
     { matkul: "React", menit: 25 }
   ];
   ```
2. Di dalam `prosesTargetBelajar`, gunakan `reduce` (Materi 5) untuk menghitung `totalMenit`, lalu panggil callback `aksiLaporan(totalMenit)`.
3. Buat 2 fungsi callback terpisah:
   - `cekTargetHarian`: jika `totalMenit >= 60`, cetak `"Mantap! Target belajar harian tercapai (totalMenit menit)."`, selain itu `"Ayo tambah sedikit lagi!"`.
   - `hitungPoinFokus`: tiap `10` menit dapat `1` poin (`Math.floor(totalMenit / 10)`), lalu cetak `"Kamu mendapatkan X poin fokus hari ini!"`.
4. Panggil `prosesTargetBelajar` dua kali dengan masing-masing callback tersebut!

<details>
<summary>Klik untuk melihat petunjuk Level 3</summary>

Di dalam `prosesTargetBelajar`:
```js
const totalMenit = daftarSesi.reduce((acc, item) => acc + item.menit, 0);
if (aksiLaporan) {
  aksiLaporan(totalMenit);
}
```
Lalu kirim `cekTargetHarian` dan `hitungPoinFokus` tanpa tanda kurung `()`!

</details>

---

## 8. Cek Pemahaman

Jawablah 5 pertanyaan berikut tanpa menjalankan kodenya terlebih dahulu:

1. **Apa yang akan tercetak? Kenapa?**
   ```js
   const kaliDua = (x) => {
     x * 2;
   };
   console.log(kaliDua(5));
   ```

2. **Apa yang salah dari baris terakhir kode di bawah ini?**
   ```js
   const eksekusi = (tugas) => {
     console.log("Mulai...");
     tugas();
   };
   const salam = () => console.log("Halo!");

   eksekusi(salam());
   ```

3. **Di React, apa bedanya `<button onClick={hapus(1)}>` dan `<button onClick={() => hapus(1)}>`?**

4. **Pada kode `daftar.filter((item) => item.aktif)`, bagian mana yang disebut callback?**

5. **Jelaskan dengan kata-katamu sendiri:**
   Apa itu **callback** dan kenapa konsep ini membuat fungsi menjadi lebih fleksibel?

---

## 9. Ringkasan Cepat (Cheat Sheet)

1. **Arrow function** adalah cara modern menulis fungsi: `const nama = (param) => { ... };`.
2. Jika hanya 1 baris yang langsung mengembalikan nilai, boleh ditulis singkat tanpa `{ }` dan `return`: `const tambah = (a, b) => a + b;`.
3. Jika memakai `{ ... }`, **wajib tulis `return`** bila ingin mengembalikan nilai.
4. **Callback** adalah fungsi yang dikirim sebagai argumen ke fungsi lain untuk dijalankan nanti.
5. **JANGAN pasang `()`** saat menitipkan callback (`pindai(aksi)`, bukan `pindai(aksi())`).
6. Jika callback butuh argumen (seperti di tombol React), bungkus dalam arrow function: `onClick={() => hapus(id)}`.
7. Selalu cek `if (callback)` sebelum memanggilnya agar tidak error jika callback tidak dikirim.

---

## Kunci Jawaban & Penjelasan Latihan

> Pastikan kamu sudah mencoba mengerjakan sendiri sebelum melihat bagian ini ya!

### Kunci Jawaban Level 1
```js
const hitungMenitBelajar = (jumlahSesi, durasiPerSesi) => jumlahSesi * durasiPerSesi;

console.log(hitungMenitBelajar(3, 25));
// Output: 75
```
**Penjelasan:** Arrow function satu baris otomatis mengembalikan hasil `jumlahSesi * durasiPerSesi` tanpa perlu `{ }` dan `return`.

---

### Kunci Jawaban Level 2
```js
const selesaikanSesi = (namaMataKuliah, durasiMenit, aksiSelesai) => {
  console.log(`Sesi belajar ${namaMataKuliah} (${durasiMenit} menit) selesai!`);
  if (aksiSelesai) {
    aksiSelesai(namaMataKuliah, durasiMenit);
  }
};

selesaikanSesi("JavaScript", 25, (matkul) => {
  console.log(`Waktunya istirahat 5 menit setelah belajar ${matkul}!`);
});
// Output:
// Sesi belajar JavaScript (25 menit) selesai!
// Waktunya istirahat 5 menit setelah belajar JavaScript!
```
**Penjelasan:** Setelah mencetak pesan selesai, `selesaikanSesi` memanggil fungsi titipan `aksiSelesai` yang kita tulis langsung sebagai inline arrow function.

---

### Kunci Jawaban Level 3
```js
const sesiHariIni = [
  { matkul: "JavaScript", menit: 25 },
  { matkul: "Basis Data", menit: 30 },
  { matkul: "React", menit: 25 }
];

const prosesTargetBelajar = (daftarSesi, aksiLaporan) => {
  const totalMenit = daftarSesi.reduce((acc, item) => acc + item.menit, 0);
  if (aksiLaporan) {
    aksiLaporan(totalMenit);
  }
};

const cekTargetHarian = (totalMenit) => {
  if (totalMenit >= 60) {
    console.log(`Mantap! Target belajar harian tercapai (${totalMenit} menit).`);
  } else {
    console.log(`Baru ${totalMenit} menit, ayo tambah sedikit lagi!`);
  }
};

const hitungPoinFokus = (totalMenit) => {
  const poin = Math.floor(totalMenit / 10);
  console.log(`Kamu mendapatkan ${poin} poin fokus hari ini!`);
};

prosesTargetBelajar(sesiHariIni, cekTargetHarian);
prosesTargetBelajar(sesiHariIni, hitungPoinFokus);
// Output:
// Mantap! Target belajar harian tercapai (80 menit).
// Kamu mendapatkan 8 poin fokus hari ini!
```
**Penjelasan:** `prosesTargetBelajar` menghitung total (`80` menit) dengan `reduce`, lalu menyerahkan angka `80` ke callback apa pun yang dititipkan (`cekTargetHarian` atau `hitungPoinFokus`).

---

### Kunci Jawaban Cek Pemahaman (Nomor 1–4)
1. **`undefined`** — karena arrow function memakai `{ ... }` tetapi lupa menulis kata `return`.
2. Salahnya pada `salam()` yang memakai tanda kurung `()`. Itu langsung menjalankan `salam` sebelum masuk ke `eksekusi` dan mengirim `undefined`, sehingga menyebabkan error `tugas is not a function`. Seharusnya: `eksekusi(salam)`.
3. `onClick={hapus(1)}` **langsung menjalankan `hapus(1)` saat komponen baru dirender** (belum diklik), sedangkan `onClick={() => hapus(1)}` menitipkan arrow function sehingga `hapus(1)` **baru berjalan ketika tombol diklik**.
4. **`(item) => item.aktif`** adalah callback yang dititipkan ke method `filter`.
