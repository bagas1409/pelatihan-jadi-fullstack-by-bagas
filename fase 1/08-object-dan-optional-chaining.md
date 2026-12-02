# Materi 8: Object dan Optional Chaining (`user?.name`)

> **Studi Kasus Utama:** Profil pengguna media sosial yang datanya kadang lengkap, kadang kosong.

---

## 1. Gambaran Besar

Di materi-materi sebelumnya, kita sudah sering melihat data berbentuk `{ nama: "Dina", nilai: 85 }`. Di aplikasi nyata dan REST API, hampir semua data datang dalam bentuk **Object**—bahkan sering kali berlapis-lapis (object di dalam object). Masalahnya, data pengguna di dunia nyata tidak selalu lengkap: ada pengguna yang belum mengisi bio, belum menautkan akun Instagram, atau datanya dari API masih kosong (`null`) saat halaman baru dibuka.

Jika kamu langsung membaca data bersarang yang ternyata kosong, JavaScript akan langsung error dan membuat halaman React-mu menjadi layar putih (crash). **Optional chaining (`?.`)** menyelesaikan masalah ini dengan membaca data secara aman tanpa crash, sehingga kamu bisa menampilkan profil pengguna dari API dengan tenang meskipun datanya tidak lengkap.

---

## 2. Analogi Dunia Nyata

Bayangkan sebuah **map biodata pengguna** di sebuah aplikasi media sosial.

- **Object** adalah satu map biodata berisi label dan isi, misalnya `nama: "Raka"`, `followers: 120`.
- **Nested Object (object bersarang)** adalah **amplop kecil di dalam map besar**—misalnya di dalam map `user`, ada amplop `kontak`, dan di dalam amplop `kontak` ada kartu `kota`.
- Masalahnya, banyak pengguna yang malas mengisi profil sampai tuntas! Kadang amplop `kontak`-nya saja **tidak ada (`null` atau `undefined`)**. Kalau kamu nekat menyuruh komputer mengambil kartu `kota` dari amplop yang tidak ada, komputer langsung panik dan **crash**.
- **Optional chaining (`?.`)** itu seperti **tangan yang sopan dan hati-hati**: sebelum membuka amplop, ia mengecek dulu, *"Amplop `kontak` ini ada nggak ya? Kalau ada, lanjut ambil `kota`. Kalau tidak ada, ya sudah berhenti baik-baik dan kembalikan `undefined`, jangan error!"*

Kita akan terus memakai analogi map biodata dan amplop bersarang ini sepanjang materi.

---

## 3. Konsep Inti, Langkah demi Langkah

Sebelum masuk ke kode, mari kenali dulu 4 istilah teknis yang akan kita pakai:

- **Properti (`key: value`):** Satu baris data di dalam object. `key` adalah nama labelnya (misalnya `nama`), dan `value` adalah isinya (misalnya `"Raka"`).
- **Nested Object (Object Bersarang):** Object yang berada di dalam object lain, contohnya `user.alamat.kota`.
- **Optional Chaining (`?.`):** Tanda `?` sebelum titik `.` untuk membaca properti secara aman. Jika bagian di sebelah kirinya `null` atau `undefined`, hasilnya langsung `undefined` (tidak crash).
- **Nullish Coalescing (`??`):** Operator **nilai cadangan (default)**. Jika sisi kiri bernilai `null` atau `undefined`, pakai nilai cadangan di sebelah kanannya. Contoh: `kota ?? "Belum diisi"`.

---

### Langkah A: Membuat dan Membaca Object

Ada dua cara membaca properti object: pakai **titik (dot notation)** yang paling umum, atau pakai **kurung siku (bracket notation)** jika nama kuncinya disimpan dalam variabel atau mengandung spasi.

