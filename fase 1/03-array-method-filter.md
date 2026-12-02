# Materi 3: Array Method `filter`

> **Studi Kasus Utama:** Mencari film dari katalog streaming berdasarkan genre dan rating.

---

## 1. Gambaran Besar

Di Materi 2, kita sudah belajar `map` untuk mengubah semua isi daftar menjadi bentuk baru—masuk 5 item, keluar tetap 5 item. Masalahnya, di aplikasi nyata, pengguna jarang ingin melihat **semua** data sekaligus; mereka ingin menyaringnya, misalnya hanya melihat produk di bawah Rp50.000, tugas yang belum selesai, atau film bergenre Action dengan rating tinggi.

`filter` menyelesaikan masalah ini dengan menyaring sebuah daftar dan hanya mengambil item yang memenuhi syarat tertentu. Kalau kamu tidak paham `filter`, kamu tidak akan bisa membuat fitur pencarian, tombol filter kategori, atau fitur hapus item di React saat mengolah data dari API.

---

## 2. Analogi Dunia Nyata

Bayangkan seorang **penjaga pintu masuk ruang VIP di sebuah festival film**.

- Di depan pintu, ada **antrean penonton** (ini adalah **array asli**).
- Penjaga pintu memegang **daftar syarat masuk**, misalnya: *"Rating tiket minimal 8 DAN membawa kartu anggota"*.
- Penonton maju **satu per satu**. Penjaga pintu mengecek syaratnya:
  - Kalau memenuhi syarat (jawabannya `true`), penonton dipersilakan masuk ke **ruangan baru** (ini adalah **array hasil `filter`**).
  - Kalau tidak memenuhi syarat (jawabannya `false`), penonton tidak masuk ruangan.
- Setelah antrean selesai dicek, isi ruangan baru bisa **lebih sedikit**, **sama banyak**, atau bahkan **kosong melompong** jika tidak ada satu pun yang memenuhi syarat. Data antrean aslinya sendiri tidak rusak.

Kita akan terus memakai analogi penjaga pintu dan syarat masuk ini sepanjang materi.

---

## 3. Konsep Inti, Langkah demi Langkah

Sebelum menulis kode `filter`, mari kenali dulu 3 istilah teknis yang akan sering kita pakai:

- **Kondisi (Syarat):** Sebuah pertanyaan di kode yang jawabannya pasti **Boolean** (`true` atau `false`, ingat Materi 1!). Contoh: `rating >= 8`.
- **Operator Perbandingan:** Simbol untuk membandingkan dua nilai:
  - `===` : sama persis (contoh: `genre === "Action"`)
  - `!==` : tidak sama dengan (contoh: `genre !== "Horor"`)
  - `>=` : lebih besar atau sama dengan
  - `<=` : lebih kecil atau sama dengan
  - `>` / `<` : lebih besar / lebih kecil
- **Operator Logika:** Simbol untuk menggabungkan beberapa syarat:
  - `&&` (dibaca **DAN**): **semua** syarat harus `true`.
  - `||` (dibaca **ATAU**): **cukup salah satu** syarat yang `true`.

---

### Langkah A: `filter` Paling Sederhana (Menyaring Angka)

Misalnya kita punya daftar rating beberapa film, dan kita hanya ingin mengambil rating yang `>= 8.0`.

```js
const daftarRating = [7.2, 8.5, 6.4, 9.0, 8.0, 5.5];

const ratingTinggi = daftarRating.filter((rating) => rating >= 8.0);

console.log("Semua rating:", daftarRating);
console.log("Rating tinggi:", ratingTinggi);
```

Penjelasan baris per baris:
- Baris 1: Array asli berisi 6 angka rating (pakai `const` seperti di Materi 1).
- Baris 3: Kita memanggil `.filter(...)` pada `daftarRating`.
  - `(rating)` adalah satu item yang sedang dicek oleh penjaga pintu.
  - `=> rating >= 8.0` adalah syarat masuknya. Jika hasilnya `true`, angka itu lolos ke `ratingTinggi`. Jika `false`, angka itu tidak diambil.
- Baris 5–6: Mencetak daftar asli dan hasil saringan untuk membuktikan array asli **tidak berubah**.

