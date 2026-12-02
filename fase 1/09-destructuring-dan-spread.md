# Materi 9: Destructuring dan Spread (`...`)

> **Studi Kasus Utama:** Data pesanan aplikasi ojek online (mengambil data, menggabungkan, dan memperbarui tanpa merusak data asli).

---

## 1. Gambaran Besar

Saat kamu sudah mulai menulis kode React interaktif, kamu akan melihat dua pola sintaks yang muncul hampir di **setiap baris**: tanda kurung seperti `const { nama, harga } = produk` dan tanda tiga titik seperti `{ ...pesanan, status: "Selesai" }`. Masalahnya, tanpa kedua fitur ini, kode kita jadi penuh dengan tulisan berulang (`pesanan.driver`, `pesanan.tujuan`, `pesanan.ongkir`) dan kita kesulitan memperbarui data tanpa merusak data aslinya.

**Destructuring** membuat pengambilan data dari object dan array menjadi super ringkas, sedangkan **Spread (`...`)** membuat kita bisa menyalin, menggabungkan, dan memperbarui data dengan aman. Kalau kamu tidak paham keduanya, kamu akan bingung saat membaca `props`, `useState`, dan cara memperbarui state di React nanti.

---

## 2. Analogi Dunia Nyata

Bayangkan kamu sedang mengelola **nota pesanan di aplikasi ojek online**.

- **Destructuring (Membongkar):** Bayangkan kamu menerima satu **kotak berisi paket data pesanan** (`driver`, `penumpang`, `tujuan`, `ongkir`). Daripada setiap kali butuh info kamu harus membuka kotak satu per satu (`pesanan.driver`, `pesanan.tujuan`, `pesanan.ongkir`), kamu langsung **mengeluarkan barang-barang yang dibutuhkan ke atas meja** sekaligus menjadi variabel masing-masing. Kotak aslinya tetap utuh!
- **Spread (`...` / Menebar & Menyalin):** Bayangkan **mesin fotokopi nota**.
  - Saat status pesanan berubah dari `"Menjemput"` menjadi `"Selesai"`, kamu **tidak mencoret-coret nota lama**. Kamu memfotokopi seluruh isi nota lama ke **kertas nota baru** (`{ ...pesananLama }`), lalu hanya menuliskan perubahan `status: "Selesai"` di bagian bawahnya. Nota lama tetap tersimpan rapi sebagai arsip!
  - Untuk daftar (array), spread seperti **menuang isi dua keranjang ke dalam satu keranjang baru** agar tergabung tanpa merusak keranjang aslinya.

Kita akan terus memakai analogi kotak pesanan dan mesin fotokopi nota ini sepanjang materi.

---

## 3. Konsep Inti, Langkah demi Langkah

Sebelum menulis kode, mari kenali dulu 3 istilah teknis yang akan kita pakai:

- **Destructuring:** Cara singkat membongkar isi **object** (`{ ... }`) atau **array** (`[ ... ]`) langsung ke dalam beberapa variabel sekaligus.
- **Spread Operator (`...`):** Simbol tiga titik di depan array atau object untuk **menyalin dan menebar** seluruh isinya ke dalam wadah baru.
- **Alias (Ganti Nama) & Default Value:** Fitur di dalam destructuring untuk mengganti nama variabel (memakai `:`) atau memberi nilai cadangan jika propertinya `undefined` (memakai `=`).

---

### Langkah A: Object Destructuring (Membongkar Object)

Bandingkan cara lama vs cara modern menggunakan destructuring:

```js
const pesanan = {
  id: "OJEK-01",
  driver: "Pak Agus",
  tujuan: "Stasiun Tugu",
  ongkir: 18000
};

// Cara lama (berulang-ulang menulis pesanan.)
// const driver = pesanan.driver;
// const tujuan = pesanan.tujuan;

// Cara modern (Object Destructuring)
const { driver, tujuan, ongkir, catatan = "Tidak ada catatan" } = pesanan;

console.log(`Driver  : ${driver}`);
console.log(`Tujuan  : ${tujuan}`);
console.log(`Ongkir  : Rp${ongkir}`);
console.log(`Catatan : ${catatan}`);
```