```js
const profil = {
  nama: "Dina Kartika",
  username: "@dinakartika",
  followers: 340,
  terverifikasi: true
};

// Cara 1: Dot notation (paling sering dipakai)
console.log(profil.nama);
console.log(profil.followers);

// Cara 2: Bracket notation (berguna saat nama properti ada di variabel)
const kunciYangDicari = "username";
console.log(profil[kunciYangDicari]);
```

Penjelasan baris per baris:
- Baris 1–6: Membuat object `profil` dengan 4 properti bertipe string, number, dan boolean (Materi 1).
- Baris 9–10: Mengambil isi `nama` dan `followers` menggunakan titik `.`.
- Baris 13–14: Mengambil isi berdasarkan nama kunci yang disimpan di variabel `kunciYangDicari`.

Output di console:
```text
Dina Kartika
340
@dinakartika
```

---

### Langkah B: Nested Object (Object di Dalam Object)

Di data API media sosial, informasi biasanya dikelompokkan lagi ke dalam sub-object (amplop di dalam map):

```js
const userLengkap = {
  nama: "Raka Pratama",
  alamat: {
    kota: "Bandung",
    provinsi: "Jawa Barat"
  },
  sosmed: {
    instagram: "@raka.dev"
  }
};

console.log(userLengkap.alamat.kota);
console.log(userLengkap.sosmed.instagram);
```

Penjelasan baris per baris:
- Baris 1–10: Object `userLengkap` memiliki dua object di dalamnya: `alamat` dan `sosmed`.
- Baris 12: Masuk ke `userLengkap`, buka `alamat`, lalu ambil `kota` -> `"Bandung"`.
- Baris 13: Masuk ke `userLengkap`, buka `sosmed`, lalu ambil `instagram` -> `"@raka.dev"`.

Output di console:
```text
Bandung
@raka.dev
```

---

### Langkah C: Masalah Data Kosong & Solusi Optional Chaining (`?.`)

Sekarang bayangkan ada pengguna baru yang **belum mengisi alamat** (`alamat: null` atau properti `sosmed` belum ada sama sekali):

```js
const userBaru = {
  nama: "Budi Santoso",
  alamat: null
};

// Kalau kita tulis userBaru.alamat.kota -> LANGSUNG CRASH (TypeError)!

// Dengan Optional Chaining (?.): AMAN!
const kota = userBaru?.alamat?.kota;
const ig = userBaru?.sosmed?.instagram;

console.log("Kota:", kota);
console.log("Instagram:", ig);
```

Penjelasan baris per baris:
- Baris 1–4: `userBaru` punya `alamat: null`, dan bahkan tidak punya properti `sosmed`.
- Baris 9: `userBaru?.alamat?.kota` mengecek dulu: `userBaru` ada, lalu `alamat` ternyata `null` -> langsung berhenti dan menghasilkan `undefined` tanpa error!
- Baris 10: `userBaru?.sosmed?.instagram` mengecek `sosmed` yang ternyata `undefined` -> langsung berhenti dan menghasilkan `undefined`.

Output di console:
```text
Kota: undefined
Instagram: undefined
```

---

### Langkah D: Pasangan Terbaik `?.` -> Nilai Cadangan `??`

Menampilkan tulisan `"Kota: undefined"` di layar tentu tidak enak dilihat pengguna. Kita bisa menggabungkan `?.` dengan **`??`** untuk memberi teks cadangan yang ramah!

```js
const userBaru = {
  nama: "Budi Santoso",
  followers: 0,
  alamat: null
};

const kota = userBaru?.alamat?.kota ?? "Kota belum diisi";
const ig = userBaru?.sosmed?.instagram ?? "Belum ditautkan";
const followers = userBaru?.followers ?? 0;

console.log(`Nama      : ${userBaru.nama}`);
console.log(`Kota      : ${kota}`);
console.log(`Instagram : ${ig}`);
console.log(`Followers : ${followers}`);
```