Output di console:
```text
Semua rating: [ 7.2, 8.5, 6.4, 9, 8, 5.5 ]
Rating tinggi: [ 8.5, 9, 8 ]
```

---

### Langkah B: `filter` pada Array Berisi Object (1 Syarat)

Sekarang kita pakai daftar film berbentuk **object** (paket data `{ ... }`, seperti di Materi 2). Kita ingin mencari semua film yang bergenre `"Action"`.

```js
const daftarFilm = [
  { judul: "Pengejaran Malam", genre: "Action", rating: 8.2 },
  { judul: "Cinta di Kampus", genre: "Romantis", rating: 7.5 },
  { judul: "Misi Rahasia", genre: "Action", rating: 7.8 },
  { judul: "Tertawa Bersama", genre: "Komedi", rating: 8.4 }
];

const filmAction = daftarFilm.filter((film) => film.genre === "Action");

console.log(filmAction);
```

Penjelasan baris per baris:
- Baris 1–6: Array berisi 4 object film. Masing-masing punya `judul`, `genre`, dan `rating`.
- Baris 8: Penjaga pintu memeriksa setiap `film`. Syaratnya: apakah `film.genre === "Action"`?
  - Film 1: `"Action" === "Action"` -> `true` (lolos).
  - Film 2: `"Romantis" === "Action"` -> `false` (tidak lolos).
  - Film 3: `"Action" === "Action"` -> `true` (lolos).
  - Film 4: `"Komedi" === "Action"` -> `false` (tidak lolos).
- Baris 10: Mencetak array baru yang hanya berisi film bergenre Action.

Output di console:
```text
[
  { judul: 'Pengejaran Malam', genre: 'Action', rating: 8.2 },
  { judul: 'Misi Rahasia', genre: 'Action', rating: 7.8 }
]
```

---

### Langkah C: `filter` dengan Gabungan Beberapa Syarat (`&&` dan `||`)

Bagaimana kalau pengguna mau mencari film bergenre `"Action"` **DAN** ratingnya minimal `8.0`? Kita pakai `&&`.

```js
const daftarFilm = [
  { judul: "Pengejaran Malam", genre: "Action", rating: 8.2 },
  { judul: "Cinta di Kampus", genre: "Romantis", rating: 7.5 },
  { judul: "Misi Rahasia", genre: "Action", rating: 7.8 },
  { judul: "Tertawa Bersama", genre: "Komedi", rating: 8.4 }
];

// Syarat DAN (&&): keduanya wajib terpenuhi
const actionTerbaik = daftarFilm.filter((film) => {
  return film.genre === "Action" && film.rating >= 8.0;
});

// Syarat ATAU (||): cukup salah satu terpenuhi
const santai = daftarFilm.filter((film) => {
  return film.genre === "Komedi" || film.genre === "Romantis";
});

console.log("Action Terbaik:", actionTerbaik);
console.log("Film Santai:", santai);
```

Penjelasan baris per baris:
- Baris 9–11: Memakai `{ ... }` sehingga wajib ada `return` (sama seperti `map` di Materi 2). Hanya `"Pengejaran Malam"` yang lolos karena genrenya `"Action"` **dan** ratingnya `8.2` (`>= 8.0`). `"Misi Rahasia"` gugur karena ratingnya `7.8`.
- Baris 14–16: Memakai `||` (ATAU). Film yang bergenre `"Komedi"` **atau** `"Romantis"` sama-sama lolos.
- Baris 18–19: Mencetak kedua hasil saringan.

Output di console:
```text
Action Terbaik: [ { judul: 'Pengejaran Malam', genre: 'Action', rating: 8.2 } ]
Film Santai: [
  { judul: 'Cinta di Kampus', genre: 'Romantis', rating: 7.5 },
  { judul: 'Tertawa Bersama', genre: 'Komedi', rating: 8.4 }
]
```

---

### Langkah D: Kalau Tidak Ada yang Cocok, Apa Hasilnya?

Jika tidak ada satu pun item yang memenuhi syarat, `filter` **tidak akan error**. Ia tetap mengembalikan **array kosong `[]`**.

```js
const daftarFilm = [
  { judul: "Pengejaran Malam", genre: "Action", rating: 8.2 },
  { judul: "Tertawa Bersama", genre: "Komedi", rating: 8.4 }
];

const filmHoror = daftarFilm.filter((film) => film.genre === "Horor");

console.log(filmHoror);
console.log("Jumlah ditemukan:", filmHoror.length);
```

