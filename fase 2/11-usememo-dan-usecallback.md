# Fase 2 — Materi 11: `useMemo` dan `useCallback` (Cukup Tahu, Jangan Berlebihan!)

> **Studi Kasus Utama:** Daftar 5.000 data mahasiswa yang difilter lewat kolom pencarian — melihat kapan optimasi membantu, kapan justru tidak perlu, dan aturan emas *"ukur dulu, baru optimalkan"*.

---

## 1. Gambaran Besar

Setiap kali sebuah state di komponen React berubah, React akan menjalankan ulang seluruh isi fungsi komponen tersebut dari atas ke bawah (*re-render*). Untuk 95% kasus sehari-hari, proses itu super cepat dan tidak terasa sama sekali.

Masalah baru muncul ketika ada **perhitungan berat** (misalnya menyaring 5.000 data) atau komponen anak besar yang terus ikut dikerjakan ulang padahal datanya tidak berubah—inilah yang disebut **render ulang yang tidak perlu**. **`useMemo`** (menghafal hasil perhitungan) dan **`useCallback`** (menghafal referensi fungsi) membantu mencegah kerja sia-sia tersebut, terutama saat kamu nanti mengolah ribuan baris data dari REST API—namun ingat, **jangan berlebihan memakainya!**

---

## 2. Analogi Dunia Nyata

Bayangkan kamu seorang **staf akademik yang baru selesai menyaring 5.000 lembar data mahasiswa** untuk mencari semua mahasiswa bernama `"Dina"`. Hasilnya kamu tulis di selembar **sticky note (catatan tempel)** di meja.

- Tiba-tiba temanmu mengklik sakelar lampu ruangan menjadi redup (**Mode Gelap**).
- **Tanpa `useMemo`:** Gara-gara lampu ruangan berubah, kamu merobek *sticky note*-mu dan **menyaring ulang seluruh 5.000 lembar dari awal**, padahal kata pencarian `"Dina"` tidak berubah sama sekali!
- **Dengan `useMemo`:** Kamu cukup mengecek: *"Apakah daftar mahasiswa atau kata pencariannya berubah? Tidak? Ya sudah, langsung pakai hasil dari sticky note tadi!"*
- **Kapan tidak perlu?** Kalau kamu cuma menghitung `10 + 5`, mengambil pulpen dan menulis *sticky note* justru **lebih repot dan lebih lambat** daripada langsung menghitung `15` di kepala!

Kita akan terus memakai analogi *sticky note* ini sepanjang materi.

---

## 3. Konsep Inti, Langkah demi Langkah

Sebelum menulis kode, kenali dulu 4 istilah teknis React di materi ini:

- **Render Ulang Tidak Perlu (*Unnecessary Re-render*):** Ketika komponen atau perhitungan berat dijalankan ulang akibat perubahan state lain yang **sama sekali tidak berhubungan** dengannya (misal ganti Mode Gelap malah menyaring ulang 5.000 data mahasiswa).
- **Memoization:** Teknik menyimpan (*cache*) hasil suatu pekerjaan agar tidak perlu dihitung ulang jika inputnya (dependency) masih sama.
- **`useMemo(() => hasilHitung, [dep])`:** Hook untuk menghafal **NILAI hasil perhitungan** (seperti array hasil `.filter()` atau angka hasil `.reduce()`).
- **`useCallback((...) => { ... }, [dep])`:** Hook untuk menghafal **FUNGSI itu sendiri** agar alamat memorinya tetap sama antar-render. Biasanya dipasangkan dengan **`React.memo`** (pembungkus komponen anak agar anak tidak ikut re-render jika semua `props`-nya sama persis).

---

### Langkah A: `useMemo` — Menghafal Hasil Perhitungan Berat

```jsx
import { useState, useMemo } from "react";

// Contoh: memfilter 5.000 data mahasiswa
const hasilFilter = useMemo(() => {
  console.log("Menyaring 5.000 data mahasiswa...");
  return semuaMahasiswa.filter((mhs) =>
    mhs.nama.toLowerCase().includes(kataKunci.trim().toLowerCase())
  );
}, [kataKunci]); // Hanya dihitung ulang jika 'kataKunci' berubah!
```

