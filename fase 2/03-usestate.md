# Fase 2 — Materi 3: `useState` (Counter, Toggle, Input Teks)

> **Studi Kasus Utama:** Panel pengaturan aplikasi musik (tombol like dengan hitungan, toggle mode gelap, dan kolom nama playlist yang tampil langsung saat diketik).

---

## 1. Gambaran Besar

Di Materi 2, kamu sudah bisa menangkap klik tombol dan ketikan pengguna di console, tapi tampilan layar masih belum berubah sama sekali. Masalahnya, kalau kamu mencoba mengubah data menggunakan variabel JavaScript biasa (`let angka = 0; angka = 1;`), React tidak tahu bahwa ada perubahan sehingga layar tetap diam membeku.

**`useState`** adalah fitur utama React yang memberi komponen "ingatan" sekaligus memberi tahu React kapan harus menggambar ulang layar (*re-render*) setiap kali datanya berubah. Kalau kamu tidak paham cara kerja `useState`—termasuk kenapa nilainya tidak langsung berubah di baris berikutnya—kamu akan sangat kebingungan saat menyimpan data hasil *fetch* API, status *loading*, dan pesan *error* di fase berikutnya.

---

## 2. Analogi Dunia Nyata

Bayangkan sebuah **papan skor elektronik di ruang kendali studio musik**.

- **Variabel `let` biasa** seperti **kertas catatan di saku celanamu**. Kalau kamu mencoret angka `0` menjadi `1` di kertas saku, angkanya memang berubah di sakumu (console), tapi **papan skor di depan layar tidak tahu apa-apa**—tetap tampil `0`!
- **`useState`** seperti **papan skor elektronik resmi** yang selalu berpasangan:
  1. **Nilai yang sedang tampil di papan** (disebut **`state`**), dan
  2. **Tombol remote pengubah resmi** (disebut **`setState`**, misalnya `setLike`).
- Setiap kali kamu menekan tombol remote `setState`, operator React menerima **pesanan pembaruan**, lalu **menggambar ulang seluruh papan (*re-render*)** dengan nilai yang baru!

Kita akan terus memakai analogi papan skor elektronik dan remote pengubah ini sepanjang materi.

---

## 3. Konsep Inti, Langkah demi Langkah

Sebelum menulis kode, mari kenali dulu 4 istilah teknis React yang akan kita pakai:

- **Hook:** Fungsi spesial bawaan React yang namanya **selalu diawali kata `use`** (seperti `useState`, `useEffect`, `useRef`). Aturan wajibnya: Hook **hanya boleh dipanggil di bagian paling atas** fungsi komponen (tidak boleh di dalam `if`, loop, atau di dalam fungsi event handler).
- **State:** Data "ingatan" milik komponen yang bisa berubah seiring waktu.
- **Re-render:** Proses React menjalankan ulang fungsi komponenmu dari atas ke bawah setelah `setState` dipanggil, lalu memperbarui tampilan di layar browser.
- **Functional Update (`setCount((prev) => prev + 1)`):** Cara memperbarui state berdasarkan **nilai paling akhir yang dijamin terbaru** (`prev`), sangat penting saat state diubah berkali-kali sekaligus atau saat toggle boolean.

Ingat **array destructuring** dari Fase 1 (`const [a, b] = arr`)—`useState` mengembalikan array berisi 2 item: `[nilaiSaatIni, fungsiPengubah]`.

---

### Langkah A: Kenapa Variabel `let` Biasa Tidak Membuat Layar Berubah?

Lihat eksperimen singkat ini (jangan dipakai untuk UI!):

```jsx
function ContohGagal() {
  let like = 0; // Cuma kertas coretan di saku!

  const handleLike = () => {
    like = like + 1;
    console.log("Di console berubah:", like); // 1, 2, 3...
  };

  return (
    <button onClick={handleLike} className="px-4 py-2 bg-gray-200 rounded">
      Like: {like} {/* Di layar TETAP 0 selamanya! */}
    </button>
  );
}
```