Output di console:
```text
[]
Jumlah ditemukan: 0
```

Ini sangat berguna di React nanti: kita bisa mengecek `if (filmHoror.length === 0)` untuk menampilkan tulisan *"Film tidak ditemukan"* di layar.

---

### Langkah E: Menggabungkan `filter` lalu `map` (Method Chaining)

**Method chaining** artinya menyambung dua method secara berurutan seperti rantai. Karena hasil `filter` adalah array baru, kita bisa langsung menyambungnya dengan `.map(...)` (Materi 2)!

Alurnya: **Saring dulu pakai `filter` -> Ubah bentuknya pakai `map`**.

```js
const daftarFilm = [
  { judul: "Pengejaran Malam", genre: "Action", rating: 8.2 },
  { judul: "Misi Rahasia", genre: "Action", rating: 7.8 },
  { judul: "Tertawa Bersama", genre: "Komedi", rating: 8.4 }
];

const judulRatingTinggi = daftarFilm
  .filter((film) => film.rating >= 8.0)
  .map((film) => `${film.judul} (Rating ${film.rating})`);

console.log(judulRatingTinggi);
```

Penjelasan baris per baris:
- Baris 8: Pertama, `filter` menyaring film dengan rating `>= 8.0` (tersisa 2 film).
- Baris 9: Kedua, hasil 2 film tadi langsung masuk ke `map` untuk diubah menjadi kalimat rapi pakai template literal (Materi 1).
- Baris 11: Mencetak hasil akhirnya.

Output di console:
```text
[ 'Pengejaran Malam (Rating 8.2)', 'Tertawa Bersama (Rating 8.4)' ]
```

---

## 4. Studi Kasus Utama: Mencari Film di Katalog Streaming

**Situasi:**
Kamu sedang membantu membuat logika pencarian untuk aplikasi streaming film lokal bernama **"NontonYuk"**. Katalog aplikasi memiliki 6 film dengan genre, rating, dan tahun rilis yang berbeda. Pengguna ingin mencari film berdasarkan genre pilihan dan batas rating minimal, lalu melihat hasilnya dalam format daftar rekomendasi yang rapi.

---

### Tahap 1: Versi Paling Dasar

Kita mulai dengan menyaring semua film yang ratingnya `>= 8.0`.

```js
const katalogFilm = [
  { id: 1, judul: "Langit Jakarta", genre: "Drama", rating: 8.1, tahun: 2022 },
  { id: 2, judul: "Orbit Terakhir", genre: "Sci-Fi", rating: 8.7, tahun: 2023 },
  { id: 3, judul: "Tawa Kosan", genre: "Komedi", rating: 7.4, tahun: 2021 },
  { id: 4, judul: "Kode Galaksi", genre: "Sci-Fi", rating: 7.6, tahun: 2020 },
  { id: 5, judul: "Bintang Utara", genre: "Sci-Fi", rating: 8.4, tahun: 2024 },
  { id: 6, judul: "Jejak Petualang", genre: "Action", rating: 8.0, tahun: 2023 }
];

const filmPopuler = katalogFilm.filter((film) => film.rating >= 8.0);

console.log("Jumlah film populer:", filmPopuler.length);
console.log(filmPopuler);
```

Output di console:
```text
Jumlah film populer: 4
[
  { id: 1, judul: 'Langit Jakarta', genre: 'Drama', rating: 8.1, tahun: 2022 },
  { id: 2, judul: 'Orbit Terakhir', genre: 'Sci-Fi', rating: 8.7, tahun: 2023 },
  { id: 5, judul: 'Bintang Utara', genre: 'Sci-Fi', rating: 8.4, tahun: 2024 },
  { id: 6, judul: 'Jejak Petualang', genre: 'Action', rating: 8, tahun: 2023 }
]
```

---

### Tahap 2: Versi Lebih Rapi dan Lengkap (Siap Jalan)

Sekarang kita buat lebih realistis: pilihan genre dan batas rating disimpan dalam variabel tersendiri (seperti pilihan pengguna dari dropdown di UI), lalu kita saring filmnya dan format tampilannya dengan `map` + template literal.

