# Materi 17: Ujian Akhir (Standar Lulus Fase 1)

> **Studi Kasus Utama:** 10 soal campuran pada **Aplikasi Reservasi Hotel ("InapNyaman")** untuk menguji kemampuanmu mengolah *array of object*, immutability, JSON, dan asynchronous secara mandiri—lengkap dengan rubrik penilaian dan kunci jawaban.

---

## 1. Gambaran Besar

Kamu sudah menempuh perjalanan panjang dari variabel paling dasar (`const`/`let`) hingga `async/await`, JSON, ES Modules, dan dua proyek latihan. Sebelum melangkah ke Fase 2 (React interaktif dengan `useState`, `useEffect`, dan integrasi RESTful API sungguhan), kita perlu memastikan semua fondasi JavaScript ini sudah benar-benar menempel di kepalamu—bukan sekadar pernah dibaca.

Ujian akhir ini terdiri dari **10 soal campuran** untuk mengukur apakah kamu sudah bisa mengolah *array of object* dan alur asinkron tanpa harus *googling* setiap baris. Jika skormu mencapai **standar lulus (minimal 80/100)**, artinya kamu sudah siap 100% membangun aplikasi React yang terhubung ke API!

---

## 2. Analogi Dunia Nyata

Bayangkan ujian ini seperti **uji praktik SIM** sebelum kamu dilepas menyetir sendiri di jalan raya.

- Materi 1–14 adalah saat kamu belajar menyalakan mesin, menginjak rem, belok kiri-kanan, dan membaca rambu lalu lintas satu per satu.
- Materi 15–16 adalah saat kamu latihan menyetir di lapangan tertutup bersama instruktur.
- **Materi 17 (Ujian Akhir)** adalah saat kamu menyetir sendiri melewati **10 rintangan gabungan** (mencari kamar, menghitung total tagihan, mengelompokkan tipe kamar, mengurutkan harga, hingga mensimulasikan ambil data dari server). Kalau lulus ujian ini, "jalan raya React & REST API" sudah aman untukmu!

---

## 3. Konsep Inti & Aturan Pengerjaan Ujian

### Aturan Main (Jujur pada Diri Sendiri!)
1. **Waktu ideal:** 45–60 menit.
2. **Tanpa membuka kunci jawaban dulu** dan usahakan **tidak googling tiap baris**.
3. Kamu **boleh** menjalankan kodemu di browser console atau Node.js untuk mengecek hasilnya—karena programmer sungguhan pun selalu mengetes kodenya!
4. Gunakan JavaScript modern (`const`/`let`, arrow function, template literal, spread, `async/await`).

### Dataset Utama Ujian: Aplikasi Reservasi Hotel ("InapNyaman")

Salin dataset di bawah ini ke file latihanmu (misalnya `ujianAkhir.js`) dan gunakan untuk menjawab **Soal 1 sampai Soal 10**:

```js
// Daftar 6 kamar hotel
const daftarKamar = [
  {
    id: 101,
    nomor: "101",
    tipe: "Standard",
    hargaPerMalam: 350000,
    kapasitas: 2,
    rating: 4.5,
    tersedia: true,
    fasilitas: { wifi: "Gratis 50Mbps", sarapan: false }
  },
  {
    id: 102,
    nomor: "102",
    tipe: "Deluxe",
    hargaPerMalam: 500000,
    kapasitas: 2,
    rating: 4.8,
    tersedia: true,
    fasilitas: { wifi: "Gratis 100Mbps", sarapan: true }
  },
  {
    id: 103,
    nomor: "103",
    tipe: "Deluxe",
    hargaPerMalam: 500000,
    kapasitas: 3,
    rating: 4.9,
    tersedia: false,
    fasilitas: null // Data fasilitas belum diisi!
  },
  {
    id: 104,
    nomor: "104",
    tipe: "Standard",
    hargaPerMalam: 350000,
    kapasitas: 1,
    rating: 4.7,
    tersedia: true,
    fasilitas: { wifi: "Gratis 50Mbps", sarapan: false }
  },
  {
    id: 105,
    nomor: "105",
    tipe: "Suite",
    hargaPerMalam: 950000,
    kapasitas: 4,
    rating: 4.9,
    tersedia: true,
    fasilitas: { wifi: "Gratis 200Mbps", sarapan: true }
  },
  {
    id: 106,
    nomor: "106",
    tipe: "Deluxe",
    hargaPerMalam: 480000,
    kapasitas: 2,
    rating: 4.6,
    tersedia: false,
    fasilitas: { wifi: "Gratis 100Mbps", sarapan: true }
  }
];

// Daftar 4 transaksi reservasi
const daftarReservasi = [
  { kode: "RSV-1", tamu: "Raka", idKamar: 101, hargaPerMalam: 350000, jumlahMalam: 2, status: "Lunas" },
  { kode: "RSV-2", tamu: "Dina", idKamar: 102, hargaPerMalam: 500000, jumlahMalam: 3, status: "Lunas" },
  { kode: "RSV-3", tamu: "Budi", idKamar: 105, hargaPerMalam: 950000, jumlahMalam: 1, status: "Menunggu Pembayaran" },
  { kode: "RSV-4", tamu: "Siti", idKamar: 104, hargaPerMalam: 350000, jumlahMalam: 2, status: "Lunas" }
];

// Daftar fasilitas umum hotel
const fasilitasHotel = ["Kolam Renang", "Gym", "Parkir Gratis", "Restoran"];
```