Penjelasan:
- Saat tombol diklik, `like` di console memang naik `1, 2, 3`.
- Tapi React **tidak pernah diberi tahu** untuk melakukan *re-render*, sehingga layar tetap membeku di angka `0`.

---

### Langkah B: `useState` untuk Counter + Functional Update

Sekarang kita ganti memakai **`useState`**:

```jsx
import { useState } from "react";

function TombolLike() {
  const [like, setLike] = useState(0); // Nilai awal = 0

  const handleTambahSatu = () => {
    setLike((prev) => prev + 1);
  };

  const handleSuperLike = () => {
    // Memakai functional update (prev => prev + 1) agar naik 3 sekaligus!
    setLike((prev) => prev + 1);
    setLike((prev) => prev + 1);
    setLike((prev) => prev + 1);
  };

  return (
    <div className="p-6 space-x-3">
      <button
        onClick={handleTambahSatu}
        className="px-4 py-2 bg-pink-600 text-white rounded-lg"
      >
        ❤️ Like ({like})
      </button>
      <button
        onClick={handleSuperLike}
        className="px-4 py-2 bg-purple-600 text-white rounded-lg"
      >
        🚀 Super Like (+3)
      </button>
    </div>
  );
}
```

Penjelasan baris per baris:
- Baris 1: Meng-import `useState` dari `"react"` (named import, Fase 1).
- Baris 4: `const [like, setLike] = useState(0);` membuat papan skor `like` dengan nilai awal `0`, dan remote pengubah bernama `setLike`.
- Baris 7: `setLike((prev) => prev + 1)` meminta React menambah nilai terbaru sebanyak 1.
- Baris 12–14: Karena kita memakai `prev => prev + 1`, ketiga pesanan antre dengan rapi (`0 -> 1 -> 2 -> 3`)!

> **Bagian ini memang sering bikin bingung:** Kenapa `setLike` **tidak langsung** mengubah nilai `like` di baris berikutnya?
> Bayangkan kamu menulis:
> ```jsx
> setLike(like + 1);
> console.log(like); // Masih mencetak 0 (nilai lama!), BUKAN 1!
> ```
> Karena `setLike` hanya **mengirim pesanan perubahan** untuk **render berikutnya**. Di render saat ini, `const like` masih tetap bernilai `0` sampai seluruh fungsi `handleTambahSatu` selesai, lalu React melakukan **re-render** dengan nilai baru `1`!

**Yang muncul di layar browser:**
Dua tombol: merah muda `❤️ Like (0)` dan ungu `🚀 Super Like (+3)`. Klik tombol pertama -> angka langsung berubah jadi `1`. Klik tombol kedua -> angka langsung meloncat jadi `4`!

> **Apa yang terjadi di balik layar?**
> 1. Pengguna klik tombol `❤️ Like (0)`.
> 2. React menjalankan `handleTambahSatu`.
> 3. `setLike((prev) => prev + 1)` menjadwalkan nilai state baru (`1`).
> 4. React melakukan **re-render**: fungsi `TombolLike()` dijalankan lagi dari atas, kali ini `like` bernilai `1`.
> 5. Layar browser diperbarui menjadi `❤️ Like (1)`!

---

### Langkah C: `useState` untuk Toggle (Boolean `true` / `false`)

Toggle seperti sakelar lampu (nyala/mati, mode gelap/terang). Nilainya cukup **boolean**!

```jsx
import { useState } from "react";

function ToggleTema() {
  const [modeGelap, setModeGelap] = useState(false);

  const handleToggle = () => {
    setModeGelap((prev) => !prev); // Membalik true -> false atau false -> true
  };

  return (
    <div
      className={`p-6 rounded-xl border ${
        modeGelap ? "bg-gray-900 text-white" : "bg-white text-gray-900"
      }`}
    >
      <p className="mb-3">Mode saat ini: {modeGelap ? "Gelap 🌙" : "Terang ☀️"}</p>
      <button
        onClick={handleToggle}
        className="px-4 py-2 bg-blue-600 text-white rounded-lg text-sm"
      >
        Ganti Tema
      </button>
    </div>
  );
}
```

