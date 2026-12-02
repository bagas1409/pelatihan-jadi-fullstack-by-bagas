# Materi 2: Array Method `map`

> **Studi Kasus Utama:** Mengubah daftar nilai mentah mahasiswa menjadi daftar yang sudah diberi keterangan lulus atau tidak lulus.

---

## 1. Gambaran Besar

Saat mengambil data dari server (API) atau mengelola data di aplikasi, hampir semua data berbentuk **daftar**—misalnya daftar produk, daftar mahasiswa, atau daftar komentar. Masalahnya, bentuk data mentah yang kita terima sering kali belum siap langsung ditampilkan ke layar, sehingga kita perlu mengubah setiap itemnya satu per satu.

Di sinilah `map` berperan: ia mengubah seluruh isi daftar menjadi daftar baru dengan bentuk yang kita inginkan secara otomatis, tanpa perlu menulis kode berulang-ulang secara manual. Kalau kamu tidak paham `map`, kamu akan langsung mentok saat belajar React, karena hampir semua daftar tampilan (seperti daftar kartu produk atau tabel dari API) di React dirender menggunakan `map`.

---

## 2. Analogi Dunia Nyata

Bayangkan sebuah **mesin stempel fotokopi otomatis** di ruang tata usaha kampus.

- Kamu punya **tumpukan lembar nilai mentah** di tangan kiri (ini adalah **array asli**). Misalnya ada 5 lembar nilai mahasiswa.
- Kamu memasukkan tumpukan itu ke mesin `map`.
- Mesin mengambil **satu lembar demi satu lembar**, membaca angkanya, lalu membuat **lembar salinan baru** yang sudah diberi stempel *"LULUS"* atau *"TIDAK LULUS"*.
- Di sisi kanan mesin, keluarlah **tumpukan baru** berisi 5 lembar yang sudah berstempel (ini adalah **array baru**).

Ada dua hal penting dari mesin ini:
1. **Jumlah lembar keluar selalu sama dengan jumlah lembar masuk.** Masuk 5 lembar, keluar pasti 5 lembar.
2. **Tumpukan asli tidak dicoret-coret.** Lembar mentah aslinya tetap utuh dan bersih.

Kita akan terus memakai analogi mesin stempel otomatis ini sepanjang materi.

---

## 3. Konsep Inti, Langkah demi Langkah

Sebelum menulis kode `map`, mari kenali dulu 4 istilah teknis yang akan kita pakai (dengan bahasa santai):

- **Array (Daftar):** Wadah untuk menyimpan banyak data sekaligus secara berurutan di dalam kurung siku `[ ... ]`. Contoh: `[80, 65, 90]`.
- **Method (Fitur Bawaan):** Kemampuan khusus yang sudah menempel pada sebuah tipe data. Cara memakainya menggunakan titik (`.`), misalnya `daftarNilai.map(...)`.
- **Arrow Function (`(item) => ...`):** Cara singkat menulis sebuah "aturan/mesin pemroses" di JavaScript. Tanda `=>` bisa kamu baca sebagai *"ubah menjadi..."*. (Kita akan bahas lebih dalam di Materi 10, sekarang cukup kenali bentuknya dulu.)
- **`return`:** Perintah di dalam mesin pemroses untuk **mengeluarkan hasil** dari satu item yang baru saja diproses.

---

### Langkah A: Mengenal Array Singkat

Di Materi 1, kita menyimpan satu data ke satu variabel `const`. Kalau datanya banyak, kita tidak perlu bikin `nilai1`, `nilai2`, `nilai3`—cukup masukkan semuanya ke satu **array**:

```js
const daftarNilai = [80, 65, 90, 55];

console.log(daftarNilai);
console.log(daftarNilai.length);
```

Penjelasan baris per baris:
- Baris 1: Kita membuat array `daftarNilai` berisi 4 angka (pakai `const` seperti di Materi 1).
- Baris 3: Mencetak seluruh isi array ke console.
- Baris 4: `.length` artinya "berapa jumlah isi di dalam daftar ini?". Hasilnya `4`.

Output di console:
```text
[ 80, 65, 90, 55 ]
4
```

---

### Langkah B: `map` Paling Sederhana (Satu Baris)