---

## 4. Studi Kasus Utama: 10 Soal Ujian Akhir (Total 100 Poin)

Masing-masing soal bernilai **10 poin**. Kerjakan berurutan dari 1 sampai 10!

### Soal 1 — `map`, Destructuring, Template Literal (10 poin)
Ubah `daftarKamar` menjadi array string bernama `labelKamar` dengan format:
`"Kamar 101 (Standard) - Rp350.000/malam"`
*(Gunakan destructuring dan `.toLocaleString("id-ID")`.)*

### Soal 2 — `filter` Multi-Kriteria (10 poin)
Cari semua kamar di `daftarKamar` yang memenuhi **semua** syarat berikut:
- `tersedia === true`
- `hargaPerMalam <= 500000`
- `kapasitas >= 2`
Simpan di `kamarCocok`. (Harus menghasilkan **2 kamar**: nomor 101 dan 102.)

### Soal 3 — `find`, Konversi Tipe Data, Optional Chaining (`?.`) & `??` (10 poin)
Buat fungsi `cekInfoWifi(idInput)` yang mencari 1 kamar berdasarkan `id` (ingat: `idInput` bisa dikirim sebagai string seperti `"103"` atau angka seperti `102`), lalu mengembalikan info `wifi`-nya secara aman tanpa crash jika `fasilitas` bernilai `null` atau kamar tidak ditemukan (cadangan: `"Info WiFi tidak tersedia"`).
Uji dengan `cekInfoWifi("102")`, `cekInfoWifi("103")`, dan `cekInfoWifi("999")`.

### Soal 4 — `filter` + `reduce` (Total & Rata-Rata) (10 poin)
Dari `daftarReservasi`:
1. Hitung `totalPendapatanLunas`: jumlahkan `hargaPerMalam * jumlahMalam` **hanya** untuk reservasi yang `status === "Lunas"`. (Hasil harus `2900000`.)
2. Hitung `rataRataMalam`: rata-rata `jumlahMalam` dari **seluruh** reservasi (dengan pengaman jika array kosong). (Hasil harus `2`.)

### Soal 5 — `reduce` Pengelompokan / Grouping (10 poin)
Gunakan `reduce` dengan nilai awal `{}` untuk menghitung **berapa jumlah kamar per `tipe`** di `daftarKamar`.
Hasil yang diharapkan:
```text
{ Standard: 2, Deluxe: 3, Suite: 1 }
```

### Soal 6 — `includes` dan `some` (10 poin)
1. Gunakan `includes` untuk mengecek apakah `"Kolam Renang"` tersedia di `fasilitasHotel`. Simpan di `punyaKolamRenang`.
2. Gunakan `some` untuk mengecek apakah ada minimal 1 reservasi di `daftarReservasi` yang statusnya `"Menunggu Pembayaran"`. Simpan di `adaYangBelumBayar`.

### Soal 7 — `sort` Multi-Kriteria + Immutability (10 poin)
Urutkan `daftarKamar` **tanpa merusak array asli** dengan 2 kriteria:
1. `hargaPerMalam` **termurah di atas** (naik).
2. Jika `hargaPerMalam` sama, `rating` **tertinggi di atas** (turun).
Simpan di `kamarTerurut`, lalu buktikan `daftarKamar[0].nomor` tetap `"101"`.