Penjelasan baris per baris:
- Baris 4: Nilai awal `modeGelap` adalah `false` (mode terang).
- Baris 7: `!prev` membalik nilai boolean (`!false` -> `true`, `!true` -> `false`).
- Baris 12–13: Class warna background dan teks otomatis berganti mengikuti state `modeGelap`.

**Yang muncul di layar browser:**
Awalnya kotak putih bertuliskan `Mode saat ini: Terang ☀️`. Saat tombol *Ganti Tema* diklik, seluruh kotak langsung berubah menjadi gelap (`bg-gray-900`) dengan teks putih `Mode saat ini: Gelap 🌙`. Diklik lagi, kembali terang!

> **Apa yang terjadi di balik layar?**
> Klik tombol -> `handleToggle` jalan -> `setModeGelap` mengubah `false` jadi `true` -> React re-render `ToggleTema()` -> ternary di `className` memilih warna gelap -> layar berubah gelap!

---

### Langkah D: `useState` untuk Input Teks (Tampil Langsung Saat Diketik)

Sekarang kita gabungkan `onChange` (Materi 2) dengan `useState` agar apa yang diketik langsung tampil di layar secara *real-time*:

```jsx
import { useState } from "react";

function InputPlaylist() {
  const [namaPlaylist, setNamaPlaylist] = useState("");

  return (
    <div className="p-6 space-y-3">
      <input
        type="text"
        value={namaPlaylist}
        onChange={(e) => setNamaPlaylist(e.target.value)}
        placeholder="Ketik nama playlist..."
        className="border border-gray-300 rounded-lg px-3 py-2 w-64"
      />
      <p className="text-gray-700">
        Judul Playlist: <strong>{namaPlaylist || "(Belum dinamai)"}</strong>
      </p>
    </div>
  );
}
```

Penjelasan baris per baris:
- Baris 4: State `namaPlaylist` dimulai dari string kosong `""`.
- Baris 10–11: Setiap huruf yang diketik memicu `onChange`, lalu `setNamaPlaylist(e.target.value)` menyimpan teks terbaru ke state.
- Baris 16: Teks `Judul Playlist:` langsung menampilkan isi `namaPlaylist` secara *live*.

**Yang muncul di layar browser:**
Kotak input dan teks `Judul Playlist: (Belum dinamai)`. Begitu kamu mengetik `"Lagu Fokus Skripsi"`, tulisan di bawahnya langsung ikut berubah huruf demi huruf tanpa perlu klik tombol apa pun!

> **Apa yang terjadi di balik layar?**
> Pengguna ketik 1 huruf `"L"` -> `onChange` jalan -> `setNamaPlaylist("L")` mengubah state -> React re-render -> `<p>` dan `<input>` diperbarui dengan `"L"`. Begitu terus setiap kali tombol keyboard ditekan!

---

## 4. Studi Kasus Utama: Panel Pengaturan Aplikasi Musik

**Situasi:**
Kamu sedang membangun **Panel Pengaturan Playlist** untuk aplikasi musik mahasiswa bernama **"NadaKampus"**. Di panel ini, pengguna bisa memberi **Like** (+1 atau +3 Super Like) pada playlist, menyalakan/mematikan **Mode Gelap**, dan mengganti **Nama Playlist** yang langsung tampil secara *live* di kartu pratinjau.

---

### Tahap 1: Versi Paling Dasar

Membuat satu state `like` dulu di `App.jsx` untuk memastikan tombol klik menaikkan angka di layar.

---

### Tahap 2: Versi Lebih Rapi & Lengkap (Siap Tempel ke Vite + Tailwind!)

Kita buat 2 file:
1. `src/components/PanelMusik.jsx` — panel interaktif dengan 3 state sekaligus (`like`, `modeGelap`, `namaPlaylist`).
2. `src/App.jsx` — pembungkus utama.

