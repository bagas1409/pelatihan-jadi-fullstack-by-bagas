# Fase 2 — Materi 5: List Rendering dengan `key` yang Benar

> **Studi Kasus Utama:** Daftar notifikasi aplikasi bank — termasuk peragaan langsung kenapa `key` harus unik & stabil, dan kenapa memakai `index` sebagai `key` bisa membuat isi input tertukar saat item dihapus.

---

## 1. Gambaran Besar

Hampir setiap halaman aplikasi modern menampilkan daftar data yang jumlahnya dinamis: daftar notifikasi bank, daftar produk, daftar komentar, atau daftar transaksi. Di React, kita menampilkan daftar tersebut dengan menggabungkan `.map()` dari Fase 1 dengan JSX.

Tapi ada satu hal krusial yang sering diremehkan pemula: atribut **`key`**. Kalau kamu asal memasang `key` (misalnya selalu memakai `index` array atau `Math.random()`), aplikasi mungkin kelihatannya jalan di awal, tetapi begitu ada item yang dihapus, ditambah di atas, atau diurutkan ulang—terutama pada data yang datang dari API—tampilan dan isi input di dalam list bisa **tertukar secara misterius**!

---

## 2. Analogi Dunia Nyata

Bayangkan **3 nasabah yang sedang duduk berjejer di ruang tunggu bank**: Andi di **Kursi 0**, Bella di **Kursi 1**, dan Candra di **Kursi 2**. Kamu menempelkan catatan *"Tagihan bermasalah"* pada Andi.

- **Memakai `index` sebagai `key`** ibarat petugas React mengenali nasabah berdasarkan **nomor kursinya** (`0, 1, 2`). Saat Andi (Kursi 0) selesai dan pulang, Bella otomatis bergeser ke Kursi 0 dan Candra ke Kursi 1. Petugas React melihat, *"Oh, Kursi 0 masih ada!"* — akibatnya **catatan *"Tagihan bermasalah"* milik Andi malah menempel di Bella**!
- **Memakai `id` unik sebagai `key`** ibarat petugas React mengenali nasabah berdasarkan **Nomor KTP (`id`)** yang melekat permanen pada masing-masing orang. Saat Andi pulang, catatan milik Andi ikut hilang bersama Andi, dan data Bella tidak tertukar sedikit pun!

Kita akan terus memakai analogi nomor kursi (`index`) vs nomor KTP (`id`) ini sepanjang materi.

---

## 3. Konsep Inti, Langkah demi Langkah

Sebelum menulis kode, kenali dulu 2 istilah teknis React di materi ini:

- **List Rendering:** Teknik mengubah array data menjadi array elemen JSX menggunakan `.map()` (ingat Fase 1: `.map()` mengubah setiap item array menjadi bentuk baru).
- **`key`:** Atribut spesial milik React (bukan untuk HTML) yang dipasang pada **elemen terluar** di dalam `.map()` agar React tahu persis item mana yang ditambah, diubah, atau dihapus saat *re-render*. Syarat wajib `key`:
  1. **Unik** di antara saudara-saudaranya dalam list yang sama.
  2. **Stabil** (tidak berubah-ubah tiap kali posisi bergeser atau komponen re-render).

---

### Langkah A: Merender Array dengan `.map()` dan `key={item.id}`

```jsx
const notifikasi = [
  { id: "ntf-1", judul: "Transfer Masuk Rp500.000", waktu: "09:10" },
  { id: "ntf-2", judul: "Pembayaran QRIS Kopi Rp25.000", waktu: "10:30" },
  { id: "ntf-3", judul: "Tagihan Listrik Rp150.000", waktu: "12:00" }
];

function ListSederhana() {
  return (
    <ul className="p-6 space-y-2">
      {notifikasi.map((item) => (
        <li
          key={item.id}
          className="p-3 bg-white border rounded-lg flex justify-between"
        >
          <span>{item.judul}</span>
          <span className="text-xs text-gray-400">{item.waktu}</span>
        </li>
      ))}
    </ul>
  );
}
```

