# Fase 2 — Materi 4: Conditional Rendering (`cond && <X />`, Ternary, Early Return)

> **Studi Kasus Utama:** Halaman pembayaran e-commerce yang menampilkan tombol, pesan, dan banner berbeda sesuai kondisi (belum login, keranjang kosong, stok habis, pembayaran berhasil) — termasuk jebakan angka `0` pada `&&`.

---

## 1. Gambaran Besar

Di aplikasi web nyata, tampilan di layar tidak pernah selalu sama setiap saat. Saat pengguna belum login, halaman pembayaran harus menampilkan tombol *"Masuk Dulu"*; saat keranjang kosong, harus muncul pesan *"Keranjang masih kosong"*; saat stok habis, tombol bayar harus nonaktif; dan saat pembayaran selesai, seluruh halaman berubah menjadi layar sukses.

**Conditional rendering** adalah teknik di React untuk menampilkan atau menyembunyikan elemen JSX berdasarkan kondisi `state` atau `props`. Kalau kamu tidak menguasai teknik ini—termasuk jebakan klasik angka `0` pada `&&`—tampilan aplikasimu akan berantakan, terutama nanti saat kamu harus menangani 4 kondisi data dari API (*loading*, *error*, *data kosong*, dan *data siap*).

---

## 2. Analogi Dunia Nyata

Bayangkan **papan informasi di meja kasir sebuah toko**:

- **Ternary (`kondisi ? <A /> : <B />`)** seperti **papan bolak-balik di pintu toko**. Sisi satu bertuliskan `"BUKA"`, sisi lainnya `"TUTUP"`. Selalu ada **satu dari dua pilihan** yang tampil.
- **Logical AND (`kondisi && <X />`)** seperti **stiker promo tambahan di kaca kasir**. Jika syarat terpenuhi (`true`), stiker *"Gratis Ongkir!"* ditempel; jika tidak (`false`), kaca dibiarkan bersih (tidak menampilkan apa-apa).
- **Early Return (`if (...) return <X />;`)** seperti **layar penuh "Terima Kasih" di mesin ATM/kasir**. Begitu transaksi selesai, mesin langsung mengganti seluruh layar dengan struk sukses dan tidak lagi menampilkan menu belanja di belakangnya.

Kita akan terus memakai analogi papan informasi meja kasir ini sepanjang materi.

---

## 3. Konsep Inti, Langkah demi Langkah

Sebelum menulis kode, kenali dulu 2 aturan penting di JSX:
- Di dalam kurung kurawal `{ ... }` JSX, kamu **TIDAK BOLEH** menulis `if / else` langsung (karena `if` bukan ekspresi yang menghasilkan nilai). Sebagai gantinya, kita memakai **ternary (`? :`)** atau **`&&`**, atau menaruh `if` **di luar `return`** (*early return*).
- React secara otomatis **tidak menampilkan apa-apa** jika di dalam `{ ... }` nilainya adalah `true`, `false`, `null`, atau `undefined`. **Pengecualian berbahaya: angka `0` TETAP DICETAK oleh React!**

---

### Langkah A: Ternary Operator (`kondisi ? <A /> : <B />`)

Pakai ternary jika kamu punya **2 pilihan tampilan** (tampilkan A atau tampilkan B).

```jsx
import { useState } from "react";

function StatusLogin() {
  const [sudahLogin, setSudahLogin] = useState(false);

  return (
    <div className="p-6 space-y-3">
      {sudahLogin ? (
        <p className="text-green-600 font-semibold">Selamat datang kembali, Dina!</p>
      ) : (
        <p className="text-red-600 font-semibold">Silakan login untuk melanjutkan.</p>
      )}

      <button
        onClick={() => setSudahLogin((prev) => !prev)}
        className="px-4 py-2 bg-blue-600 text-white rounded-lg text-sm"
      >
        {sudahLogin ? "Logout" : "Login Sekarang"}
      </button>
    </div>
  );
}
```