**1. File: `src/components/PanelMusik.jsx`**
```jsx
import { useState } from "react";

function PanelMusik() {
  const [like, setLike] = useState(0);
  const [modeGelap, setModeGelap] = useState(false);
  const [namaPlaylist, setNamaPlaylist] = useState("Fokus Ngoding Malam");

  const handleLike = () => {
    setLike((prev) => prev + 1);
  };

  const handleSuperLike = () => {
    setLike((prev) => prev + 1);
    setLike((prev) => prev + 1);
    setLike((prev) => prev + 1);
  };

  const handleResetLike = () => {
    setLike(0);
  };

  return (
    <div
      className={`p-6 rounded-2xl border shadow-md transition-colors space-y-6 ${
        modeGelap
          ? "bg-gray-900 border-gray-700 text-white"
          : "bg-white border-gray-200 text-gray-900"
      }`}
    >
      {/* Header & Toggle Mode Gelap */}
      <div className="flex items-center justify-between">
        <div>
          <p className="text-xs uppercase tracking-wider text-blue-500 font-semibold">
            NadaKampus Studio
          </p>
          <h2 className="text-xl font-bold mt-0.5">
            {namaPlaylist || "Playlist Tanpa Nama"}
          </h2>
        </div>

        <button
          onClick={() => setModeGelap((prev) => !prev)}
          className={`px-3 py-1.5 rounded-lg text-xs font-semibold border ${
            modeGelap
              ? "bg-gray-800 border-gray-600 text-yellow-300"
              : "bg-gray-100 border-gray-300 text-gray-700"
          }`}
        >
          {modeGelap ? "☀️ Mode Terang" : "🌙 Mode Gelap"}
        </button>
      </div>

      {/* Input Nama Playlist (Live Preview) */}
      <div>
        <label className="block text-sm font-medium mb-1">
          Ubah Nama Playlist
        </label>
        <input
          type="text"
          value={namaPlaylist}
          onChange={(e) => setNamaPlaylist(e.target.value)}
          placeholder="Masukkan nama playlist..."
          className={`w-full px-3 py-2 rounded-lg border text-sm ${
            modeGelap
              ? "bg-gray-800 border-gray-600 text-white"
              : "bg-gray-50 border-gray-300 text-gray-900"
          }`}
        />
        <p className="text-xs text-gray-400 mt-1">
          Panjang judul: {namaPlaylist.length} karakter
        </p>
      </div>

      {/* Counter Like */}
      <div className="pt-4 border-t border-gray-200/30 flex items-center justify-between">
        <div>
          <p className="text-xs text-gray-400">Total Suka</p>
          <p className="text-2xl font-bold">❤️ {like}</p>
        </div>

        <div className="flex gap-2">
          <button
            onClick={handleLike}
            className="px-3 py-2 bg-pink-600 text-white text-sm font-medium rounded-lg hover:bg-pink-700"
          >
            +1 Like
          </button>
          <button
            onClick={handleSuperLike}
            className="px-3 py-2 bg-purple-600 text-white text-sm font-medium rounded-lg hover:bg-purple-700"
          >
            +3 Super
          </button>
          <button
            onClick={handleResetLike}
            className="px-3 py-2 bg-gray-500 text-white text-sm font-medium rounded-lg hover:bg-gray-600"
          >
            Reset
          </button>
        </div>
      </div>
    </div>
  );
}

export default PanelMusik;
```

**2. File: `src/App.jsx`**
```jsx
import PanelMusik from "./components/PanelMusik";

function App() {
  return (
    <div className="min-h-screen bg-gray-100 flex items-center justify-center p-6">
      <div className="w-full max-w-md">
        <PanelMusik />
      </div>
    </div>
  );
}

export default App;
```

---