Penjelasan baris per baris:
- Baris 1–6: Object `pesanan` dengan 4 properti (tidak ada properti `catatan`).
- Baris 13: Membongkar `driver`, `tujuan`, dan `ongkir` langsung menjadi variabel. Karena `catatan` tidak ada di `pesanan`, ia otomatis mengambil **nilai cadangan (`=`)** yaitu `"Tidak ada catatan"`.
- Baris 15–18: Langsung memakai variabelnya di template literal (Materi 1) tanpa perlu menulis `pesanan.` lagi.

Output di console:
```text
Driver  : Pak Agus
Tujuan  : Stasiun Tugu
Ongkir  : Rp18000
Catatan : Tidak ada catatan
```

**Bagaimana jika ingin mengganti nama variabelnya (Alias)?**
Misalnya di object namanya `nama`, tapi kamu mau menyimpannya di variabel `namaDriver`:

```js
const driverObj = { nama: "Pak Agus", plat: "AB 1234 XY" };

// Ambil properti 'nama', simpan ke variabel baru bernama 'namaDriver'
const { nama: namaDriver, plat } = driverObj;

console.log(`${namaDriver} (${plat})`);
```

Output di console:
```text
Pak Agus (AB 1234 XY)
```

---

### Langkah B: Array Destructuring (Membongkar Array)

Berbeda dengan object yang melihat **nama key**, array destructuring mengambil data berdasarkan **urutan posisi** (pertama, kedua, dst.) dan memakai **kurung siku `[ ... ]`**:

```js
const rutePerjalanan = ["Kos Melati", "Kampus Teknik", "Stasiun Tugu"];

const [titikJemput, titikSinggah, titikTujuan] = rutePerjalanan;

console.log(`Jemput : ${titikJemput}`);
console.log(`Tujuan : ${titikTujuan}`);
```

Penjelasan baris per baris:
- Baris 1: Array berisi 3 nama lokasi secara berurutan.
- Baris 3: Item pertama masuk ke `titikJemput`, item kedua ke `titikSinggah`, item ketiga ke `titikTujuan`.
- *(Info penting: Nanti di React, `useState` memakai array destructuring persis seperti ini: `const [data, setData] = useState(...)`!)*

Output di console:
```text
Jemput : Kos Melati
Tujuan : Stasiun Tugu
```

---

### Langkah C: Spread pada Array (`[...array]`)

Di Materi 7 (`sort`), kita sudah sempat memakai `[...array]` untuk menyalin array. Ternyata spread juga bisa dipakai untuk **menambah item baru** dan **menggabungkan dua array** tanpa merusak array aslinya!

```js
const ruteAwal = ["Kos Melati", "Kampus"];
const ruteTambahan = ["Mall Jogja", "Stasiun"];

// 1. Menambah 1 item baru di akhir tanpa mengubah ruteAwal
const ruteDenganMampir = [...ruteAwal, "Indomaret"];

// 2. Menggabungkan dua array
const ruteLengkap = [...ruteAwal, ...ruteTambahan];

console.log("Rute awal     :", ruteAwal);
console.log("Rute mampir   :", ruteDenganMampir);
console.log("Rute lengkap  :", ruteLengkap);
```

Penjelasan baris per baris:
- Baris 5: Menebar isi `ruteAwal` ke array baru lalu menambahkan `"Indomaret"` di belakangnya.
- Baris 8: Menebar isi `ruteAwal` dan `ruteTambahan` ke dalam satu array gabungan baru.
- Baris 10: Membuktikan `ruteAwal` tetap berisi 2 item seperti semula!

Output di console:
```text
Rute awal     : [ 'Kos Melati', 'Kampus' ]
Rute mampir   : [ 'Kos Melati', 'Kampus', 'Indomaret' ]
Rute lengkap  : [ 'Kos Melati', 'Kampus', 'Mall Jogja', 'Stasiun' ]
```

---

