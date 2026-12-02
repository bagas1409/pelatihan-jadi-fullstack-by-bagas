# Fase 2 — Materi 13: Custom Hook (`useToggle`, `useDebounce`)

> **Studi Kasus Utama:** Kolom pencarian kos-kosan yang menunggu pengguna berhenti mengetik sebelum memfilter (`useDebounce`), plus modal yang dibuka-tutup dengan `useToggle`.

---

## 1. Gambaran Besar

Semakin banyak halaman di aplikasi React-mu, kamu akan sadar bahwa ada **logika Hooks yang sama persis** yang terus kamu tulis ulang di banyak komponen—misalnya state buka-tutup modal/dropdown, atau `useEffect` + `setTimeout` untuk menunda pencarian sampai pengguna selesai mengetik.

**Custom Hook** memungkinkan kamu membungkus logika Hooks yang berulang itu ke dalam **satu fungsi buatan sendiri** yang bisa dipakai ulang di komponen mana pun dengan 1 baris saja. Khusus **`useDebounce`**, ini adalah senjata wajib saat kamu nanti membuat fitur pencarian ke REST API agar server tidak dibanjiri request setiap satu huruf diketik!

---

## 2. Analogi Dunia Nyata

Bayangkan dua hal di kehidupan sehari-hari:

- **Custom Hook** seperti **bumbu dasar siap pakai di dapur**. Daripada setiap kali memasak di 5 panci berbeda (5 komponen) kamu harus mengupas dan mengulek bumbu dari awal (menulis `useState` + `useEffect` + `clearTimeout` berulang-ulang), kamu buat satu botol bumbu dasar (`useToggle` atau `useDebounce`) lalu tinggal tuang saat dibutuhkan!
- **Debounce** seperti **pelayan yang sabar saat kamu memesan**: ketika kamu sedang mengeja `"M-e-l-a-t-i"`, pelayan tidak langsung lari ke dapur di huruf `"M"`, lalu lari lagi di `"Me"`, lalu `"Mel"`. Ia **menunggu sampai kamu diam 0,5 detik (`500` ms)**, barulah ia pergi ke dapur membawa kata lengkap `"Melati"`!

Kita akan terus memakai analogi bumbu dasar dan pelayan sabar ini sepanjang materi.

---

## 3. Konsep Inti, Langkah demi Langkah

Sebelum menulis kode, kenali dulu 3 aturan penting tentang Custom Hook:

- **Apa itu Custom Hook?** Fungsi JavaScript biasa yang di dalamnya **memanggil Hook React lain** (`useState`, `useEffect`, `useRef`, dll.).
- **Aturan Wajib Penamaan:** Nama Custom Hook **WAJIB diawali kata `"use"`** (contoh: `useToggle`, `useDebounce`, `useLocalStorage`). Mengapa? Agar React tahu fungsi itu adalah Hook dan bisa menegakkan *Rules of Hooks* (tidak boleh dipanggil di dalam `if` atau loop).
- **Berbagi Logika, BUKAN Berbagi State:** Jika Komponen A dan Komponen B sama-sama memanggil `useToggle()`, masing-masing mendapat **state sendiri yang terpisah**!

---

### Langkah A: Membuat Custom Hook `useToggle`

Biasanya untuk modal/dropdown kita selalu menulis `const [buka, setBuka] = useState(false)` + fungsi `toggle`, `buka`, `tutup`. Mari kita bungkus menjadi **`src/hooks/useToggle.js`**:

```js
import { useState } from "react";

function useToggle(nilaiAwal = false) {
  const [nilai, setNilai] = useState(nilaiAwal);

  const toggle = () => setNilai((prev) => !prev);
  const buka = () => setNilai(true);
  const tutup = () => setNilai(false);

  return { nilai, toggle, buka, tutup };
}

export default useToggle;
```

Penjelasan baris per baris:
- Baris 3: Namanya diawali `use` (`useToggle`), menerima `nilaiAwal` default `false`.
- Baris 6–8: Menyediakan 3 fungsi siap pakai (`toggle`, `buka`, `tutup`).
- Baris 10: Mengembalikan object `{ nilai, toggle, buka, tutup }` agar pemakainya bisa langsung destructuring!