### Tebak Dulu!
Sebelum kamu menjalankan kode di atas, coba jawab 2 pertanyaan ini:
1. Jika di `handleSuperLike` kita ganti `setLike((prev) => prev + 1)` sebanyak 3 kali menjadi `setLike(like + 1)` sebanyak 3 kali, lalu tombol `+3 Super` diklik saat `like = 0`, angka `like` akan menjadi berapa?
2. Jika kamu menghapus semua teks di kotak input *Ubah Nama Playlist* sampai kosong, apa yang akan muncul di judul `<h2>` bagian atas?

**Jawaban:**
1. Angka `like` hanya akan naik menjadi **`1`** (bukan `3`!), karena di render saat itu nilai `like` masih `0`, sehingga ketiga baris sama-sama mengirim pesanan `setLike(0 + 1)`! Itulah kenapa functional update `prev => prev + 1` wajib dipakai jika update bergantung pada nilai sebelumnya berkali-kali.
2. Judul `<h2>` akan menampilkan **`"Playlist Tanpa Nama"`** berkat `{namaPlaylist || "Playlist Tanpa Nama"}`!

**Tampilan & perilaku akhir di layar browser:**
Sebuah kartu panel musik modern di tengah layar. Saat tombol *🌙 Mode Gelap* diklik, seluruh kartu berubah gelap. Saat kamu mengetik di kotak *Ubah Nama Playlist*, judul besar di atas dan hitungan jumlah karakter langsung berubah seketika. Klik `+1 Like` menaikkan skor +1, klik `+3 Super` menaikkan +3, dan `Reset` mengembalikannya ke `0`.

---

## 5. Kesalahan Umum yang Sering Dialami Pemula

### Kesalahan 1: Mengira `setState` Langsung Mengubah Nilai di Baris Berikutnya

**Bagian ini memang sering bikin bingung.**

**Kode yang salah (keliru ekspektasi):**
```jsx
const [angka, setAngka] = useState(0);

const handleKlik = () => {
  setAngka(angka + 1);
  console.log("Nilai sekarang:", angka); // Masih 0, BUKAN 1!
};
```

**Penyebab:**
`setAngka` menjadwalkan nilai baru untuk **render berikutnya**. Variabel `angka` di dalam fungsi saat ini tetap memegang snapshot nilai lama (`0`).

**Versi yang benar:**
Jika kamu langsung butuh nilai barunya di dalam fungsi yang sama, simpan dulu ke variabel `const angkaBaru = angka + 1;`:
```jsx
const handleKlik = () => {
  const angkaBaru = angka + 1;
  setAngka(angkaBaru);
  console.log("Nilai baru:", angkaBaru); // 1!
};
```

---

### Kesalahan 2: Mengubah State Tanpa `setState` (Assignment Langsung)

**Kode yang salah:**
```jsx
let [angka, setAngka] = useState(0);
const handleKlik = () => {
  angka = angka + 1; // SALAH! Tidak memicu re-render!
};
```

**Gejala di layar:** Layar tetap menampilkan `0` selamanya.

**Versi yang benar:** Selalu pakai `const [angka, setAngka] = useState(0);` dan ubah hanya lewat `setAngka(...)`.

---

### Kesalahan 3: Memanggil `useState` di Dalam `if` atau Fungsi Handler

**Kode yang salah:**
```jsx
function Contoh({ aktif }) {
  if (aktif) {
    const [nilai, setNilai] = useState(0); // DILARANG!
  }
  return <p>Halo</p>;
}
```

**Gejala di console:**
Error React: `React Hook "useState" is called conditionally. React Hooks must be called in the exact same order in every component render.`

**Penyebab:** React melacak semua state berdasarkan **urutan pemanggilan** dari atas ke bawah.

**Versi yang benar:** Selalu tulis semua `useState(...)` di baris paling atas komponen, sebelum `if` atau fungsi lainnya!

---

### Kesalahan 4: Memanggil `setState` Langsung di Badan Komponen (Infinite Loop!)

**Kode yang salah:**
```jsx
function Bahaya() {
  const [angka, setAngka] = useState(0);
  setAngka(angka + 1); // JANGAN PERNAH! Render -> setAngka -> Render lagi -> tak berhenti!
  return <p>{angka}</p>;
}
```