### Langkah D: Spread pada Object (`{ ...object }`)

Ini adalah teknik yang **paling sering dipakai di React** untuk memperbarui sebagian data object tanpa merusak object aslinya:

```js
const pesananAwal = {
  id: "OJEK-01",
  driver: "Pak Agus",
  ongkir: 18000,
  status: "Menjemput"
};

// Membuat object baru: salin semua isi pesananAwal, lalu perbarui 'status' & tambah 'tip'
const pesananSelesai = {
  ...pesananAwal,
  status: "Selesai",
  tip: 5000
};

console.log("Pesanan awal   :", pesananAwal);
console.log("Pesanan selesai:", pesananSelesai);
```

Penjelasan baris per baris:
- Baris 9–13: `{ ...pesananAwal }` menyalin semua properti (`id`, `driver`, `ongkir`, `status`). Lalu baris `status: "Selesai"` **menimpa** nilai `status` yang lama, dan `tip: 5000` menambahkan properti baru.
- Baris 15–16: `pesananAwal` masih berstatus `"Menjemput"` dan tidak punya `tip`, sedangkan `pesananSelesai` sudah terbarui!

Output di console:
```text
Pesanan awal   : { id: 'OJEK-01', driver: 'Pak Agus', ongkir: 18000, status: 'Menjemput' }
Pesanan selesai: {
  id: 'OJEK-01',
  driver: 'Pak Agus',
  ongkir: 18000,
  status: 'Selesai',
  tip: 5000
}
```

---

## 4. Studi Kasus Utama: Data Pesanan Aplikasi Ojek Online

**Situasi:**
Kamu sedang membantu membuat logika transaksi untuk aplikasi ojek online lokal bernama **"AntarCepat"**. Data penumpang dan data driver datang dari dua sumber terpisah, lalu harus digabungkan menjadi satu object pesanan. Di tengah perjalanan, status pesanan berubah dan penumpang menambahkan tip, namun data pesanan awal tidak boleh rusak karena disimpan untuk riwayat (log) aplikasi.

---

### Tahap 1: Versi Paling Dasar

Kita gabungkan info dasar pesanan dan perbarui statusnya menggunakan spread, lalu cetak dengan destructuring.

```js
const infoPesanan = {
  id: "AC-201",
  penumpang: "Raka",
  ongkir: 15000,
  status: "Mencari Driver"
};

// Perbarui status dan tambahkan nama driver tanpa mengubah infoPesanan
const pesananAktif = {
  ...infoPesanan,
  driver: "Pak Budi",
  status: "Menuju Lokasi"
};

// Ambil data dengan destructuring
const { id, penumpang, driver, status } = pesananAktif;

console.log(`[${id}] ${penumpang} dijemput oleh ${driver} — Status: ${status}`);
```

Output di console:
```text
[AC-201] Raka dijemput oleh Pak Budi — Status: Menuju Lokasi
```

---

### Tahap 2: Versi Lebih Rapi dan Lengkap (Siap Jalan)

Sekarang kita simulasikan alur lengkap:
1. Menggabungkan data **pesanan**, **driver**, dan **promo** menggunakan spread object.
2. Menambahkan titik berhenti tambahan ke daftar rute menggunakan spread array.
3. Memperbarui status menjadi `"Selesai"` + menambahkan tip tanpa merusak data sebelumnya.
4. Membongkar hasilnya memakai destructuring (lengkap dengan alias dan nilai cadangan) lalu mencetak struk ringkasannya.

Kamu bisa langsung menjalankan kode ini di browser console atau Node.js:

```js
// 1. Data dari berbagai sumber (seperti beberapa response API)
const dataPenumpang = {
  nama: "Dina Kartika",
  jemput: "Asrama Mahasiswa",
  tujuan: "Stasiun Gambir"
};

const dataDriver = {
  nama: "Pak Hendra",
  platNomor: "B 4567 KLM",
  ratingDriver: 4.9
};

const tarif = {
  ongkir: 24000,
  diskon: 4000
};

const ruteAwal = [dataPenumpang.jemput, dataPenumpang.tujuan];

// 2. Gabungkan data driver & tarif ke dalam object pesanan (hati-hati: keduanya punya key 'nama'!)
const { nama: namaPenumpang, jemput, tujuan } = dataPenumpang;
const { nama: namaDriver, platNomor } = dataDriver;

const pesananBerjalan = {
  idPesanan: "AC-909",
  namaPenumpang,
  namaDriver,
  platNomor,
  ...tarif,
  rute: [...ruteAwal],
  status: "Dalam Perjalanan"
};

// 3. Penumpang minta mampir sebentar ke ATM, lalu perjalanan selesai dan beri tip
const pesananSelesai = {
  ...pesananBerjalan,
  rute: [jemput, "ATM Center", tujuan],
  tip: 5000,
  status: "Selesai"
};

// 4. Bongkar data pesananSelesai dengan destructuring + nilai cadangan
const {
  idPesanan,
  ongkir,
  diskon,
  tip = 0,
  status,
  rute
} = pesananSelesai;

const totalBayar = ongkir - diskon + tip;

// 5. Cetak laporan & buktikan data sebelumnya tidak berubah
console.log("====== RINGKASAN ANTARCEPAT ======");
console.log(`ID Pesanan : ${idPesanan}`);
console.log(`Penumpang  : ${namaPenumpang}`);
console.log(`Driver     : ${namaDriver} (${platNomor})`);
console.log(`Rute Akhir : ${rute.join(" -> ")}`);
console.log(`Status     : ${status}`);
console.log(`Total Bayar: Rp${totalBayar} (Ongkir Rp${ongkir} - Diskon Rp${diskon} + Tip Rp${tip})`);
console.log("==================================");
console.log("Cek status pesananBerjalan (tetap aman):", pesananBerjalan.status);
console.log("Cek ruteAwal (tetap aman):", ruteAwal);
```

Output di console:
```text
====== RINGKASAN ANTARCEPAT ======
ID Pesanan : AC-909
Penumpang  : Dina Kartika
Driver     : Pak Hendra (B 4567 KLM)
Rute Akhir : Asrama Mahasiswa -> ATM Center -> Stasiun Gambir
Status     : Selesai
Total Bayar: Rp25000 (Ongkir Rp24000 - Diskon Rp4000 + Tip Rp5000)
==================================
Cek status pesananBerjalan (tetap aman): Dalam Perjalanan
Cek ruteAwal (tetap aman): [ 'Asrama Mahasiswa', 'Stasiun Gambir' ]
```

*(Catatan kecil: di Baris 27–29, menulis `namaPenumpang,` saja adalah singkatan modern dari `namaPenumpang: namaPenumpang,` ketika nama key dan nama variabelnya sama persis!)*

---

## 5. Kesalahan Umum yang Sering Dialami Pemula

### Kesalahan 1: Salah Urutan Saat Memperbarui Properti dengan Spread Object

**Bagian ini memang sering bikin bingung.** Pada spread object, **siapa yang ditulis paling bawah/belakang, dialah yang menang (menimpa)!**

**Kode yang salah:**
```js
const pesanan = { id: 1, status: "Menjemput" };

// Salah urutan! ...pesanan ditaruh di bawah, sehingga menimpa kembali status!
const pesananBaru = {
  status: "Selesai",
  ...pesanan
};

console.log(pesananBaru.status);
```

**Hasil yang keliru:**
```text
Menjemput
```

**Penyebab:**
`status: "Selesai"` langsung ditimpa lagi oleh `status: "Menjemput"` yang berasal dari `...pesanan`.

**Versi yang benar:**
Selalu taruh `...objectLama` **di atas/depan**, baru properti yang mau diubah di bawahnya:
```js
const pesananBaru = {
  ...pesanan,
  status: "Selesai"
};
console.log(pesananBaru.status); // Output: Selesai
```

---

### Kesalahan 2: Salah Nama Properti Saat Object Destructuring