Kamu bisa langsung menjalankan kode ini di browser console atau Node.js:

```js
// 1. Katalog film (seperti data dari REST API)
const katalogFilm = [
  { id: 1, judul: "Langit Jakarta", genre: "Drama", rating: 8.1, tahun: 2022 },
  { id: 2, judul: "Orbit Terakhir", genre: "Sci-Fi", rating: 8.7, tahun: 2023 },
  { id: 3, judul: "Tawa Kosan", genre: "Komedi", rating: 7.4, tahun: 2021 },
  { id: 4, judul: "Kode Galaksi", genre: "Sci-Fi", rating: 7.6, tahun: 2020 },
  { id: 5, judul: "Bintang Utara", genre: "Sci-Fi", rating: 8.4, tahun: 2024 },
  { id: 6, judul: "Jejak Petualang", genre: "Action", rating: 8.0, tahun: 2023 }
];

// 2. Pilihan filter dari pengguna
const genreDicari = "sci-fi"; // Sengaja huruf kecil untuk latihan antisipasi input user!
const ratingMinimal = 8.0;

// 3. Proses penyaringan dengan filter
const hasilFilter = katalogFilm.filter((film) => {
  // Ubah kedua teks jadi huruf kecil agar tidak gagal karena beda huruf besar/kecil
  const cocokGenre = film.genre.toLowerCase() === genreDicari.toLowerCase();
  const cocokRating = film.rating >= ratingMinimal;

  return cocokGenre && cocokRating;
});

// 4. Ubah hasil saringan menjadi daftar teks siap tampil menggunakan map
const daftarRekomendasi = hasilFilter.map((film) => {
  return `🎬 ${film.judul} (${film.tahun}) - Genre: ${film.genre} | Rating: ${film.rating}`;
});

// 5. Tampilkan hasil di console
console.log(`=== HASIL PENCARIAN: Genre "${genreDicari}", Rating >= ${ratingMinimal} ===`);
console.log(`Ditemukan ${hasilFilter.length} film:`);
console.log(daftarRekomendasi);
```

Output di console:
```text
=== HASIL PENCARIAN: Genre "sci-fi", Rating >= 8 ===
Ditemukan 2 film:
[
  '🎬 Orbit Terakhir (2023) - Genre: Sci-Fi | Rating: 8.7',
  '🎬 Bintang Utara (2024) - Genre: Sci-Fi | Rating: 8.4'
]
```

Perhatikan betapa bersihnya alur ini:
- Variabel `cocokGenre` dan `cocokRating` membuat syaratnya gampang dibaca seperti kalimat biasa.
- `.toLowerCase()` melindungi kita dari masalah huruf besar/kecil (`"Sci-Fi"` vs `"sci-fi"`).
- `filter` menyaring datanya, lalu `map` merapikan tampilannya.

---

## 5. Kesalahan Umum yang Sering Dialami Pemula

### Kesalahan 1: Pakai `=` (Satu Sama Dengan) Bukannya `===` (Tiga Sama Dengan)

**Bagian ini memang sering bikin bingung.**
- `=` artinya **mengisi / mengubah nilai** (seperti `let x = 5`).
- `===` artinya **membandingkan apakah sama** (hasilnya `true` atau `false`).

**Kode yang salah:**
```js
const film = [
  { judul: "A", genre: "Action" },
  { judul: "B", genre: "Komedi" }
];

const hasil = film.filter((item) => item.genre = "Action");
console.log(hasil);
```

**Hasil yang keliru:**
```text
[ { judul: 'A', genre: 'Action' }, { judul: 'B', genre: 'Action' } ]
```

**Penyebab:**
`item.genre = "Action"` malah **mengubah semua genre film menjadi `"Action"`**, bukan membandingkannya!

**Versi yang benar:**
```js
const film = [
  { judul: "A", genre: "Action" },
  { judul: "B", genre: "Komedi" }
];

const hasil = film.filter((item) => item.genre === "Action");
console.log(hasil);
// Output: [ { judul: 'A', genre: 'Action' } ]
```

---

### Kesalahan 2: Salah Pilih `map` Padahal Maksudnya `filter`

**Kode yang salah:**
```js
const angka = [5, 12, 8, 20];
const besar = angka.map((n) => n >= 10);

console.log(besar);
```