Penjelasan baris per baris:
- Baris 4: State `sudahLogin` bernilai awal `false`.
- Baris 8–12: Jika `sudahLogin` bernilai `true`, tampilkan `<p>` hijau; jika `false`, tampilkan `<p>` merah.
- Baris 18: Ternary juga bisa dipakai langsung untuk mengganti teks di dalam tombol (`"Logout"` vs `"Login Sekarang"`).

**Yang muncul di layar browser:**
Awalnya tampil teks merah `"Silakan login untuk melanjutkan."` dan tombol biru `"Login Sekarang"`. Saat tombol diklik, teks langsung berganti menjadi hijau `"Selamat datang kembali, Dina!"` dan teks tombol berubah menjadi `"Logout"`.

> **Apa yang terjadi di balik layar?**
> 1. Pengguna klik tombol `"Login Sekarang"`.
> 2. `onClick` menjalankan `setSudahLogin((prev) => !prev)` -> state berubah `false` menjadi `true`.
> 3. React melakukan **re-render** pada `StatusLogin()`.
> 4. Kedua ternary mengevaluasi `true` -> JSX baru mengembalikan teks hijau dan tombol `"Logout"`.
> 5. Layar browser langsung diperbarui!

---

### Langkah B: Logical AND (`kondisi && <X />`) dan Jebakan Angka `0`

Pakai `&&` jika kamu ingin **menampilkan sesuatu saat kondisi `true`, dan tidak menampilkan apa-apa saat `false`**.

> **Bagian ini memang sering bikin bingung: Jebakan Angka `0`!**
> Di JavaScript, `0 && <p>Ada item</p>` **tidak** mengembalikan `false`, melainkan mengembalikan angka **`0`**! Dan karena React tetap mencetak angka `0` ke layar, muncullah angka `0` nyasar yang aneh!

```jsx
import { useState } from "react";

function BannerKeranjang() {
  const [jumlahItem, setJumlahItem] = useState(0);

  return (
    <div className="p-6 space-y-3">
      {/* ❌ SALAH: Saat jumlahItem === 0, angka "0" ikut muncul di layar! */}
      {/* {jumlahItem && <p>Kamu punya {jumlahItem} barang di keranjang.</p>} */}

      {/* ✅ BENAR: Pastikan sisi kiri berupa Boolean (jumlahItem > 0)! */}
      {jumlahItem > 0 && (
        <p className="p-3 bg-blue-50 text-blue-700 rounded-lg">
          Kamu punya <strong>{jumlahItem}</strong> barang di keranjang.
        </p>
      )}

      <button
        onClick={() => setJumlahItem((prev) => prev + 1)}
        className="px-4 py-2 bg-gray-800 text-white rounded-lg text-sm"
      >
        + Tambah Barang (Sekarang: {jumlahItem})
      </button>
    </div>
  );
}
```

Penjelasan baris per baris:
- Baris 9 (dikomentari): Jika diaktifkan saat `jumlahItem === 0`, layar menampilkan angka `0` mentah!
- Baris 12: `jumlahItem > 0` menghasilkan boolean `false` (saat `0`) atau `true` (saat `>= 1`). Karena `false` diabaikan React, layar bersih tanpa angka `0` nyasar!

**Yang muncul di layar browser:**
Awalnya hanya ada tombol hitam `+ Tambah Barang (Sekarang: 0)` tanpa banner biru dan tanpa angka `0` nyasar. Begitu tombol diklik sekali, banner biru *"Kamu punya 1 barang di keranjang."* langsung muncul!

> **Apa yang terjadi di balik layar?**
> Klik tombol -> `setJumlahItem` ubah `0` jadi `1` -> React re-render -> `1 > 0` bernilai `true` -> `true && <p>...</p>` menghasilkan elemen `<p>` -> banner biru muncul di layar!

---

### Langkah C: Early Return (`if (...) return <X />;`)

Jika ada kondisi besar yang mengubah **seluruh isi halaman** (misalnya pembayaran sudah berhasil), jangan paksakan memakai ternary raksasa di dalam `return`. Pakailah **early return** di atas `return` utama:

```jsx
function LayarHasil({ berhasil }) {
  if (berhasil) {
    return (
      <div className="p-6 bg-green-50 border border-green-200 rounded-xl text-center">
        <h2 className="text-xl font-bold text-green-700">Pembayaran Berhasil! 🎉</h2>
        <p className="text-sm text-green-600 mt-1">Pesananmu sedang dikemas.</p>
      </div>
    );
  }

  // Kode di bawah ini hanya jalan jika berhasil === false
  return <p className="p-6 text-gray-600">Menunggu pembayaran...</p>;
}
```

Penjelasan: Jika `berhasil` bernilai `true`, fungsi langsung keluar (*return*) dengan kotak hijau dan tidak pernah menyentuh `return` di bawahnya. Kodenya jadi sangat bersih!

---

## 4. Studi Kasus Utama: Halaman Pembayaran E-Commerce ("CheckoutKu")

**Situasi:**
Kamu sedang membangun **Halaman Pembayaran (Checkout)** untuk toko online **"CheckoutKu"**. Halaman ini harus menampilkan banner, pesan, dan status tombol bayar yang berbeda untuk 4 kondisi nyata: **belum login**, **keranjang kosong**, **stok habis**, dan **pembayaran berhasil**. Supaya kamu bisa langsung menguji semua kondisi di browser, kita sediakan panel kontrol simulasi di bagian atas halaman.

---

### Tahap 1: Versi Paling Dasar

Hanya mengecek 1 kondisi (sudah login atau belum) menggunakan ternary operator (seperti Langkah A).

---

### Tahap 2: Versi Lebih Rapi & Lengkap (Siap Tempel ke Vite + Tailwind!)

Kita buat 2 file:
1. `src/components/HalamanPembayaran.jsx` — menggabungkan *early return*, *ternary*, dan `&&` (bebas jebakan angka `0`!).
2. `src/App.jsx` — pembungkus utama.