### Soal 8 — Immutability (`map` + Spread Object) (10 poin)
Buat fungsi `ubahStatusKamar(daftar, idTarget, statusTersediaBaru)` yang mengembalikan array baru di mana hanya kamar dengan `id === idTarget` yang properti `tersedia`-nya berubah.
Uji dengan mengubah kamar `101` menjadi `tersedia: false`, lalu buktikan `daftarKamar[0].tersedia` yang asli tetap `true`!

### Soal 9 — `JSON.stringify`, `JSON.parse`, dan `try/catch` (10 poin)
1. Ubah `daftarReservasi` menjadi teks JSON (`jsonReservasi`).
2. Buat fungsi `parseAman(teksJson)` yang mengembalikan hasil `JSON.parse(teksJson)` di dalam `try`, dan jika gagal (`catch`) mengembalikan array kosong `[]`.
3. Uji `parseAman(jsonReservasi)` (harus mengembalikan array berisi 4 item) dan `parseAman("{rusak}")` (harus mengembalikan `[]` tanpa crash).

### Soal 10 — `async/await`, `delay`, `try/catch/finally` (10 poin)
1. Buat fungsi `fetchKamarPalsu(idKamar)` yang menunggu `500` ms memakai `delay(500)`, mencari kamar di `daftarKamar` pakai `find`, lalu:
   - Jika ketemu: kembalikan object kamarnya.
   - Jika tidak ketemu: `throw new Error("Kamar tidak ditemukan!")`.
2. Buat fungsi `async` bernama `tampilkanDetailKamar(idKamar)` yang mencetak `"Loading..."`, memanggil `await fetchKamarPalsu(idKamar)` di dalam `try/catch/finally`, mencetak detail kamar jika sukses atau pesan error jika gagal, dan selalu mencetak `"Selesai memuat."` di `finally`.
3. Uji untuk ID `105` (sukses) dan ID `999` (gagal).

---

### Rubrik Penilaian & Standar Lulus

Hitung skormu sendiri dengan jujur setelah mencocokkan dengan kunci jawaban di bagian paling bawah:

- **10 poin per soal** jika kode berjalan benar, menghasilkan output tepat, dan mengikuti aturan modern/immutable.
- **5 poin per soal** jika output benar, tapi masih melanggar aturan penting (misalnya lupa menyalin array sebelum `.sort()`, atau lupa `try/catch`, atau masih memutasi data asli).
- **0 poin per soal** jika error, tidak selesai, atau hasilnya keliru.

| Rentang Skor | Predikat | Rekomendasi Tindak Lanjut |
| --- | --- | --- |
| **90 – 100** | **Lulus Sangat Baik** | Fondasi JavaScript kamu sudah sangat kuat! Langsung tancap gas ke Fase 2 (React Interaktif & REST API). |
| **80 – 89** | **Lulus (Standar Lulus)** | Kamu sudah siap lanjut ke React & API! Cukup tinjau ulang 1–2 materi dari soal yang masih kurang tepat. |
| **60 – 79** | **Hampir Lulus** | Ulangi materi yang paling banyak salah (biasanya `reduce`, `immutability`, atau `async/await`), lalu coba lagi soal tersebut besok. |
| **< 60** | **Perlu Penguatan** | Jangan berkecil hati! Ulangi latihan di Materi 2–5 (`map`, `filter`, `find`, `reduce`) dan Proyek 15–16 dulu sebelum lanjut ke React. |

---

## 5. Kesalahan Umum Saat Mengerjakan Ujian

1. **Memutasi `daftarKamar` di Soal 7 atau Soal 8:** Memanggil `daftarKamar.sort(...)` langsung atau mengubah `kamar.tersedia = false` langsung di dalam `map` membuat soal lain ikut rusak!
2. **Lupa nilai awal `0` atau `{}` di Soal 4 & Soal 5 (`reduce`):** Menyebabkan hasil `"[object Object]..."` atau `NaN`.
3. **Lupa mengubah `idInput` string menjadi `Number(idInput)` di Soal 3:** Menyebabkan `find` mengembalikan `undefined` untuk `"102"`.
4. **Lupa `await` saat memanggil `tampilkanDetailKamar` atau `fetchKamarPalsu` di Soal 10:** Menyebabkan hasil tercetak `Promise { <pending> }` atau urutan log berantakan.

---

## 6. Hubungan dengan React dan API

