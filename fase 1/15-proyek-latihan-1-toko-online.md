# Materi 15: Proyek Latihan 1 — Toko Online (20 Produk Dummy)

> **Studi Kasus Utama:** Membangun logika inti toko online berisi 20 produk dummy: fitur *search*, *filter* kategori, *sort* harga, tambah ke keranjang secara immutable, dan hitung total keranjang.

---

## 1. Gambaran Besar

Selamat! Kamu sudah menyelesaikan 14 materi inti JavaScript. Sekarang saatnya membuktikan bahwa kamu bukan cuma paham teori per bab, melainkan bisa **menggabungkan semuanya dalam satu proyek nyata**.

Di proyek latihan pertama ini, kita akan membangun seluruh "otak" sebuah toko online berisi 20 produk—mulai dari mencari barang, menyaring kategori, mengurutkan harga, sampai mengelola keranjang belanja. Pola logika yang kamu tulis hari ini adalah **persis 100% logika yang sama** yang nanti akan kamu pasang di belakang tampilan React saat membuat aplikasi e-commerce sungguhan.

---

## 2. Analogi Dunia Nyata

Bayangkan sebuah **supermarket modern dengan 4 meja layanan berurutan**:

1. **Meja Pencarian (`cariProduk`):** Pembeli menyebut kata kunci (misalnya `"polos"`), petugas menyaring semua rak yang namanya mengandung kata tersebut.
2. **Meja Lorong Kategori (`filterKategori`):** Pembeli memilih lorong `"Makanan"` atau `"Semua"`, petugas hanya menampilkan rak dari lorong tersebut.
3. **Meja Pengurutan (`urutkanHarga`):** Pembeli minta barang disusun dari yang paling murah ke paling mahal (tanpa mengacak-acak susunan rak gudang aslinya!).
4. **Meja Kasir (`tambahKeKeranjang` & `hitungTotalKeranjang`):** Pembeli memasukkan barang ke keranjang (kalau barang yang sama dimasukkan lagi, jumlahnya bertambah, bukan dicatat dua kali), lalu kasir menjumlahkan total barang dan total bayarnya.

Kita akan membangun keempat meja layanan ini satu per satu!

---

## 3. Konsep Inti, Langkah demi Langkah

Di proyek ini tidak ada sintaks baru yang menakutkan—kita hanya **merangkai ulang jurus-jurus dari Materi 1–14**:

- **Search (`cariProduk`):** Menggunakan `.filter()` (Materi 3) + `.toLowerCase()` + `.includes()` (Materi 4) agar pencarian tidak peduli huruf besar/kecil.
- **Filter Kategori (`filterKategori`):** Menggunakan `.filter()` dengan pengecualian khusus: jika pengguna memilih `"Semua"`, kembalikan seluruh daftar produk apa adanya!
- **Sort Harga (`urutkanHarga`):** Menggunakan `[...daftar].sort(...)` (Materi 7 & 11) agar array asli tidak ikut rusak.
- **Tambah ke Keranjang (`tambahKeKeranjang`):** Menggunakan `.find()` (Materi 4) untuk mengecek apakah barang sudah ada di keranjang:
  - Jika **sudah ada**, perbarui `qty`-nya secara **immutable** pakai `.map()` + spread `{ ...item, qty: item.qty + 1 }` (Materi 9 & 11).
  - Jika **belum ada**, tambahkan barang baru secara **immutable** pakai `[...keranjang, { ...produk, qty: 1 }]`.
- **Hitung Total Keranjang (`hitungTotalKeranjang`):** Menggunakan `.reduce()` (Materi 5) untuk menghitung `totalItem` dan `totalHarga` sekaligus.

Lihat contoh kecil alur gabungannya (*pipeline*):

```js
const contohProduk = [
  { id: 1, nama: "Kopi Arabika", kategori: "Makanan", harga: 60000 },
  { id: 2, nama: "Keripik Pisang", kategori: "Makanan", harga: 25000 },
  { id: 3, nama: "Kaos Polos", kategori: "Pakaian", harga: 65000 }
];

// Alur: Filter kategori -> Urutkan harga termurah -> Format tampilan
const hasil = contohProduk
  .filter((p) => p.kategori === "Makanan")
  .sort((a, b) => a.harga - b.harga)
  .map((p) => `${p.nama} - Rp${p.harga.toLocaleString("id-ID")}`);

console.log(hasil);
```

