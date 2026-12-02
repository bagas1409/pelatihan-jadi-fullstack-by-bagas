# Materi 7: Array Method `sort`

> **Studi Kasus Utama:** Membuat papan peringkat (leaderboard) sebuah game, termasuk urutan naik/turun dan urut berdasarkan beberapa kriteria.

---

## 1. Gambaran Besar

Saat menerima daftar data dari server (API)—seperti daftar produk, daftar skor pemain, atau daftar transaksi—urutannya sering kali masih acak. Padahal pengguna hampir selalu mengharapkan fitur pengurutan, misalnya *"Urutkan dari harga termurah"*, *"Rating tertinggi"*, atau *"Peringkat 1 sampai 10"*.

`sort` menyelesaikan masalah ini dengan menyusun ulang isi array sesuai aturan yang kamu tentukan. Kalau kamu tidak paham cara kerja `sort`—terutama dua jebakan besarnya saat mengurutkan angka dan mengubah array asli—urutan angka di aplikasimu bisa berantakan (`100` muncul sebelum `20`) dan tampilan React-mu bisa gagal memperbarui layar.

---

## 2. Analogi Dunia Nyata

Bayangkan seorang **wasit turnamen game** yang sedang menyusun **papan peringkat (leaderboard)** dari daftar peserta.

- Wasit membandingkan **dua pemain sekaligus** (sebut saja `a` dan `b`) lalu memutuskan siapa yang berhak berdiri di atas.
- Kalau wasit tidak diberi aturan penilaian khusus, ia akan mengurutkan seperti **daftar absen alfabet**—akibatnya skor `100` malah dianggap lebih kecil dari `20` karena angka depannya `"1"` datang sebelum `"2"`.
- Karena itu, kita memberi wasit **aturan pembanding** (*compare function*): misalnya skor tertinggi di atas, atau kalau skornya **seri**, pemain dengan waktu penyelesaian tercepat yang menang (**aturan penentu kedua / tie-breaker**).
- Satu peringatan penting: wasit `sort` langsung **menggeser barisan asli** di tempat! Jadi kalau kamu tidak mau urutan daftar pendaftaran aslinya rusak, kamu harus membuat **salinan daftarnya dulu** sebelum menyuruh wasit mengurutkannya.

Kita akan terus memakai analogi wasit papan peringkat ini sepanjang materi.

---

## 3. Konsep Inti, Langkah demi Langkah

Sebelum menulis kode, mari kenali 4 istilah teknis yang akan kita pakai:

- **Ascending (Naik):** Urutan dari kecil ke besar (`1, 2, 3`) atau A ke Z.
- **Descending (Turun):** Urutan dari besar ke kecil (`100, 50, 10`) atau Z ke A.
- **Compare Function (Fungsi Pembanding):** Aturan `(a, b) => ...` yang kita berikan ke `sort` untuk menentukan siapa yang ditaruh di depan.
  - Jika hasilnya **negatif (`< 0`)** -> `a` ditaruh di depan `b`.
  - Jika hasilnya **positif (`> 0`)** -> `b` ditaruh di depan `a`.
  - Jika hasilnya **`0`** -> posisi `a` dan `b` dianggap seri (tidak ditukar).
- **Salinan Array (`[...arrayAsli]`):** Cara cepat membuat fotokopi array baru sebelum di-`sort`, agar array aslinya tidak ikut berubah. (Kita akan bahas tanda `...` ini lebih dalam di Materi 9 tentang *Spread*.)

---

### Langkah A: Jebakan `sort()` Tanpa Aturan vs Mengurutkan Angka

> **Bagian ini memang sering bikin bingung.** Secara default, `sort()` tanpa parameter mengubah semua item menjadi **teks (string)** lalu mengurutkannya berdasarkan abjad!

Lihat perbedaannya:

```js
const skor = [100, 20, 5, 300, 40];

// SALAH: sort() tanpa fungsi pembanding (diurutkan seperti teks!)
const urutSalah = [...skor].sort();

// BENAR (Naik / Ascending): kecil ke besar pakai a - b
const urutNaik = [...skor].sort((a, b) => a - b);

// BENAR (Turun / Descending): besar ke kecil pakai b - a
const urutTurun = [...skor].sort((a, b) => b - a);

console.log("Asli       :", skor);
console.log("Salah      :", urutSalah);
console.log("Urut Naik  :", urutNaik);
console.log("Urut Turun :", urutTurun);
```