Penjelasan baris per baris:
- Baris 7: Karena `userBaru?.alamat?.kota` hasilnya `undefined`, operator `??` otomatis memilih teks cadangan `"Kota belum diisi"`.
- Baris 8: Karena `instagram` tidak ada, dipilih `"Belum ditautkan"`.
- Baris 9: `userBaru?.followers` bernilai `0` (bukan `null`/`undefined`), jadi angka `0` tetap dipertahankan!

Output di console:
```text
Nama      : Budi Santoso
Kota      : Kota belum diisi
Instagram : Belum ditautkan
Followers : 0
```

---

## 4. Studi Kasus Utama: Profil Pengguna Media Sosial

**Situasi:**
Kamu sedang membangun halaman profil untuk aplikasi media sosial kampus bernama **"KampusGram"**. Data profil datang dari server, tapi tidak semua mahasiswa melengkapi profilnya—ada yang lengkap sampai bio, kota, dan link GitHub, ada yang baru daftar (kosong sebagian), bahkan ada data akun yang sedang memuat (`null`). Kamu perlu menampilkan kartu profil semua pengguna tersebut dengan aman tanpa satu pun error.

---

### Tahap 1: Versi Paling Dasar

Kita coba tampilkan data satu pengguna yang tidak lengkap memakai `?.` dan `??`.

```js
const akun = {
  nama: "Siti Rahma",
  bio: null,
  detail: {
    jurusan: "Teknik Informatika"
    // properti angkatan belum diisi
  }
};

const bioTampil = akun?.bio ?? "Pengguna belum menulis bio.";
const jurusanTampil = akun?.detail?.jurusan ?? "Jurusan belum diisi";
const angkatanTampil = akun?.detail?.angkatan ?? "-";

console.log(`Nama     : ${akun.nama}`);
console.log(`Bio      : ${bioTampil}`);
console.log(`Jurusan  : ${jurusanTampil}`);
console.log(`Angkatan : ${angkatanTampil}`);
```

Output di console:
```text
Nama     : Siti Rahma
Bio      : Pengguna belum menulis bio.
Jurusan  : Teknik Informatika
Angkatan : -
```

---

### Tahap 2: Versi Lebih Rapi dan Lengkap (Siap Jalan)

Sekarang kita olah beberapa akun sekaligus (yang lengkap, yang setengah kosong, hingga yang `null`) menggunakan `map` (Materi 2), optional chaining `?.`, nullish coalescing `??`, dan template literal (Materi 1).

Kamu bisa langsung menjalankan kode ini di browser console atau Node.js:

```js
// 1. Daftar profil dari API (ada yang lengkap, setengah kosong, bahkan null!)
const daftarProfil = [
  {
    id: 1,
    nama: "Dina Kartika",
    followers: 420,
    bio: "Suka ngoding React & desain UI",
    lokasi: { kota: "Yogyakarta", negara: "Indonesia" },
    sosmed: { github: "github.com/dina", instagram: "@dinakartika" }
  },
  {
    id: 2,
    nama: "Budi Santoso",
    followers: 0,
    bio: null,
    lokasi: null
    // properti sosmed tidak ada sama sekali
  },
  null // Misalnya data satu user gagal dimuat atau akun sudah dihapus
];

// 2. Ubah setiap profil menjadi kartu teks siap tampil secara aman
const kartuProfil = daftarProfil.map((user, index) => {
  // Jika seluruh object user bernilai null, tetap aman berkat user?.nama
  const nama = user?.nama ?? "Pengguna Tidak Dikenal";
  const followers = user?.followers ?? 0;
  const bio = user?.bio ?? "Belum ada bio";
  const kota = user?.lokasi?.kota ?? "Lokasi dirahasiakan";
  const github = user?.sosmed?.github ?? "Belum terhubung";

  return `
--- PROFIL #${index + 1} ---
Nama      : ${nama}
Followers : ${followers}
Bio       : ${bio}
Kota      : ${kota}
GitHub    : ${github}`;
});

// 3. Cetak semua kartu profil
console.log(kartuProfil.join("\n"));
```