Cara memakainya di komponen mana pun:
```jsx
const modal = useToggle(false);
// Tinggal panggil: modal.nilai, modal.buka(), modal.tutup(), modal.toggle()!
```

> **Apa yang terjadi di balik layar?**
> Saat komponen memanggil `useToggle(false)`, React mendaftarkan `useState(false)` milik komponen tersebut. Saat `modal.buka()` diklik -> `setNilai(true)` -> komponen re-render -> modal muncul!

---

### Langkah B: Membuat Custom Hook `useDebounce`

> **Bagian ini memang sering bikin bingung.** Kuncinya ada di **cleanup `clearTimeout`** pada `useEffect` (Materi 9)!

**File: `src/hooks/useDebounce.js`**
```js
import { useState, useEffect } from "react";

function useDebounce(nilai, jedaMs = 500) {
  const [nilaiDebounced, setNilaiDebounced] = useState(nilai);

  useEffect(() => {
    // 1. Pasang timer: baru perbarui nilaiDebounced setelah diam selama 'jedaMs'
    const idTimer = setTimeout(() => {
      setNilaiDebounced(nilai);
    }, jedaMs);

    // 2. CLEANUP: Jika 'nilai' berubah lagi SEBELUM jeda habis, BATALKAN timer lama!
    return () => {
      clearTimeout(idTimer);
    };
  }, [nilai, jedaMs]);

  return nilaiDebounced;
}

export default useDebounce;
```

Penjelasan baris per baris:
- Baris 4: `nilaiDebounced` adalah versi "sabar" dari `nilai` yang diketik pengguna.
- Baris 8–10: Setiap kali pengguna mengetik 1 huruf, `setTimeout` dipasang untuk menunggu `500` ms.
- Baris 13–15: **Inilah keajaibannya!** Jika dalam 100 ms pengguna mengetik huruf berikutnya, `useEffect` menjalankan **cleanup `clearTimeout(idTimer)`** sehingga timer huruf sebelumnya dibatalkan! Baru setelah pengguna benar-benar berhenti mengetik selama 500 ms, `setNilaiDebounced(nilai)` akhirnya dijalankan!

> **Apa yang terjadi di balik layar?**
> Pengguna ketik `"k"` -> timer 500ms mulai -> 100ms kemudian ketik `"ko"` -> timer `"k"` dibatalkan, timer `"ko"` mulai -> 100ms kemudian ketik `"kos"` -> timer `"ko"` dibatalkan, timer `"kos"` mulai -> pengguna diam 500ms -> `nilaiDebounced` baru berubah menjadi `"kos"` **1 kali saja**!

---

## 4. Studi Kasus Utama: Pencarian Kos-Kosan & Modal Info ("CariKos")

**Situasi:**
Kamu membangun halaman pencarian kos-kosan **"CariKos"** dengan 6 data kos di sekitar kampus. Kolom pencariannya memakai **`useDebounce`** (jeda 500 ms) sehingga proses penyaringan baru berjalan setelah pengguna berhenti mengetik (lengkap dengan indikator *"Mengetik..."*), dan tersedia modal **"Aturan & Tips Cari Kos"** yang dibuka-tutup menggunakan **`useToggle`**.

---

### Tahap 1: Versi Paling Dasar

Membuat 1 tombol yang membuka dan menutup kotak pengumuman menggunakan `useToggle(false)` (seperti Langkah A).

---

### Tahap 2: Versi Lebih Rapi & Lengkap (Siap Tempel ke Vite + Tailwind!)

Buat 4 file rapi:
1. `src/hooks/useToggle.js` (dari Langkah A di atas)
2. `src/hooks/useDebounce.js` (dari Langkah B di atas)
3. `src/components/CariKos.jsx`
4. `src/App.jsx`