Misalnya dosen berbaik hati memberi **bonus +5 poin** ke semua nilai mahasiswa. Mari masukkan `daftarNilai` ke mesin `map`:

```js
const daftarNilai = [80, 65, 90, 55];

const nilaiBonus = daftarNilai.map((nilai) => nilai + 5);

console.log("Nilai asli:", daftarNilai);
console.log("Nilai bonus:", nilaiBonus);
```

Penjelasan baris per baris:
- Baris 1: Daftar nilai asli yang berisi 4 angka.
- Baris 3: Kita memanggil `.map(...)` pada `daftarNilai`.
  - `(nilai)` adalah nama sementara untuk **satu item yang sedang lewat di mesin**. Kamu bebas menamainya apa saja (misalnya `angka` atau `n`), tapi pilih nama yang jelas.
  - `=> nilai + 5` artinya: *"ambil satu nilai itu, tambah 5, lalu langsung keluarkan sebagai hasil baru"*.
  - Seluruh hasil tumpukan baru disimpan ke variabel `nilaiBonus`.
- Baris 5–6: Mencetak array asli dan array baru untuk membuktikan bahwa array asli **tidak berubah**.

Output di console:
```text
Nilai asli: [ 80, 65, 90, 55 ]
Nilai bonus: [ 85, 70, 95, 60 ]
```

---

### Langkah C: `map` dengan Logika Lebih dari Satu Baris (`if/else` dan `return`)

Bagaimana kalau aturannya agak panjang? Misalnya: jika nilai `>= 70` maka `"Lulus"`, selain itu `"Tidak Lulus"`.

Kalau aturan di dalam `map` butuh lebih dari satu baris, kita bungkus pakai kurung kurawal `{ ... }` dan **WAJIB** menulis kata kunci `return`.

```js
const daftarNilai = [80, 65, 90, 55];

const daftarStatus = daftarNilai.map((nilai) => {
  if (nilai >= 70) {
    return "Lulus";
  } else {
    return "Tidak Lulus";
  }
});

console.log(daftarStatus);
```

Penjelasan baris per baris:
- Baris 1: Daftar nilai mentah.
- Baris 3: Memulai mesin `map`. Karena pakai `{`, kita bisa menulis beberapa baris logika di dalamnya.
- Baris 4–5: Jika `nilai` lebih besar atau sama dengan `70`, keluarkan (`return`) teks `"Lulus"`.
- Baris 6–7: Jika tidak, keluarkan teks `"Tidak Lulus"`.
- Baris 11: Mencetak daftar status hasil olahan `map`.

Output di console:
```text
[ 'Lulus', 'Tidak Lulus', 'Lulus', 'Tidak Lulus' ]
```

Perhatikan: masuk 4 angka, keluar 4 teks. Urutannya juga tetap sama persis!

---

### Langkah D: `map` pada Daftar Paket Data (Object)

Di aplikasi nyata (dan data API), satu item biasanya bukan cuma satu angka, melainkan satu **paket data** yang disebut **Object**—ditulis dengan kurung kurawal `{ nama: "Raka", nilai: 80 }`. (Kita akan kupas tuntas Object di Materi 8; sekarang cukup tahu bahwa untuk mengambil isinya, kita pakai titik, seperti `mhs.nama` dan `mhs.nilai`.)

Mari gabungkan `map` dengan **template literal** dari Materi 1:

```js
const daftarMahasiswa = [
  { nama: "Raka", nilai: 85 },
  { nama: "Dina", nilai: 62 },
  { nama: "Budi", nilai: 74 }
];

const ringkasan = daftarMahasiswa.map((mhs) => {
  const status = mhs.nilai >= 70 ? "Lulus" : "Tidak Lulus";
  return `${mhs.nama} (${mhs.nilai}) - ${status}`;
});

console.log(ringkasan);
```