Penjelasan baris per baris:
- Baris 9: `.filter(...)` menyaring produk kategori `"Makanan"` (dan otomatis menghasilkan array baru, sehingga aman langsung di-`.sort()` di baris berikutnya!).
- Baris 10: `.sort((a, b) => a.harga - b.harga)` mengurutkan dari harga termurah ke termahal.
- Baris 11: `.map(...)` merapikan hasil menjadi teks siap tampil.

Output di console:
```text
[ 'Keripik Pisang - Rp25.000', 'Kopi Arabika - Rp60.000' ]
```

---

## 4. Studi Kasus Utama: Proyek Toko Online (20 Produk Dummy)

**Situasi:**
Kamu sedang membangun versi awal toko online **"KampusMart"** yang menjual 20 produk dari 4 kategori (*Elektronik*, *Pakaian*, *Aksesoris*, *Makanan*). Sebelum membuat tampilan React-nya, kamu perlu menyelesaikan 5 fungsi logika inti di bawah ini.

---

### Tahap 1: Kerangka Kode untuk Kamu Lengkapi Sendiri!

Salin seluruh kerangka kode di bawah ini ke sebuah file (misalnya `tokoOnline.js`), lalu lengkapi bagian **`// TODO`** langkah demi langkah:
- **Langkah 1:** Lengkapi `cariProduk(daftar, kataKunci)`
- **Langkah 2:** Lengkapi `filterKategori(daftar, kategori)`
- **Langkah 3:** Lengkapi `urutkanHarga(daftar, arah)` (`"termurah"` atau `"termahal"`)
- **Langkah 4:** Lengkapi `tambahKeKeranjang(keranjang, produk)` (wajib immutable!)
- **Langkah 5:** Lengkapi `hitungTotalKeranjang(keranjang)` (mengembalikan `{ totalItem, totalHarga }`)