Output di console:
```text

--- PROFIL #1 ---
Nama      : Dina Kartika
Followers : 420
Bio       : Suka ngoding React & desain UI
Kota      : Yogyakarta
GitHub    : github.com/dina

--- PROFIL #2 ---
Nama      : Budi Santoso
Followers : 0
Bio       : Belum ada bio
Kota      : Lokasi dirahasiakan
GitHub    : Belum terhubung

--- PROFIL #3 ---
Nama      : Pengguna Tidak Dikenal
Followers : 0
Bio       : Belum ada bio
Kota      : Lokasi dirahasiakan
GitHub    : Belum terhubung
```

Lihat hasilnya: meskipun Profil #2 datanya bolong-bolong dan Profil #3 bahkan `null` total, program **tidak crash sama sekali** dan tetap menampilkan informasi yang rapi!

---

## 5. Kesalahan Umum yang Sering Dialami Pemula

### Kesalahan 1: Mengakses Properti Bersarang Tanpa `?.`

**Kode yang salah:**
```js
const user = {
  nama: "Eko",
  alamat: null
};

console.log(user.alamat.kota);
```

**Hasil error:**
```text
TypeError: Cannot read properties of null (reading 'kota')
```

**Penyebab:**
`user.alamat` bernilai `null`. Kamu langsung mencoba membaca `.kota` dari `null`.

**Versi yang benar:**
```js
console.log(user?.alamat?.kota ?? "Belum diisi");
// Output: Belum diisi
```

---

### Kesalahan 2: Lupa Menaruh `?.` di Tingkat yang Benar

**Kode yang salah:**
```js
const user = {
  nama: "Eko"
  // alamat tidak ada (undefined)
};

// Hanya pasang ?. di user, tapi lupa di alamat!
console.log(user?.alamat.kota);
```

**Hasil error:**
```text
TypeError: Cannot read properties of undefined (reading 'kota')
```

**Penyebab:**
`user` memang ada, jadi `user?.alamat` menghasilkan `undefined`. Lalu `.kota` (tanpa `?`) tetap memaksa membaca properti dari `undefined`!

**Versi yang benar:**
Pasang `?.` di setiap tingkat yang berpotensi kosong:
```js
console.log(user?.alamat?.kota); // Output: undefined (aman, tidak crash!)
```

---

### Kesalahan 3: Tertukar `||` dengan `??` Saat Nilainya Angka `0`

**Bagian ini memang sering bikin bingung.** Banyak orang memakai `||` (ATAU) sebagai nilai cadangan. Tapi hati-hati kalau nilainya angka `0`!

**Kode yang salah (keliru logika):**
```js
const user = {
  nama: "Budi",
  followers: 0
};

const jumlahFollowers = user.followers || "Belum diketahui";
console.log(jumlahFollowers);
```

**Hasil yang keliru:**
```text
Belum diketahui
```

**Penyebab:**
Operator `||` menganggap angka `0`, string kosong `""`, dan `false` sebagai "kosong", padahal `0` followers adalah angka yang valid!

**Versi yang benar:**
Gunakan **`??`**, karena `??` **hanya** mengganti jika nilainya `null` atau `undefined`.
```js
const jumlahFollowers = user?.followers ?? "Belum diketahui";
console.log(jumlahFollowers); // Output: 0
```

---

### Kesalahan 4: Memakai `?.` untuk Mengisi / Mengubah Nilai

**Kode yang salah:**
```js
const user = { nama: "Dina" };
user?.nama = "Raka";
```

**Hasil error:**
```text
SyntaxError: Invalid left-hand side in assignment
```

**Penyebab:**
Optional chaining (`?.`) hanya boleh dipakai untuk **membaca** data, bukan untuk **mengubah** data di sebelah kiri tanda `=`.

**Versi yang benar:**
Cek dulu dengan `if (user)` sebelum mengubah:
```js
const user = { nama: "Dina" };
if (user) {
  user.nama = "Raka";
}
console.log(user.nama); // Output: Raka
```