Penjelasan baris per baris:
- Baris 1–5: Array berisi 3 paket data mahasiswa. Masing-masing punya `nama` dan `nilai`.
- Baris 7: Mesin `map` mengambil satu per satu paket data, kita beri nama sementara `mhs`.
- Baris 8: `mhs.nilai >= 70 ? "Lulus" : "Tidak Lulus"` adalah bentuk singkat dari `if/else` (disebut **ternary operator**). Cara bacanya: *"Apakah `mhs.nilai >= 70`? Kalau ya (`?`), pilih `"Lulus"`. Kalau tidak (`:`), pilih `"Tidak Lulus"`."*
- Baris 9: Mengembalikan kalimat rapi menggunakan template literal (backtick `` `...` ``).
- Baris 12: Mencetak hasilnya ke console.

Output di console:
```text
[
  'Raka (85) - Lulus',
  'Dina (62) - Tidak Lulus',
  'Budi (74) - Lulus'
]
```

---

## 4. Studi Kasus Utama: Mengubah Daftar Nilai Mentah Mahasiswa

**Situasi:**
Dosen mata kuliah Pemrograman Web baru saja selesai mengoreksi UTS kelasmu. Beliau punya daftar data mentah mahasiswa (hanya nama dan angka nilai), lalu memintamu mengubahnya menjadi daftar laporan resmi yang sudah memiliki keterangan **Lulus/Tidak Lulus** (batas lulus 70) dan **Grade (A, B, C, D)** agar mudah ditampilkan di portal akademik.

---

### Tahap 1: Versi Paling Dasar

Kita mulai dengan daftar angka nilai mentah dulu, lalu mengubah setiap angkanya menjadi teks keterangan lulus/tidak.

```js
const nilaiMentah = [88, 64, 72, 55, 91];

const hasilUjian = nilaiMentah.map((nilai) => {
  if (nilai >= 70) {
    return `Nilai ${nilai}: Lulus`;
  } else {
    return `Nilai ${nilai}: Tidak Lulus`;
  }
});

console.log(hasilUjian);
```

Output di console:
```text
[
  'Nilai 88: Lulus',
  'Nilai 64: Tidak Lulus',
  'Nilai 72: Lulus',
  'Nilai 55: Tidak Lulus',
  'Nilai 91: Lulus'
]
```

---

### Tahap 2: Versi Lebih Rapi dan Lengkap (Siap Jalan)

Di portal akademik sungguhan, kita butuh nama mahasiswa, nilai, grade (`A` untuk `>= 85`, `B` untuk `>= 70`, `C` untuk `>= 60`, dan `D` untuk di bawah `60`), status kelulusan, serta kalimat ringkasannya.

Kamu bisa langsung menjalankan kode lengkap ini di browser console atau Node.js:

```js
// 1. Data mentah mahasiswa (mirip data yang datang dari API)
const dataNilaiMentah = [
  { nama: "Andi", nilai: 88 },
  { nama: "Bella", nilai: 64 },
  { nama: "Candra", nilai: 72 },
  { nama: "Dewi", nilai: 55 },
  { nama: "Eko", nilai: 91 }
];

// 2. Mengolah setiap mahasiswa dengan map menjadi object laporan lengkap
const laporanNilai = dataNilaiMentah.map((mhs) => {
  // Tentukan status lulus (batas lulus 70)
  const status = mhs.nilai >= 70 ? "Lulus" : "Tidak Lulus";

  // Tentukan grade huruf (pakai let karena nilainya dipilih sesuai kondisi)
  let grade;
  if (mhs.nilai >= 85) {
    grade = "A";
  } else if (mhs.nilai >= 70) {
    grade = "B";
  } else if (mhs.nilai >= 60) {
    grade = "C";
  } else {
    grade = "D";
  }

  // Kembalikan paket data (object) baru yang sudah lengkap
  return {
    nama: mhs.nama,
    nilai: mhs.nilai,
    grade: grade,
    status: status,
    keterangan: `${mhs.nama} mendapat nilai ${mhs.nilai} (${grade}) - ${status}`
  };
});

// 3. Tampilkan hasilnya di console
console.log("=== LAPORAN NILAI MAHASISWA ===");
console.log(laporanNilai);

// 4. Buktikan data asli tetap utuh
console.log("=== JUMLAH DATA ASLI ===", dataNilaiMentah.length);
```