**Hasil yang keliru:**
```text
[ false, true, false, true ]
```

**Penyebab:**
`map` mengubah setiap item menjadi hasil dari `n >= 10` (yaitu `true`/`false`). Kalau kamu mau **mengambil angka-angkanya** yang memenuhi syarat, pakailah `filter`.

**Versi yang benar:**
```js
const angka = [5, 12, 8, 20];
const besar = angka.filter((n) => n >= 10);

console.log(besar); // Output: [ 12, 20 ]
```

---

### Kesalahan 3: Lupa `return` Saat Memakai Kurung Kurawal `{ ... }`

**Kode yang salah:**
```js
const rating = [6, 8, 9, 5];

const bagus = rating.filter((r) => {
  r >= 8;
});

console.log(bagus);
```

**Hasil yang keliru:**
```text
[]
```

**Penyebab:**
Karena tidak ada `return`, penjaga pintu menerima `undefined` untuk setiap item. Di JavaScript, `undefined` dianggap tidak memenuhi syarat (`false`), sehingga tidak ada satu pun item yang lolos.

**Versi yang benar:**
```js
const rating = [6, 8, 9, 5];

const bagus = rating.filter((r) => {
  return r >= 8;
});

console.log(bagus); // Output: [ 8, 9 ]
```

---

### Kesalahan 4: Tidak Sadar Perbandingan Teks Itu Sensitif Huruf Besar/Kecil

**Kode yang salah:**
```js
const katalog = [
  { judul: "Orbit Terakhir", genre: "Sci-Fi" }
];

const hasil = katalog.filter((f) => f.genre === "sci-fi");
console.log(hasil);
```

**Hasil yang keliru:**
```text
[]
```

**Penyebab:**
Bagi JavaScript, `"Sci-Fi"` dan `"sci-fi"` itu **berbeda** karena huruf `S` dan `F` besar vs kecil.

**Versi yang benar:**
Samakan dulu keduanya dengan `.toLowerCase()`:
```js
const katalog = [
  { judul: "Orbit Terakhir", genre: "Sci-Fi" }
];

const hasil = katalog.filter((f) => f.genre.toLowerCase() === "sci-fi");
console.log(hasil);
// Output: [ { judul: 'Orbit Terakhir', genre: 'Sci-Fi' } ]
```

---

## 6. Hubungan dengan React dan API

Di React, pola `.filter(...).map(...)` dipakai hampir di setiap halaman yang punya tombol filter kategori atau kotak pencarian. Contohnya:

```jsx
function DaftarFilm() {
  // Anggap data ini diambil dari API
  const katalogFilm = [
    { id: 1, judul: "Orbit Terakhir", genre: "Sci-Fi", rating: 8.7 },
    { id: 2, judul: "Tawa Kosan", genre: "Komedi", rating: 7.4 },
    { id: 3, judul: "Bintang Utara", genre: "Sci-Fi", rating: 8.4 }
  ];

  // Anggap pengguna baru saja memilih filter "Sci-Fi"
  const genreAktif = "Sci-Fi";

  // 1. Saring datanya dulu dengan filter
  const filmTampil = katalogFilm.filter((film) => film.genre === genreAktif);

  return (
    <div className="space-y-3">
      <h2>Menampilkan Genre: {genreAktif}</h2>

      {/* 2. Tampilkan hasil saringan ke layar dengan map */}
      {filmTampil.map((film) => (
        <div key={film.id} className="p-4 border rounded">
          <h3>{film.judul}</h3>
          <p>{`Rating: ${film.rating}`}</p>
        </div>
      ))}
    </div>
  );
}
```

Lihat cara kerjanya:
- Data asli `katalogFilm` dari API **tetap utuh** (tidak dihapus).
- `filter` hanya mengambil bagian yang sesuai pilihan pengguna (`filmTampil`).
- `map` menampilkan `filmTampil` menjadi kartu-kartu di layar.

---

## 7. Latihan Bertingkat

Untuk latihan ini, kita pakai kasus baru: **Aplikasi Pencari Kos-Kosan di Sekitar Kampus**.

Coba kerjakan sendiri dulu di console browser atau Node.js sebelum membuka petunjuk dan kunci jawaban di bawah!