Penjelasan baris per baris:
- Baris 4: `useMemo` menerima sebuah fungsi yang **mengembalikan nilai** (array hasil `.filter()`).
- Baris 9: Dependency array `[kataKunci]` artinya: jika komponen re-render karena hal lain (misalnya `modeGelap` berubah), React **langsung memakai hasil lama** dari *sticky note* tanpa menjalankan `.filter()` lagi!

> **Apa yang terjadi di balik layar?**
> 1. Pengguna klik tombol **Mode Gelap** -> `setModeGelap` memicu re-render.
> 2. React sampai di baris `useMemo`, lalu mengecek `[kataKunci]`: nilainya masih sama persis!
> 3. React **melewati** penyaringan 5.000 data dan langsung mengembalikan array lama -> tombol Mode Gelap terasa instan!

---

### Langkah B: `useCallback` + `React.memo` — Menjaga Referensi Fungsi

> **Bagian ini memang sering bikin bingung.** Mengapa kita butuh `useCallback`?
> Di JavaScript, setiap kali komponen Parent re-render, fungsi biasa seperti `const handleReset = () => setKataKunci("");` **dibuat ulang menjadi fungsi baru dengan alamat memori baru** (`fnLama === fnBaru` -> `false`!).
> Akibatnya, kalau komponen anak dibungkus `React.memo`, anak tetap mengira prop `onReset` berubah dan **tetap ikut re-render**—kecuali fungsi itu dibungkus `useCallback`!

```jsx
import { memo, useCallback } from "react";

// Komponen anak dibungkus memo(): hanya re-render jika props-nya benar-benar berubah
const TombolReset = memo(function TombolReset({ onReset }) {
  console.log("TombolReset ikut dirender!");
  return (
    <button onClick={onReset} className="px-3 py-1.5 bg-gray-200 rounded-lg text-xs">
      Reset Pencarian
    </button>
  );
});

// Di komponen Parent:
const handleReset = useCallback(() => {
  setKataKunci("");
}, []); // Referensi fungsi tetap sama di setiap render!
```

---

### Langkah C: Aturan Emas — "Ukur Dulu, Baru Optimalkan!"

**Jangan** menaruh `useMemo` dan `useCallback` di setiap baris kode React-mu!
- **TIDAK PERLU** untuk: daftar kecil (10–100 item), perhitungan sederhana (`a + b`), atau komponen biasa yang tidak terasa lambat.
- **BARU PAKAI** ketika: kamu benar-benar merasakan layar terasa berat/lag saat mengetik atau mengklik (atau sudah mengukurnya di console / React DevTools), biasanya pada ribuan data, grafik berat, atau fungsi yang menjadi dependency `useEffect`.

---

## 4. Studi Kasus Utama: Filter 5.000 Data Mahasiswa

**Situasi:**
Kamu membuat halaman pencarian cepat untuk **5.000 data mahasiswa** sebuah universitas. Halaman ini memiliki kotak pencarian, tombol **Mode Gelap** (tidak ada hubungannya dengan data mahasiswa), dan komponen anak `TombolReset`. Kita akan melihat langsung di console bagaimana `useMemo` dan `useCallback` mencegah perhitungan berat dan render ulang yang tidak perlu saat Mode Gelap diklik!

---

### Tahap 1: Versi Tanpa Optimasi

Tanpa `useMemo`, setiap kali kamu mengklik tombol **Mode Gelap**, di console akan terus tercetak `"Menyaring 5.000 mahasiswa..."` padahal kamu sama sekali tidak mengetik di kotak pencarian!

---

### Tahap 2: Versi Lebih Rapi & Lengkap (Siap Tempel ke Vite + Tailwind!)

Kita buat 2 file:
1. `src/components/Daftar5000Mahasiswa.jsx` — membuat 5.000 data mahasiswa sekali di luar komponen, memakai `useMemo` untuk penyaringan, dan `React.memo` + `useCallback` untuk tombol reset.
2. `src/App.jsx` — pembungkus utama.