**Gejala di layar / console:**
Aplikasi langsung crash dengan error: `Too many re-renders. React limits the number of renders to prevent an infinite loop.`

**Versi yang benar:** `setState` hanya boleh dipanggil di dalam **event handler** (seperti `onClick`) atau di dalam `useEffect` (yang akan kita pelajari di Materi 9).

---

## 6. Hubungan dengan API

Saat kamu mengambil data dari REST API nanti, seluruh siklus **loading -> data / error** yang kita pelajari di Fase 1 akan disimpan menggunakan 3 `useState`:

```jsx
function DaftarLaguApi() {
  const [lagu, setLagu] = useState([]);       // Menyimpan array data dari API
  const [loading, setLoading] = useState(false); // Toggle status sedang memuat
  const [error, setError] = useState(null);   // Menyimpan pesan error jika gagal

  // Nanti saat tombol "Muat Lagu" diklik, kita panggil setLoading(true),
  // lalu setLagu(hasilApi) atau setError(pesan), lalu setLoading(false)!
  return (
    <div className="p-4">
      <p>Status loading: {loading ? "Sedang memuat..." : "Siap"}</p>
      <p>Jumlah lagu: {lagu.length}</p>
    </div>
  );
}
```

---

## 7. Latihan Bertingkat

Untuk latihan ini, kita pakai kasus baru: **Remote AC Pintar ("SejukApp")**.

### Level 1 (Mudah — Meniru Contoh)
Buat komponen `PengaturSuhu` dengan state `suhu` (nilai awal `24`). Sediakan tombol `"-"` (menurunkan suhu 1°C) dan `"+"` (menaikkan suhu 1°C) memakai functional update, lalu tampilkan suhu di layar (`24°C`).

<details>
<summary>Klik untuk melihat petunjuk Level 1</summary>

Gunakan `const [suhu, setSuhu] = useState(24);` dengan `setSuhu((prev) => prev - 1)` dan `setSuhu((prev) => prev + 1)`.

</details>

---

### Level 2 (Sedang — Mengubah dan Menggabungkan)
Kembangkan `PengaturSuhu`:
1. Tambahkan batas aman: suhu **tidak boleh kurang dari 16°C** dan **tidak boleh lebih dari 30°C**.
2. Tambahkan state boolean `menyala` (nilai awal `true`) dan tombol `"Power ON / OFF"`. Jika `menyala === false`, ubah warna layar remote menjadi abu-abu gelap dan tampilkan tulisan `"AC Mati"`.

<details>
<summary>Klik untuk melihat petunjuk Level 2</summary>

Untuk batas bawah: `setSuhu((prev) => (prev > 16 ? prev - 1 : prev))`.
Untuk batas atas: `setSuhu((prev) => (prev < 30 ? prev + 1 : prev))`.

</details>

---

### Level 3 (Menantang — Memecahkan Masalah Sendiri)
Tanpa kerangka kode, bangun komponen lengkap `RemoteAC` yang menggabungkan:
1. **Input teks** nama ruangan (nilai awal `"Kamar Tidur"`) yang tampil langsung di bagian atas layar remote.
2. **Toggle Power** (ON/OFF) — saat OFF, tombol `+` dan `-` diberi atribut `disabled={!menyala}` agar tidak bisa diklik!
3. **Counter Suhu** (16°C – 30°C) plus satu tombol **"Mode Turbo (16°C)"** yang langsung menyetel suhu ke `16` sekaligus memastikan `menyala` menjadi `true`!

<details>
<summary>Klik untuk melihat petunjuk Level 3</summary>

Di tombol Mode Turbo, kamu boleh memanggil dua setter sekaligus di dalam satu handler:
```jsx
const handleTurbo = () => {
  setMenyala(true);
  setSuhu(16);
};
```

</details>

---

## 8. Cek Pemahaman