**1. File: `src/components/HalamanPembayaran.jsx`**
```jsx
import { useState } from "react";

function HalamanPembayaran() {
  const [sudahLogin, setSudahLogin] = useState(true);
  const [jumlahItem, setJumlahItem] = useState(2);
  const [stokTersedia, setStokTersedia] = useState(true);
  const [sudahBayar, setSudahBayar] = useState(false);

  const hargaSatuan = 75000;
  const totalBayar = jumlahItem * hargaSatuan;
  const bisaBayar = sudahLogin && jumlahItem > 0 && stokTersedia;

  const handleBayar = () => {
    if (bisaBayar) {
      setSudahBayar(true);
    }
  };

  const handleReset = () => {
    setSudahBayar(false);
    setJumlahItem(2);
    setStokTersedia(true);
    setSudahLogin(true);
  };

  // EARLY RETURN: Jika pembayaran sudah berhasil, langsung tampilkan layar sukses penuh!
  if (sudahBayar) {
    return (
      <div className="bg-white p-8 rounded-2xl border border-green-200 shadow-sm text-center space-y-4">
        <div className="text-4xl">✅</div>
        <h2 className="text-2xl font-bold text-green-700">Pembayaran Berhasil!</h2>
        <p className="text-sm text-gray-600">
          Terima kasih telah membayar <strong>Rp{totalBayar.toLocaleString("id-ID")}</strong> untuk{" "}
          {jumlahItem} barang.
        </p>
        <button
          onClick={handleReset}
          className="px-5 py-2.5 bg-green-600 text-white rounded-lg text-sm font-semibold hover:bg-green-700"
        >
          Belanja Lagi
        </button>
      </div>
    );
  }

  return (
    <div className="bg-white p-6 rounded-2xl border border-gray-200 shadow-sm space-y-5">
      <h1 className="text-xl font-bold text-gray-900">Checkout — CheckoutKu</h1>

      {/* Panel Kontrol Simulasi (untuk mengetes semua kondisi langsung di browser!) */}
      <div className="p-3 bg-gray-50 rounded-xl border border-gray-200 space-y-2">
        <p className="text-xs font-semibold uppercase text-gray-500">
          Panel Simulasi Kondisi:
        </p>
        <div className="flex flex-wrap gap-2 text-xs">
          <button
            onClick={() => setSudahLogin((prev) => !prev)}
            className="px-2.5 py-1.5 rounded border bg-white hover:bg-gray-100"
          >
            Login: <strong>{sudahLogin ? "Sudah" : "Belum"}</strong>
          </button>
          <button
            onClick={() => setJumlahItem((prev) => (prev > 0 ? 0 : 2))}
            className="px-2.5 py-1.5 rounded border bg-white hover:bg-gray-100"
          >
            Item: <strong>{jumlahItem}</strong>
          </button>
          <button
            onClick={() => setStokTersedia((prev) => !prev)}
            className="px-2.5 py-1.5 rounded border bg-white hover:bg-gray-100"
          >
            Stok: <strong>{stokTersedia ? "Ada" : "Habis"}</strong>
          </button>
        </div>
      </div>

      {/* KONDISI 1: Banner jika belum login (pakai &&) */}
      {!sudahLogin && (
        <div className="p-3 bg-yellow-50 border border-yellow-200 rounded-lg text-sm text-yellow-800">
          ⚠️ Kamu belum login. Silakan masuk terlebih dahulu untuk membayar.
        </div>
      )}

      {/* KONDISI 2: Banner jika keranjang kosong (aman dari jebakan 0!) */}
      {jumlahItem === 0 && (
        <div className="p-3 bg-gray-100 border border-gray-300 rounded-lg text-sm text-gray-700">
          🛒 Keranjang belanjamu masih kosong.
        </div>
      )}

      {/* KONDISI 3: Banner jika barang ada tapi stok habis */}
      {jumlahItem > 0 && !stokTersedia && (
        <div className="p-3 bg-red-50 border border-red-200 rounded-lg text-sm text-red-700">
          ❌ Maaf, stok barang di keranjangmu sedang habis.
        </div>
      )}

      {/* Ringkasan Belanja (hanya tampil jika jumlahItem > 0) */}
      {jumlahItem > 0 && (
        <div className="p-4 bg-blue-50/50 rounded-xl border border-blue-100 flex justify-between items-center">
          <div>
            <p className="text-sm font-medium text-gray-800">Kaos Kampus Premium</p>
            <p className="text-xs text-gray-500">
              {jumlahItem} pcs × Rp{hargaSatuan.toLocaleString("id-ID")}
            </p>
          </div>
          <p className="text-lg font-bold text-blue-700">
            Rp{totalBayar.toLocaleString("id-ID")}
          </p>
        </div>
      )}

      {/* Tombol Aksi Utama (pakai ternary) */}
      {!sudahLogin ? (
        <button
          onClick={() => setSudahLogin(true)}
          className="w-full py-3 bg-yellow-500 text-white font-semibold rounded-xl hover:bg-yellow-600"
        >
          Login untuk Melanjutkan
        </button>
      ) : (
        <button
          onClick={handleBayar}
          disabled={!bisaBayar}
          className="w-full py-3 bg-blue-600 text-white font-semibold rounded-xl hover:bg-blue-700 disabled:bg-gray-300 disabled:cursor-not-allowed"
        >
          {bisaBayar
            ? `Bayar Sekarang (Rp${totalBayar.toLocaleString("id-ID")})`
            : "Tidak Dapat Melanjutkan Pembayaran"}
        </button>
      )}
    </div>
  );
}

export default HalamanPembayaran;
```

**2. File: `src/App.jsx`**
```jsx
import HalamanPembayaran from "./components/HalamanPembayaran";

function App() {
  return (
    <div className="min-h-screen bg-gray-100 flex items-center justify-center p-6">
      <div className="w-full max-w-md">
        <HalamanPembayaran />
      </div>
    </div>
  );
}

export default App;
```

---

