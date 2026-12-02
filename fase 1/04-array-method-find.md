# Materi 4: Array Method `find`

> **Studi Kasus Utama:** Mencari kontak di buku telepon berdasarkan ID atau nama.

---

## 1. Gambaran Besar

Di Materi 3, kita belajar `filter` untuk mengambil **beberapa** data yang cocok sekaligus dalam bentuk daftar (array) baru. Tapi di aplikasi nyata, sering kali kita hanya butuh **SATU data spesifik saja**—misalnya membuka halaman detail satu produk, mengambil profil satu user berdasarkan ID, atau mencari satu nomor kontak untuk langsung ditelepon.

`find` menyelesaikan masalah ini dengan mencari item **pertama** yang cocok lalu langsung memberikannya kepadamu (bukan dalam bentuk array lagi). Kalau kamu tidak paham `find` dan cara menangani kondisi saat data tidak ditemukan, aplikasi React-mu akan sangat mudah crash (layar putih error) saat membuka halaman detail atau saat mencari data dari API berdasarkan ID.

---

## 2. Analogi Dunia Nyata

Bayangkan kamu sedang mencari nomor telepon seorang teman di **buku telepon kertas** (atau laci kartu nama).

- Buku telepon itu berisi puluhan kartu kontak yang berurutan (ini adalah **array asli**).
- Kamu membuka halaman satu per satu dari awal untuk mencari nama `"Budi"`.
- **Begitu ketemu kartu `"Budi"` yang pertama**, kamu **langsung berhenti membalik halaman** dan mengambil **satu kartu itu saja** di tanganmu. Kamu tidak perlu mengecek halaman sisanya, dan kamu tidak membawa satu map penuh—cuma satu kartu!
- Kalau kamu sudah membalik sampai halaman paling belakang dan ternyata tidak ada nama `"Budi"`, tanganmu **kosong** (di JavaScript nilainya `undefined`).

Kita akan terus memakai analogi buku telepon ini sepanjang materi.

---

## 3. Konsep Inti, Langkah demi Langkah

Sebelum menulis kode `find`, mari kenali 2 istilah teknis yang akan kita pakai:

- **ID (Identifier):** Nomor identitas unik untuk setiap data (seperti NIM mahasiswa). Nama orang bisa saja kembar (`"Budi"` ada dua), tapi ID pasti berbeda (`id: 101` dan `id: 102`).
- **`.includes(...)` pada String:** Fitur bawaan milik teks (string) untuk mengecek apakah suatu teks **mengandung** potongan kata tertentu. Hasilnya `true` atau `false`. Contoh: `"Budi Santoso".includes("Budi")` hasilnya `true`.

---

### Langkah A: `find` Paling Sederhana (Mencari Angka)

Misalnya kita punya daftar nomor antrean, dan kita ingin mencari **angka pertama** yang lebih besar dari `10`.

```js
const antrean = [4, 8, 12, 15, 20];

const ketemu = antrean.find((nomor) => nomor > 10);

console.log(ketemu);
```

Penjelasan baris per baris:
- Baris 1: Array berisi 5 angka.
- Baris 3: Kita memanggil `.find(...)` pada `antrean`.
  - Dicek `4 > 10` -> `false`.
  - Dicek `8 > 10` -> `false`.
  - Dicek `12 > 10` -> `true`! **Langsung berhenti!** Angka `15` dan `20` tidak dicek lagi.
- Baris 5: Mencetak hasil `ketemu`. Perhatikan hasilnya adalah angka `12` langsung, **bukan `[12]`**.

Output di console:
```text
12
```

---

### Langkah B: Perbedaan Langsung `filter` vs `find`

Biar makin nempel bedanya dengan Materi 3, coba bandingkan keduanya pada data yang sama persis:

```js
const daftarNama = ["Andi", "Budi", "Citra", "Budi"];

const pakaiFilter = daftarNama.filter((nama) => nama === "Budi");
const pakaiFind = daftarNama.find((nama) => nama === "Budi");

console.log("Hasil filter:", pakaiFilter);
console.log("Hasil find:", pakaiFind);
```