1. **Apa yang tampil di layar setelah tombol diklik 2 kali pada kode ini? Kenapa?**
   ```jsx
   const [skor, setSkor] = useState(0);
   const handleKlik = () => {
     setSkor(skor + 1);
     setSkor(skor + 1);
   };
   ```

2. **Kenapa kode di bawah ini mencetak `0` di console padahal tombol baru saja diklik?**
   ```jsx
   const [count, setCount] = useState(0);
   const handleKlik = () => {
     setCount(count + 1);
     console.log(count);
   };
   ```

3. **Kenapa kita tidak bisa memakai `let count = 0` biasa untuk membuat tombol counter di React?**

4. **Apa error yang terjadi jika kamu menaruh `setCount(count + 1)` langsung di badan komponen (bukan di dalam `onClick`)?**

5. **Jelaskan dengan kata-katamu sendiri:**
   Apa urutan kejadian (*di balik layar*) yang dilakukan React mulai dari saat pengguna mengklik tombol sampai angka baru muncul di layar?

---

## 9. Ringkasan Cepat (Cheat Sheet)

1. **`useState(nilaiAwal)`** memberi komponen "ingatan" dan mengembalikan `[nilai, fungsiPengubah]`.
2. Variabel `let` biasa **tidak** memicu re-render; hanya memanggil `setState` yang membuat React menggambar ulang layar.
3. **`setState` tidak mengubah nilai secara instan** di baris berikutnya—nilai baru baru tersedia di render berikutnya.
4. Gunakan **functional update** (`setCount((prev) => prev + 1)` atau `setOn((prev) => !prev)`) saat nilai baru bergantung pada nilai sebelumnya.
5. **Rules of Hooks:** selalu panggil `useState` di bagian paling atas fungsi komponen (jangan di dalam `if` atau loop).
6. Jangan pernah memanggil `setState` langsung di badan komponen (menyebabkan *infinite loop* / `Too many re-renders`).
7. Satu komponen boleh memiliki beberapa `useState` terpisah (misalnya untuk angka, boolean toggle, dan teks input).

---

### Materi Berikutnya
Di **Materi 4**, kita akan belajar **Conditional Rendering (`cond && <X />` dan ternary)**. Kenapa urutannya begini? Karena sekarang kamu sudah bisa menyimpan berbagai state yang berubah-ubah; langkah berikutnya adalah mempelajari cara menampilkan atau menyembunyikan tombol, pesan, dan banner yang berbeda secara rapi sesuai kondisi state tersebut (sekaligus menghindari jebakan klasik angka `0` pada `&&`)!

---

## Kunci Jawaban & Penjelasan Latihan

### Kunci Jawaban Level 1
```jsx
import { useState } from "react";

function PengaturSuhu() {
  const [suhu, setSuhu] = useState(24);

  return (
    <div className="p-6 max-w-xs bg-white border rounded-xl text-center space-y-4">
      <p className="text-4xl font-bold text-blue-600">{suhu}°C</p>
      <div className="flex justify-center gap-3">
        <button
          onClick={() => setSuhu((prev) => prev - 1)}
          className="px-4 py-2 bg-gray-200 rounded-lg font-bold"
        >
          -
        </button>
        <button
          onClick={() => setSuhu((prev) => prev + 1)}
          className="px-4 py-2 bg-gray-200 rounded-lg font-bold"
        >
          +
        </button>
      </div>
    </div>
  );
}

export default PengaturSuhu;
```

---