Coba lihat kembali 10 soal yang baru saja kamu kerjakan—setiap soal adalah **komponen nyata** dari aplikasi web profesional:
- Soal 1 (`map`) = merender daftar kartu kamar di halaman utama.
- Soal 2 & 7 (`filter` + `sort`) = fitur filter pencarian & urutkan harga di sidebar.
- Soal 3 (`find` + `?.`) = halaman detail kamar ketika pengguna mengklik satu kartu.
- Soal 4 & 5 (`reduce`) = kartu statistik di dashboard admin hotel.
- Soal 6 (`includes` + `some`) = badge fasilitas & notifikasi pembayaran tertunda.
- Soal 8 (Immutability) = tombol ubah status kamar di React `useState`.
- Soal 9 & 10 (JSON + `async/await`) = komunikasi `fetch` ke REST API & penyimpanan `localStorage`.

Kalau kamu bisa mengerjakan 10 soal ini dengan lancar, **tidak ada lagi logika dasar React/API yang terasa asing bagimu!**

---

## 7. Latihan Bertingkat (Bonus Pengayaan — Sistem Perpustakaan Kampus)

Jika kamu ingin latihan tambahan di luar 10 soal ujian, coba 3 soal bonus dengan kasus baru **Perpustakaan Kampus ("PustakaKampus")**:

```js
const bukuPerpus = [
  { id: 1, judul: "Algoritma & Struktur Data", rak: "Komputer", dipinjam: false, denda: 0 },
  { id: 2, judul: "Basis Data Relasional", rak: "Komputer", dipinjam: true, denda: 5000 },
  { id: 3, judul: "Desain Interaksi", rak: "Desain", dipinjam: true, denda: 10000 }
];
```

### Level 1 (Mudah)
Ambil semua judul buku yang sedang `dipinjam === true` menggunakan `.filter(...).map(...)`.

<details>
<summary>Klik untuk melihat petunjuk Level 1</summary>

`bukuPerpus.filter((b) => b.dipinjam).map((b) => b.judul)`

</details>

### Level 2 (Sedang)
Hitung total seluruh `denda` di `bukuPerpus` menggunakan `reduce`.

<details>
<summary>Klik untuk melihat petunjuk Level 2</summary>

`bukuPerpus.reduce((acc, b) => acc + b.denda, 0)`

</details>

### Level 3 (Menantang)
Buat fungsi immutable `kembalikanBuku(daftar, idBuku)` yang mengubah `dipinjam` menjadi `false` dan `denda` menjadi `0` untuk buku dengan `id === idBuku`, lalu bungkus pemanggilannya dalam simulasi `async/await` dengan `delay(400)`.

<details>
<summary>Klik untuk melihat petunjuk Level 3</summary>

Gunakan `daftar.map((b) => b.id === idBuku ? { ...b, dipinjam: false, denda: 0 } : b)`.

</details>

---

## 8. Cek Pemahaman (Refleksi Akhir Fase 1)

1. **Method array mana yang kamu pilih jika ingin:** (a) mengubah bentuk tiap item, (b) mengambil sebagian item, (c) mengambil 1 item pertama, (d) meringkas jadi 1 angka/object?
2. **Kenapa di React kita dilarang memutasi array/object state secara langsung?**
3. **Apa yang harus selalu kamu tulis saat menggunakan `await` agar aplikasi tidak crash ketika server error?**
4. **Apa perbedaan cara `import` antara `export default` dan `named export`?**
5. **Jelaskan dengan kata-katamu sendiri:**
   Dari Materi 1 sampai 17, konsep mana yang awalnya paling membingungkan bagimu tapi sekarang sudah mulai terasa masuk akal? Coba jelaskan konsep itu dalam 2–3 kalimat seolah kamu sedang mengajari temanmu!

---

## 9. Ringkasan Cepat (Peta Besar JavaScript untuk React & API)

1. **Data dasar:** Pakai `const` (default) atau `let` (jika berubah), pahami 5 tipe data, dan rangkai teks dengan template literal `` `${...}` ``.
2. **Olah array:** `map` (ubah bentuk), `filter` (saring), `find` (cari 1), `reduce` (ringkas/kelompokkan), `some`/`includes` (cek boolean), `[...arr].sort()` (urutkan).
3. **Akses data aman:** Gunakan optional chaining `?.` dan nullish coalescing `??` untuk data tidak lengkap dari API.
4. **Kode ringkas & aman:** Gunakan **destructuring** untuk mengambil data dan **spread (`...`)** untuk menyalin/memperbarui secara **immutable** (wajib untuk React `useState`!).
5. **Event & fleksibilitas:** Tulis fungsi modern dengan arrow function, dan titipkan **callback** tanpa `()` pada event seperti `onClick={() => ...}`.
6. **Komunikasi API:** Gunakan `async/await` + `try/catch/finally` untuk siklus `loading` -> `data`/`error`, serta `JSON.stringify`/`JSON.parse` untuk kirim data & `localStorage`.
7. **Struktur proyek:** Pecah kode menjadi file-file kecil yang rapi dengan ES Modules (`import`/`export`).