Penjelasan baris per baris:
- Baris 1: Daftar skor asli yang urutannya masih acak.
- Baris 4: `[...skor]` menyalin array dulu, lalu `.sort()` tanpa aturan menganggap `100` adalah teks `"100"`, sehingga `"100"` muncul sebelum `"20"`.
- Baris 7: `(a, b) => a - b` mengurutkan angka dari **kecil ke besar**. Contoh: `a = 5, b = 20` -> `5 - 20 = -15` (negatif), maka `5` ditaruh di depan `20`.
- Baris 10: `(a, b) => b - a` mengurutkan angka dari **besar ke kecil**. Contoh: `a = 20, b = 300` -> `300 - 20 = 280` (positif), maka `300` ditaruh di depan `20`.
- Baris 12–15: Mencetak keempat hasil. Karena kita memakai `[...skor]`, array `skor` yang asli tetap aman!

Output di console:
```text
Asli       : [ 100, 20, 5, 300, 40 ]
Salah      : [ 100, 20, 300, 40, 5 ]
Urut Naik  : [ 5, 20, 40, 100, 300 ]
Urut Turun : [ 300, 100, 40, 20, 5 ]
```

---

### Langkah B: Mengurutkan Teks (Abjad A–Z dan Z–A)

Untuk mengurutkan teks (seperti nama pemain), gunakan method bawaan string bernama **`.localeCompare(...)`** yang khusus dibuat untuk membandingkan urutan abjad dengan rapi:

```js
const namaPemain = ["Raka", "Dina", "Budi", "Siti"];

const urutAZ = [...namaPemain].sort((a, b) => a.localeCompare(b));
const urutZA = [...namaPemain].sort((a, b) => b.localeCompare(a));

console.log("A - Z:", urutAZ);
console.log("Z - A:", urutZA);
```

Penjelasan baris per baris:
- Baris 3: `a.localeCompare(b)` menghasilkan angka negatif jika `a` lebih dulu di kamus dibanding `b` (urutan A–Z).
- Baris 4: `b.localeCompare(a)` membalik urutannya menjadi Z–A.

Output di console:
```text
A - Z: [ 'Budi', 'Dina', 'Raka', 'Siti' ]
Z - A: [ 'Siti', 'Raka', 'Dina', 'Budi' ]
```

---

### Langkah C: Mengurutkan Array of Object Berdasarkan 1 Kriteria

Di aplikasi nyata, data berbentuk array of object. Cara mengurutkannya sama persis—tinggal ambil properti yang mau dibandingkan (`a.skor` dan `b.skor`):

```js
const pemain = [
  { nama: "Raka", skor: 1500 },
  { nama: "Dina", skor: 2400 },
  { nama: "Siti", skor: 900 }
];

// Urutkan dari skor tertinggi ke terendah
const peringkat = [...pemain].sort((a, b) => b.skor - a.skor);

console.log(peringkat);
```

Penjelasan baris per baris:
- Baris 8: Kita menyalin `pemain` dengan `[...pemain]`, lalu membandingkan `b.skor - a.skor` agar skor paling besar berada di posisi paling atas.

Output di console:
```text
[
  { nama: 'Dina', skor: 2400 },
  { nama: 'Raka', skor: 1500 },
  { nama: 'Siti', skor: 900 }
]
```

---

### Langkah D: Mengurutkan Berdasarkan Beberapa Kriteria (Tie-Breaker)

Bagaimana kalau ada **dua pemain yang skornya sama persis**? Misalnya Dina dan Budi sama-sama mendapat skor `2400`, tapi Budi menyelesaikan game dalam `80` detik sedangkan Dina `95` detik. Tentu Budi yang lebih cepat harus berada di atas Dina!

Caranya gampang: cek kriteria pertama dulu. Jika **tidak sama (`!==`)**, urutkan pakai kriteria pertama. Jika **sama**, lanjutkan ke kriteria kedua!