```js
// ==========================================
// DATA DUMMY 20 PRODUK KAMPUSMART
// ==========================================
const produkKampusMart = [
  { id: 1, nama: "Mouse Wireless Silent", kategori: "Elektronik", harga: 145000, stok: 12, rating: 4.8 },
  { id: 2, nama: "Keyboard Mechanical Mini", kategori: "Elektronik", harga: 420000, stok: 7, rating: 4.9 },
  { id: 3, nama: "Headset Gaming Bass", kategori: "Elektronik", harga: 275000, stok: 5, rating: 4.6 },
  { id: 4, nama: "Powerbank 10000mAh", kategori: "Elektronik", harga: 195000, stok: 15, rating: 4.7 },
  { id: 5, nama: "Lampu Meja Belajar LED", kategori: "Elektronik", harga: 85000, stok: 0, rating: 4.5 },
  { id: 6, nama: "Kaos Polos Katun Hitam", kategori: "Pakaian", harga: 65000, stok: 25, rating: 4.6 },
  { id: 7, nama: "Hoodie Fleece Abu-Abu", kategori: "Pakaian", harga: 185000, stok: 10, rating: 4.8 },
  { id: 8, nama: "Kemeja Flanel Kotak", kategori: "Pakaian", harga: 155000, stok: 8, rating: 4.7 },
  { id: 9, nama: "Jaket Windbreaker Kampus", kategori: "Pakaian", harga: 240000, stok: 6, rating: 4.9 },
  { id: 10, nama: "Celana Chino Cream", kategori: "Pakaian", harga: 165000, stok: 9, rating: 4.5 },
  { id: 11, nama: "Totebag Kanvas Tebal", kategori: "Aksesoris", harga: 45000, stok: 30, rating: 4.7 },
  { id: 12, nama: "Topi Baseball Polos", kategori: "Aksesoris", harga: 55000, stok: 18, rating: 4.4 },
  { id: 13, nama: "Tumbler Stainless 500ml", kategori: "Aksesoris", harga: 95000, stok: 14, rating: 4.8 },
  { id: 14, nama: "Tas Laptop Anti Air", kategori: "Aksesoris", harga: 210000, stok: 11, rating: 4.9 },
  { id: 15, nama: "Dompet Kulit Minimalis", kategori: "Aksesoris", harga: 115000, stok: 0, rating: 4.6 },
  { id: 16, nama: "Kopi Bubuk Arabika 200g", kategori: "Makanan", harga: 60000, stok: 20, rating: 4.9 },
  { id: 17, nama: "Keripik Pisang Coklat", kategori: "Makanan", harga: 25000, stok: 35, rating: 4.7 },
  { id: 18, nama: "Granola Madu Sarapan", kategori: "Makanan", harga: 50000, stok: 16, rating: 4.6 },
  { id: 19, nama: "Teh Hijau Celup Premium", kategori: "Makanan", harga: 35000, stok: 22, rating: 4.5 },
  { id: 20, nama: "Coklat Batang Dark 70%", kategori: "Makanan", harga: 30000, stok: 19, rating: 4.8 }
];

// LANGKAH 1: Fungsi Search (tidak sensitif huruf besar/kecil)
const cariProduk = (daftar, kataKunci) => {
  // TODO: Saring produk yang namanya mengandung kataKunci
};

// LANGKAH 2: Fungsi Filter Kategori (jika "Semua", kembalikan seluruh daftar)
const filterKategori = (daftar, kategori) => {
  // TODO: Cek jika kategori === "Semua", lalu saring sesuai kategori
};

// LANGKAH 3: Fungsi Sort Harga ("termurah" = naik, "termahal" = turun, wajib salin array!)
const urutkanHarga = (daftar, arah = "termurah") => {
  // TODO: Salin array dengan [...daftar], lalu sort berdasarkan harga
};

// LANGKAH 4: Tambah ke Keranjang secara Immutable (jika sudah ada, qty + 1)
const tambahKeKeranjang = (keranjang, produk) => {
  // TODO: Cek pakai .find(), lalu gunakan .map() atau spread [...]
};

// LANGKAH 5: Hitung Total Item & Total Harga Keranjang
const hitungTotalKeranjang = (keranjang) => {
  // TODO: Gunakan .reduce() untuk menghitung totalItem dan totalHarga
};

// === UJI COBA KERANGKA KAMU DI SINI ===
// console.log("1. Cari 'polos':", cariProduk(produkKampusMart, "polos"));
// console.log("2. Kategori Makanan:", filterKategori(produkKampusMart, "Makanan"));
```

---

### Tahap 2: Solusi Lengkap & Rapi (Siap Jalan)

Setelah kamu mencoba melengkapi kerangka di atas, bandingkan dengan solusi lengkap berikut yang bisa langsung dijalankan di browser console atau Node.js:

```js
const produkKampusMart = [
  { id: 1, nama: "Mouse Wireless Silent", kategori: "Elektronik", harga: 145000, stok: 12, rating: 4.8 },
  { id: 2, nama: "Keyboard Mechanical Mini", kategori: "Elektronik", harga: 420000, stok: 7, rating: 4.9 },
  { id: 3, nama: "Headset Gaming Bass", kategori: "Elektronik", harga: 275000, stok: 5, rating: 4.6 },
  { id: 4, nama: "Powerbank 10000mAh", kategori: "Elektronik", harga: 195000, stok: 15, rating: 4.7 },
  { id: 5, nama: "Lampu Meja Belajar LED", kategori: "Elektronik", harga: 85000, stok: 0, rating: 4.5 },
  { id: 6, nama: "Kaos Polos Katun Hitam", kategori: "Pakaian", harga: 65000, stok: 25, rating: 4.6 },
  { id: 7, nama: "Hoodie Fleece Abu-Abu", kategori: "Pakaian", harga: 185000, stok: 10, rating: 4.8 },
  { id: 8, nama: "Kemeja Flanel Kotak", kategori: "Pakaian", harga: 155000, stok: 8, rating: 4.7 },
  { id: 9, nama: "Jaket Windbreaker Kampus", kategori: "Pakaian", harga: 240000, stok: 6, rating: 4.9 },
  { id: 10, nama: "Celana Chino Cream", kategori: "Pakaian", harga: 165000, stok: 9, rating: 4.5 },
  { id: 11, nama: "Totebag Kanvas Tebal", kategori: "Aksesoris", harga: 45000, stok: 30, rating: 4.7 },
  { id: 12, nama: "Topi Baseball Polos", kategori: "Aksesoris", harga: 55000, stok: 18, rating: 4.4 },
  { id: 13, nama: "Tumbler Stainless 500ml", kategori: "Aksesoris", harga: 95000, stok: 14, rating: 4.8 },
  { id: 14, nama: "Tas Laptop Anti Air", kategori: "Aksesoris", harga: 210000, stok: 11, rating: 4.9 },
  { id: 15, nama: "Dompet Kulit Minimalis", kategori: "Aksesoris", harga: 115000, stok: 0, rating: 4.6 },
  { id: 16, nama: "Kopi Bubuk Arabika 200g", kategori: "Makanan", harga: 60000, stok: 20, rating: 4.9 },
  { id: 17, nama: "Keripik Pisang Coklat", kategori: "Makanan", harga: 25000, stok: 35, rating: 4.7 },
  { id: 18, nama: "Granola Madu Sarapan", kategori: "Makanan", harga: 50000, stok: 16, rating: 4.6 },
  { id: 19, nama: "Teh Hijau Celup Premium", kategori: "Makanan", harga: 35000, stok: 22, rating: 4.5 },
  { id: 20, nama: "Coklat Batang Dark 70%", kategori: "Makanan", harga: 30000, stok: 19, rating: 4.8 }
];

const formatRupiah = (angka) => `Rp${angka.toLocaleString("id-ID")}`;

// 1. Fungsi Search
const cariProduk = (daftar, kataKunci) => {
  const kata = kataKunci.trim().toLowerCase();
  if (!kata) return daftar; // Jika kotak pencarian kosong, tampilkan semua
  return daftar.filter((p) => p.nama.toLowerCase().includes(kata));
};

// 2. Fungsi Filter Kategori
const filterKategori = (daftar, kategori) => {
  if (!kategori || kategori.toLowerCase() === "semua") {
    return daftar;
  }
  return daftar.filter(
    (p) => p.kategori.toLowerCase() === kategori.toLowerCase()
  );
};

// 3. Fungsi Sort Harga (Immutable)
const urutkanHarga = (daftar, arah = "termurah") => {
  return [...daftar].sort((a, b) => {
    return arah === "termahal" ? b.harga - a.harga : a.harga - b.harga;
  });
};

// 4. Fungsi Tambah ke Keranjang (Immutable)
const tambahKeKeranjang = (keranjang, produk) => {
  const sudahAda = keranjang.find((item) => item.id === produk.id);

  if (sudahAda) {
    return keranjang.map((item) =>
      item.id === produk.id ? { ...item, qty: item.qty + 1 } : item
    );
  }

  return [...keranjang, { id: produk.id, nama: produk.nama, harga: produk.harga, qty: 1 }];
};

// 5. Fungsi Hitung Total Keranjang
const hitungTotalKeranjang = (keranjang) => {
  const totalItem = keranjang.reduce((acc, item) => acc + item.qty, 0);
  const totalHarga = keranjang.reduce((acc, item) => acc + item.harga * item.qty, 0);
  return { totalItem, totalHarga };
};

// ==========================================
// SIMULASI PENGGUNAAN KAMPUSMART
// ==========================================
console.log("=== 1. SEARCH KATA 'polos' ===");
const hasilCari = cariProduk(produkKampusMart, "polos");
console.log(hasilCari.map((p) => `${p.nama} (${formatRupiah(p.harga)})`));

console.log("\n=== 2. FILTER 'Makanan' + SORT TERMURAH ===");
const makanan = filterKategori(produkKampusMart, "Makanan");
const makananTermurah = urutkanHarga(makanan, "termurah");
console.log(makananTermurah.map((p) => `${p.nama} — ${formatRupiah(p.harga)}`));

console.log("\n=== 3. SIMULASI KERANJANG BELANJA ===");
let keranjang = [];
const mouse = produkKampusMart.find((p) => p.id === 1);
const totebag = produkKampusMart.find((p) => p.id === 11);

keranjang = tambahKeKeranjang(keranjang, mouse);
keranjang = tambahKeKeranjang(keranjang, totebag);
keranjang = tambahKeKeranjang(keranjang, totebag); // Beli totebag 2 pcs!

const { totalItem, totalHarga } = hitungTotalKeranjang(keranjang);
console.log("Isi Keranjang:", keranjang);
console.log(`Ringkasan    : ${totalItem} item — Total ${formatRupiah(totalHarga)}`);
```