---

## Kunci Jawaban Lengkap & Penjelasan Ujian Akhir

> Cek bagian ini hanya setelah kamu selesai mengerjakan seluruh 10 soal ya!

### Kunci Jawaban Soal 1
```js
const labelKamar = daftarKamar.map(({ nomor, tipe, hargaPerMalam }) => {
  return `Kamar ${nomor} (${tipe}) - Rp${hargaPerMalam.toLocaleString("id-ID")}/malam`;
});
console.log("Soal 1:", labelKamar);
```
**Penjelasan:** Memakai `map` + destructuring di parameter + template literal + `.toLocaleString("id-ID")`.

---

### Kunci Jawaban Soal 2
```js
const kamarCocok = daftarKamar.filter(
  (k) => k.tersedia === true && k.hargaPerMalam <= 500000 && k.kapasitas >= 2
);
console.log("Soal 2:", kamarCocok.map((k) => k.nomor));
// Output: [ '101', '102' ]
```
**Penjelasan:** Ketiga syarat digabung dengan `&&` sehingga hanya kamar `101` dan `102` yang lolos.

---

### Kunci Jawaban Soal 3
```js
const cekInfoWifi = (idInput) => {
  const kamar = daftarKamar.find((k) => k.id === Number(idInput));
  return kamar?.fasilitas?.wifi ?? "Info WiFi tidak tersedia";
};

console.log("Soal 3 (102):", cekInfoWifi("102")); // Gratis 100Mbps
console.log("Soal 3 (103):", cekInfoWifi("103")); // Info WiFi tidak tersedia
console.log("Soal 3 (999):", cekInfoWifi("999")); // Info WiFi tidak tersedia
```
**Penjelasan:** `Number(idInput)` memastikan string `"102"` cocok dengan number `102`. `kamar?.fasilitas?.wifi ?? ...` mencegah crash baik saat `fasilitas: null` (kamar 103) maupun saat kamar tidak ketemu (999).

---

### Kunci Jawaban Soal 4
```js
const totalPendapatanLunas = daftarReservasi
  .filter((r) => r.status === "Lunas")
  .reduce((acc, r) => acc + r.hargaPerMalam * r.jumlahMalam, 0);

const totalMalam = daftarReservasi.reduce((acc, r) => acc + r.jumlahMalam, 0);
const rataRataMalam =
  daftarReservasi.length > 0 ? totalMalam / daftarReservasi.length : 0;

console.log("Soal 4 Total Lunas:", totalPendapatanLunas); // 2900000
console.log("Soal 4 Rata-rata  :", rataRataMalam);        // 2
```
**Penjelasan:** Filter reservasi `"Lunas"` dulu, lalu hitung `hargaPerMalam * jumlahMalam` dengan `reduce` bernilai awal `0`.

---

### Kunci Jawaban Soal 5
```js
const jumlahPerTipe = daftarKamar.reduce((acc, kamar) => {
  const tipe = kamar.tipe;
  if (!acc[tipe]) {
    acc[tipe] = 0;
  }
  acc[tipe] = acc[tipe] + 1;
  return acc;
}, {});

console.log("Soal 5:", jumlahPerTipe);
// Output: { Standard: 2, Deluxe: 3, Suite: 1 }
```
**Penjelasan:** Mulai dari `{}`, setiap tipe yang belum ada diinisialisasi `0`, lalu ditambah `1` setiap kali ditemukan.

---

### Kunci Jawaban Soal 6
```js
const punyaKolamRenang = fasilitasHotel.includes("Kolam Renang");
const adaYangBelumBayar = daftarReservasi.some(
  (r) => r.status === "Menunggu Pembayaran"
);

console.log("Soal 6:", punyaKolamRenang, adaYangBelumBayar);
// Output: true true
```
**Penjelasan:** `includes` cocok untuk array string sederhana (`fasilitasHotel`), sedangkan `some` cocok untuk array of object (`daftarReservasi`).