```js
const pemain = [
  { nama: "Dina", skor: 2400, waktuDetik: 95 },
  { nama: "Budi", skor: 2400, waktuDetik: 80 },
  { nama: "Raka", skor: 1500, waktuDetik: 120 }
];

const peringkat = [...pemain].sort((a, b) => {
  // Kriteria 1: Skor tertinggi di atas (descending)
  if (b.skor !== a.skor) {
    return b.skor - a.skor;
  }

  // Kriteria 2 (jika skor seri): Waktu tercepat di atas (ascending)
  return a.waktuDetik - b.waktuDetik;
});

console.log(peringkat);
```

Penjelasan baris per baris:
- Baris 9–11: Jika skor `a` dan `b` berbeda, langsung tentukan pemenangnya lewat `b.skor - a.skor`.
- Baris 14: Kode hanya sampai ke baris ini kalau skor mereka **seri** (`a.skor === b.skor`). Maka kita bandingkan `a.waktuDetik - b.waktuDetik` (waktu lebih kecil = lebih cepat = di atas).

Output di console:
```text
[
  { nama: 'Budi', skor: 2400, waktuDetik: 80 },
  { nama: 'Dina', skor: 2400, waktuDetik: 95 },
  { nama: 'Raka', skor: 1500, waktuDetik: 120 }
]
```

---

## 4. Studi Kasus Utama: Papan Peringkat (Leaderboard) Game

**Situasi:**
Kamu sedang membuat fitur **Leaderboard** untuk turnamen game balap online di kampus bernama **"TurboKampus"**. Dari server, kamu menerima daftar 5 pemain beserta skor akhir dan waktu penyelesaian (dalam detik). Panitia meminta papan peringkat diurutkan dari **skor tertinggi**, lalu jika ada skor yang seri, pemain dengan **waktu tercepat** berada di atas, dan dicetak lengkap dengan nomor peringkat `#1` sampai `#5`.

---

### Tahap 1: Versi Paling Dasar

Kita urutkan berdasarkan skor tertinggi saja terlebih dahulu.

```js
const dataPemain = [
  { nama: "Raka", skor: 1500, waktuDetik: 120 },
  { nama: "Dina", skor: 2400, waktuDetik: 95 },
  { nama: "Budi", skor: 2400, waktuDetik: 80 },
  { nama: "Siti", skor: 900, waktuDetik: 110 },
  { nama: "Eko", skor: 1500, waktuDetik: 105 }
];

const urutSkor = [...dataPemain].sort((a, b) => b.skor - a.skor);

console.log(urutSkor);
```

Output di console:
```text
[
  { nama: 'Dina', skor: 2400, waktuDetik: 95 },
  { nama: 'Budi', skor: 2400, waktuDetik: 80 },
  { nama: 'Raka', skor: 1500, waktuDetik: 120 },
  { nama: 'Eko', skor: 1500, waktuDetik: 105 },
  { nama: 'Siti', skor: 900, waktuDetik: 110 }
]
```
Perhatikan masalahnya: `Dina` (95 detik) masih di atas `Budi` (80 detik), dan `Raka` (120 detik) masih di atas `Eko` (105 detik)!

---

### Tahap 2: Versi Lebih Rapi dan Lengkap (Siap Jalan)

Sekarang kita tambahkan kriteria kedua (waktu tercepat), sekaligus menampilkan versi urutan nama A–Z dan mencetak papan peringkat rapi menggunakan `map` (Materi 2) + template literal (Materi 1).

*(Catatan kecil: di dalam `.map((item, index) => ...)`, parameter kedua bernama `index` adalah nomor urutan item dimulai dari `0`, jadi `index + 1` menghasilkan nomor peringkat `1, 2, 3, ...`!)*

Kamu bisa langsung menjalankan kode ini di browser console atau Node.js:

```js
// 1. Data peserta turnamen dari API
const dataPemain = [
  { nama: "Raka", skor: 1500, waktuDetik: 120 },
  { nama: "Dina", skor: 2400, waktuDetik: 95 },
  { nama: "Budi", skor: 2400, waktuDetik: 80 },
  { nama: "Siti", skor: 900, waktuDetik: 110 },
  { nama: "Eko", skor: 1500, waktuDetik: 105 }
];

// 2. Urutkan Leaderboard: Skor tertinggi dulu, lalu waktu tercepat
const leaderboard = [...dataPemain].sort((a, b) => {
  if (b.skor !== a.skor) {
    return b.skor - a.skor; // Skor besar di atas
  }
  return a.waktuDetik - b.waktuDetik; // Waktu kecil (cepat) di atas
});

// 3. Format tampilan papan peringkat dengan map + template literal
const tampilanPeringkat = leaderboard.map((pemain, index) => {
  const peringkat = index + 1;
  return `#${peringkat} ${pemain.nama} — Skor: ${pemain.skor} (${pemain.waktuDetik} detik)`;
});

// 4. Contoh tambahan: Urutkan daftar peserta berdasarkan nama (A - Z)
const urutNama = [...dataPemain]
  .sort((a, b) => a.nama.localeCompare(b.nama))
  .map((pemain) => pemain.nama);

// 5. Cetak ke console
console.log("====== LEADERBOARD TURBOKAMPUS ======");
console.log(tampilanPeringkat.join("\n"));
console.log("=====================================");
console.log("Daftar peserta (A-Z):", urutNama);
console.log("Cek data asli urutan pertama tetap:", dataPemain[0].nama);
```
*(Catatan: `.join("\n")` menggabungkan array string menjadi satu teks dengan pemisah baris baru `\n` agar tercetak rapi ke bawah.)*

Output di console:
```text
====== LEADERBOARD TURBOKAMPUS ======
#1 Budi — Skor: 2400 (80 detik)
#2 Dina — Skor: 2400 (95 detik)
#3 Eko — Skor: 1500 (105 detik)
#4 Raka — Skor: 1500 (120 detik)
#5 Siti — Skor: 900 (110 detik)
=====================================
Daftar peserta (A-Z): [ 'Budi', 'Dina', 'Eko', 'Raka', 'Siti' ]
Cek data asli urutan pertama tetap: Raka
```

Sekarang `Budi` naik ke `#1` mengalahkan `Dina`, `Eko` naik ke `#3` mengalahkan `Raka`, dan data asli `dataPemain` tetap aman di urutan awalnya!

---

## 5. Kesalahan Umum yang Sering Dialami Pemula

### Kesalahan 1: Mengurutkan Angka Pakai `.sort()` Tanpa Compare Function

**Kode yang salah:**
```js
const harga = [50000, 9000, 120000, 25000];
const urut = [...harga].sort();

console.log(urut);
```

**Hasil yang keliru:**
```text
[ 120000, 25000, 50000, 9000 ]
```

**Penyebab:**
Tanpa fungsi pembanding, angka diubah menjadi teks dan diurutkan dari karakter pertamanya (`"1"` -> `"2"` -> `"5"` -> `"9"`).

**Versi yang benar:**
```js
const harga = [50000, 9000, 120000, 25000];
const urut = [...harga].sort((a, b) => a - b);

console.log(urut); // Output: [ 9000, 25000, 50000, 120000 ]
```

---

### Kesalahan 2: Lupa Menyalin Array Sebelum `.sort()` (Merusak Data Asli)

**Bagian ini memang sering bikin bingung.** Tidak seperti `map` dan `filter`, `sort` langsung mengubah array yang dipanggilnya!

**Kode yang salah:**
```js
const skorAsli = [30, 10, 50];
const skorUrut = skorAsli.sort((a, b) => a - b);

console.log("Skor asli:", skorAsli); // Ikut berubah!
```

**Hasil yang keliru:**
```text
Skor asli: [ 10, 30, 50 ]
```

**Penyebab:**
`sort` melakukan mutasi (mengubah langsung di tempat). Di React nanti, mengubah array state langsung dengan `.sort()` bisa membuat tampilan **tidak ter-update**!

**Versi yang benar:**
Selalu salin dulu dengan `[...array]`:
```js
const skorAsli = [30, 10, 50];
const skorUrut = [...skorAsli].sort((a, b) => a - b);

console.log("Skor asli:", skorAsli); // [ 30, 10, 50 ] (tetap aman!)
console.log("Skor urut:", skorUrut); // [ 10, 30, 50 ]
```