Penjelasan baris per baris:
- Baris 3: `filter` mengecek seluruh array sampai habis dan mengembalikan **array** berisi semua `"Budi"`.
- Baris 4: `find` berhenti begitu ketemu `"Budi"` yang pertama dan langsung mengembalikan **teks `"Budi"`** (bukan array).

Output di console:
```text
Hasil filter: [ 'Budi', 'Budi' ]
Hasil find: Budi
```

---

### Langkah C: `find` pada Array Berisi Object (Mencari Berdasarkan ID)

Di aplikasi nyata, `find` paling sering dipakai untuk mencari satu object berdasarkan `id`-nya.

```js
const bukuTelepon = [
  { id: 1, nama: "Andi Pratama", nomorHp: "0812-1111-2222" },
  { id: 2, nama: "Bella Sari", nomorHp: "0813-3333-4444" },
  { id: 3, nama: "Candra Wijaya", nomorHp: "0856-5555-6666" }
];

const kontak = bukuTelepon.find((item) => item.id === 2);

console.log(kontak);
console.log(`Nomor HP ${kontak.nama}: ${kontak.nomorHp}`);
```

Penjelasan baris per baris:
- Baris 1–5: Array berisi 3 object kontak.
- Baris 7: Mencari satu kontak yang punya `id === 2`. Hasilnya langsung berupa **1 object** `{ id: 2, nama: "Bella Sari", ... }`.
- Baris 9: Mencetak seluruh object kontak tersebut.
- Baris 10: Karena `kontak` langsung berupa object (bukan array), kita bisa langsung mengambil `kontak.nama` dan `kontak.nomorHp` lalu merangkainya dengan template literal (Materi 1).

Output di console:
```text
{ id: 2, nama: 'Bella Sari', nomorHp: '0813-3333-4444' }
Nomor HP Bella Sari: 0813-3333-4444
```

---

### Langkah D: Kalau Data Tidak Ditemukan (`undefined`)

**Bagian ini memang sering bikin bingung.**
Di Materi 3, kalau `filter` tidak menemukan data, hasilnya adalah array kosong `[]`.
Tapi kalau `find` tidak menemukan data, hasilnya adalah **`undefined`** (ingat Materi 1: kosong/tidak ada!).

```js
const bukuTelepon = [
  { id: 1, nama: "Andi Pratama", nomorHp: "0812-1111-2222" },
  { id: 2, nama: "Bella Sari", nomorHp: "0813-3333-4444" }
];

const hasil = bukuTelepon.find((item) => item.id === 99);

console.log(hasil);

// Cek keamanan dulu sebelum memakai datanya!
if (hasil) {
  console.log(`Ditemukan: ${hasil.nama} (${hasil.nomorHp})`);
} else {
  console.log("Maaf, kontak dengan ID 99 tidak ditemukan.");
}
```

Penjelasan baris per baris:
- Baris 6: Mencari kontak dengan `id === 99`. Karena tidak ada, `hasil` berisi `undefined`.
- Baris 8: Mencetak `undefined`.
- Baris 11–15: Kita melakukan pengecekan `if (hasil)`. Kalau `hasil` ada isinya (object), cetak nama dan nomor HP-nya. Kalau `undefined`, tampilkan pesan ramah bahwa kontak tidak ditemukan.

Output di console:
```text
undefined
Maaf, kontak dengan ID 99 tidak ditemukan.
```

---

## 4. Studi Kasus Utama: Mencari Kontak di Buku Telepon

**Situasi:**
Kamu sedang membuat fitur pencarian cepat untuk aplikasi **Buku Telepon Kampus**. Daftar kontaknya menyimpan dosen, teman sekelas, dan admin jurusan lengkap dengan ID, nama lengkap, nomor HP, dan kategori. Pengguna ingin bisa mencari satu kontak secara tepat menggunakan **ID**, atau mencari cepat menggunakan **potongan nama** (misalnya cukup ketik `"sari"` untuk menemukan `"Bella Sari"`), sekaligus menampilkan pesan yang jelas jika kontak tidak ditemukan.

---

### Tahap 1: Versi Paling Dasar