**3. File: `src/components/CariKos.jsx`**
```jsx
import { useState } from "react";
import useToggle from "../hooks/useToggle";
import useDebounce from "../hooks/useDebounce";

const daftarKos = [
  { id: 1, nama: "Kos Melati Asri", area: "Pogung", harga: 850000 },
  { id: 2, nama: "Kos Mawar Indah", area: "Seturan", harga: 1100000 },
  { id: 3, nama: "Kos Putra Flamboyan", area: "Pogung", harga: 750000 },
  { id: 4, nama: "Kos Putri Anggrek", area: "Gejayan", harga: 950000 },
  { id: 5, nama: "Kos Eksklusif Cemara", area: "Seturan", harga: 1500000 },
  { id: 6, nama: "Kos Hemat Kenanga", area: "Gejayan", harga: 650000 }
];

function CariKos() {
  const [kataKunci, setKataKunci] = useState("");
  const kataDebounced = useDebounce(kataKunci, 500);
  const modalTips = useToggle(false);

  // Indikator bahwa pengguna baru mengetik dan debounce masih menunggu 500ms
  const sedangMenunggu = kataKunci !== kataDebounced;

  // Penyaringan HANYA memakai 'kataDebounced', bukan 'kataKunci' mentah!
  const kosTampil = daftarKos.filter((kos) => {
    const k = kataDebounced.trim().toLowerCase();
    return (
      kos.nama.toLowerCase().includes(k) || kos.area.toLowerCase().includes(k)
    );
  });

  return (
    <div className="space-y-4">
      <div className="bg-white p-5 rounded-2xl border border-gray-200 shadow-sm space-y-3">
        <div className="flex items-center justify-between">
          <div>
            <h1 className="text-xl font-bold text-gray-900">🏠 CariKos</h1>
            <p className="text-xs text-gray-500">Pencarian pintar dengan useDebounce (500ms)</p>
          </div>
          <button
            onClick={modalTips.buka}
            className="px-3 py-1.5 bg-blue-50 text-blue-700 text-xs font-semibold rounded-lg hover:bg-blue-100"
          >
            💡 Tips Cari Kos
          </button>
        </div>

        <input
          type="text"
          value={kataKunci}
          onChange={(e) => setKataKunci(e.target.value)}
          placeholder="Ketik nama kos atau area (misal: Pogung)..."
          className="w-full border border-gray-300 rounded-xl px-3.5 py-2.5 text-sm"
        />

        <div className="flex justify-between text-xs text-gray-400">
          <span>
            {sedangMenunggu
              ? "⏳ Menunggu kamu selesai mengetik..."
              : `✅ Menampilkan ${kosTampil.length} kos untuk "${kataDebounced || "semua"}"`}
          </span>
        </div>
      </div>

      {/* Daftar Hasil Kos */}
      {kosTampil.length === 0 ? (
        <p className="p-6 bg-white border rounded-xl text-center text-sm text-gray-400">
          Kos tidak ditemukan untuk kata kunci "{kataDebounced}".
        </p>
      ) : (
        <div className="grid grid-cols-1 sm:grid-cols-2 gap-3">
          {kosTampil.map((kos) => (
            <div key={kos.id} className="bg-white p-4 rounded-xl border border-gray-200">
              <span className="text-xs px-2 py-0.5 bg-gray-100 text-gray-600 rounded-full">
                {kos.area}
              </span>
              <h2 className="font-bold text-gray-900 mt-1.5 text-sm">{kos.nama}</h2>
              <p className="text-blue-600 font-semibold text-sm mt-1">
                Rp{kos.harga.toLocaleString("id-ID")}/bulan
              </p>
            </div>
          ))}
        </div>
      )}

      {/* Modal Tips yang dikontrol oleh useToggle */}
      {modalTips.nilai && (
        <div className="fixed inset-0 bg-black/50 flex items-center justify-center p-4 z-50">
          <div className="bg-white p-6 rounded-2xl max-w-sm w-full space-y-4 shadow-xl">
            <h2 className="font-bold text-lg text-gray-900">💡 Tips Memilih Kos</h2>
            <ul className="text-sm text-gray-600 space-y-1.5 list-disc pl-5">
              <li>Selalu survei lokasi langsung sebelum transfer DP.</li>
              <li>Pastikan sinyal WiFi dan aliran air lancar.</li>
              <li>Tanyakan apakah harga sudah termasuk listrik.</li>
            </ul>
            <button
              onClick={modalTips.tutup}
              className="w-full py-2 bg-blue-600 text-white text-sm font-semibold rounded-xl"
            >
              Mengerti, Tutup
            </button>
          </div>
        </div>
      )}
    </div>
  );
}

export default CariKos;
```