---

### Kesalahan 3: Mengurangkan Teks (`a.nama - b.nama`) Saat Mengurutkan String

**Kode yang salah:**
```js
const pemain = [
  { nama: "Raka" },
  { nama: "Budi" },
  { nama: "Dina" }
];

const urut = [...pemain].sort((a, b) => a.nama - b.nama);
console.log(urut);
```

**Hasil yang keliru (tidak terurut):**
```text
[ { nama: 'Raka' }, { nama: 'Budi' }, { nama: 'Dina' } ]
```

**Penyebab:**
Teks tidak bisa dikurangi secara matematika (`"Raka" - "Budi"` hasilnya `NaN`!).

**Versi yang benar:**
Gunakan `.localeCompare()` untuk teks:
```js
const urut = [...pemain].sort((a, b) => a.nama.localeCompare(b.nama));
console.log(urut);
// Output: [ { nama: 'Budi' }, { nama: 'Dina' }, { nama: 'Raka' } ]
```

---

### Kesalahan 4: Tertukar Antara `a - b` dan `b - a`

Cara menghafalnya gampang:
- **`a - b`** = **A**wal ke akhir = kecil ke besar (**Naik / Ascending**).
- **`b - a`** = **B**esar dulu = besar ke kecil (**Turun / Descending**).

---

## 6. Hubungan dengan React dan API

Di React, hampir semua halaman katalog (toko online, papan peringkat, daftar tugas) punya dropdown **"Urutkan berdasarkan..."**. Di sanalah kamu akan selalu memakai pola `[...data].sort(...)` sebelum `.map(...)`:

```jsx
function PapanPeringkat() {
  // Anggap data ini diambil dari REST API
  const dataPemain = [
    { id: 1, nama: "Raka", skor: 1500 },
    { id: 2, nama: "Budi", skor: 2400 },
    { id: 3, nama: "Siti", skor: 900 }
  ];

  // Anggap pilihan pengguna dari dropdown ("tertinggi" atau "terendah")
  const urutan = "tertinggi";

  // WAJIB salin dulu dengan [...dataPemain] agar state/data asli tidak rusak!
  const pemainTerurut = [...dataPemain].sort((a, b) => {
    if (urutan === "tertinggi") {
      return b.skor - a.skor;
    }
    return a.skor - b.skor;
  });

  return (
    <div className="space-y-2">
      <h2>Leaderboard ({urutan})</h2>
      {pemainTerurut.map((p, index) => (
        <div key={p.id} className="p-3 border rounded flex justify-between">
          <span>{`#${index + 1} ${p.nama}`}</span>
          <span className="font-bold">{`${p.skor} poin`}</span>
        </div>
      ))}
    </div>
  );
}
```

---

## 7. Latihan Bertingkat

Untuk latihan ini, kita pakai kasus baru: **Aplikasi Pencari Tiket Pesawat ("TerbangYuk")**.

Coba kerjakan sendiri dulu di console browser atau Node.js sebelum membuka petunjuk dan kunci jawaban di bawah!

### Level 1 (Mudah — Meniru Contoh)
Diberikan daftar harga tiket pesawat (dalam rupiah):
```js
const hargaTiket = [1200000, 850000, 2100000, 950000, 750000];
```
Gunakan `[...hargaTiket].sort(...)` untuk mengurutkan harga dari **termurah ke termahal** (naik). Simpan ke variabel `tiketTermurah`, lalu cetak `tiketTermurah` dan `hargaTiket` (pastikan yang asli tidak berubah!).

Output yang diharapkan:
```text
Termurah: [ 750000, 850000, 950000, 1200000, 2100000 ]
Asli    : [ 1200000, 850000, 2100000, 950000, 750000 ]
```

<details>
<summary>Klik untuk melihat petunjuk Level 1</summary>

Untuk kecil ke besar (termurah ke termahal), gunakan `(a, b) => a - b`.

</details>

---

### Level 2 (Sedang — Mengubah dan Menggabungkan)
Diberikan daftar maskapai beserta rating layanannya:
```js
const daftarPenerbangan = [
  { maskapai: "Garuda", harga: 1500000, durasiMenit: 90, rating: 4.8 },
  { maskapai: "Citilink", harga: 950000, durasiMenit: 100, rating: 4.4 },
  { maskapai: "Pelita", harga: 950000, durasiMenit: 85, rating: 4.6 },
  { maskapai: "AirAsia", harga: 800000, durasiMenit: 110, rating: 4.2 }
];
```
1. Urutkan `daftarPenerbangan` dari **rating tertinggi ke terendah** tanpa merusak array asli. Simpan ke variabel `urutRating`.
2. Urutkan juga berdasarkan **nama maskapai A–Z**. Simpan ke variabel `urutMaskapai`.
Cetak keduanya ke console.

<details>
<summary>Klik untuk melihat petunjuk Level 2</summary>

- Rating tertinggi ke terendah: `b.rating - a.rating`.
- Nama maskapai A–Z: `a.maskapai.localeCompare(b.maskapai)`.

</details>

---

### Level 3 (Menantang — Memecahkan Masalah Sendiri)
Masih menggunakan `daftarPenerbangan` dari Level 2 di atas:
Pengguna ingin mencari penerbangan dengan 2 kriteria:
1. **Harga termurah di atas** (kecil ke besar).
2. Jika harganya **sama** (seperti Citilink dan Pelita yang sama-sama Rp950.000), pilih yang **durasi penerbangannya lebih cepat** (`durasiMenit` lebih kecil di atas).
3. Sambungkan hasilnya dengan `.map(...)` untuk mencetak daftar rapi:
   `"AirAsia - Rp800000 (110 menit)"`, dst.

Output yang diharapkan:
```text
[
  'AirAsia - Rp800000 (110 menit)',
  'Pelita - Rp950000 (85 menit)',
  'Citilink - Rp950000 (100 menit)',
  'Garuda - Rp1500000 (90 menit)'
]
```

<details>
<summary>Klik untuk melihat petunjuk Level 3</summary>

Di dalam `.sort((a, b) => { ... })`:
- Jika `a.harga !== b.harga`, kembalikan `a.harga - b.harga`.
- Jika sama, kembalikan `a.durasiMenit - b.durasiMenit`.
Lalu sambung dengan `.map((item) => ...)`.

</details>

---

## 8. Cek Pemahaman

Jawablah 5 pertanyaan berikut tanpa menjalankan kodenya terlebih dahulu:

1. **Apa yang akan tercetak? Kenapa?**
   ```js
   const angka = [10, 2, 100, 30];
   console.log([...angka].sort());
   ```

2. **Apa isi `asli` pada baris terakhir? Kenapa?**
   ```js
   const asli = [5, 1, 9];
   const hasil = asli.sort((a, b) => a - b);
   console.log(asli);
   ```

3. **Manakah yang mengurutkan angka dari BESAR ke KECIL: `(a, b) => a - b` atau `(a, b) => b - a`?**

4. **Bagaimana cara mengurutkan array object berdasarkan nama secara abjad A–Z?**
   ```js
   const produk = [{ nama: "Tas" }, { nama: "Buku" }, { nama: "Pena" }];
   ```

5. **Jelaskan dengan kata-katamu sendiri:**
   Mengapa kita selalu disarankan menulis `[...arrayAsli].sort(...)` daripada langsung `arrayAsli.sort(...)`, terutama jika nanti dipakai di React?

---

## 9. Ringkasan Cepat (Cheat Sheet)

1. **`sort`** digunakan untuk mengurutkan isi array (angka, teks, atau object).
2. **Jangan pernah panggil `.sort()` kosong untuk angka** — karena angka akan diurutkan seperti teks (`100` sebelum `20`).
3. **Urut angka naik (kecil -> besar):** `(a, b) => a - b`.
4. **Urut angka turun (besar -> kecil):** `(a, b) => b - a`.
5. **Urut teks A–Z:** `(a, b) => a.localeCompare(b)` (balik `b` dan `a` untuk Z–A).
6. **Multi-kriteria (tie-breaker):** cek `if (kriteria1TidakSama) return ...;`, lalu kembalikan perbandingan kriteria kedua di bawahnya.
7. **`sort` mengubah array asli!** Selalu salin dulu pakai **`[...arrayAsli].sort(...)`** agar data asli (dan state React) tetap aman.

---

## Kunci Jawaban & Penjelasan Latihan

> Pastikan kamu sudah mencoba mengerjakan sendiri sebelum melihat bagian ini ya!

### Kunci Jawaban Level 1
```js
const hargaTiket = [1200000, 850000, 2100000, 950000, 750000];