### Tebak Dulu!
Sebelum menjalankan kode di atas, coba jawab 2 pertanyaan ini:
1. Jika di Panel Simulasi kamu mengubah **Item: 0** dan **Stok: Habis**, apakah banner merah *"Maaf, stok barang di keranjangmu sedang habis"* ikut muncul?
2. Saat semua kondisi normal (sudah login, item 2, stok ada), apa yang terjadi ketika kamu klik **Bayar Sekarang**?

**Jawaban:**
1. **Tidak muncul!** Karena syarat banner merah adalah `jumlahItem > 0 && !stokTersedia`. Kalau keranjang kosong (`0`), masuk akal hanya banner *"Keranjang belanjamu masih kosong"* yang tampil.
2. `setSudahBayar(true)` dijalankan -> React re-render -> masuk ke blok **early return** `if (sudahBayar)` -> seluruh formulir checkout langsung berganti menjadi layar hijau *"Pembayaran Berhasil!"* dengan tombol *"Belanja Lagi"*.

**Tampilan & perilaku akhir di layar browser:**
Halaman checkout bersih di tengah layar. Kamu bisa menekan tombol simulasi *Login*, *Item*, dan *Stok* untuk melihat banner peringatan kuning/abu-abu/merah muncul dan menghilang seketika, serta tombol utama otomatis berubah teks/warna atau menjadi nonaktif!

---

## 5. Kesalahan Umum yang Sering Dialami Pemula

### Kesalahan 1: Jebakan Angka `0` pada Operator `&&`

**Kode yang salah:**
```jsx
const [pesanBaru, setPesanBaru] = useState(0);

return (
  <div>
    {pesanBaru && <span>Kamu punya {pesanBaru} pesan baru!</span>}
  </div>
);
```

**Gejala di layar:**
Di layar muncul angka **`0`** sendirian yang sangat mengganggu!

**Penyebab:**
`0 && <span>...</span>` dievaluasi JavaScript menjadi `0`, dan React tetap merender angka `0`.

**Versi yang benar:**
Ubah sisi kiri menjadi **Boolean** (`pesanBaru > 0` atau `Boolean(pesanBaru)`):
```jsx
{pesanBaru > 0 && <span>Kamu punya {pesanBaru} pesan baru!</span>}
```

---

### Kesalahan 2: Menulis `if / else` Langsung di Dalam `{ ... }` JSX

**Kode yang salah:**
```jsx
return (
  <div>
    {if (sudahLogin) { <p>Halo!</p> }}
  </div>
);
```

**Gejala di console:**
`SyntaxError: Unexpected token 'if'`

**Penyebab:**
Kurung kurawal `{ ... }` di JSX hanya menerima **expression** (sesuatu yang menghasilkan nilai, seperti ternary atau `&&`), bukan **statement** (`if`, `for`).

**Versi yang benar:**
Gunakan ternary `{sudahLogin ? <p>Halo!</p> : null}` atau `&&` `{sudahLogin && <p>Halo!</p>}`, atau taruh `if` di luar `return`.

---

### Kesalahan 3: Ternary Bersarang Berlapis-lapis di Dalam JSX

**Kode yang kurang rapi:**
```jsx
{loading ? <p>Loading</p> : error ? <p>Error</p> : data.length === 0 ? <p>Kosong</p> : <p>Ada</p>}
```
Susah dibaca dan gampang salah kurung!

**Versi yang benar:**
Gunakan **early return** berurutan sebelum `return` utama:
```jsx
if (loading) return <p>Loading...</p>;
if (error) return <p>Error: {error}</p>;
if (data.length === 0) return <p>Data masih kosong.</p>;
return <p>Data siap ditampilkan!</p>;
```

---

### Kesalahan 4: Lupa Menulis `null` di Cabang Else pada Ternary

Jika kamu cuma mau menampilkan sesuatu saat kondisi `true` dan tidak mau menampilkan apa-apa saat `false`, pakai `&&` (`kondisi && <X />`), bukan `kondisi ? <X />` tanpa `: null` (karena ternary tanpa `:` langsung `SyntaxError`).