Output di console:
```text
=== LAPORAN NILAI MAHASISWA ===
[
  {
    nama: 'Andi',
    nilai: 88,
    grade: 'A',
    status: 'Lulus',
    keterangan: 'Andi mendapat nilai 88 (A) - Lulus'
  },
  {
    nama: 'Bella',
    nilai: 64,
    grade: 'C',
    status: 'Tidak Lulus',
    keterangan: 'Bella mendapat nilai 64 (C) - Tidak Lulus'
  },
  {
    nama: 'Candra',
    nilai: 72,
    grade: 'B',
    status: 'Lulus',
    keterangan: 'Candra mendapat nilai 72 (B) - Lulus'
  },
  {
    nama: 'Dewi',
    nilai: 55,
    grade: 'D',
    status: 'Tidak Lulus',
    keterangan: 'Dewi mendapat nilai 55 (D) - Tidak Lulus'
  },
  {
    nama: 'Eko',
    nilai: 91,
    grade: 'A',
    status: 'Lulus',
    keterangan: 'Eko mendapat nilai 91 (A) - Lulus'
  }
]
=== JUMLAH DATA ASLI === 5
```

Lihat bagaimana `dataNilaiMentah` yang tadinya cuma punya `nama` dan `nilai` berhasil disulap menjadi `laporanNilai` yang siap pakai di UI, tanpa merusak data aslinya sama sekali!

---

## 5. Kesalahan Umum yang Sering Dialami Pemula

### Kesalahan 1: Lupa Menulis `return` Saat Memakai Kurung Kurawal `{ ... }`

**Bagian ini memang sering bikin bingung.** Kalau arrow function cuma satu baris tanpa `{ }`, hasilnya otomatis keluar. Tapi begitu kamu menulis `{ ... }`, kamu **wajib** menulis `return`.

**Kode yang salah:**
```js
const angka = [10, 20, 30];

const hasil = angka.map((item) => {
  item * 2;
});

console.log(hasil);
```

**Hasil yang keliru:**
```text
[ undefined, undefined, undefined ]
```

**Penyebab:**
Mesin `map` sudah menghitung `item * 2`, tapi karena tidak ada perintah `return`, mesin tidak mengeluarkan apa-apa. Di JavaScript, tidak mengeluarkan apa-apa artinya `undefined` (ingat Materi 1!).

**Versi yang benar:**
```js
const angka = [10, 20, 30];

// Cara 1: pakai kurung kurawal + return
const hasil1 = angka.map((item) => {
  return item * 2;
});

// Cara 2: satu baris tanpa kurung kurawal (otomatis return)
const hasil2 = angka.map((item) => item * 2);

console.log(hasil1); // [ 20, 40, 60 ]
console.log(hasil2); // [ 20, 40, 60 ]
```

---

### Kesalahan 2: Tidak Menyimpan Hasil `map` ke Variabel Baru

**Kode yang salah:**
```js
const nilai = [60, 70, 80];

nilai.map((n) => n + 10);

console.log(nilai);
```

**Hasil yang keliru:**
```text
[ 60, 70, 80 ]
```

**Penyebab:**
Ingat analogi mesin stempel fotokopi: `map` **tidak mengubah array asli**, melainkan menghasilkan array baru. Karena hasilnya tidak ditampung ke variabel (`const nilaiBaru = ...`), hasil kerjanya langsung terbuang sia-sia.

**Versi yang benar:**
```js
const nilai = [60, 70, 80];

const nilaiBaru = nilai.map((n) => n + 10);

console.log(nilaiBaru); // [ 70, 80, 90 ]
```

---

### Kesalahan 3: Mengembalikan Object Satu Baris Tanpa Tanda Kurung Biasa `(...)`

**Bagian ini memang sering bikin bingung.** Kalau kamu mau menulis `map` satu baris yang langsung mengembalikan object `{ ... }`, JavaScript salah mengira kurung kurawal `{` itu adalah pembuka blok kode, bukan object.

**Kode yang salah:**
```js
const nama = ["Raka", "Dina"];

const hasil = nama.map((n) => { namaDepan: n });

console.log(hasil);
```

**Hasil yang keliru:**
```text
[ undefined, undefined ]
```

**Penyebab:**
JavaScript mengira `{ namaDepan: n }` adalah blok fungsi biasa tanpa `return`.