**4. File: `src/App.jsx`**
```jsx
import CariKos from "./components/CariKos";

function App() {
  return (
    <div className="min-h-screen bg-gray-100 p-6">
      <div className="max-w-xl mx-auto">
        <CariKos />
      </div>
    </div>
  );
}

export default App;
```

---

### Tebak Dulu!
Sebelum menjalankan kode di atas, coba jawab 2 pertanyaan ini:
1. Kamu mengetik kata `"pogung"` (6 huruf) secara cepat dalam 0,3 detik lalu berhenti. Berapa kali `kataDebounced` berubah nilai?
2. Jika kita membuat modal kedua `const modalFilter = useToggle(false);` di komponen yang sama, apakah mengklik `modalTips.buka()` ikut membuka `modalFilter`?

**Jawaban:**
1. **Hanya 1 kali** (langsung menjadi `"pogung"` setelah diam 500 ms)! Selama kamu mengetik, di bawah input akan muncul tulisan `⏳ Menunggu kamu selesai mengetik...`, lalu 0,5 detik setelah berhenti, daftar kos langsung tersaring!
2. **Tidak!** Setiap pemanggilan `useToggle()` membuat state boolean terpisah milik masing-masing.

---

## 5. Kesalahan Umum yang Sering Dialami Pemula

### Kesalahan 1: Tidak Memberi Awalan `"use"` pada Nama Custom Hook

**Kode yang salah:**
```js
function buatToggle() { // ❌ Harus diawali 'use', misalnya useToggle!
  const [on, setOn] = useState(false);
  return [on, () => setOn((p) => !p)];
}
```
**Penyebab:** Tanpa awalan `"use"`, React/ESLint tidak mengenalinya sebagai Hook sehingga tidak bisa mendeteksi pelanggaran *Rules of Hooks*.

---

### Kesalahan 2: Lupa `clearTimeout` di Cleanup `useDebounce`

**Gejala di layar:** Jika kamu mengetik `"pogung"`, daftar kos berkedip-kedip 6 kali (`"p"`, `"po"`, `"pog"`, `"pogu"`, `"pogun"`, `"pogung"`) dengan jeda 500 ms! Debounce gagal total tanpa `return () => clearTimeout(idTimer);`!

---

### Kesalahan 3: Mengira Custom Hook Berbagi State Global Antar Komponen

Jika `Header` dan `Sidebar` sama-sama memanggil `useToggle()`, state mereka **tetap terpisah**. Untuk berbagi state antar banyak halaman/komponen, kita akan belajar **Context API dan Zustand** di Materi 15!

---

### Kesalahan 4: Memanggil Custom Hook di Dalam `onClick` atau `if`

Custom Hook tetap tunduk pada **Rules of Hooks**: hanya boleh dipanggil di level paling atas fungsi komponen (atau di dalam Custom Hook lain).

---

## 6. Hubungan dengan API

Kombinasi `useDebounce` + `useEffect` adalah pola wajib di setiap fitur pencarian yang memanggil REST API:

```jsx
function PencarianProdukApi() {
  const [cari, setCari] = useState("");
  const cariDebounced = useDebounce(cari, 500);

  useEffect(() => {
    if (!cariDebounced.trim()) return;
    // Di fase berikutnya, di sinilah fetch(`/api/produk?q=${cariDebounced}`) dipanggil!
    // Hasilnya: hanya 1 request API per pencarian, bukan 1 request per huruf!
    console.log(`Mengirim request API untuk: "${cariDebounced}"`);
  }, [cariDebounced]);

  return <input value={cari} onChange={(e) => setCari(e.target.value)} />;
}
```