Kita cari satu kontak berdasarkan ID persis, lalu cetak nomor HP-nya.

```js
const daftarKontak = [
  { id: 101, nama: "Pak Hendra", nomorHp: "0811-1000-2000", kategori: "Dosen" },
  { id: 102, nama: "Bella Sari", nomorHp: "0812-3000-4000", kategori: "Teman" },
  { id: 103, nama: "Budi Santoso", nomorHp: "0813-5000-6000", kategori: "Teman" }
];

const kontakDipilih = daftarKontak.find((k) => k.id === 102);

if (kontakDipilih) {
  console.log(`${kontakDipilih.nama} - ${kontakDipilih.nomorHp}`);
} else {
  console.log("Kontak tidak ditemukan.");
}
```

Output di console:
```text
Bella Sari - 0812-3000-4000
```

---

### Tahap 2: Versi Lebih Rapi dan Lengkap (Siap Jalan)

Sekarang kita kembangkan:
1. Mencari berdasarkan **ID** (untuk klik detail kontak).
2. Mencari berdasarkan **potongan nama** tanpa peduli huruf besar/kecil (menggunakan `.toLowerCase()` dan `.includes()`).
3. Menangani kasus ketika kontak **tidak ditemukan** dengan rapi.

Kamu bisa langsung menjalankan kode ini di browser console atau Node.js:

```js
// 1. Data buku telepon (seperti data dari API)
const bukuTelepon = [
  { id: 101, nama: "Pak Hendra", nomorHp: "0811-1000-2000", kategori: "Dosen" },
  { id: 102, nama: "Bella Sari", nomorHp: "0812-3000-4000", kategori: "Teman" },
  { id: 103, nama: "Budi Santoso", nomorHp: "0813-5000-6000", kategori: "Teman" },
  { id: 104, nama: "Admin Prodi", nomorHp: "0815-7000-8000", kategori: "Kampus" },
  { id: 105, nama: "Budi Hartono", nomorHp: "0857-9000-1000", kategori: "Dosen" }
];

// === PENCARIAN 1: Berdasarkan ID ===
const idDicari = 104;
const hasilById = bukuTelepon.find((kontak) => kontak.id === idDicari);

console.log("=== CARI BERDASARKAN ID ===");
if (hasilById) {
  console.log(`Nama     : ${hasilById.nama}`);
  console.log(`Nomor HP : ${hasilById.nomorHp}`);
  console.log(`Kategori : ${hasilById.kategori}`);
} else {
  console.log(`Kontak dengan ID ${idDicari} tidak ditemukan.`);
}

// === PENCARIAN 2: Berdasarkan Potongan Nama ===
const kataKunci = "budi";
const hasilByNama = bukuTelepon.find((kontak) => {
  return kontak.nama.toLowerCase().includes(kataKunci.toLowerCase());
});

console.log("\n=== CARI BERDASARKAN NAMA ===");
if (hasilByNama) {
  console.log(`Ketemu (yang pertama): ${hasilByNama.nama} - ${hasilByNama.nomorHp}`);
} else {
  console.log(`Kontak dengan nama "${kataKunci}" tidak ditemukan.`);
}

// === PENCARIAN 3: Data Tidak Ada ===
const kataTidakAda = "zaki";
const hasilKosong = bukuTelepon.find((kontak) => {
  return kontak.nama.toLowerCase().includes(kataTidakAda.toLowerCase());
});

console.log("\n=== CARI YANG TIDAK ADA ===");
if (hasilKosong) {
  console.log(`Ketemu: ${hasilKosong.nama}`);
} else {
  console.log(`Kontak dengan nama "${kataTidakAda}" tidak ditemukan.`);
}
```

Output di console:
```text
=== CARI BERDASARKAN ID ===
Nama     : Admin Prodi
Nomor HP : 0815-7000-8000
Kategori : Kampus

=== CARI BERDASARKAN NAMA ===
Ketemu (yang pertama): Budi Santoso - 0813-5000-6000

=== CARI YANG TIDAK ADA ===
Kontak dengan nama "zaki" tidak ditemukan.
```