Penjelasan baris per baris:
- Baris 10: Memanggil `.map()` pada array `notifikasi`.
- Baris 12: `key={item.id}` dipasang pada tag `<li>` karena `<li>` adalah **elemen terluar** yang dikembalikan oleh `.map()`.
- Baris 15–16: Menampilkan `item.judul` dan `item.waktu` di setiap baris.

**Yang muncul di layar browser:**
Tiga kotak putih berjejer ke bawah menampilkan masing-masing judul notifikasi di kiri dan jam di kanan, tanpa peringatan apa pun di browser console.

> **Apa yang terjadi di balik layar?**
> 1. React menjalankan `ListSederhana()` dan memproses `.map()` menghasilkan 3 elemen `<li>`.
> 2. React mencatat peta identitas internal: `"ntf-1"` -> elemen 1, `"ntf-2"` -> elemen 2, `"ntf-3"` -> elemen 3.
> 3. Nanti saat ada 1 notifikasi dihapus, React cukup mencocokkan `key` untuk menghapus **hanya 1 elemen `<li>` itu saja** tanpa mengganggu elemen lainnya!

---

### Langkah B: Memahami Bug `key={index}` Secara Nyata!

> **Bagian ini memang sering bikin bingung.** Banyak pemula bertanya, *"Aku pakai `key={index}` kok nggak ada error merah di console?"*
> Betul—tidak ada error merah, tapi ada **bug tersembunyi** saat item punya state internal atau `<input>` lalu ada item yang dihapus dari atas/tengah!

Lihat apa yang terjadi ketika kita punya daftar 3 notifikasi dengan kotak `<input placeholder="Catatan..." />` di tiap baris:
- Kamu mengetik `"Cek bukti transfer"` di kotak input **Notifikasi 1** (`id: "ntf-1"`).
- Lalu kamu mengklik **Hapus** pada **Notifikasi 1**.
- **Jika `key={index}`:** React melihat index `0` masih ada (sekarang diisi Notifikasi 2), jadi kotak input lama di index `0` **dipertahankan**! Akibatnya tulisan `"Cek bukti transfer"` sekarang malah pindah ke **Notifikasi 2**!
- **Jika `key={item.id}`:** React melihat key `"ntf-1"` hilang, sehingga elemen beserta kotak inputnya **benar-benar dihapus**, dan Notifikasi 2 tetap bersih!

*(Kapan `index` masih boleh dipakai? Hanya jika daftarnya 100% statis—tidak pernah ditambah, dihapus, difilter, atau diurutkan ulang. Tapi sebagai kebiasaan baik: **selalu pakai `id` unik**!)*

---

## 4. Studi Kasus Utama: Daftar Notifikasi Aplikasi Bank ("BankKampus Mobile")

**Situasi:**
Kamu sedang membangun halaman **Notifikasi Transaksi** untuk aplikasi mobile banking **"BankKampus Mobile"**. Setiap notifikasi punya tombol **Hapus** dan satu kotak **Catatan Pribadi** (misalnya untuk menandai *"Uang kos"* atau *"Split bill"*). Di bagian atas, kita sediakan tombol **Mode `key`** supaya kamu bisa **membuktikan sendiri bug `key={index}` vs `key={item.id}`** langsung di browser!

---

### Tahap 1: Versi Paling Dasar

Hanya merender 3 notifikasi statis memakai `.map()` dan `key={item.id}` (seperti Langkah A).

---

### Tahap 2: Versi Lebih Rapi & Lengkap dengan Peragaan Bug (Siap Tempel ke Vite + Tailwind!)