---

## 6. Hubungan dengan API

Pola **early return** di conditional rendering adalah standar emas untuk menangani 4 kondisi data REST API di React:

```jsx
function DaftarProdukApi({ loading, error, produk }) {
  if (loading) {
    return <p className="text-gray-500">Sedang memuat produk dari server...</p>;
  }

  if (error) {
    return <p className="text-red-600">Terjadi kesalahan: {error}</p>;
  }

  if (produk.length === 0) {
    return <p className="text-gray-600">Belum ada produk tersedia.</p>;
  }

  return (
    <div>
      <p>Menampilkan {produk.length} produk siap dibeli!</p>
    </div>
  );
}
```

---

## 7. Latihan Bertingkat

Untuk latihan ini, kita pakai kasus baru: **Halaman Status Ujian Online Kampus ("UjianKu")**.

### Level 1 (Mudah — Meniru Contoh)
Buat komponen `KartuAksesUjian` dengan state boolean `sudahMulai` (nilai awal `false`).
- Gunakan **ternary**: jika `sudahMulai === false`, tampilkan `"Ujian belum dimulai."`; jika `true`, tampilkan `"Ujian sedang berlangsung! Kerjakan dengan jujur."`.
- Sediakan 1 tombol untuk mengubah `sudahMulai` antara `true` dan `false`.

<details>
<summary>Klik untuk melihat petunjuk Level 1</summary>

Gunakan `{sudahMulai ? <p>...</p> : <p>...</p>}` dan `onClick={() => setSudahMulai((prev) => !prev)}`.

</details>

---

### Level 2 (Sedang — Mengubah dan Menggabungkan)
Buat komponen `PanelRaguRagu` dengan state angka `jumlahRagu` (nilai awal `0`):
- Tampilkan banner kuning *"Kamu masih punya X soal yang ditandai ragu-ragu!"* **hanya jika `jumlahRagu > 0`** (pastikan **tidak muncul angka `0`** saat `jumlahRagu === 0`!).
- Sediakan tombol `"+ Tandai Ragu"` dan `"Hapus Semua Tanda"` (reset ke `0`).

<details>
<summary>Klik untuk melihat petunjuk Level 2</summary>

Pastikan menulis `{jumlahRagu > 0 && (<div ...>...</div>)}`, BUKAN `{jumlahRagu && ...}`.

</details>

---

### Level 3 (Menantang — Memecahkan Masalah Sendiri)
Tanpa kerangka kode, bangun komponen `HalamanUjian` dengan 3 state:
- `status` (`"belum"`, `"berlangsung"`, atau `"selesai"`)
- `sisaWaktu` (angka, nilai awal `5` menit)
- `soalRagu` (angka, nilai awal `0`)

Ketentuan tampilan:
1. Jika `status === "selesai"`, pakai **early return** untuk menampilkan layar hijau *"Jawaban Berhasil Dikumpulkan!"* + tombol `"Ulangi Simulasi"`.
2. Jika `status === "belum"`, tampilkan pesan *"Klik tombol di bawah untuk memulai ujian."* dan tombol `"Mulai Ujian"`.
3. Jika `status === "berlangsung"`:
   - Jika `sisaWaktu <= 2`, tampilkan banner merah *"Waktu hampir habis!"* memakai `&&`.
   - Jika `soalRagu > 0`, tampilkan banner kuning *"Ada X soal ragu-ragu"* (tanpa jebakan angka `0`!).
   - Sediakan tombol `"Kurangi 1 Menit"`, `"+1 Soal Ragu"`, dan `"Kumpulkan Jawaban"` (mengubah `status` jadi `"selesai"`).

<details>
<summary>Klik untuk melihat petunjuk Level 3</summary>

Taruh `if (status === "selesai") return (...);` paling atas, lalu gunakan `status === "belum" ? (...) : (...)` di bawahnya.

</details>

---

## 8. Cek Pemahaman