Perhatikan Pencarian 2: di buku telepon ada dua orang bernama Budi (`Budi Santoso` dan `Budi Hartono`), tapi `find` hanya mengembalikan **`Budi Santoso`** karena ia yang **pertama kali ketemu**. (Kalau kamu mau menampilkan *semua* Budi sekaligus, barulah pakai `filter`!)

---

## 5. Kesalahan Umum yang Sering Dialami Pemula

### Kesalahan 1: Langsung Akses Properti Tanpa Mengecek `undefined`

**Bagian ini memang sering bikin bingung.** Pemula sering langsung menulis `hasil.nama` padahal datanya belum tentu ketemu.

**Kode yang salah:**
```js
const kontak = [
  { id: 1, nama: "Andi" },
  { id: 2, nama: "Bella" }
];

const ketemu = kontak.find((k) => k.id === 99);
console.log(ketemu.nama);
```

**Hasil error:**
```text
TypeError: Cannot read properties of undefined (reading 'nama')
```

**Penyebab:**
Karena `id === 99` tidak ada, `ketemu` bernilai `undefined`. Saat kamu memaksa membaca `undefined.nama`, JavaScript langsung crash!

**Versi yang benar:**
Selalu cek dulu dengan `if (ketemu)` sebelum mengakses propertinya.
```js
const kontak = [
  { id: 1, nama: "Andi" },
  { id: 2, nama: "Bella" }
];

const ketemu = kontak.find((k) => k.id === 99);

if (ketemu) {
  console.log(ketemu.nama);
} else {
  console.log("Kontak tidak ditemukan.");
}
```
*(Catatan: Nanti di Materi 8, kita juga akan belajar cara lebih singkatnya pakai `ketemu?.nama`!)*

---

### Kesalahan 2: Salah Tipe Data Saat Mencari ID (`"2"` vs `2`)

**Kode yang salah:**
```js
const kontak = [
  { id: 1, nama: "Andi" },
  { id: 2, nama: "Bella" }
];

// Misalnya ID datang dari URL atau input teks (berupa string!)
const idDariUrl = "2";
const ketemu = kontak.find((k) => k.id === idDariUrl);

console.log(ketemu);
```

**Hasil yang keliru:**
```text
undefined
```

**Penyebab:**
Di data, `id` bertipe **number** (`2`), sedangkan `idDariUrl` bertipe **string** (`"2"`). Operator `===` mengecek nilai sekaligus tipe datanya (ingat Materi 1!), sehingga `2 === "2"` bernilai `false`.

**Versi yang benar:**
Ubah dulu `idDariUrl` menjadi angka dengan `Number(idDariUrl)`.
```js
const kontak = [
  { id: 1, nama: "Andi" },
  { id: 2, nama: "Bella" }
];

const idDariUrl = "2";
const ketemu = kontak.find((k) => k.id === Number(idDariUrl));

console.log(ketemu);
// Output: { id: 2, nama: 'Bella' }
```

---

### Kesalahan 3: Pakai `filter` Padahal Butuh 1 Object Langsung

**Kode yang salah:**
```js
const kontak = [
  { id: 1, nama: "Andi", hp: "0812" },
  { id: 2, nama: "Bella", hp: "0813" }
];

const hasil = kontak.filter((k) => k.id === 2);
console.log(hasil.nama);
```

**Hasil yang keliru:**
```text
undefined
```

**Penyebab:**
`filter` mengembalikan **array** `[ { id: 2, nama: "Bella", hp: "0813" } ]`, bukan object langsung. Array tidak punya properti `.nama`!

**Versi yang benar:**
Gunakan `find` kalau memang cuma mau mengambil satu item.
```js
const kontak = [
  { id: 1, nama: "Andi", hp: "0812" },
  { id: 2, nama: "Bella", hp: "0813" }
];

const hasil = kontak.find((k) => k.id === 2);
console.log(hasil.nama); // Output: Bella
```

---

### Kesalahan 4: Mengira `find` Mengembalikan Semua Data yang Cocok