---

## 6. Hubungan dengan React dan API

Saat halaman React baru pertama kali dibuka, data dari REST API biasanya belum datang (nilainya masih `null` selama loading). Tanpa `?.`, komponen React akan langsung crash sebelum data API sempat tiba!

```jsx
function KartuProfil({ user }) {
  // Saat baru dibuka, 'user' dari API sering masih bernilai null!
  // Dengan ?. dan ??, tampilan tetap aman dan tidak pernah crash.
  return (
    <div className="p-4 border rounded space-y-1">
      <h2 className="font-bold text-lg">
        {user?.nama ?? "Memuat nama..."}
      </h2>
      <p className="text-gray-600">
        {user?.bio ?? "Pengguna belum mengisi bio."}
      </p>
      <p className="text-sm">
        {`Kota: ${user?.lokasi?.kota ?? "-"}`}
      </p>
      <p className="text-sm">
        {`Followers: ${user?.followers ?? 0}`}
      </p>
    </div>
  );
}
```

Selain untuk object, `?.` juga sangat sering dipakai pada **hasil `find` (Materi 4)**:
```js
const kontak = bukuTelepon.find((k) => k.id === 99);
console.log(kontak?.nama ?? "Kontak tidak ditemukan");
```
Tidak perlu takut `Cannot read properties of undefined` lagi!

---

## 7. Latihan Bertingkat

Untuk latihan ini, kita pakai kasus baru: **Sistem Pelacakan Paket Ekspedisi ("KirimCepat")**. Data paket dari kurir kadang lengkap, kadang alamat atau nama kurirnya belum diisi (`null`).

Coba kerjakan sendiri dulu di console browser atau Node.js sebelum membuka petunjuk dan kunci jawaban di bawah!

### Level 1 (Mudah — Meniru Contoh)
Diberikan object paket berikut:
```js
const paket = {
  resi: "KC-001",
  penerima: {
    nama: "Andi",
    kota: "Surabaya"
  }
};
```
Cetak kalimat menggunakan template literal:
`"Paket KC-001 ditujukan kepada Andi di kota Surabaya."`

<details>
<summary>Klik untuk melihat petunjuk Level 1</summary>

Ambil `paket.resi`, `paket.penerima.nama`, dan `paket.penerima.kota` lalu masukkan ke dalam template literal dengan backtick `` `...` ``.

</details>

---

### Level 2 (Sedang — Mengubah dan Menggabungkan)
Diberikan data paket yang kurirnya belum ditugaskan (`null`):
```js
const paketBaru = {
  resi: "KC-002",
  beratKg: 2,
  penerima: {
    nama: "Bella"
    // properti kota tidak ada
  },
  kurir: null
};
```
Gunakan **optional chaining (`?.`)** dan **nullish coalescing (`??`)** untuk mengambil:
- `kotaPenerima` (cadangan: `"Kota belum ditentukan"`)
- `namaKurir` dari `paketBaru.kurir.nama` (cadangan: `"Belum ada kurir"`)
Lalu cetak ke console dengan template literal tanpa terjadi error!

Output yang diharapkan:
```text
Resi KC-002 | Penerima: Bella (Kota belum ditentukan) | Kurir: Belum ada kurir
```

<details>
<summary>Klik untuk melihat petunjuk Level 2</summary>

Gunakan `paketBaru?.penerima?.kota ?? "Kota belum ditentukan"` dan `paketBaru?.kurir?.nama ?? "Belum ada kurir"`.

</details>

---