Kita buat 3 file rapi:
1. `src/components/ItemNotifikasi.jsx` — komponen satu baris notifikasi (punya input catatan sendiri).
2. `src/components/DaftarNotifikasi.jsx` — mengelola state array notifikasi, tombol hapus (memakai `.filter()` dari Fase 1!), tombol reset, dan sakelar perbandingan `key={item.id}` vs `key={index}`.
3. `src/App.jsx` — halaman utama.

**1. File: `src/components/ItemNotifikasi.jsx`**
```jsx
function ItemNotifikasi({ notif, onHapus }) {
  return (
    <div className="p-4 bg-white border border-gray-200 rounded-xl shadow-sm space-y-2">
      <div className="flex items-start justify-between gap-3">
        <div>
          <span
            className={`inline-block px-2 py-0.5 text-xs font-semibold rounded-full mb-1 ${
              notif.tipe === "masuk"
                ? "bg-green-100 text-green-700"
                : "bg-red-100 text-red-700"
            }`}
          >
            {notif.tipe === "masuk" ? "Dana Masuk" : "Pengeluaran"}
          </span>
          <h3 className="font-semibold text-gray-900 text-sm">{notif.judul}</h3>
          <p className="text-xs text-gray-400">{notif.waktu}</p>
        </div>

        <button
          onClick={() => onHapus(notif.id)}
          className="px-2.5 py-1 text-xs font-medium text-red-600 bg-red-50 rounded-lg hover:bg-red-100"
        >
          Hapus
        </button>
      </div>

      {/* Input catatan ini sengaja berdiri sendiri di dalam item untuk memperagakan efek key! */}
      <input
        type="text"
        placeholder={`Tulis catatan untuk "${notif.judul}"...`}
        className="w-full border border-gray-200 rounded-lg px-3 py-1.5 text-xs bg-gray-50"
      />
    </div>
  );
}

export default ItemNotifikasi;
```

**2. File: `src/components/DaftarNotifikasi.jsx`**
```jsx
import { useState } from "react";
import ItemNotifikasi from "./ItemNotifikasi";

const dataAwalNotifikasi = [
  { id: "ntf-101", judul: "Transfer Masuk Rp500.000", waktu: "09:15", tipe: "masuk" },
  { id: "ntf-102", judul: "QRIS Kopi Senja Rp25.000", waktu: "11:40", tipe: "keluar" },
  { id: "ntf-103", judul: "Bayar WiFi Kos Rp100.000", waktu: "14:05", tipe: "keluar" }
];

function DaftarNotifikasi() {
  const [notifikasi, setNotifikasi] = useState(dataAwalNotifikasi);
  const [pakaiIndexBug, setPakaiIndexBug] = useState(false);

  const handleHapus = (idTarget) => {
    // Memakai .filter() agar immutable (Fase 1)
    setNotifikasi((prev) => prev.filter((item) => item.id !== idTarget));
  };

  const handleReset = () => {
    setNotifikasi(dataAwalNotifikasi);
  };

  return (
    <div className="space-y-4">
      {/* Header & Sakelar Eksperimen Bug Key */}
      <div className="p-4 bg-white border border-gray-200 rounded-xl shadow-sm space-y-3">
        <div className="flex items-center justify-between">
          <div>
            <h1 className="text-lg font-bold text-gray-900">BankKampus Mobile</h1>
            <p className="text-xs text-gray-500">
              Total notifikasi: {notifikasi.length}
            </p>
          </div>
          <button
            onClick={handleReset}
            className="px-3 py-1.5 text-xs bg-gray-100 hover:bg-gray-200 rounded-lg font-medium"
          >
            Reset Daftar
          </button>
        </div>

        <div className="flex items-center justify-between pt-2 border-t text-xs">
          <span>
            Mode key aktif:{" "}
            <strong className={pakaiIndexBug ? "text-red-600" : "text-green-600"}>
              {pakaiIndexBug ? "key={index} (ADA BUG!)" : "key={item.id} (BENAR)"}
            </strong>
          </span>
          <button
            onClick={() => setPakaiIndexBug((prev) => !prev)}
            className="px-2.5 py-1 bg-blue-50 text-blue-700 rounded-lg font-medium hover:bg-blue-100"
          >
            Ganti Mode Key
          </button>
        </div>
      </div>

      {/* Daftar Notifikasi atau Pesan Kosong */}
      {notifikasi.length === 0 ? (
        <div className="p-8 text-center bg-white border rounded-xl text-sm text-gray-500">
          🎉 Semua notifikasi sudah dibersihkan!
        </div>
      ) : (
        <div className="space-y-3">
          {notifikasi.map((item, index) => (
            <ItemNotifikasi
              key={pakaiIndexBug ? index : item.id}
              notif={item}
              onHapus={handleHapus}
            />
          ))}
        </div>
      )}
    </div>
  );
}

export default DaftarNotifikasi;
```