**Versi yang benar:**
Bungkus object dengan tanda kurung biasa `({ ... })`, atau pakai `{ return { ... }; }` biar lebih jelas dibaca.
```js
const nama = ["Raka", "Dina"];

// Cara 1: bungkus dengan kurung biasa
const hasil1 = nama.map((n) => ({ namaDepan: n }));

// Cara 2: pakai return secara jelas (lebih ramah pemula!)
const hasil2 = nama.map((n) => {
  return { namaDepan: n };
});

console.log(hasil1); // [ { namaDepan: 'Raka' }, { namaDepan: 'Dina' } ]
console.log(hasil2); // [ { namaDepan: 'Raka' }, { namaDepan: 'Dina' } ]
```

---

### Kesalahan 4: Memakai `map` Padahal Tidak Ingin Membuat Array Baru

**Kode yang salah (kurang tepat):**
```js
const nama = ["Raka", "Dina", "Budi"];

nama.map((n) => {
  console.log(`Halo ${n}`);
});
```

**Penyebab:**
Kode di atas memang jalan di console, tapi secara konsep keliru. `map` dibuat khusus untuk **mengubah data menjadi array baru**. Kalau tujuanmu cuma mencetak sesuatu tanpa butuh array baru, lebih tepat pakai `forEach` (atau `for...of`). Biasakan memakai `map` hanya saat kamu benar-benar mengambil hasil array barunya.

**Versi yang benar (jika memang butuh array baru):**
```js
const nama = ["Raka", "Dina", "Budi"];

const daftarSapaan = nama.map((n) => `Halo ${n}`);

console.log(daftarSapaan); // [ 'Halo Raka', 'Halo Dina', 'Halo Budi' ]
```

---

## 6. Hubungan dengan React dan API

Di React, `map` adalah senjata paling sering dipakai setiap hari! Ketika kamu mengambil daftar data dari API (misalnya daftar nilai mahasiswa), kamu menggunakan `map` untuk mengubah **daftar data** menjadi **daftar elemen tampilan (JSX)**.

```jsx
function DaftarNilai() {
  // Anggap data ini baru saja datang dari REST API
  const dataMahasiswa = [
    { id: 1, nama: "Andi", nilai: 88 },
    { id: 2, nama: "Bella", nilai: 64 },
    { id: 3, nama: "Candra", nilai: 72 }
  ];

  return (
    <div className="space-y-3">
      {dataMahasiswa.map((mhs) => {
        const status = mhs.nilai >= 70 ? "Lulus" : "Tidak Lulus";

        return (
          <div key={mhs.id} className="p-4 border rounded">
            <h3>{mhs.nama}</h3>
            <p>{`Nilai: ${mhs.nilai} (${status})`}</p>
          </div>
        );
      })}
    </div>
  );
}
```

Lihat cara kerjanya:
- `dataMahasiswa` berisi 3 paket data.
- `dataMahasiswa.map(...)` mengubah 3 paket data tersebut menjadi **3 kotak `<div>`** di layar secara otomatis!
- Atribut `key={mhs.id}` adalah "nomor absen unik" yang diminta React supaya React tahu item mana yang mana jika datanya nanti berubah.

---

## 7. Latihan Bertingkat

Untuk latihan ini, kita pakai kasus baru: **Daftar Harga Menu Kantin Kampus**.

Coba kerjakan sendiri dulu di console browser atau Node.js sebelum membuka petunjuk dan kunci jawaban di paling bawah!

### Level 1 (Mudah — Meniru Contoh)
Kantin kampus menaikkan semua harga menu sebesar `2000` karena harga bahan naik.
Diberikan array harga lama:
```js
const hargaLama = [10000, 15000, 12000, 8000];
```
Gunakan `map` untuk membuat array baru bernama `hargaBaru` yang setiap angkanya sudah ditambah `2000`, lalu cetak `hargaBaru` ke console.

Output yang diharapkan:
```text
[ 12000, 17000, 14000, 10000 ]
```

<details>
<summary>Klik untuk melihat petunjuk Level 1</summary>

Gunakan bentuk satu baris: `const hargaBaru = hargaLama.map((harga) => ...);`.