**1. File: `src/components/Daftar5000Mahasiswa.jsx`**
```jsx
import { useState, useMemo, useCallback, memo } from "react";

// Membuat 5.000 data dummy SEKALI saja di luar komponen (agar tidak dibuat ulang tiap render)
const daftarJurusan = ["Teknik Informatika", "Sistem Informasi", "Ilmu Komputer", "Teknik Elektro"];
const semuaMahasiswa = Array.from({ length: 5000 }, (_, i) => ({
  id: i + 1,
  nama: `Mahasiswa ${i + 1}`,
  nim: `2105${String(i + 1).padStart(5, "0")}`,
  jurusan: daftarJurusan[i % daftarJurusan.length]
}));

// Komponen anak dibungkus React.memo
const TombolReset = memo(function TombolReset({ onReset }) {
  console.log("[Render Anak] TombolReset dirender!");
  return (
    <button
      onClick={onReset}
      className="px-3 py-2 bg-gray-200 text-gray-800 rounded-lg text-xs font-medium hover:bg-gray-300"
    >
      Reset
    </button>
  );
});

function Daftar5000Mahasiswa() {
  const [kataKunci, setKataKunci] = useState("");
  const [modeGelap, setModeGelap] = useState(false);

  // ✅ useMemo: Hanya menyaring 5.000 data saat 'kataKunci' berubah!
  const hasilFilter = useMemo(() => {
    const mulai = performance.now();
    const kata = kataKunci.trim().toLowerCase();
    const hasil = semuaMahasiswa.filter(
      (mhs) =>
        mhs.nama.toLowerCase().includes(kata) ||
        mhs.jurusan.toLowerCase().includes(kata)
    );
    const selesai = performance.now();
    console.log(
      `[useMemo] Menyaring 5.000 data selesai dalam ${(selesai - mulai).toFixed(2)} ms`
    );
    return hasil;
  }, [kataKunci]);

  // ✅ useCallback: Referensi fungsi stabil sehingga TombolReset (memo) tidak ikut re-render
  const handleReset = useCallback(() => {
    setKataKunci("");
  }, []);

  // Tampilkan 20 data teratas saja agar DOM tetap ringan
  const tampilDiLayar = hasilFilter.slice(0, 20);

  return (
    <div
      className={`p-6 rounded-2xl border shadow-sm space-y-4 transition-colors ${
        modeGelap
          ? "bg-gray-900 border-gray-700 text-white"
          : "bg-white border-gray-200 text-gray-900"
      }`}
    >
      <div className="flex items-center justify-between">
        <div>
          <h1 className="text-lg font-bold">Direktori 5.000 Mahasiswa</h1>
          <p className="text-xs text-gray-400">
            Buka Console (F12) lalu coba klik Mode Gelap vs ketik pencarian!
          </p>
        </div>
        <button
          onClick={() => setModeGelap((prev) => !prev)}
          className="px-3 py-1.5 rounded-lg text-xs font-semibold bg-blue-600 text-white"
        >
          {modeGelap ? "☀️ Terang" : "🌙 Gelap"}
        </button>
      </div>

      {/* Kotak Pencarian + TombolReset (memo) */}
      <div className="flex gap-2">
        <input
          type="text"
          value={kataKunci}
          onChange={(e) => setKataKunci(e.target.value)}
          placeholder="Cari nama atau jurusan (misal: Elektro)..."
          className={`flex-1 border rounded-lg px-3 py-2 text-sm ${
            modeGelap
              ? "bg-gray-800 border-gray-600 text-white"
              : "bg-gray-50 border-gray-300 text-gray-900"
          }`}
        />
        <TombolReset onReset={handleReset} />
      </div>

      <p className="text-xs text-gray-400">
        Ditemukan <strong>{hasilFilter.length}</strong> mahasiswa (menampilkan 20 teratas):
      </p>

      <ul className="space-y-1.5 max-h-72 overflow-y-auto">
        {tampilDiLayar.map((mhs) => (
          <li
            key={mhs.id}
            className={`p-2.5 rounded-lg border text-xs flex justify-between ${
              modeGelap ? "border-gray-700 bg-gray-800" : "border-gray-100 bg-gray-50"
            }`}
          >
            <span className="font-semibold">
              {mhs.nama} ({mhs.nim})
            </span>
            <span className="text-blue-500">{mhs.jurusan}</span>
          </li>
        ))}
      </ul>
    </div>
  );
}

export default Daftar5000Mahasiswa;
```