**Kode yang salah (salah ekspektasi):**
```js
const kontak = [
  { nama: "Andi", kategori: "Teman" },
  { nama: "Bella", kategori: "Teman" },
  { nama: "Pak Hendra", kategori: "Dosen" }
];

// Ingin mengambil semua teman, tapi malah pakai find
const semuaTeman = kontak.find((k) => k.kategori === "Teman");
console.log(semuaTeman);
```

**Hasil yang keliru:**
```text
{ nama: 'Andi', kategori: 'Teman' }
```

**Penyebab:**
`find` berhenti di kecocokan pertama (`Andi`), sehingga `Bella` tidak ikut terambil.

**Versi yang benar:**
Ingat aturan praktisnya:
- Butuh **1 item saja** -> pakai **`find`**.
- Butuh **banyak item / daftar** -> pakai **`filter`**.

---

## 6. Hubungan dengan React dan API

Di React, `find` sangat sering dipakai pada **halaman detail**—misalnya saat pengguna mengklik satu kontak di daftar, lalu React perlu menampilkan detail lengkap kontak tersebut berdasarkan `id` yang dipilih.

```jsx
function DetailKontak({ idDipilih }) {
  // Anggap daftar kontak ini berasal dari API
  const daftarKontak = [
    { id: 101, nama: "Pak Hendra", nomorHp: "0811-1000-2000", kategori: "Dosen" },
    { id: 102, nama: "Bella Sari", nomorHp: "0812-3000-4000", kategori: "Teman" },
    { id: 103, nama: "Admin Prodi", nomorHp: "0815-7000-8000", kategori: "Kampus" }
  ];

  // Cari SATU kontak sesuai ID yang diklik pengguna
  const kontak = daftarKontak.find((item) => item.id === Number(idDipilih));

  // Pengaman: kalau tidak ketemu, tampilkan pesan ramah (jangan sampai crash!)
  if (!kontak) {
    return <p className="text-red-500">Kontak tidak ditemukan.</p>;
  }

  return (
    <div className="p-4 border rounded">
      <h2>{kontak.nama}</h2>
      <p>{`Nomor HP: ${kontak.nomorHp}`}</p>
      <p>{`Kategori: ${kontak.kategori}`}</p>
    </div>
  );
}
```

Lihat polanya:
1. Cari satu data dengan `.find(...)` (plus `Number(...)` untuk jaga-jaga kalau `idDipilih` datang dari URL sebagai string).
2. Cek `if (!kontak)` untuk mencegah error jika data tidak ditemukan.
3. Render detail propertinya langsung (`kontak.nama`, `kontak.nomorHp`).

---

## 7. Latihan Bertingkat

Untuk latihan ini, kita pakai kasus baru: **Sistem Parkir Kampus** (mencari data kendaraan yang sedang terparkir berdasarkan nomor karcis atau plat nomor).

Coba kerjakan sendiri dulu di console browser atau Node.js sebelum membuka petunjuk dan kunci jawaban di bawah!

### Level 1 (Mudah — Meniru Contoh)
Diberikan daftar nomor karcis kendaraan yang sedang parkir:
```js
const daftarKarcis = [105, 208, 312, 415, 520];
```
Gunakan `find` untuk mencari **nomor karcis pertama** yang lebih besar dari `300`. Simpan ke variabel `karcisKetemu`, lalu cetak ke console.

Output yang diharapkan:
```text
312
```

<details>
<summary>Klik untuk melihat petunjuk Level 1</summary>

Gunakan bentuk satu baris: `const karcisKetemu = daftarKarcis.find((nomor) => ...);`.

</details>

---

### Level 2 (Sedang — Mengubah dan Menggabungkan)
Diberikan data kendaraan yang sedang terparkir di kampus:
```js
const dataParkir = [
  { karcis: 11, plat: "B 1234 ABC", jenis: "Motor", pemilik: "Raka" },
  { karcis: 12, plat: "D 5678 XYZ", jenis: "Mobil", pemilik: "Dina" },
  { karcis: 13, plat: "B 9999 DEF", jenis: "Motor", pemilik: "Eko" }
];
```
1. Cari kendaraan dengan nomor `karcis === 12` menggunakan `find`.
2. Jika ditemukan, cetak menggunakan template literal:
   `"Kendaraan milik Dina (Mobil) dengan plat D 5678 XYZ ditemukan."`