Output di console:
```text
=== 1. SEARCH KATA 'polos' ===
[ 'Kaos Polos Katun Hitam (Rp65.000)', 'Topi Baseball Polos (Rp55.000)' ]

=== 2. FILTER 'Makanan' + SORT TERMURAH ===
[
  'Keripik Pisang Coklat — Rp25.000',
  'Coklat Batang Dark 70% — Rp30.000',
  'Teh Hijau Celup Premium — Rp35.000',
  'Granola Madu Sarapan — Rp50.000',
  'Kopi Bubuk Arabika 200g — Rp60.000'
]

=== 3. SIMULASI KERANJANG BELANJA ===
Isi Keranjang: [
  { id: 1, nama: 'Mouse Wireless Silent', harga: 145000, qty: 1 },
  { id: 11, nama: 'Totebag Kanvas Tebal', harga: 45000, qty: 2 }
]
Ringkasan    : 3 item — Total Rp235.000
```

---

## 5. Kesalahan Umum Saat Menggabungkan Banyak Fitur

### Kesalahan 1: Lupa Menangani Kategori `"Semua"` atau Kotak Search Kosong

**Bagian ini memang sering bikin bingung.** Jika pengguna belum mengetik apa pun di search (`""`) atau memilih tab `"Semua"`, fungsi filter yang kaku bisa membuat katalog tampil **kosong melompong**!

**Versi yang benar:**
Selalu beri pengaman di awal fungsi:
```js
if (!kategori || kategori.toLowerCase() === "semua") return daftar;
```

---

### Kesalahan 2: Menambah Barang Sama ke Keranjang Tanpa Mengecek Duplikat

**Kode yang kurang tepat:**
Langsung melakukan `[...keranjang, { ...produk, qty: 1 }]` tanpa `.find()` dulu -> akibatnya saat pengguna klik "+ Keranjang" 3 kali pada barang yang sama, muncul 3 baris duplikat (bukan `qty: 3`).

**Versi yang benar:**
Cek dulu dengan `.find((item) => item.id === produk.id)`. Jika sudah ada, tambah `qty`-nya dengan `.map()` + spread!

---

### Kesalahan 3: Lupa Mengalikan `item.harga * item.qty` Saat Hitung Total

**Kode yang salah:**
```js
// Salah! Kalau qty = 2, tetap dihitung 1x harga!
const total = keranjang.reduce((acc, item) => acc + item.harga, 0);
```

**Versi yang benar:**
```js
const total = keranjang.reduce((acc, item) => acc + item.harga * item.qty, 0);
```

---

### Kesalahan 4: Lupa `.trim()` pada Input Pencarian

Jika pengguna tidak sengaja mengetik spasi di belakang (`"kopi "`), `.includes("kopi ")` bisa gagal menemukan `"Kopi Bubuk Arabika"`. Method `.trim()` menghapus spasi berlebih di awal dan akhir teks!

---

## 6. Hubungan dengan React dan API

Lihat betapa langsungnya 5 fungsi proyek ini terpakai di komponen React toko online:

```jsx
import { useState } from "react";

function HalamanToko({ produk }) {
  const [kataKunci, setKataKunci] = useState("");
  const [kategori, setKategori] = useState("Semua");
  const [urutan, setUrutan] = useState("termurah");
  const [keranjang, setKeranjang] = useState([]);

  // Gabungkan 3 fungsi yang baru kamu buat secara berurutan!
  const hasilFilter = filterKategori(produk, kategori);
  const hasilCari = cariProduk(hasilFilter, kataKunci);
  const produkTampil = urutkanHarga(hasilCari, urutan);

  const { totalItem, totalHarga } = hitungTotalKeranjang(keranjang);

  const handleTambah = (item) => {
    setKeranjang((prev) => tambahKeKeranjang(prev, item));
  };

  return (
    <div className="p-4">
      <p>{`Keranjang: ${totalItem} item (${formatRupiah(totalHarga)})`}</p>
      {/* Render produkTampil dengan .map() dan pasang onClick={() => handleTambah(item)} */}
    </div>
  );
}
```

Semua logika beratnya sudah terpisah rapi dalam fungsi-fungsi JavaScript murni, sehingga komponen React-mu jadi bersih dan gampang dibaca!

---

## 7. Latihan Bertingkat

Untuk latihan ini, kita pakai kasus baru: **Toko Buku Online ("BacaYuk")**.

```js
const katalogBuku = [
  { id: 1, judul: "Dasar JavaScript", kategori: "Pemrograman", harga: 95000, stok: 8 },
  { id: 2, judul: "React untuk Pemula", kategori: "Pemrograman", harga: 120000, stok: 0 },
  { id: 3, judul: "Filosofi Teras", kategori: "Pengembangan Diri", harga: 85000, stok: 15 },
  { id: 4, judul: "Atomic Habits", kategori: "Pengembangan Diri", harga: 110000, stok: 10 },
  { id: 5, judul: "Desain UI Modern", kategori: "Desain", harga: 105000, stok: 4 }
];
```

### Level 1 (Mudah — Meniru Contoh)
Buat fungsi `hanyaStokTersedia(daftarBuku)` yang menyaring buku dengan `stok > 0`. Uji pada `katalogBuku` dan cetak jumlah buku yang tersedia (`4`).

<details>
<summary>Klik untuk melihat petunjuk Level 1</summary>

Gunakan `daftarBuku.filter((buku) => buku.stok > 0)`.

</details>

---

### Level 2 (Sedang — Mengubah dan Menggabungkan)
Buat fungsi `hapusDariKeranjang(keranjang, idTarget)` secara **immutable** yang menghapus buku dengan `id === idTarget` menggunakan `filter`.
Uji pada:
```js
const keranjangBuku = [
  { id: 1, judul: "Dasar JavaScript", harga: 95000, qty: 1 },
  { id: 3, judul: "Filosofi Teras", harga: 85000, qty: 2 }
];
```
Hapus buku dengan `id: 1` dan pastikan `keranjangBuku` asli tetap berisi 2 item!

<details>
<summary>Klik untuk melihat petunjuk Level 2</summary>

`const hapusDariKeranjang = (keranjang, idTarget) => keranjang.filter((item) => item.id !== idTarget);`

</details>

---

### Level 3 (Menantang — Memecahkan Masalah Sendiri)
Buat fungsi `kurangiQty(keranjang, idTarget)` secara **immutable**:
- Jika item yang dicari memiliki `qty > 1`, kurangi `qty`-nya sebesar `1` (pakai `map` + spread).
- Jika item tersebut `qty === 1`, **hapus** item tersebut dari keranjang (pakai `filter`)!
Uji pada `keranjangBuku` dari Level 2:
1. Panggil `kurangiQty(keranjangBuku, 3)` -> `qty` buku id `3` berkurang dari `2` menjadi `1`.
2. Panggil `kurangiQty(keranjangBuku, 1)` -> buku id `1` (yang qty-nya `1`) langsung terhapus dari keranjang!

<details>
<summary>Klik untuk melihat petunjuk Level 3</summary>

Cari dulu itemnya dengan `const target = keranjang.find((item) => item.id === idTarget);`.
- Jika `!target`, kembalikan `keranjang`.
- Jika `target.qty === 1`, kembalikan `keranjang.filter((item) => item.id !== idTarget)`.
- Selain itu, kembalikan `keranjang.map((item) => item.id === idTarget ? { ...item, qty: item.qty - 1 } : item)`.

</details>

---

## 8. Cek Pemahaman