**2. File: `src/App.jsx`**
```jsx
import Daftar5000Mahasiswa from "./components/Daftar5000Mahasiswa";

function App() {
  return (
    <div className="min-h-screen bg-gray-100 p-6">
      <div className="max-w-lg mx-auto">
        <Daftar5000Mahasiswa />
      </div>
    </div>
  );
}

export default App;
```

---

### Tebak Dulu!
Buka Console (F12) setelah menjalankan kode di atas, lalu tebak 2 hal ini:
1. Ketika kamu mengklik tombol **🌙 Gelap / ☀️ Terang** sebanyak 5 kali, berapa kali tulisan `[useMemo] Menyaring 5.000 data...` dan `[Render Anak] TombolReset dirender!` muncul di console?
2. Ketika kamu mengetik kata `"Elektro"` di kotak pencarian, apakah `[useMemo] Menyaring 5.000 data...` berjalan?

**Jawaban:**
1. **0 kali (tidak muncul sama sekali!)** — karena `kataKunci` tidak berubah (dijaga `useMemo`) dan referensi `handleReset` tidak berubah (dijaga `useCallback` + `React.memo`)!
2. **Ya, berjalan!** Karena `kataKunci` berubah, sehingga `useMemo` tahu ia memang harus menyaring ulang data sesuai kata kunci terbaru.

---

## 5. Kesalahan Umum yang Sering Dialami Pemula

### Kesalahan 1: Membungkus Semua Perhitungan Sederhana (*Premature Optimization*)

**Kode yang berlebihan (JANGAN ditiru):**
```jsx
const total = useMemo(() => harga * qty, [harga, qty]); // ❌ Terlalu sepele!
```
**Versi yang benar:** Cukup tulis `const total = harga * qty;` — lebih cepat, lebih bersih!

---

### Kesalahan 2: Memakai `useCallback` Tanpa `React.memo` di Komponen Anak

**Bagian ini memang sering bikin bingung.** Jika `TombolReset` tidak dibungkus `memo(...)`, membungkus `handleReset` dengan `useCallback` **tidak mencegah `TombolReset` ikut re-render** karena anak selalu ikut re-render saat Parent re-render!

---

### Kesalahan 3: Lupa Memasukkan Variabel ke Dependency Array

```jsx
// ❌ SALAH: memakai 'kataKunci' tapi dependency array-nya kosong []!
const hasil = useMemo(() => semua.filter((x) => x.nama.includes(kataKunci)), []);
```
**Gejala di layar:** Kotak pencarian diketik apa pun, hasil di layar **tidak pernah berubah**!
**Versi yang benar:** Selalu masukkan semua state/prop yang dipakai di dalam fungsi ke dependency array `[kataKunci]`.

---

### Kesalahan 4: Membuat Data Dummy Besar di Dalam Badan Komponen

Kalau `Array.from({ length: 5000 }, ...)` ditaruh **di dalam** `function Daftar5000Mahasiswa()`, maka 5.000 data itu dibuat ulang di setiap render! Data statis sebaiknya ditaruh **di luar fungsi komponen** (atau di file terpisah).

---

## 6. Hubungan dengan API

Saat aplikasimu mengambil ribuan baris data dari REST API (misalnya laporan transaksi 1 tahun dari `GET /api/transaksi`), `useMemo` berguna untuk menyaring dan mengurutkan data `[transaksi, kataKunci, urutan]` agar tidak dihitung ulang ketika pengguna hanya membuka-tutup modal atau mengganti tema!

---