1. **Apa yang tampil di layar pada kode berikut saat `diskon` bernilai `0`? Kenapa?**
   ```jsx
   const diskon = 0;
   return <div>{diskon && <p>Diskon {diskon}%</p>}</div>;
   ```

2. **Bagaimana cara memperbaiki kode nomor 1 di atas agar layar bersih (tidak mencetak `0`)?**

3. **Kapan sebaiknya kita memilih `&&`, kapan memilih ternary (`? :`), dan kapan memilih *early return*?**

4. **Mengapa kita tidak bisa menulis `<div>{if (aktif) { return <p>Aktif</p> }}</div>` di dalam JSX?**

5. **Jelaskan dengan kata-katamu sendiri:**
   Apa saja 4 nilai yang otomatis diabaikan (tidak dirender) oleh React di dalam `{ ... }`, dan kenapa angka `0` menjadi jebakan khusus?

---

## 9. Ringkasan Cepat (Cheat Sheet)

1. **Ternary (`kondisi ? <A /> : <B />`)**: memilih 1 dari 2 tampilan.
2. **Logical AND (`kondisi && <X />`)**: tampilkan jika `true`, sembunyikan jika `false`.
3. **Jebakan angka `0`:** jangan pernah tulis `{angka && <X />}` — selalu jadikan boolean dulu: **`{angka > 0 && <X />}`**!
4. **Early return (`if (...) return <X />;`)**: paling rapi untuk kondisi layar penuh (seperti `loading`, `error`, atau layar sukses).
5. Jangan menulis `if / else` langsung di dalam `{ ... }` JSX.
6. Hindari ternary bersarang banyak lapis; pecah menjadi *early return* atau variabel pembantu.
7. Pola *early return* (`loading` -> `error` -> `kosong` -> `data`) adalah pola standar untuk menampilkan data dari REST API di React.

---

### Materi Berikutnya
Di **Materi 5**, kita akan belajar **List Rendering dengan `key` yang benar**. Kenapa urutannya begini? Karena setelah bisa menentukan *apakah* sebuah elemen tampil atau tidak, langkah berikutnya adalah menampilkan **banyak elemen sekaligus dari sebuah array** (seperti daftar notifikasi atau daftar produk dari API) sekaligus memahami kenapa atribut `key` yang salah (memakai `index`) bisa menimbulkan bug aneh pada input!

---

## Kunci Jawaban & Penjelasan Latihan

### Kunci Jawaban Level 1
```jsx
import { useState } from "react";

function KartuAksesUjian() {
  const [sudahMulai, setSudahMulai] = useState(false);

  return (
    <div className="p-6 max-w-sm bg-white border rounded-xl space-y-3">
      {sudahMulai ? (
        <p className="text-green-700 font-semibold">
          Ujian sedang berlangsung! Kerjakan dengan jujur.
        </p>
      ) : (
        <p className="text-gray-600">Ujian belum dimulai.</p>
      )}
      <button
        onClick={() => setSudahMulai((prev) => !prev)}
        className="px-4 py-2 bg-blue-600 text-white rounded-lg text-sm"
      >
        {sudahMulai ? "Hentikan Ujian" : "Mulai Ujian"}
      </button>
    </div>
  );
}

export default KartuAksesUjian;
```

---

### Kunci Jawaban Level 2
```jsx
import { useState } from "react";

function PanelRaguRagu() {
  const [jumlahRagu, setJumlahRagu] = useState(0);

  return (
    <div className="p-6 max-w-sm bg-white border rounded-xl space-y-3">
      {jumlahRagu > 0 && (
        <div className="p-3 bg-yellow-50 border border-yellow-200 rounded-lg text-sm text-yellow-800">
          Kamu masih punya <strong>{jumlahRagu}</strong> soal yang ditandai ragu-ragu!
        </div>
      )}
      <div className="flex gap-2">
        <button
          onClick={() => setJumlahRagu((prev) => prev + 1)}
          className="px-3 py-2 bg-yellow-500 text-white rounded-lg text-sm"
        >
          + Tandai Ragu
        </button>
        <button
          onClick={() => setJumlahRagu(0)}
          className="px-3 py-2 bg-gray-200 text-gray-800 rounded-lg text-sm"
        >
          Hapus Semua Tanda
        </button>
      </div>
    </div>
  );
}

export default PanelRaguRagu;
```