---

## 7. Latihan Bertingkat

Untuk latihan ini, kita pakai kasus baru: **Custom Hook `useCounter` & `useLocalStorage` untuk Pencatat Skor Game ("SkorCepat")**.

### Level 1 (Mudah — Meniru Contoh)
Buat Custom Hook `src/hooks/useCounter.js` dengan parameter `(nilaiAwal = 0)` yang mengembalikan `{ angka, tambah, kurang, reset }`. Pakai `useCounter` di 2 tim berbeda (`timA` dan `timB`) dalam satu halaman untuk membuktikan keduanya punya state sendiri yang independen!

<details>
<summary>Klik untuk melihat petunjuk Level 1</summary>

`const tambah = () => setAngka((prev) => prev + 1);` — lalu panggil `const timA = useCounter(0);` dan `const timB = useCounter(0);`.

</details>

---

### Level 2 (Sedang — Mengubah dan Menggabungkan)
Kembangkan `useCounter(nilaiAwal = 0, langkah = 1)` agar menerima parameter kedua `langkah` (misalnya `useCounter(0, 5)` menaikkan dan menurunkan skor kelipatan `5`!).

<details>
<summary>Klik untuk melihat petunjuk Level 2</summary>

`const tambah = () => setAngka((prev) => prev + langkah);`

</details>

---

### Level 3 (Menantang — Memecahkan Masalah Sendiri)
Tanpa kerangka kode, buat Custom Hook **`src/hooks/useLocalStorage.js`** dengan parameter `(kunci, nilaiAwal)`:
1. Membaca nilai awal dari `localStorage.getItem(kunci)` lalu di-`JSON.parse` secara aman di dalam `try/catch` (jika kosong/rusak, pakai `nilaiAwal`).
2. Setiap kali state berubah, otomatis simpan ke `localStorage.setItem(kunci, JSON.stringify(nilai))` lewat `useEffect`.
3. Kembalikan `[nilai, setNilai]` (persis seperti `useState`!), lalu coba pakai `const [namaPemain, setNamaPemain] = useLocalStorage("pemain", "Guest");` dan refresh browser untuk membuktikan datanya tetap tersimpan!

<details>
<summary>Klik untuk melihat petunjuk Level 3</summary>

Gunakan lazy initial state di `useState(() => { try { ... } catch { return nilaiAwal; } })`, lalu `useEffect(() => { localStorage.setItem(kunci, JSON.stringify(nilai)); }, [kunci, nilai]);`.

</details>

---

## 8. Cek Pemahaman

1. **Mengapa nama setiap Custom Hook WAJIB diawali dengan kata `"use"`?**
2. **Apa yang terjadi pada `useDebounce` jika kita lupa menulis `return () => clearTimeout(idTimer)`?**
3. **Jika Komponen A dan Komponen B sama-sama memanggil `useToggle(false)`, apakah keduanya berbagi state boolean yang sama?**
4. **Mengapa `useDebounce` sangat penting saat membuat kotak pencarian yang memanggil REST API?**
5. **Jelaskan dengan kata-katamu sendiri:**
   Kapan kamu sebaiknya membuat sebuah **Custom Hook**, dan apa bedanya Custom Hook dengan fungsi JavaScript biasa (seperti `formatRupiah`)?

---

## 9. Ringkasan Cepat (Cheat Sheet)

1. **Custom Hook** adalah fungsi yang membungkus logika Hooks React (`useState`, `useEffect`, dll.) agar bisa dipakai ulang di banyak komponen.
2. Nama Custom Hook **WAJIB diawali `"use"`** (`useToggle`, `useDebounce`, `useLocalStorage`).
3. Custom Hook tetap mengikuti **Rules of Hooks** (hanya dipanggil di level teratas komponen/hook lain).
4. Custom Hook **berbagi logika, BUKAN berbagi state**—tiap pemanggilan punya state lokal sendiri.
5. **`useToggle`** menyederhanakan state boolean buka/tutup (modal, dropdown, sidebar).
6. **`useDebounce`** menunda perubahan nilai sampai pengguna berhenti mengetik selama `X` ms, dan **wajib** memakai cleanup `clearTimeout`.
7. Simpan Custom Hook secara rapi di folder **`src/hooks/`**.