**3. File: `src/App.jsx`**
```jsx
import DaftarNotifikasi from "./components/DaftarNotifikasi";

function App() {
  return (
    <div className="min-h-screen bg-gray-100 p-6">
      <div className="max-w-md mx-auto">
        <DaftarNotifikasi />
      </div>
    </div>
  );
}

export default App;
```

---

### Tebak Dulu!
Coba bayangkan eksperimen ini sebelum menjalankannya di browser:
1. Kamu klik **Ganti Mode Key** agar menjadi **`key={index} (ADA BUG!)`**. Lalu kamu ketik `"Uang bulanan"` di kotak catatan **notifikasi pertama** (*Transfer Masuk Rp500.000*), kemudian kamu klik **Hapus** pada notifikasi pertama itu. Ke mana perginya tulisan `"Uang bulanan"`?
2. Sekarang kamu klik **Reset Daftar**, ganti ke mode **`key={item.id} (BENAR)`**, ulangi langkah yang sama. Apa yang terjadi sekarang?

**Jawaban:**
1. Pada mode **`key={index}`**, tulisan `"Uang bulanan"` **TIDAK HILANG**, melainkan **pindah menempel ke *QRIS Kopi Senja Rp25.000***! Karena React mengira elemen di index `0` masih orang yang sama!
2. Pada mode **`key={item.id}`**, tulisan `"Uang bulanan"` **ikut terhapus bersih** bersama *Transfer Masuk Rp500.000*, dan *QRIS Kopi Senja* tetap bersih kosong!

**Tampilan & perilaku akhir di layar browser:**
Tampilan mobile banking yang rapi dengan 3 kartu notifikasi ber-badge hijau/merah. Begitu semua notifikasi dihapus, muncul kotak kosong `"🎉 Semua notifikasi sudah dibersihkan!"`.

---

## 5. Kesalahan Umum yang Sering Dialami Pemula

### Kesalahan 1: Lupa Memasang `key` di Dalam `.map()`

**Kode yang salah:**
```jsx
{notifikasi.map((item) => (
  <div>{item.judul}</div> // Lupa key!
))}
```

**Gejala di console:**
Peringatan merah: `Warning: Each child in a list should have a unique "key" prop.`

**Versi yang benar:** Selalu pasang `key={item.id}` pada elemen terluar di dalam `.map()`.

---

### Kesalahan 2: Memakai `Math.random()` Sebagai `key`

**Kode yang salah:**
```jsx
{notifikasi.map((item) => (
  <ItemNotifikasi key={Math.random()} notif={item} />
))}
```

**Gejala di layar:**
Setiap kali komponen *re-render*, semua item hancur dan dibuat ulang dari nol—akibatnya **kursor input selalu hilang (keluar fokus)** dan isi input terhapus setiap kali ada perubahan state!

**Penyebab:** `Math.random()` menghasilkan angka baru di setiap render sehingga tidak **stabil**.

**Versi yang benar:** Gunakan `item.id` yang tetap dari data (atau buat ID sekali saat data ditambahkan menggunakan `crypto.randomUUID()`).

---