**Kode yang salah:**
```js
const driver = { namaLengkap: "Pak Agus", rating: 4.9 };

// Di object namanya 'namaLengkap', tapi dibongkar jadi 'nama'
const { nama, rating } = driver;
console.log(nama, rating);
```

**Hasil yang keliru:**
```text
undefined 4.9
```

**Penyebab:**
Object destructuring mencocokkan **nama key secara persis**. Karena tidak ada key `nama`, hasilnya `undefined`.

**Versi yang benar:**
Pakai nama key yang persis, atau gunakan alias (`:`):
```js
const { namaLengkap: nama, rating } = driver;
console.log(nama, rating); // Output: Pak Agus 4.9
```

---

### Kesalahan 3: Tertukar Kurung `{ }` dan `[ ]`

**Kode yang salah:**
```js
const rute = ["Kos", "Kampus"];
const { awal, akhir } = rute; // Salah! Array harus pakai [ ]
console.log(awal, akhir);
```

**Hasil yang keliru:**
```text
undefined undefined
```

**Versi yang benar:**
```js
const [awal, akhir] = rute;
console.log(awal, akhir); // Output: Kos Kampus
```

---

### Kesalahan 4: Mengira `{ ...obj }` Menyalin Object di Dalam Object (*Shallow Copy*)

**Bagian ini memang sering bikin bingung.** Spread `{ ...obj }` hanya menyalin **lapisan paling luar**. Kalau di dalamnya ada nested object (Materi 8), kamu harus men-spread lapisan dalamnya juga kalau mau mengubahnya.

**Kode yang salah:**
```js
const pesananAsli = {
  id: 1,
  tujuan: { kota: "Bandung" }
};

const pesananBaru = { ...pesananAsli };
pesananBaru.tujuan.kota = "Jakarta"; // Ikut mengubah pesananAsli!

console.log("Asli:", pesananAsli.tujuan.kota); // Jadi Jakarta!
```

**Versi yang benar:**
Spread juga nested object `tujuan`-nya:
```js
const pesananAsli = {
  id: 1,
  tujuan: { kota: "Bandung" }
};

const pesananBaru = {
  ...pesananAsli,
  tujuan: {
    ...pesananAsli.tujuan,
    kota: "Jakarta"
  }
};

console.log("Asli:", pesananAsli.tujuan.kota); // Tetap Bandung!
console.log("Baru:", pesananBaru.tujuan.kota); // Jakarta
```

---

## 6. Hubungan dengan React dan API

Di React, **destructuring** dan **spread** dipakai terus-menerus:
1. **Destructuring** dipakai untuk menerima `props` di komponen dan mengambil hasil `useState` (`const [pesanan, setPesanan] = useState(...)`).
2. **Spread** dipakai setiap kali kamu mau memperbarui state object atau menambah item ke state array!

```jsx
// 1. Destructuring langsung di parameter props komponen React
function KartuPesanan({ driver, tujuan, ongkir, status }) {
  return (
    <div className="p-4 border rounded">
      <h3>{`Driver: ${driver}`}</h3>
      <p>{`Tujuan: ${tujuan}`}</p>
      <p>{`Ongkir: Rp${ongkir} (${status})`}</p>
    </div>
  );
}

// 2. Cara memperbarui state di React memakai spread (tanpa merusak state lama)
// setPesanan({ ...pesanan, status: "Selesai" });
// setDaftarRute([...daftarRute, "Stasiun"]);
```

Tanpa destructuring dan spread, kode React akan terasa sangat kaku dan panjang. (Di Materi 11 nanti kita akan membahas lebih dalam *kenapa* React mewajibkan pola spread ini!)

---

## 7. Latihan Bertingkat

Untuk latihan ini, kita pakai kasus baru: **Aplikasi Booking Lapangan Futsal ("MainBareng")**.

Coba kerjakan sendiri dulu di console browser atau Node.js sebelum membuka petunjuk dan kunci jawaban di bawah!