---

### Kunci Jawaban Soal 7
```js
const kamarTerurut = [...daftarKamar].sort((a, b) => {
  if (a.hargaPerMalam !== b.hargaPerMalam) {
    return a.hargaPerMalam - b.hargaPerMalam; // Termurah di atas
  }
  return b.rating - a.rating; // Jika harga sama, rating tertinggi di atas
});

console.log("Soal 7 Urut:", kamarTerurut.map((k) => `${k.nomor} (${k.hargaPerMalam}, ★${k.rating})`));
console.log("Soal 7 Asli tetap 101:", daftarKamar[0].nomor);
// Output Urut:
// [
//   '104 (350000, ★4.7)',
//   '101 (350000, ★4.5)',
//   '106 (480000, ★4.6)',
//   '103 (500000, ★4.9)',
//   '102 (500000, ★4.8)',
//   '105 (950000, ★4.9)'
// ]
```
**Penjelasan:** `[...daftarKamar]` menyalin array dulu agar `daftarKamar` asli tidak berubah.

---

### Kunci Jawaban Soal 8
```js
const ubahStatusKamar = (daftar, idTarget, statusTersediaBaru) => {
  return daftar.map((kamar) =>
    kamar.id === idTarget ? { ...kamar, tersedia: statusTersediaBaru } : kamar
  );
};

const kamarSetelahUpdate = ubahStatusKamar(daftarKamar, 101, false);
console.log("Soal 8 Baru:", kamarSetelahUpdate[0].tersedia); // false
console.log("Soal 8 Asli:", daftarKamar[0].tersedia);        // true
```
**Penjelasan:** Memakai `map` + spread `{ ...kamar, tersedia: statusTersediaBaru }` sehingga object asli tidak pernah dimutasi.

---

### Kunci Jawaban Soal 9
```js
const jsonReservasi = JSON.stringify(daftarReservasi);

const parseAman = (teksJson) => {
  try {
    return JSON.parse(teksJson);
  } catch (err) {
    return [];
  }
};

console.log("Soal 9 Valid:", parseAman(jsonReservasi).length); // 4
console.log("Soal 9 Rusak:", parseAman("{rusak}"));            // []
```
**Penjelasan:** `try/catch` mencegah `SyntaxError` saat menerima string JSON yang rusak.

---

### Kunci Jawaban Soal 10
```js
const delay = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

const fetchKamarPalsu = async (idKamar) => {
  await delay(500);
  const kamar = daftarKamar.find((k) => k.id === idKamar);
  if (!kamar) {
    throw new Error(`Kamar dengan ID ${idKamar} tidak ditemukan!`);
  }
  return kamar;
};

const tampilkanDetailKamar = async (idKamar) => {
  console.log(`\nLoading detail kamar ${idKamar}...`);
  try {
    const kamar = await fetchKamarPalsu(idKamar);
    console.log(`Sukses: Kamar ${kamar.nomor} (${kamar.tipe}) - Rp${kamar.hargaPerMalam.toLocaleString("id-ID")}`);
  } catch (err) {
    console.log(`Error: ${err.message}`);
  } finally {
    console.log("Selesai memuat.");
  }
};

const jalankanUjian10 = async () => {
  await tampilkanDetailKamar(105);
  await tampilkanDetailKamar(999);
};

jalankanUjian10();
```
**Penjelasan:** Menggabungkan `delay`, `find`, `throw new Error`, `async/await`, dan `try/catch/finally` dalam satu alur lengkap.

---

### Kunci Jawaban Latihan Bonus (PustakaKampus)
```js
// Level 1
const judulDipinjam = bukuPerpus.filter((b) => b.dipinjam).map((b) => b.judul);
// [ 'Basis Data Relasional', 'Desain Interaksi' ]

// Level 2
const totalDenda = bukuPerpus.reduce((acc, b) => acc + b.denda, 0);
// 15000

// Level 3
const kembalikanBuku = (daftar, idBuku) =>
  daftar.map((b) => (b.id === idBuku ? { ...b, dipinjam: false, denda: 0 } : b));

const prosesPengembalian = async (idBuku) => {
  console.log("Memproses pengembalian...");
  await delay(400);
  const hasil = kembalikanBuku(bukuPerpus, idBuku);
  console.log("Berhasil dikembalikan:", hasil);
};
```