const tiketTermurah = [...hargaTiket].sort((a, b) => a - b);

console.log("Termurah:", tiketTermurah);
console.log("Asli    :", hargaTiket);
```
**Penjelasan:** `[...hargaTiket]` membuat salinan array dulu, lalu `(a, b) => a - b` mengurutkannya dari angka terkecil ke terbesar tanpa mengubah `hargaTiket`.

---

### Kunci Jawaban Level 2
```js
const daftarPenerbangan = [
  { maskapai: "Garuda", harga: 1500000, durasiMenit: 90, rating: 4.8 },
  { maskapai: "Citilink", harga: 950000, durasiMenit: 100, rating: 4.4 },
  { maskapai: "Pelita", harga: 950000, durasiMenit: 85, rating: 4.6 },
  { maskapai: "AirAsia", harga: 800000, durasiMenit: 110, rating: 4.2 }
];

const urutRating = [...daftarPenerbangan].sort((a, b) => b.rating - a.rating);
const urutMaskapai = [...daftarPenerbangan].sort((a, b) =>
  a.maskapai.localeCompare(b.maskapai)
);

console.log("Urut Rating Tertinggi:", urutRating);
console.log("Urut Nama Maskapai A-Z:", urutMaskapai);
```
**Penjelasan:** `b.rating - a.rating` menempatkan rating tertinggi (`4.8`) di awal, sedangkan `a.maskapai.localeCompare(b.maskapai)` mengurutkan nama maskapai sesuai abjad (`AirAsia`, `Citilink`, `Garuda`, `Pelita`).

---

### Kunci Jawaban Level 3
```js
const daftarPenerbangan = [
  { maskapai: "Garuda", harga: 1500000, durasiMenit: 90, rating: 4.8 },
  { maskapai: "Citilink", harga: 950000, durasiMenit: 100, rating: 4.4 },
  { maskapai: "Pelita", harga: 950000, durasiMenit: 85, rating: 4.6 },
  { maskapai: "AirAsia", harga: 800000, durasiMenit: 110, rating: 4.2 }
];

const rekomendasiTerbaik = [...daftarPenerbangan]
  .sort((a, b) => {
    if (a.harga !== b.harga) {
      return a.harga - b.harga; // Kriteria 1: harga termurah
    }
    return a.durasiMenit - b.durasiMenit; // Kriteria 2: durasi tercepat
  })
  .map((item) => `${item.maskapai} - Rp${item.harga} (${item.durasiMenit} menit)`);

console.log(rekomendasiTerbaik);
// Output:
// [
//   'AirAsia - Rp800000 (110 menit)',
//   'Pelita - Rp950000 (85 menit)',
//   'Citilink - Rp950000 (100 menit)',
//   'Garuda - Rp1500000 (90 menit)'
// ]
```
**Penjelasan:** `AirAsia` paling murah sehingga di posisi pertama. `Pelita` dan `Citilink` sama-sama Rp950.000, sehingga `if (a.harga !== b.harga)` dilewati dan tie-breaker `a.durasiMenit - b.durasiMenit` menempatkan `Pelita` (85 menit) di atas `Citilink` (100 menit).

---

### Kunci Jawaban Cek Pemahaman (Nomor 1–4)
1. **`[ 10, 100, 2, 30 ]`** — karena `.sort()` tanpa compare function mengubah angka menjadi teks dan mengurutkannya secara alfabet.
2. **`[ 1, 5, 9 ]`** — karena `.sort()` mengubah langsung array asli (`asli`) di tempat jika tidak disalin terlebih dahulu.
3. **`(a, b) => b - a`** (descending: besar ke kecil).
4. `[...produk].sort((a, b) => a.nama.localeCompare(b.nama))`.