3. Jika tidak ditemukan, cetak `"Data parkir tidak ditemukan."`

<details>
<summary>Klik untuk melihat petunjuk Level 2</summary>

Gunakan `const kendaraan = dataParkir.find((item) => item.karcis === 12);` lalu cek dengan `if (kendaraan) { ... } else { ... }`.

</details>

---

### Level 3 (Menantang — Memecahkan Masalah Sendiri)
Masih menggunakan `dataParkir` dari Level 2 di atas:
1. Seorang petugas ingin mencari kendaraan berdasarkan input plat nomor: `const cariPlat = "b 9999 def";` (perhatikan: huruf kecil semua!).
2. Gunakan `find` untuk mencari kendaraan yang plat nomornya cocok **tanpa peduli huruf besar/kecil**.
3. Lakukan juga pencarian kedua untuk `const karcisDariInput = "11";` (perhatikan: berupa string!) agar tetap bisa menemukan data milik `"Raka"`.
4. Cetak hasil kedua pencarian dengan aman menggunakan `if/else` dan template literal.

<details>
<summary>Klik untuk melihat petunjuk Level 3</summary>

- Untuk plat nomor: bandingkan `item.plat.toLowerCase() === cariPlat.toLowerCase()`.
- Untuk karcis string `"11"`: ubah dulu pakai `Number(karcisDariInput)` saat dibandingkan dengan `item.karcis`.

</details>

---

## 8. Cek Pemahaman

Jawablah 5 pertanyaan berikut tanpa menjalankan kodenya terlebih dahulu:

1. **Apa yang akan tercetak? Kenapa?**
   ```js
   const angka = [5, 10, 15, 20];
   const hasil = angka.find((n) => n > 100);
   console.log(hasil);
   ```

2. **Apa yang akan tercetak? Kenapa angka `20` tidak ikut muncul?**
   ```js
   const angka = [5, 10, 15, 20];
   const hasil = angka.find((n) => n >= 15);
   console.log(hasil);
   ```

3. **Apa yang terjadi kalau kode ini dijalankan?**
   ```js
   const user = [
     { id: 1, nama: "Ayu" },
     { id: 2, nama: "Bima" }
   ];
   const ketemu = user.find((u) => u.id === 5);
   console.log(ketemu.nama);
   ```

4. **Mengapa kode di bawah ini mencetak `undefined`, padahal ID `2` ada di dalam array?**
   ```js
   const user = [
     { id: 1, nama: "Ayu" },
     { id: 2, nama: "Bima" }
   ];
   const ketemu = user.find((u) => u.id === "2");
   console.log(ketemu);
   ```

5. **Jelaskan dengan kata-katamu sendiri:**
   Kapan kamu harus memilih `find` dan kapan harus memilih `filter`? Sebutkan juga perbedaan hasil keduanya saat data tidak ditemukan!

---

## 9. Ringkasan Cepat (Cheat Sheet)

1. **`find`** mencari dan mengembalikan **SATU item pertama** yang memenuhi syarat, lalu langsung berhenti.
2. Hasil `find` adalah **itemnya langsung** (bukan dibungkus array `[...]`).
3. Jika tidak ada item yang cocok, `find` mengembalikan **`undefined`** (bukan `[]`).
4. **Selalu cek `if (hasil)`** sebelum mengakses properti (`hasil.nama`) agar tidak kena error `Cannot read properties of undefined`.
5. Hati-hati perbedaan tipe data saat mencari ID: ubah string ke angka dengan `Number(id)` jika ID di data berupa number.
6. Aturan cepat: butuh **1 data unik** (misalnya by ID) -> pakai **`find`**; butuh **banyak data** -> pakai **`filter`**.
7. Di React, `find` paling sering dipakai untuk menampilkan **halaman detail** satu item berdasarkan ID.

---

## Kunci Jawaban & Penjelasan Latihan

> Pastikan kamu sudah mencoba mengerjakan sendiri sebelum melihat bagian ini ya!