### Level 3 (Menantang — Memecahkan Masalah Sendiri)
Diberikan daftar 3 pengiriman ekspedisi yang kondisinya bermacam-macam:
```js
const daftarPengiriman = [
  {
    resi: "KC-101",
    biaya: 15000,
    penerima: { nama: "Raka", alamat: { kota: "Bandung" } },
    kurir: { nama: "Pak Agus" }
  },
  {
    resi: "KC-102",
    biaya: 0, // Gratis ongkir!
    penerima: { nama: "Siti", alamat: null },
    kurir: null
  },
  {
    resi: "KC-103",
    biaya: 20000,
    penerima: null,
    kurir: { nama: "Pak Budi" }
  }
];
```
Gunakan `map`, `?.`, `??`, dan template literal untuk menghasilkan array string berformat:
`"KC-101 -> Raka (Bandung) | Ongkir: Rp15000 | Kurir: Pak Agus"`

Dengan ketentuan nilai cadangan:
- Jika nama penerima kosong -> `"Tanpa Nama"`
- Jika kota kosong -> `"Alamat kosong"`
- Jika ongkir kosong -> `0` (perhatikan: `KC-102` ongkirnya memang `0`, jangan sampai tertimpa teks lain!)
- Jika nama kurir kosong -> `"Menunggu kurir"`

<details>
<summary>Klik untuk melihat petunjuk Level 3</summary>

Di dalam `daftarPengiriman.map((item) => { ... })`, pastikan kamu memakai `??` (bukan `||`) terutama untuk `item?.biaya ?? 0`, dan pasang `?.` di setiap tingkat seperti `item?.penerima?.alamat?.kota`.

</details>

---

## 8. Cek Pemahaman

Jawablah 5 pertanyaan berikut tanpa menjalankan kodenya terlebih dahulu:

1. **Apa yang akan tercetak? Apakah error atau aman?**
   ```js
   const user = { nama: "Raka" };
   console.log(user?.alamat?.kota);
   ```

2. **Apa yang akan terjadi saat kode ini dijalankan? Kenapa?**
   ```js
   const user = { nama: "Raka" };
   console.log(user?.alamat.kota);
   ```

3. **Apa bedanya hasil `hasilA` dan `hasilB` di bawah ini?**
   ```js
   const jumlahPoin = 0;
   const hasilA = jumlahPoin || 100;
   const hasilB = jumlahPoin ?? 100;
   console.log(hasilA, hasilB);
   ```

4. **Bagaimana cara menulis pembacaan hasil `find` di bawah ini secara aman dalam 1 baris memakai `?.` dan `??`?**
   ```js
   const produk = [{ id: 1, nama: "Kopi" }];
   const ketemu = produk.find((p) => p.id === 99);
   // Cetak nama produk, atau "Produk tidak ditemukan" jika tidak ada
   ```

5. **Jelaskan dengan kata-katamu sendiri:**
   Apa gunanya optional chaining (`?.`) saat kita mengambil data dari REST API untuk ditampilkan di React?

---

## 9. Ringkasan Cepat (Cheat Sheet)

1. **Object** menyimpan data dalam pasangan `key: value` di dalam `{ ... }`.
2. Membaca properti: pakai titik (`user.nama`) atau kurung siku (`user[namaKunci]`).
3. **Nested object** adalah object di dalam object (`user.alamat.kota`).
4. **Optional chaining (`?.`)** membaca properti secara aman: jika sisi kiri `null` atau `undefined`, langsung mengembalikan `undefined` tanpa crash.
5. Pasang `?.` di **setiap tingkat** yang mungkin kosong (`user?.alamat?.kota`).
6. Gabungkan dengan **Nullish Coalescing (`??`)** untuk memberi nilai cadangan yang ramah: `user?.alamat?.kota ?? "Belum diisi"`.
7. `??` lebih aman daripada `||` untuk angka karena tidak menganggap `0` sebagai kosong; dan `?.` hanya untuk **membaca**, bukan mengisi nilai.

---

## Kunci Jawaban & Penjelasan Latihan

> Pastikan kamu sudah mencoba mengerjakan sendiri sebelum melihat bagian ini ya!