### Level 1 (Mudah — Meniru Contoh)
Kamu sedang mencari kos dengan budget maksimal Rp900.000 per bulan.
Diberikan daftar harga kos:
```js
const hargaKos = [750000, 1200000, 850000, 1500000, 600000, 900000];
```
Gunakan `filter` untuk membuat array baru bernama `kosTerjangkau` yang berisi harga `<= 900000`, lalu cetak ke console.

Output yang diharapkan:
```text
[ 750000, 850000, 600000, 900000 ]
```

<details>
<summary>Klik untuk melihat petunjuk Level 1</summary>

Gunakan bentuk satu baris: `const kosTerjangkau = hargaKos.filter((harga) => ...);`.

</details>

---

### Level 2 (Sedang — Mengubah dan Menggabungkan)
Diberikan daftar kos di sekitar kampus:
```js
const daftarKos = [
  { nama: "Kos Melati", harga: 850000, punyaAC: true, tersedia: true },
  { nama: "Kos Mawar", harga: 700000, punyaAC: false, tersedia: true },
  { nama: "Kos Anggrek", harga: 1300000, punyaAC: true, tersedia: false },
  { nama: "Kos Flamboyan", harga: 950000, punyaAC: true, tersedia: true }
];
```
Gunakan `filter` untuk mencari kos yang **masih tersedia (`tersedia === true`) DAN punya AC (`punyaAC === true`)**. Simpan ke variabel `kosPilihan`, lalu cetak ke console.

<details>
<summary>Klik untuk melihat petunjuk Level 2</summary>

Gabungkan dua syarat menggunakan `&&`: `kos.tersedia === true && kos.punyaAC === true` (atau lebih singkat lagi: `kos.tersedia && kos.punyaAC` karena keduanya sudah boolean!).

</details>

---

### Level 3 (Menantang — Memecahkan Masalah Sendiri)
Masih menggunakan `daftarKos` dari Level 2 di atas:
1. Saring kos yang **masih tersedia (`tersedia === true`) DAN harganya `<= 900000`**.
2. Langsung sambungkan (chaining) dengan `map` dan **template literal** (Materi 1 & 2) agar menghasilkan daftar teks dengan format:
   `"Kos Melati - Rp850000/bulan"`
3. Simpan ke variabel `rekomendasiKos` dan cetak ke console.

Output yang diharapkan:
```text
[ 'Kos Melati - Rp850000/bulan', 'Kos Mawar - Rp700000/bulan' ]
```

<details>
<summary>Klik untuk melihat petunjuk Level 3</summary>

Gunakan chaining:
```js
const rekomendasiKos = daftarKos
  .filter((kos) => ...)
  .map((kos) => ...);
```

</details>

---

## 8. Cek Pemahaman

Jawablah 5 pertanyaan berikut tanpa menjalankan kodenya terlebih dahulu:

1. **Apa yang akan tercetak? Kenapa?**
   ```js
   const angka = [10, 20, 30, 40];
   const hasil = angka.filter((n) => n > 50);
   console.log(hasil);
   ```

2. **Apa yang akan tercetak? Kenapa?**
   ```js
   const nilai = [60, 80, 90];
   const lulus = nilai.filter((n) => {
     n >= 70;
   });
   console.log(lulus);
   ```

3. **Apa bedanya hasil `caraA` dan `caraB` di bawah ini?**
   ```js
   const umur = [15, 20, 17, 25];
   const caraA = umur.map((u) => u >= 18);
   const caraB = umur.filter((u) => u >= 18);
   ```

4. **Apakah kode di bawah ini sudah benar? Jika salah, di mana kesalahannya?**
   ```js
   const film = [
     { judul: "A", genre: "Drama" },
     { judul: "B", genre: "Action" }
   ];
   const drama = film.filter((f) => f.genre = "Drama");
   ```

5. **Jelaskan dengan kata-katamu sendiri:**
   Apa perbedaan utama antara `map` (Materi 2) dan `filter` (Materi 3), dan kapan kita sebaiknya menggabungkan keduanya?

---

## 9. Ringkasan Cepat (Cheat Sheet)