</details>

---

### Level 2 (Sedang — Mengubah dan Menggabungkan)
Diberikan daftar nama makanan di kantin:
```js
const daftarMenu = ["Nasi Goreng", "Mie Ayam", "Soto Ayam", "Es Teh"];
```
Gunakan `map` dan **template literal** (Materi 1) untuk membuat array baru bernama `labelMenu` yang hasilnya seperti ini:
```text
[
  'Menu Kantin: Nasi Goreng',
  'Menu Kantin: Mie Ayam',
  'Menu Kantin: Soto Ayam',
  'Menu Kantin: Es Teh'
]
```

<details>
<summary>Klik untuk melihat petunjuk Level 2</summary>

Di dalam `map`, kembalikan string menggunakan backtick: `` `Menu Kantin: ${menu}` ``.

</details>

---

### Level 3 (Menantang — Memecahkan Masalah Sendiri)
Kantin sedang mengadakan **Promo Jumat Berkah: diskon 10%** untuk semua menu!
Diberikan data menu berikut:
```js
const menuKantin = [
  { nama: "Nasi Goreng", harga: 15000 },
  { nama: "Mie Ayam", harga: 12000 },
  { nama: "Ayam Geprek", harga: 18000 },
  { nama: "Es Jeruk", harga: 5000 }
];
```
Gunakan `map` untuk menghasilkan array baru bernama `menuPromo`. Setiap item di dalam `menuPromo` harus berbentuk **object** dengan 4 properti:
- `nama`: nama menu
- `hargaAsli`: harga sebelum diskon
- `hargaPromo`: harga setelah diskon 10% (rumus: `harga * 0.9`)
- `info`: string menggunakan template literal dengan format `"Nasi Goreng: Rp15000 -> Rp13500"`

Cetak `menuPromo` ke console.

<details>
<summary>Klik untuk melihat petunjuk Level 3</summary>

Di dalam `.map((item) => { ... })`:
1. Hitung dulu `const hargaPromo = item.harga * 0.9;`.
2. Gunakan `return { nama: ..., hargaAsli: ..., hargaPromo: ..., info: ... };`.

</details>

---

## 8. Cek Pemahaman

Jawablah 5 pertanyaan berikut tanpa menjalankan kodenya terlebih dahulu:

1. **Apa yang akan tercetak? Kenapa?**
   ```js
   const angka = [2, 4, 6];
   const hasil = angka.map((x) => {
     x * 10;
   });
   console.log(hasil);
   ```

2. **Berapa panjang (`.length`) array `hasil` di bawah ini? Apakah `map` bisa mengurangi jumlah item?**
   ```js
   const nilai = [50, 80, 90, 40];
   const hasil = nilai.map((n) => n >= 70);
   console.log(hasil.length);
   console.log(hasil);
   ```

3. **Apa yang akan tercetak dari `harga` (baris terakhir)? Kenapa?**
   ```js
   const harga = [5000, 10000];
   const diskon = harga.map((h) => h - 1000);
   console.log(harga);
   ```

4. **Perbaiki kode di bawah ini agar mencetak `["Halo Raka", "Halo Dina"]`:**
   ```js
   const nama = ["Raka", "Dina"];
   const sapa = nama.map((n) => "Halo ${n}");
   console.log(sapa);
   ```

5. **Jelaskan dengan kata-katamu sendiri:**
   Kalau ada temanmu bertanya, *"Sebenarnya `map` di JavaScript itu gunanya buat apa sih, dan kenapa penting banget buat React?"*, bagaimana kamu menjelaskannya dalam 2–3 kalimat sederhana?

---

## 9. Ringkasan Cepat (Cheat Sheet)

1. **`map`** digunakan untuk mengubah setiap item di dalam array menjadi bentuk baru.
2. **`map` selalu menghasilkan array baru** dan **tidak mengubah array asli**.
3. **Jumlah item hasil `map` selalu sama** dengan jumlah item array aslinya (masuk 5, keluar 5).
4. Bentuk satu baris tanpa `{ }` otomatis mengembalikan hasil: `arr.map((item) => item * 2)`.
5. Jika memakai kurung kurawal `{ ... }`, **wajib menulis `return`** — kalau lupa, hasilnya jadi `[undefined, ...]`.
6. Jangan lupa menyimpan hasil `map` ke variabel baru (`const hasil = arr.map(...)`).
7. Di React, `map` adalah cara utama untuk mengubah daftar data dari API menjadi daftar komponen tampilan (JSX).