---

### Materi Berikutnya
Di **Materi 14**, kita akan belajar **Form: Validasi Manual, lalu React Hook Form + Zod**. Kenapa urutannya begini? Setelah paham cara kerja Custom Hook, kamu sekarang siap memahami library form profesional paling populer di ekosistem React—yaitu **React Hook Form** (yang inti cara kerjanya adalah Custom Hook `useForm()`!)—dipadukan dengan **Zod** agar validasi formulir panjang jadi super rapi, aman, dan hemat kode!

---

## Kunci Jawaban & Penjelasan Latihan

### Kunci Jawaban Level 1 & 2 (`src/hooks/useCounter.js`)
```js
import { useState } from "react";

function useCounter(nilaiAwal = 0, langkah = 1) {
  const [angka, setAngka] = useState(nilaiAwal);

  const tambah = () => setAngka((prev) => prev + langkah);
  const kurang = () => setAngka((prev) => prev - langkah);
  const reset = () => setAngka(nilaiAwal);

  return { angka, tambah, kurang, reset };
}

export default useCounter;
```

**Contoh pemakaian di `SkorCepat.jsx`:**
```jsx
import useCounter from "../hooks/useCounter";

function SkorCepat() {
  const timA = useCounter(0, 1);
  const timB = useCounter(0, 5);

  return (
    <div className="p-6 max-w-sm mx-auto space-y-4">
      <div className="p-4 bg-white border rounded-xl flex justify-between items-center">
        <span className="font-bold">Tim A: {timA.angka}</span>
        <div className="space-x-1">
          <button onClick={timA.kurang} className="px-2 py-1 bg-gray-200 rounded">-1</button>
          <button onClick={timA.tambah} className="px-2 py-1 bg-blue-600 text-white rounded">+1</button>
          <button onClick={timA.reset} className="px-2 py-1 bg-gray-100 rounded text-xs">Reset</button>
        </div>
      </div>

      <div className="p-4 bg-white border rounded-xl flex justify-between items-center">
        <span className="font-bold">Tim B: {timB.angka}</span>
        <div className="space-x-1">
          <button onClick={timB.kurang} className="px-2 py-1 bg-gray-200 rounded">-5</button>
          <button onClick={timB.tambah} className="px-2 py-1 bg-green-600 text-white rounded">+5</button>
          <button onClick={timB.reset} className="px-2 py-1 bg-gray-100 rounded text-xs">Reset</button>
        </div>
      </div>
    </div>
  );
}
```

---

### Kunci Jawaban Level 3 (`src/hooks/useLocalStorage.js`)
```js
import { useState, useEffect } from "react";

function useLocalStorage(kunci, nilaiAwal) {
  const [nilai, setNilai] = useState(() => {
    try {
      const tersimpan = localStorage.getItem(kunci);
      return tersimpan !== null ? JSON.parse(tersimpan) : nilaiAwal;
    } catch {
      return nilaiAwal;
    }
  });

  useEffect(() => {
    localStorage.setItem(kunci, JSON.stringify(nilai));
  }, [kunci, nilai]);

  return [nilai, setNilai];
}

export default useLocalStorage;
```

---

### Kunci Jawaban Cek Pemahaman (Nomor 1–4)
1. Agar React dan alat pemeriksa kode (linter) mengenalinya sebagai Hook dan memastikan *Rules of Hooks* dipatuhi.
2. Timer huruf-huruf sebelumnya tidak pernah dibatalkan, sehingga semua perubahan ketikan tetap tereksekusi satu per satu setelah jeda—debounce tidak bekerja!
3. **Tidak!** Keduanya berbagi *logika*, tetapi masing-masing memiliki state boolean sendiri yang terpisah.
4. Agar aplikasi tidak mengirim puluhan request API untuk setiap satu huruf yang diketik; cukup 1 request setelah pengguna selesai mengetik!