### Level 1 (Mudah — Meniru Contoh)
Diberikan data booking lapangan futsal:
```js
const booking = {
  kode: "FUT-01",
  lapangan: "Lapangan A",
  jam: "19:00 - 20:00",
  harga: 120000
};
```
Gunakan **object destructuring** untuk membongkar `lapangan`, `jam`, dan `harga`, lalu cetak dengan template literal:
`"Booking Lapangan A pukul 19:00 - 20:00 seharga Rp120000."`

<details>
<summary>Klik untuk melihat petunjuk Level 1</summary>

Tulis `const { lapangan, jam, harga } = booking;` lalu gunakan ketiganya di dalam `console.log(...)`.

</details>

---

### Level 2 (Sedang — Mengubah dan Menggabungkan)
Diberikan dua daftar pemain dari dua kelas yang mau main futsal bareng:
```js
const timA = ["Raka", "Budi", "Eko"];
const timB = ["Dina", "Siti"];
```
1. Gabungkan `timA`, `timB`, dan satu pemain tambahan `"Andi"` ke dalam array baru bernama `semuaPemain` menggunakan **spread array**.
2. Gunakan **array destructuring** untuk mengambil nama kapten (pemain pertama) dan wakil kapten (pemain kedua) dari `semuaPemain`.
3. Cetak `semuaPemain`, `kapten`, dan `wakilKapten`.

<details>
<summary>Klik untuk melihat petunjuk Level 2</summary>

- Gabung: `const semuaPemain = [...timA, ...timB, "Andi"];`
- Destructuring: `const [kapten, wakilKapten] = semuaPemain;`

</details>

---

### Level 3 (Menantang — Memecahkan Masalah Sendiri)
Diberikan data booking awal berikut:
```js
const bookingAwal = {
  kode: "FUT-99",
  lapangan: "Lapangan B",
  harga: 150000,
  lunas: false
};
```
1. Buat object baru bernama `bookingLunas` dengan **spread** yang menyalin semua isi `bookingAwal`, mengubah `lunas` menjadi `true`, dan menambahkan properti `metodeBayar: "QRIS"`.
2. Bongkar `bookingLunas` dengan **destructuring** (ambil `kode`, `harga`, `lunas`, `metodeBayar`, dan tambahkan nilai cadangan `catatan = "Bawa bola sendiri"`).
3. Cetak ringkasan `bookingLunas` dan buktikan bahwa `bookingAwal.lunas` tetap `false`.

<details>
<summary>Klik untuk melihat petunjuk Level 3</summary>

Ingat urutan spread! Taruh `...bookingAwal` di paling atas, lalu `lunas: true` dan `metodeBayar: "QRIS"` di bawahnya.

</details>

---

## 8. Cek Pemahaman

Jawablah 5 pertanyaan berikut tanpa menjalankan kodenya terlebih dahulu:

1. **Apa yang akan tercetak? Kenapa?**
   ```js
   const user = { nama: "Budi", role: "tamu" };
   const userBaru = { role: "admin", ...user };
   console.log(userBaru.role);
   ```

2. **Apa yang akan tercetak?**
   ```js
   const warna = ["Merah", "Kuning", "Hijau"];
   const [pertama, kedua] = warna;
   console.log(kedua);
   ```

3. **Apa yang akan tercetak? Kenapa?**
   ```js
   const produk = { judul: "Sepatu", harga: 200000 };
   const { nama, diskon = 0 } = produk;
   console.log(nama, diskon);
   ```

4. **Bagaimana cara menggabungkan array `a = [1, 2]` dan `b = [3, 4]` sambil menambahkan angka `5` di belakangnya dalam 1 baris tanpa mengubah `a` dan `b`?**

5. **Jelaskan dengan kata-katamu sendiri:**
   Apa perbedaan fungsi **destructuring** dan **spread (`...`)**, dan kenapa spread sangat berguna saat kita ingin memperbarui data object/array?

---

## 9. Ringkasan Cepat (Cheat Sheet)