## 7. Latihan Bertingkat

Untuk latihan ini, kita pakai kasus baru: **Rekap 3.000 Transaksi Penjualan Toko ("RekapJualan")**.

### Level 1 (Mudah — Meniru Contoh)
Buat 3.000 transaksi dummy di luar komponen (`{ id, kategori: "Makanan"|"Minuman"|"Snack", nominal }`). Di dalam komponen `RekapJualan`, gunakan `useMemo` untuk menghitung `totalOmzet` berdasarkan state `kategoriAktif` (`"Semua"`, `"Makanan"`, `"Minuman"`, `"Snack"`), dan tambahkan `console.log("Menghitung omzet...")` di dalamnya.

<details>
<summary>Klik untuk melihat petunjuk Level 1</summary>

```jsx
const totalOmzet = useMemo(() => {
  console.log("Menghitung omzet...");
  return semuaTransaksi
    .filter((t) => kategoriAktif === "Semua" || t.kategori === kategoriAktif)
    .reduce((acc, t) => acc + t.nominal, 0);
}, [kategoriAktif]);
```

</details>

---

### Level 2 (Sedang — Mengubah dan Menggabungkan)
Tambahkan state `ukuranBesar` (boolean toggle) dan tombol `"Perbesar / Perkecil Teks"` di `RekapJualan`. Klik tombol tersebut dan buktikan di console bahwa `"Menghitung omzet..."` **tidak muncul** saat ukuran teks berubah, tetapi **muncul** saat `kategoriAktif` diganti!

<details>
<summary>Klik untuk melihat petunjuk Level 2</summary>

Karena `ukuranBesar` tidak ada di dependency array `[kategoriAktif]`, perubahan ukuran teks tidak memicu `useMemo` berjalan ulang.

</details>

---

### Level 3 (Menantang — Memecahkan Masalah Sendiri)
Tanpa kerangka kode, tambahkan komponen anak `TombolKategori` yang dibungkus **`React.memo`** (dengan `console.log("TombolKategori dirender")`) untuk memilih kategori, lalu kirim callback `handlePilihKategori` yang dibungkus **`useCallback`**. Buktikan di console bahwa saat tombol `"Perbesar / Perkecil Teks"` diklik, `TombolKategori` **tidak ikut re-render**!

<details>
<summary>Klik untuk melihat petunjuk Level 3</summary>

`const handlePilihKategori = useCallback((kat) => setKategoriAktif(kat), []);`

</details>

---

## 8. Cek Pemahaman

1. **Apa perbedaan utama antara apa yang dihafal oleh `useMemo` vs `useCallback`?**
2. **Kenapa kita dilarang membungkus perhitungan sederhana seperti `a + b` dengan `useMemo`?**
3. **Jika kamu membungkus fungsi `handleKlik` dengan `useCallback`, apakah komponen anak otomatis berhenti ikut re-render tanpa `React.memo`?**
4. **Apa akibatnya jika kamu memakai state `kataKunci` di dalam `useMemo`, tapi lupa memasukkannya ke dependency array (`[]`)?**
5. **Jelaskan dengan kata-katamu sendiri:**
   Apa yang dimaksud dengan *"render ulang tidak perlu"* dan apa arti aturan *"ukur dulu, baru optimalkan"* di React?

---

## 9. Ringkasan Cepat (Cheat Sheet)

1. **`useMemo`** menghafal **hasil perhitungan** (`const hasil = useMemo(() => ..., [dep])`).
2. **`useCallback`** menghafal **referensi fungsi** (`const fn = useCallback(() => ..., [dep])`).
3. **`React.memo`** membungkus komponen anak agar tidak ikut re-render jika `props`-nya sama (sering dipasangkan dengan `useCallback`).
4. **Aturan emas:** **Ukur dulu, baru optimalkan!** Jangan pakai `useMemo`/`useCallback` untuk hal sepele.
5. Selalu masukkan semua state/prop yang dipakai ke dalam **dependency array** agar data tidak basi.
6. Taruh data statis besar **di luar** fungsi komponen agar tidak dibuat ulang tiap render.
7. Fokus utama pemula adalah menulis kode yang **benar dan mudah dibaca** dulu—baru pakai `useMemo`/`useCallback` ketika benar-benar ada masalah performa!