### Kunci Jawaban Level 1
```js
const paket = {
  resi: "KC-001",
  penerima: {
    nama: "Andi",
    kota: "Surabaya"
  }
};

console.log(`Paket ${paket.resi} ditujukan kepada ${paket.penerima.nama} di kota ${paket.penerima.kota}.`);
// Output: Paket KC-001 ditujukan kepada Andi di kota Surabaya.
```
**Penjelasan:** Kita mengakses properti bersarang dengan titik berurutan: `paket.penerima.nama` dan `paket.penerima.kota`.

---

### Kunci Jawaban Level 2
```js
const paketBaru = {
  resi: "KC-002",
  beratKg: 2,
  penerima: {
    nama: "Bella"
  },
  kurir: null
};

const kotaPenerima = paketBaru?.penerima?.kota ?? "Kota belum ditentukan";
const namaKurir = paketBaru?.kurir?.nama ?? "Belum ada kurir";

console.log(`Resi ${paketBaru.resi} | Penerima: ${paketBaru.penerima.nama} (${kotaPenerima}) | Kurir: ${namaKurir}`);
// Output: Resi KC-002 | Penerima: Bella (Kota belum ditentukan) | Kurir: Belum ada kurir
```
**Penjelasan:** Meskipun `paketBaru.penerima.kota` bernilai `undefined` dan `paketBaru.kurir` bernilai `null`, penggunaan `?.` mencegah error dan `??` langsung menggantinya dengan teks cadangan.

---

### Kunci Jawaban Level 3
```js
const daftarPengiriman = [
  {
    resi: "KC-101",
    biaya: 15000,
    penerima: { nama: "Raka", alamat: { kota: "Bandung" } },
    kurir: { nama: "Pak Agus" }
  },
  {
    resi: "KC-102",
    biaya: 0,
    penerima: { nama: "Siti", alamat: null },
    kurir: null
  },
  {
    resi: "KC-103",
    biaya: 20000,
    penerima: null,
    kurir: { nama: "Pak Budi" }
  }
];

const ringkasan = daftarPengiriman.map((item) => {
  const nama = item?.penerima?.nama ?? "Tanpa Nama";
  const kota = item?.penerima?.alamat?.kota ?? "Alamat kosong";
  const biaya = item?.biaya ?? 0;
  const kurir = item?.kurir?.nama ?? "Menunggu kurir";

  return `${item.resi} -> ${nama} (${kota}) | Ongkir: Rp${biaya} | Kurir: ${kurir}`;
});

console.log(ringkasan);
```
**Output di console:**
```text
[
  'KC-101 -> Raka (Bandung) | Ongkir: Rp15000 | Kurir: Pak Agus',
  'KC-102 -> Siti (Alamat kosong) | Ongkir: Rp0 | Kurir: Menunggu kurir',
  'KC-103 -> Tanpa Nama (Alamat kosong) | Ongkir: Rp20000 | Kurir: Pak Budi'
]
```
**Penjelasan:** Semua properti bersarang diakses dengan `?.` di tiap tingkat sehingga tidak ada satu pun yang error meskipun `alamat`, `penerima`, atau `kurir` bernilai `null`. Penggunaan `??` juga menjaga ongkir `0` pada `KC-102` tetap tampil sebagai `Rp0`.

---

### Kunci Jawaban Cek Pemahaman (Nomor 1–4)
1. **`undefined` (aman, tidak error)** — karena `?.` mengecek `alamat` terlebih dahulu sebelum mengakses `kota`.
2. **Error (`TypeError: Cannot read properties of undefined (reading 'kota')`)** — karena lupa memasang `?` setelah `alamat` (`user?.alamat.kota`).
3. **`hasilA` = `100`**, **`hasilB` = `0`** — karena `||` menganggap `0` sebagai kosong sehingga diganti `100`, sedangkan `??` hanya mengganti `null` atau `undefined`, jadi `0` tetap `0`.
4. `console.log(ketemu?.nama ?? "Produk tidak ditemukan");`