### Kesalahan 3: Menaruh `key` di Dalam Komponen Anak, Bukan di Dalam `.map()`

**Kode yang salah:**
```jsx
// Di DaftarNotifikasi.jsx:
{notifikasi.map((item) => (
  <ItemNotifikasi notif={item} /> // ❌ Tidak ada key di sini!
))}

// Di ItemNotifikasi.jsx:
function ItemNotifikasi({ notif }) {
  return <div key={notif.id}>...</div>; // ❌ Salah tempat!
}
```

**Penyebab:** `key` harus ditaruh tepat di **elemen yang langsung berada di dalam `.map()`**.

**Versi yang benar:** `<ItemNotifikasi key={item.id} notif={item} />`.

---

### Kesalahan 4: Mencoba Membaca `key` di Dalam `props` Anak

React memakai `key` hanya untuk kebutuhan internalnya dan **tidak meneruskannya ke `props`**. Jika komponen anak butuh `id`-nya, kirimkan juga sebagai prop biasa: `<ItemNotifikasi key={item.id} id={item.id} notif={item} />`.

---

## 6. Hubungan dengan API

Setiap data daftar yang kamu ambil dari database lewat REST API (seperti daftar transaksi, produk, atau postingan) hampir selalu sudah memiliki kolom `id` unik (seperti `id: 101` atau `_id: "65a..."`). Kamu tinggal langsung memakainya sebagai `key`:

```jsx
function DaftarTransaksiApi({ transaksi }) {
  return (
    <div className="space-y-2">
      {transaksi.map((trx) => (
        <div key={trx.id} className="p-3 border rounded-lg">
          <p className="font-medium">{trx.keterangan}</p>
          <p className="text-sm text-gray-500">Rp{trx.nominal.toLocaleString("id-ID")}</p>
        </div>
      ))}
    </div>
  );
}
```

---

## 7. Latihan Bertingkat

Untuk latihan ini, kita pakai kasus baru: **Daftar Antrean Pasien Klinik Kampus ("KlinikSehat")**.

### Level 1 (Mudah — Meniru Contoh)
Diberikan data awal pasien:
```js
const pasienAwal = [
  { id: "P-01", nama: "Andi Pratama", keluhan: "Demam" },
  { id: "P-02", nama: "Bella Sari", keluhan: "Sakit Kepala" },
  { id: "P-03", nama: "Candra Wijaya", keluhan: "Flu & Batuk" }
];
```
Buat komponen `AntreanKlinik` yang merender daftar pasien tersebut menggunakan `.map()` dengan `key={pasien.id}` dalam kartu rapi.

<details>
<summary>Klik untuk melihat petunjuk Level 1</summary>

Simpan `pasienAwal` ke `useState(pasienAwal)` atau langsung render dengan `pasienAwal.map((pasien) => <div key={pasien.id}>...</div>)`.

</details>

---

### Level 2 (Sedang — Mengubah dan Menggabungkan)
Kembangkan `AntreanKlinik`:
1. Simpan daftar pasien di `useState`.
2. Tambahkan tombol **"Selesai Diperiksa"** pada setiap kartu pasien yang menghapus pasien tersebut dari daftar memakai `.filter()`.
3. Jika semua pasien sudah selesai (`antrean.length === 0`), tampilkan pesan `"Tidak ada antrean pasien saat ini."` (pakai conditional rendering dari Materi 4!).

<details>
<summary>Klik untuk melihat petunjuk Level 2</summary>

`const handleSelesai = (id) => setAntrean((prev) => prev.filter((p) => p.id !== id));`

</details>

---