1. **`filter`** digunakan untuk **menyaring** array dan hanya mengambil item yang memenuhi syarat (`true`).
2. **`filter` selalu menghasilkan array baru** dan **tidak mengubah array asli**.
3. Jumlah item hasil `filter` bisa **lebih sedikit**, **sama**, atau **kosong (`[]`)** jika tidak ada yang cocok.
4. Gunakan **`===`** untuk membandingkan (bukan `=`).
5. Gunakan **`&&`** (DAN) jika semua syarat harus terpenuhi, dan **`||`** (ATAU) jika cukup salah satu syarat terpenuhi.
6. Jika memakai `{ ... }`, **wajib menulis `return`** — kalau lupa, hasilnya selalu `[]`.
7. Pola **`.filter(...).map(...)`** sangat umum di React: saring datanya dulu, lalu ubah menjadi tampilan.

---

## Kunci Jawaban & Penjelasan Latihan

> Pastikan kamu sudah mencoba mengerjakan sendiri sebelum melihat bagian ini ya!

### Kunci Jawaban Level 1
```js
const hargaKos = [750000, 1200000, 850000, 1500000, 600000, 900000];

const kosTerjangkau = hargaKos.filter((harga) => harga <= 900000);

console.log(kosTerjangkau);
// Output: [ 750000, 850000, 600000, 900000 ]
```
**Penjelasan:** Setiap angka dicek dengan syarat `harga <= 900000`. Angka `900000` ikut lolos karena kita memakai `<=` (lebih kecil **atau sama dengan**).

---

### Kunci Jawaban Level 2
```js
const daftarKos = [
  { nama: "Kos Melati", harga: 850000, punyaAC: true, tersedia: true },
  { nama: "Kos Mawar", harga: 700000, punyaAC: false, tersedia: true },
  { nama: "Kos Anggrek", harga: 1300000, punyaAC: true, tersedia: false },
  { nama: "Kos Flamboyan", harga: 950000, punyaAC: true, tersedia: true }
];

const kosPilihan = daftarKos.filter((kos) => {
  return kos.tersedia === true && kos.punyaAC === true;
});

console.log(kosPilihan);
```
**Output di console:**
```text
[
  { nama: 'Kos Melati', harga: 850000, punyaAC: true, tersedia: true },
  { nama: 'Kos Flamboyan', harga: 950000, punyaAC: true, tersedia: true }
]
```
**Penjelasan:** `Kos Mawar` gugur karena `punyaAC: false`, sedangkan `Kos Anggrek` gugur karena `tersedia: false`. Hanya `Kos Melati` dan `Kos Flamboyan` yang memenuhi kedua syarat.

---

### Kunci Jawaban Level 3
```js
const daftarKos = [
  { nama: "Kos Melati", harga: 850000, punyaAC: true, tersedia: true },
  { nama: "Kos Mawar", harga: 700000, punyaAC: false, tersedia: true },
  { nama: "Kos Anggrek", harga: 1300000, punyaAC: true, tersedia: false },
  { nama: "Kos Flamboyan", harga: 950000, punyaAC: true, tersedia: true }
];

const rekomendasiKos = daftarKos
  .filter((kos) => kos.tersedia === true && kos.harga <= 900000)
  .map((kos) => `${kos.nama} - Rp${kos.harga}/bulan`);

console.log(rekomendasiKos);
// Output: [ 'Kos Melati - Rp850000/bulan', 'Kos Mawar - Rp700000/bulan' ]
```
**Penjelasan:** Pertama, `filter` menyaring kos yang tersedia dan harganya `<= 900000` (lolos: `Kos Melati` dan `Kos Mawar`). Lalu hasil saringan tersebut langsung masuk ke `map` untuk diubah menjadi kalimat rapi dengan template literal.

---

### Kunci Jawaban Cek Pemahaman (Nomor 1–4)
1. **`[]` (array kosong)** — karena tidak ada angka yang lebih besar dari `50`. `filter` tidak error, tapi mengembalikan array kosong.
2. **`[]` (array kosong)** — karena memakai kurung kurawal `{ ... }` tapi lupa menulis `return`.
3. **`caraA`** menghasilkan **`[ false, true, false, true ]`** (array boolean dengan jumlah item tetap 4), sedangkan **`caraB`** menghasilkan **`[ 20, 25 ]`** (array berisi angka asli yang lolos syarat).
4. **Salah** — menggunakan `=` (pengisian nilai), bukan `===` (perbandingan). Seharusnya `f.genre === "Drama"`.