---

## Kunci Jawaban & Penjelasan Latihan

> Pastikan kamu sudah mencoba mengerjakan sendiri sebelum melihat bagian ini ya!

### Kunci Jawaban Level 1
```js
const hargaLama = [10000, 15000, 12000, 8000];

const hargaBaru = hargaLama.map((harga) => harga + 2000);

console.log(hargaBaru);
// Output: [ 12000, 17000, 14000, 10000 ]
```
**Penjelasan:** Setiap angka di `hargaLama` masuk ke variabel sementara `harga`, ditambah `2000`, lalu langsung dikembalikan ke array baru `hargaBaru`.

---

### Kunci Jawaban Level 2
```js
const daftarMenu = ["Nasi Goreng", "Mie Ayam", "Soto Ayam", "Es Teh"];

const labelMenu = daftarMenu.map((menu) => `Menu Kantin: ${menu}`);

console.log(labelMenu);
// Output:
// [
//   'Menu Kantin: Nasi Goreng',
//   'Menu Kantin: Mie Ayam',
//   'Menu Kantin: Soto Ayam',
//   'Menu Kantin: Es Teh'
// ]
```
**Penjelasan:** Setiap teks di `daftarMenu` disisipkan ke dalam template literal dengan backtick `` `...` `` sehingga semua item otomatis punya awalan `"Menu Kantin: "`.

---

### Kunci Jawaban Level 3
```js
const menuKantin = [
  { nama: "Nasi Goreng", harga: 15000 },
  { nama: "Mie Ayam", harga: 12000 },
  { nama: "Ayam Geprek", harga: 18000 },
  { nama: "Es Jeruk", harga: 5000 }
];

const menuPromo = menuKantin.map((item) => {
  const hargaPromo = item.harga * 0.9;

  return {
    nama: item.nama,
    hargaAsli: item.harga,
    hargaPromo: hargaPromo,
    info: `${item.nama}: Rp${item.harga} -> Rp${hargaPromo}`
  };
});

console.log(menuPromo);
```
**Output di console:**
```text
[
  {
    nama: 'Nasi Goreng',
    hargaAsli: 15000,
    hargaPromo: 13500,
    info: 'Nasi Goreng: Rp15000 -> Rp13500'
  },
  {
    nama: 'Mie Ayam',
    hargaAsli: 12000,
    hargaPromo: 10800,
    info: 'Mie Ayam: Rp12000 -> Rp10800'
  },
  {
    nama: 'Ayam Geprek',
    hargaAsli: 18000,
    hargaPromo: 16200,
    info: 'Ayam Geprek: Rp18000 -> Rp16200'
  },
  {
    nama: 'Es Jeruk',
    hargaAsli: 5000,
    hargaPromo: 4500,
    info: 'Es Jeruk: Rp5000 -> Rp4500'
  }
]
```
**Penjelasan:** Karena kita perlu menghitung `hargaPromo` terlebih dahulu lalu menyusun object baru, kita memakai kurung kurawal `{ ... }` dan `return`. Data asli `menuKantin` tetap aman tanpa berubah.

---

### Kunci Jawaban Cek Pemahaman (Nomor 1–4)
1. **`[ undefined, undefined, undefined ]`** — karena memakai `{ ... }` tapi lupa menulis kata `return`.
2. **Panjangnya `4`**, dan isi `hasil` adalah **`[ false, true, true, false ]`**. `map` **tidak bisa** mengurangi jumlah item (untuk menyaring item, kita akan belajar `filter` di Materi 3!).
3. **`[ 5000, 10000 ]`** — karena `map` tidak mengubah array asli `harga`; hasil pengurangannya ada di variabel `diskon`.
4. Ganti tanda kutip ganda `"..."` menjadi backtick `` `...` ``:
   ```js
   const sapa = nama.map((n) => `Halo ${n}`);
   ```