1. **Mengapa fungsi `cariProduk` sebaiknya memakai `.trim().toLowerCase()` pada kata kunci?**
2. **Di fungsi `tambahKeKeranjang`, kenapa kita memakai `find` dulu sebelum memutuskan pakai `map` atau spread `[...keranjang, baru]`?**
3. **Jika kita menggabungkan `filterKategori` -> `cariProduk` -> `urutkanHarga`, apakah urutan antara `filter` dan `sort` berpengaruh terhadap hasil akhirnya?**
4. **Apa yang terjadi pada `hitungTotalKeranjang` jika `keranjang` masih kosong `[]`?**
5. **Jelaskan dengan kata-katamu sendiri:**
   Mengapa memisahkan fungsi logika (search, filter, sort, keranjang) dari kode tampilan React membuat proyek lebih mudah dikelola?

---

## 9. Ringkasan Cepat (Cheat Sheet)

1. Proyek nyata adalah **gabungan sederhana** dari `filter`, `find`, `map`, `sort`, `reduce`, spread, dan immutability.
2. **Search:** `.filter((p) => p.nama.toLowerCase().includes(kata.trim().toLowerCase()))`.
3. **Filter kategori:** tangani nilai `"Semua"` atau kosong agar tidak menampilkan daftar kosong.
4. **Sort:** selalu salin dulu `[...daftar].sort(...)` agar data asli aman.
5. **Tambah ke keranjang:** cek dengan `.find()` -> kalau ada update `qty` pakai `.map()` + spread; kalau belum ada tambahkan pakai `[...keranjang, baru]`.
6. **Total keranjang:** hitung `acc + item.harga * item.qty` memakai `.reduce(..., 0)`.
7. Biasakan mengetes tiap fungsi satu per satu di console sebelum dipasang ke React!

---

## Kunci Jawaban & Penjelasan Latihan

### Kunci Jawaban Level 1
```js
const hanyaStokTersedia = (daftarBuku) => daftarBuku.filter((buku) => buku.stok > 0);

const tersedia = hanyaStokTersedia(katalogBuku);
console.log("Jumlah buku tersedia:", tersedia.length);
// Output: Jumlah buku tersedia: 4
```

### Kunci Jawaban Level 2
```js
const hapusDariKeranjang = (keranjang, idTarget) => {
  return keranjang.filter((item) => item.id !== idTarget);
};

const hasilHapus = hapusDariKeranjang(keranjangBuku, 1);
console.log("Setelah hapus:", hasilHapus);
console.log("Asli tetap   :", keranjangBuku.length); // 2
```

### Kunci Jawaban Level 3
```js
const kurangiQty = (keranjang, idTarget) => {
  const target = keranjang.find((item) => item.id === idTarget);
  if (!target) return keranjang;

  if (target.qty === 1) {
    return keranjang.filter((item) => item.id !== idTarget);
  }

  return keranjang.map((item) =>
    item.id === idTarget ? { ...item, qty: item.qty - 1 } : item
  );
};

console.log("Kurangi id 3:", kurangiQty(keranjangBuku, 3));
console.log("Kurangi id 1:", kurangiQty(keranjangBuku, 1));
```
**Penjelasan:** Jika `qty === 1`, item langsung dibuang dengan `filter`. Jika `qty > 1`, hanya `qty` item tersebut yang dikurangi `1` dengan `map` + spread tanpa merusak array asli.

### Kunci Jawaban Cek Pemahaman (Nomor 1–4)
1. `.trim()` menghapus spasi tidak sengaja di awal/akhir ketikan pengguna, dan `.toLowerCase()` membuat pencarian tidak gagal gara-gara beda huruf besar/kecil.
2. Untuk mengecek apakah produk sudah ada di keranjang: jika sudah ada kita cukup menaikkan `qty`-nya (pakai `map`), jika belum baru menambah item baru (pakai spread).
3. Hasil akhirnya tetap sama, tetapi menyaring (`filter`) **lebih dulu** sebelum `sort` lebih efisien karena `sort` jadi bekerja pada jumlah data yang lebih sedikit.
4. Tetap aman: `totalItem` bernilai `0` dan `totalHarga` bernilai `0` karena nilai awal `reduce` adalah `0`.