1. **Object destructuring (`const { a, b } = obj`)**: membongkar properti berdasarkan **nama key**.
2. Bisa memberi **nilai cadangan** (`{ catatan = "-" }`) dan **ganti nama/alias** (`{ nama: namaDriver }`).
3. **Array destructuring (`const [x, y] = arr`)**: membongkar isi array berdasarkan **urutan posisi**.
4. **Spread array (`[...arr1, ...arr2, itemBaru]`)**: menyalin, menggabungkan, atau menambah item ke array baru tanpa merusak array asli.
5. **Spread object (`{ ...objLama, status: "Baru" }`)**: menyalin object lalu menimpa/menambah properti tertentu tanpa merusak object asli.
6. **Urutan spread object penting:** taruh `...objLama` di depan/atas, dan properti yang ingin diperbarui di belakang/bawah.
7. Spread hanya menyalin lapisan luar (*shallow copy*); untuk nested object, spread juga object di dalamnya.

---

## Kunci Jawaban & Penjelasan Latihan

> Pastikan kamu sudah mencoba mengerjakan sendiri sebelum melihat bagian ini ya!

### Kunci Jawaban Level 1
```js
const booking = {
  kode: "FUT-01",
  lapangan: "Lapangan A",
  jam: "19:00 - 20:00",
  harga: 120000
};

const { lapangan, jam, harga } = booking;

console.log(`Booking ${lapangan} pukul ${jam} seharga Rp${harga}.`);
// Output: Booking Lapangan A pukul 19:00 - 20:00 seharga Rp120000.
```
**Penjelasan:** Ketiga properti dibongkar langsung sesuai nama key-nya ke dalam variabel masing-masing.

---

### Kunci Jawaban Level 2
```js
const timA = ["Raka", "Budi", "Eko"];
const timB = ["Dina", "Siti"];

const semuaPemain = [...timA, ...timB, "Andi"];
const [kapten, wakilKapten] = semuaPemain;

console.log("Semua pemain :", semuaPemain);
console.log("Kapten       :", kapten);
console.log("Wakil kapten :", wakilKapten);
// Output:
// Semua pemain : [ 'Raka', 'Budi', 'Eko', 'Dina', 'Siti', 'Andi' ]
// Kapten       : Raka
// Wakil kapten : Budi
```
**Penjelasan:** Spread `[...timA, ...timB, "Andi"]` menggabungkan semuanya ke array baru tanpa mengubah `timA` dan `timB`. Array destructuring mengambil urutan ke-1 (`Raka`) dan ke-2 (`Budi`).

---

### Kunci Jawaban Level 3
```js
const bookingAwal = {
  kode: "FUT-99",
  lapangan: "Lapangan B",
  harga: 150000,
  lunas: false
};

const bookingLunas = {
  ...bookingAwal,
  lunas: true,
  metodeBayar: "QRIS"
};

const {
  kode,
  harga,
  lunas,
  metodeBayar,
  catatan = "Bawa bola sendiri"
} = bookingLunas;

console.log(`[${kode}] Rp${harga} | Lunas: ${lunas} (${metodeBayar}) | Catatan: ${catatan}`);
console.log("Cek bookingAwal.lunas tetap:", bookingAwal.lunas);
// Output:
// [FUT-99] Rp150000 | Lunas: true (QRIS) | Catatan: Bawa bola sendiri
// Cek bookingAwal.lunas tetap: false
```
**Penjelasan:** `...bookingAwal` ditaruh di atas sehingga `lunas: true` menimpanya di object baru, sementara `bookingAwal.lunas` tetap `false`. Karena `catatan` tidak ada di object, nilai cadangan `"Bawa bola sendiri"` otomatis dipakai.

---

### Kunci Jawaban Cek Pemahaman (Nomor 1–4)
1. **`"tamu"`** — karena `...user` ditaruh di belakang, sehingga `role: "tamu"` dari `user` menimpa kembali `role: "admin"`.
2. **`"Kuning"`** — karena `kedua` mengambil item di urutan kedua pada array `warna`.
3. **`undefined 0`** — `nama` bernilai `undefined` karena di object key-nya adalah `judul` (bukan `nama`), sedangkan `diskon` memakai nilai cadangan `0`.
4. `const gabungan = [...a, ...b, 5];`