### Kunci Jawaban Level 2
```jsx
import { useState } from "react";

function PengaturSuhu() {
  const [suhu, setSuhu] = useState(24);
  const [menyala, setMenyala] = useState(true);

  const turunkanSuhu = () => setSuhu((prev) => (prev > 16 ? prev - 1 : prev));
  const naikkanSuhu = () => setSuhu((prev) => (prev < 30 ? prev + 1 : prev));

  return (
    <div
      className={`p-6 max-w-xs border rounded-xl text-center space-y-4 ${
        menyala ? "bg-white text-gray-900" : "bg-gray-800 text-gray-400"
      }`}
    >
      <p className="text-4xl font-bold">{menyala ? `${suhu}°C` : "AC Mati"}</p>
      <div className="flex justify-center gap-3">
        <button onClick={turunkanSuhu} className="px-4 py-2 bg-gray-200 text-gray-900 rounded-lg font-bold">
          -
        </button>
        <button onClick={naikkanSuhu} className="px-4 py-2 bg-gray-200 text-gray-900 rounded-lg font-bold">
          +
        </button>
      </div>
      <button
        onClick={() => setMenyala((prev) => !prev)}
        className={`w-full py-2 rounded-lg text-white font-semibold ${
          menyala ? "bg-red-500" : "bg-green-600"
        }`}
      >
        {menyala ? "Matikan AC" : "Nyalakan AC"}
      </button>
    </div>
  );
}

export default PengaturSuhu;
```

---

### Kunci Jawaban Level 3
```jsx
import { useState } from "react";

function RemoteAC() {
  const [ruangan, setRuangan] = useState("Kamar Tidur");
  const [suhu, setSuhu] = useState(24);
  const [menyala, setMenyala] = useState(true);

  const handleTurbo = () => {
    setMenyala(true);
    setSuhu(16);
  };

  return (
    <div className="p-6 max-w-sm bg-white border rounded-2xl shadow-sm space-y-4">
      <input
        type="text"
        value={ruangan}
        onChange={(e) => setRuangan(e.target.value)}
        className="w-full border rounded-lg px-3 py-1.5 text-sm"
      />

      <div
        className={`p-5 rounded-xl text-center ${
          menyala ? "bg-blue-50 text-blue-900" : "bg-gray-800 text-gray-400"
        }`}
      >
        <p className="text-xs uppercase tracking-wide">{ruangan || "Ruangan"}</p>
        <p className="text-4xl font-bold mt-1">{menyala ? `${suhu}°C` : "OFF"}</p>
      </div>

      <div className="flex gap-2">
        <button
          disabled={!menyala}
          onClick={() => setSuhu((prev) => (prev > 16 ? prev - 1 : prev))}
          className="flex-1 py-2 bg-gray-200 rounded-lg font-bold disabled:opacity-40"
        >
          -
        </button>
        <button
          disabled={!menyala}
          onClick={() => setSuhu((prev) => (prev < 30 ? prev + 1 : prev))}
          className="flex-1 py-2 bg-gray-200 rounded-lg font-bold disabled:opacity-40"
        >
          +
        </button>
      </div>

      <div className="flex gap-2">
        <button
          onClick={() => setMenyala((prev) => !prev)}
          className={`flex-1 py-2 text-white rounded-lg text-sm font-semibold ${
            menyala ? "bg-red-500" : "bg-green-600"
          }`}
        >
          {menyala ? "Power OFF" : "Power ON"}
        </button>
        <button
          onClick={handleTurbo}
          className="flex-1 py-2 bg-blue-600 text-white rounded-lg text-sm font-semibold"
        >
          ❄️ Mode Turbo
        </button>
      </div>
    </div>
  );
}

export default RemoteAC;
```

---

### Kunci Jawaban Cek Pemahaman (Nomor 1–4)
1. Yang tampil di layar adalah **`2`** (bukan `4`!). Setiap 1 kali klik, kedua `setSkor(skor + 1)` memakai nilai `skor` yang sama dari render saat itu sehingga tiap klik hanya naik `+1` (2 klik = `2`).
2. Karena `setCount(count + 1)` tidak langsung mengubah variabel `count` di render saat ini; ia menjadwalkan nilai baru `1` untuk render berikutnya.
3. Karena mengubah variabel `let` biasa tidak memberi tahu React untuk melakukan *re-render*, sehingga tampilan layar tidak akan ikut berubah.
4. Aplikasi crash dengan error **`Too many re-renders`** (*infinite loop*), karena setiap render langsung memicu `setCount` yang memicu render lagi tanpa henti.