---

### Materi Berikutnya
Di **Materi 12**, kita akan belajar **React Router (`Routes`, `Link`, `useParams`, `useNavigate`)**. Kenapa urutannya begini? Kamu sekarang sudah menguasai seluruh Hooks penting di dalam satu halaman; langkah berikutnya adalah mengubah aplikasimu menjadi **aplikasi web multi-halaman sungguhan** lengkap dengan navigasi URL (seperti `/buku`, `/buku/12`, dan halaman 404) tanpa me-reload browser!

---

## Kunci Jawaban & Penjelasan Latihan

### Kunci Jawaban Level 1, 2, & 3 (Tergabung Lengkap)
```jsx
import { useState, useMemo, useCallback, memo } from "react";

const kategoriList = ["Makanan", "Minuman", "Snack"];
const semuaTransaksi = Array.from({ length: 3000 }, (_, i) => ({
  id: i + 1,
  kategori: kategoriList[i % 3],
  nominal: ((i % 10) + 1) * 5000
}));

const TombolKategori = memo(function TombolKategori({ onPilih }) {
  console.log("[Anak] TombolKategori dirender!");
  return (
    <div className="flex flex-wrap gap-2">
      {["Semua", ...kategoriList].map((kat) => (
        <button
          key={kat}
          onClick={() => onPilih(kat)}
          className="px-3 py-1.5 bg-blue-50 text-blue-700 rounded-lg text-xs font-medium"
        >
          {kat}
        </button>
      ))}
    </div>
  );
});

function RekapJualan() {
  const [kategoriAktif, setKategoriAktif] = useState("Semua");
  const [ukuranBesar, setUkuranBesar] = useState(false);

  const totalOmzet = useMemo(() => {
    console.log("[useMemo] Menghitung omzet 3.000 transaksi...");
    return semuaTransaksi
      .filter((t) => kategoriAktif === "Semua" || t.kategori === kategoriAktif)
      .reduce((acc, t) => acc + t.nominal, 0);
  }, [kategoriAktif]);

  const handlePilihKategori = useCallback((kat) => {
    setKategoriAktif(kat);
  }, []);

  return (
    <div className="p-6 max-w-md mx-auto bg-white border rounded-2xl space-y-4">
      <div className="flex justify-between items-center">
        <h2 className="font-bold">RekapJualan (3.000 Transaksi)</h2>
        <button
          onClick={() => setUkuranBesar((prev) => !prev)}
          className="px-2.5 py-1 bg-gray-100 rounded text-xs"
        >
          {ukuranBesar ? "Teks Normal" : "Perbesar Teks"}
        </button>
      </div>

      <TombolKategori onPilih={handlePilihKategori} />

      <div className="p-4 bg-green-50 border border-green-200 rounded-xl">
        <p className="text-xs text-green-700">Total Omzet ({kategoriAktif}):</p>
        <p className={`font-bold text-green-800 ${ukuranBesar ? "text-3xl" : "text-xl"}`}>
          Rp{totalOmzet.toLocaleString("id-ID")}
        </p>
      </div>
    </div>
  );
}

export default RekapJualan;
```

---

### Kunci Jawaban Cek Pemahaman (Nomor 1–4)
1. **`useMemo`** menghafal **nilai hasil perhitungan** (array, angka, object), sedangkan **`useCallback`** menghafal **referensi fungsi** itu sendiri.
2. Karena `useMemo` sendiri membutuhkan memori dan biaya pengecekan dependency; untuk perhitungan sepele, memakai `useMemo` justru lebih lambat dan membuat kode lebih rumit.
3. **Tidak!** Tanpa `React.memo` di komponen anak, anak tetap ikut re-render setiap kali Parent re-render.
4. Hasil perhitungan menjadi **basi (*stale*)**—tidak pernah diperbarui meskipun `kataKunci` sudah berubah!