### Level 3 (Menantang — Memecahkan Masalah Sendiri)
Tanpa kerangka kode, pecah `AntreanKlinik` menjadi 2 komponen (`KartuPasien.jsx` dan `AntreanKlinik.jsx`):
1. Di `AntreanKlinik.jsx`, tambahkan tombol **"+ Tambah Pasien Darurat"** yang menambahkan pasien baru di **urutan paling atas** (`[pasienBaru, ...prev]`) dengan ID unik menggunakan `crypto.randomUUID()`.
2. Di `KartuPasien.jsx`, sertakan input kecil `"Catatan dokter..."` agar kamu bisa mengetes bahwa saat pasien darurat masuk di paling atas, catatan dokter pada pasien lain **tidak tertukar** berkat `key={pasien.id}`!

<details>
<summary>Klik untuk melihat petunjuk Level 3</summary>

Buat pasien baru:
```js
const pasienBaru = {
  id: crypto.randomUUID(),
  nama: "Pasien Darurat",
  keluhan: "Prioritas"
};
setAntrean((prev) => [pasienBaru, ...prev]);
```

</details>

---

## 8. Cek Pemahaman

1. **Sebutkan 2 syarat wajib agar sebuah nilai cocok dijadikan `key` di React!**
2. **Kenapa memakai `key={Math.random()}` sangat buruk untuk performa dan UX, terutama jika di dalam list ada `<input>`?**
3. **Di mana posisi yang benar untuk meletakkan prop `key`: di dalam `.map()` pada `<ItemNotifikasi key={item.id} />`, atau di dalam tag `<div>` di file `ItemNotifikasi.jsx`?**
4. **Kapan `key={index}` masih dianggap aman dipakai?**
5. **Jelaskan dengan kata-katamu sendiri:**
   Kenapa menghapus item pertama pada daftar yang memakai `key={index}` bisa membuat isi input di item pertama malah pindah ke item kedua?

---

## 9. Ringkasan Cepat (Cheat Sheet)

1. Render array di JSX menggunakan **`.map()`**, dan **wajib** pasang prop **`key`** pada elemen terluar di dalam `.map()`.
2. `key` harus **unik** (di antara saudara dalam list) dan **stabil** (tidak berubah antar render).
3. **Selalu gunakan `item.id`** (dari data/API) sebagai `key`—hindari `index` jika daftar bisa ditambah, dihapus, atau diurutkan ulang.
4. **Jangan pernah pakai `Math.random()`** sebagai `key` karena memaksa React menghancurkan dan membuat ulang komponen di tiap render.
5. Jika membuat data baru di frontend tanpa backend, buat ID unik memakai **`crypto.randomUUID()`**.
6. React tidak meneruskan `key` ke `props` komponen anak—kirim prop terpisah (misalnya `id={item.id}`) jika anak membutuhkannya.
7. Gabungkan list rendering dengan conditional rendering (`list.length === 0 ? <PesanKosong /> : ...`) untuk menangani daftar kosong dengan rapi.

---

### Materi Berikutnya
Di **Materi 6**, kita akan belajar **Controlled Input (`value` + `onChange`)**. Kenapa urutannya begini? Di Materi 5 tadi, `<input>` catatan di dalam kartu notifikasi masih menyimpan teksnya sendiri di browser (*uncontrolled*). Untuk formulir nyata (pencarian, registrasi dengan banyak kolom, dropdown, checkbox, radio), kita perlu **mengontrol penuh semua input memakai state React** agar mudah divalidasi, di-reset, dan dikirim ke API!

---

## Kunci Jawaban & Penjelasan Latihan