---

### Kunci Jawaban Level 3
```jsx
import { useState } from "react";

function HalamanUjian() {
  const [status, setStatus] = useState("belum");
  const [sisaWaktu, setSisaWaktu] = useState(5);
  const [soalRagu, setSoalRagu] = useState(0);

  const handleReset = () => {
    setStatus("belum");
    setSisaWaktu(5);
    setSoalRagu(0);
  };

  if (status === "selesai") {
    return (
      <div className="p-6 max-w-md bg-green-50 border border-green-200 rounded-xl text-center space-y-3">
        <h2 className="text-xl font-bold text-green-700">Jawaban Berhasil Dikumpulkan!</h2>
        <button
          onClick={handleReset}
          className="px-4 py-2 bg-green-600 text-white rounded-lg text-sm"
        >
          Ulangi Simulasi
        </button>
      </div>
    );
  }

  return (
    <div className="p-6 max-w-md bg-white border rounded-xl space-y-4">
      <h2 className="text-lg font-bold">UjianKu — Pemrograman Web</h2>

      {status === "belum" ? (
        <div className="space-y-3">
          <p className="text-sm text-gray-600">Klik tombol di bawah untuk memulai ujian.</p>
          <button
            onClick={() => setStatus("berlangsung")}
            className="w-full py-2 bg-blue-600 text-white rounded-lg font-semibold"
          >
            Mulai Ujian
          </button>
        </div>
      ) : (
        <div className="space-y-3">
          <p className="text-sm font-medium">Sisa Waktu: {sisaWaktu} menit</p>

          {sisaWaktu <= 2 && (
            <div className="p-3 bg-red-50 border border-red-200 rounded-lg text-sm text-red-700">
              ⏰ Waktu hampir habis! Segera periksa jawabanmu.
            </div>
          )}

          {soalRagu > 0 && (
            <div className="p-3 bg-yellow-50 border border-yellow-200 rounded-lg text-sm text-yellow-800">
              ⚠️ Ada {soalRagu} soal yang masih ragu-ragu.
            </div>
          )}

          <div className="flex flex-wrap gap-2">
            <button
              onClick={() => setSisaWaktu((prev) => (prev > 0 ? prev - 1 : 0))}
              className="px-3 py-1.5 bg-gray-100 border rounded-lg text-xs"
            >
              -1 Menit
            </button>
            <button
              onClick={() => setSoalRagu((prev) => prev + 1)}
              className="px-3 py-1.5 bg-yellow-100 border rounded-lg text-xs"
            >
              +1 Soal Ragu
            </button>
            <button
              onClick={() => setStatus("selesai")}
              className="px-3 py-1.5 bg-green-600 text-white rounded-lg text-xs font-semibold"
            >
              Kumpulkan Jawaban
            </button>
          </div>
        </div>
      )}
    </div>
  );
}

export default HalamanUjian;
```

---

### Kunci Jawaban Cek Pemahaman (Nomor 1–4)
1. Yang tampil di layar adalah angka **`0`** — karena `0 && <p>...</p>` mengembalikan `0`, dan React tetap mencetak angka `0` ke layar.
2. Ubah menjadi `{diskon > 0 && <p>Diskon {diskon}%</p>}`.
3. **`&&`** untuk tampil/sembunyi 1 elemen; **ternary (`? :`)** untuk memilih 1 dari 2 elemen; **early return** untuk mengganti keseluruhan tampilan komponen (misalnya `loading`, `error`, atau halaman sukses).
4. Karena `if` adalah *statement* (bukan *expression* yang menghasilkan nilai), sehingga tidak sah ditulis di dalam `{ ... }` JSX.