### Kunci Jawaban Level 1
```js
const daftarKarcis = [105, 208, 312, 415, 520];

const karcisKetemu = daftarKarcis.find((nomor) => nomor > 300);

console.log(karcisKetemu);
// Output: 312
```
**Penjelasan:** `find` mengecek `105` (`false`), `208` (`false`), lalu `312` (`true`). Begitu `312` cocok, `find` langsung berhenti dan mengembalikan `312`.

---

### Kunci Jawaban Level 2
```js
const dataParkir = [
  { karcis: 11, plat: "B 1234 ABC", jenis: "Motor", pemilik: "Raka" },
  { karcis: 12, plat: "D 5678 XYZ", jenis: "Mobil", pemilik: "Dina" },
  { karcis: 13, plat: "B 9999 DEF", jenis: "Motor", pemilik: "Eko" }
];

const kendaraan = dataParkir.find((item) => item.karcis === 12);

if (kendaraan) {
  console.log(`Kendaraan milik ${kendaraan.pemilik} (${kendaraan.jenis}) dengan plat ${kendaraan.plat} ditemukan.`);
} else {
  console.log("Data parkir tidak ditemukan.");
}
// Output: Kendaraan milik Dina (Mobil) dengan plat D 5678 XYZ ditemukan.
```
**Penjelasan:** `find` langsung mengembalikan 1 object milik Dina, sehingga kita bisa langsung menulis `kendaraan.pemilik`, `kendaraan.jenis`, dan `kendaraan.plat`.

---

### Kunci Jawaban Level 3
```js
const dataParkir = [
  { karcis: 11, plat: "B 1234 ABC", jenis: "Motor", pemilik: "Raka" },
  { karcis: 12, plat: "D 5678 XYZ", jenis: "Mobil", pemilik: "Dina" },
  { karcis: 13, plat: "B 9999 DEF", jenis: "Motor", pemilik: "Eko" }
];

// 1. Cari berdasarkan plat nomor (abaikan huruf besar/kecil)
const cariPlat = "b 9999 def";
const hasilPlat = dataParkir.find(
  (item) => item.plat.toLowerCase() === cariPlat.toLowerCase()
);

if (hasilPlat) {
  console.log(`Plat cocok: ${hasilPlat.plat} milik ${hasilPlat.pemilik}`);
} else {
  console.log("Plat nomor tidak ditemukan.");
}

// 2. Cari berdasarkan karcis yang berupa string
const karcisDariInput = "11";
const hasilKarcis = dataParkir.find(
  (item) => item.karcis === Number(karcisDariInput)
);

if (hasilKarcis) {
  console.log(`Karcis ${hasilKarcis.karcis} milik ${hasilKarcis.pemilik} (${hasilKarcis.jenis})`);
} else {
  console.log("Nomor karcis tidak ditemukan.");
}
```
**Output di console:**
```text
Plat cocok: B 9999 DEF milik Eko
Karcis 11 milik Raka (Motor)
```
**Penjelasan:** `.toLowerCase()` membuat pencarian plat tetap cocok meski huruf kecil semua, sedangkan `Number(karcisDariInput)` mengubah `"11"` menjadi angka `11` agar cocok saat dibandingkan dengan `===`.

---

### Kunci Jawaban Cek Pemahaman (Nomor 1–4)
1. **`undefined`** — karena tidak ada angka yang lebih besar dari `100`, dan `find` mengembalikan `undefined` saat tidak menemukan kecocokan.
2. **`15`** — karena `find` hanya mengambil **item pertama** yang memenuhi syarat (`15 >= 15` sudah `true`), lalu langsung berhenti tanpa mengecek `20`.
3. **Error (`TypeError: Cannot read properties of undefined (reading 'nama')`)** — karena `ketemu` bernilai `undefined` dan kita langsung mengakses `.nama` tanpa mengecek `if (ketemu)`.
4. Karena tipe datanya berbeda: di array `u.id` adalah **number** (`2`), sedangkan `"2"` adalah **string**. Operator `===` menilai `2 === "2"` sebagai `false`.