### Kunci Jawaban Level 1 & 2
```jsx
import { useState } from "react";

const pasienAwal = [
  { id: "P-01", nama: "Andi Pratama", keluhan: "Demam" },
  { id: "P-02", nama: "Bella Sari", keluhan: "Sakit Kepala" },
  { id: "P-03", nama: "Candra Wijaya", keluhan: "Flu & Batuk" }
];

function AntreanKlinik() {
  const [antrean, setAntrean] = useState(pasienAwal);

  const handleSelesai = (idTarget) => {
    setAntrean((prev) => prev.filter((p) => p.id !== idTarget));
  };

  return (
    <div className="p-6 max-w-md mx-auto space-y-3">
      <h2 className="text-lg font-bold">Antrean KlinikSehat ({antrean.length})</h2>

      {antrean.length === 0 ? (
        <p className="p-4 bg-white border rounded-xl text-sm text-gray-500 text-center">
          Tidak ada antrean pasien saat ini.
        </p>
      ) : (
        antrean.map((pasien) => (
          <div
            key={pasien.id}
            className="p-4 bg-white border rounded-xl flex justify-between items-center"
          >
            <div>
              <p className="font-semibold text-sm">{pasien.nama}</p>
              <p className="text-xs text-gray-500">Keluhan: {pasien.keluhan}</p>
            </div>
            <button
              onClick={() => handleSelesai(pasien.id)}
              className="px-3 py-1.5 bg-green-600 text-white text-xs rounded-lg"
            >
              Selesai Diperiksa
            </button>
          </div>
        ))
      )}
    </div>
  );
}

export default AntreanKlinik;
```

---

### Kunci Jawaban Level 3

**`src/components/KartuPasien.jsx`**
```jsx
function KartuPasien({ pasien, onSelesai }) {
  return (
    <div className="p-4 bg-white border rounded-xl space-y-2">
      <div className="flex justify-between items-center">
        <div>
          <p className="font-semibold text-sm">{pasien.nama}</p>
          <p className="text-xs text-gray-500">Keluhan: {pasien.keluhan}</p>
        </div>
        <button
          onClick={() => onSelesai(pasien.id)}
          className="px-3 py-1 bg-green-600 text-white text-xs rounded-lg"
        >
          Selesai
        </button>
      </div>
      <input
        type="text"
        placeholder="Catatan dokter..."
        className="w-full border rounded-lg px-2.5 py-1 text-xs bg-gray-50"
      />
    </div>
  );
}

export default KartuPasien;
```

**`src/components/AntreanKlinik.jsx`**
```jsx
import { useState } from "react";
import KartuPasien from "./KartuPasien";

function AntreanKlinik() {
  const [antrean, setAntrean] = useState([
    { id: "P-01", nama: "Andi Pratama", keluhan: "Demam" },
    { id: "P-02", nama: "Bella Sari", keluhan: "Sakit Kepala" }
  ]);

  const handleTambahDarurat = () => {
    const pasienBaru = {
      id: crypto.randomUUID(),
      nama: "Pasien Darurat",
      keluhan: "Prioritas"
    };
    setAntrean((prev) => [pasienBaru, ...prev]);
  };

  const handleSelesai = (id) => {
    setAntrean((prev) => prev.filter((p) => p.id !== id));
  };

  return (
    <div className="p-6 max-w-md mx-auto space-y-3">
      <div className="flex justify-between items-center">
        <h2 className="font-bold text-lg">KlinikSehat</h2>
        <button
          onClick={handleTambahDarurat}
          className="px-3 py-1.5 bg-red-600 text-white text-xs font-semibold rounded-lg"
        >
          + Pasien Darurat
        </button>
      </div>

      {antrean.map((pasien) => (
        <KartuPasien key={pasien.id} pasien={pasien} onSelesai={handleSelesai} />
      ))}
    </div>
  );
}

export default AntreanKlinik;
```

---

### Kunci Jawaban Cek Pemahaman (Nomor 1–4)
1. **Unik** (tidak ada duplikat di list yang sama) dan **stabil** (tidak berubah saat re-render atau posisi bergeser).
2. Karena setiap render angkanya berubah, React mengira semua item adalah komponen baru -> menghancurkan dan membuat ulang semua DOM, sehingga fokus dan isi `<input>` hilang!
3. Tepat di dalam `.map()` pada `<ItemNotifikasi key={item.id} />`.
4. Hanya jika daftarnya **100% statis** (tidak pernah ditambah, dihapus, difilter, atau diurutkan ulang).
