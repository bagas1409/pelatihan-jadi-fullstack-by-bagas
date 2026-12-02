# Fase 2 — Materi 10: `useRef`

> **Studi Kasus Utama:** Formulir login yang otomatis fokus ke kolom pertama, tombol **"scroll ke atas"** di halaman panjang, dan **penghitung berapa kali komponen di-render** — lengkap dengan perbedaan jelas antara `useRef` dan `useState`.

---

## 1. Gambaran Besar

Sampai Materi 9, setiap kali kita ingin menyimpan nilai di React, kita selalu memakai `useState`—dan setiap kali `setState` dipanggil, React langsung menggambar ulang layar (*re-render*). Masalahnya, ada dua kebutuhan nyata yang tidak bisa diselesaikan oleh `useState`: (1) kita ingin **menyentuh elemen HTML asli** secara langsung (seperti mengarahkan kursor ke kotak input login atau menggulir halaman ke atas), dan (2) kita ingin **menyimpan sebuah nilai yang bertahan antar-render tanpa memicu re-render**.

**`useRef`** menyelesaikan kedua masalah tersebut sekaligus. Kalau kamu paham bedanya `useRef` dan `useState`, kamu bisa membuat pengalaman pengguna (UX) yang mulus (auto-fokus, *smooth scroll*) dan nanti di fase API kamu juga bisa memakainya untuk menyimpan referensi timer atau pembatal request (`AbortController`) tanpa menyebabkan render berlebih.

---

## 2. Analogi Dunia Nyata

Bayangkan ruang kerjamu yang punya **papan pengumuman** dan **laci rahasia + penunjuk laser**:

- **`useState`** seperti **papan pengumuman di dinding**. Setiap kali kamu mengganti tulisan di papan, seluruh ruangan langsung bereaksi (React melakukan **re-render** layar).
- **`useRef`** ibarat gabungan dua alat:
  1. **Laci rahasia (`{ current: ... }`):** Kamu bisa menyimpan dan mengubah catatan di dalamnya (`ref.current = ...`). Catatannya **tidak hilang** meski komponen re-render, tetapi **tidak memicu re-render sama sekali**!
  2. **Penunjuk laser (`ref={namaRef}`):** Kamu mengarahkannya ke satu elemen HTML asli di layar (misalnya kotak input email atau bagian atas halaman) agar bisa memberi perintah fisik browser seperti `.focus()` atau `.scrollIntoView()`.

Kita akan terus memakai analogi papan pengumuman vs laci rahasia + penunjuk laser ini sepanjang materi.

---

## 3. Konsep Inti, Langkah demi Langkah

Sebelum menulis kode, kenali dulu 2 istilah teknis:

- **DOM (*Document Object Model*):** Elemen HTML asli yang sedang hidup di layar browser (seperti kotak `<input>` atau `<div>` sungguhan).
- **Ref Object (`{ current: nilaiAwal }`):** Object sederhana berisi **satu properti bernama `.current`** yang dikembalikan oleh `useRef(nilaiAwal)`.

### Perbedaan `useRef` vs `useState`

| Aspek | `useState` | `useRef` |
| --- | --- | --- |
| Bentuk nilai | `[nilai, setNilai]` | `{ current: nilai }` |
| Mengubah nilai | Lewat `setNilai(...)` | Langsung `ref.current = ...` |
| Memicu **re-render** layar? | **YA** (layar langsung update) | **TIDAK** (diam-diam di belakang layar) |
| Bertahan antar-render? | Ya | Ya |
| Kapan dipakai? | Semua data yang tampil di layar | Akses elemen DOM (`.focus()`, `.scrollIntoView()`), simpan ID timer, hitung render |

---

### Langkah A: Kegunaan 1 — Auto-Fokus ke Kolom Input (`inputRef.current.focus()`)

```jsx
import { useRef, useEffect } from "react";

function FormFokusOtomatis() {
  const emailRef = useRef(null); // 1. Buat penunjuk laser (awal: null)

  // 2. Setelah komponen selesai muncul di layar (mount), arahkan kursor ke input!
  useEffect(() => {
    emailRef.current.focus();
  }, []);

  return (
    <div className="p-6 max-w-sm space-y-3">
      {/* 3. Pasang penunjuk laser ke elemen <input> lewat atribut ref */}
      <input
        ref={emailRef}
        type="email"
        placeholder="Kursor langsung aktif di sini!"
        className="w-full border border-gray-300 rounded-lg px-3 py-2 text-sm"
      />
    </div>
  );
}
```

Penjelasan baris per baris:
- Baris 4: Membuat ref dengan nilai awal `null` (karena sebelum `return` selesai dirender, elemen `<input>` belum ada di layar).
- Baris 15: `ref={emailRef}` menempelkan referensi elemen `<input>` asli ke `emailRef.current`.
- Baris 7–9: Di dalam `useEffect(..., [])` (yang jalan **setelah** layar selesai digambar), kita panggil `emailRef.current.focus()`.

**Yang muncul di layar browser:**
Begitu halaman dibuka, kotak input email langsung menyala (bergaris biru fokus) dan kursor berkedip di dalamnya—pengguna bisa langsung mengetik tanpa perlu mengklik kotak input dulu!

> **Apa yang terjadi di balik layar?**
> 1. React merender `FormFokusOtomatis()` -> `<input>` dibuat di DOM browser.
> 2. React otomatis mengisi `emailRef.current` dengan elemen `<input>` asli tersebut.
> 3. `useEffect(..., [])` berjalan -> memanggil `.focus()` langsung pada DOM `<input>`.

---

### Langkah B: Kegunaan 1 (Lanjutan) — Scroll Mulus ke Elemen Tertentu

Kita cukup menempelkan `ref={atasRef}` di elemen paling atas halaman, lalu memanggil `atasRef.current.scrollIntoView({ behavior: "smooth" })` saat tombol *"Kembali ke Atas"* diklik!

```jsx
const atasRef = useRef(null);

const handleKeAtas = () => {
  atasRef.current?.scrollIntoView({ behavior: "smooth" });
};
```

---

### Langkah C: Kegunaan 2 — Menghitung Jumlah Render Tanpa Infinite Loop

> **Bagian ini memang sering bikin bingung.** Kalau kamu mencoba menghitung berapa kali komponen di-render memakai `useState` di dalam `useEffect`, aplikasi akan **crash karena infinite loop** (render -> `setRenderCount` -> render lagi!).

Dengan `useRef`, kita bisa menaikkan `renderCount.current += 1` **tanpa memicu render baru**:

```jsx
import { useState, useRef, useEffect } from "react";

function PenghitungRender() {
  const [teks, setTeks] = useState("");
  const jumlahRender = useRef(1); // Laci rahasia: mulai dari render ke-1

  useEffect(() => {
    jumlahRender.current = jumlahRender.current + 1;
  });

  return (
    <div className="p-6 space-y-2">
      <input
        value={teks}
        onChange={(e) => setTeks(e.target.value)}
        placeholder="Ketik untuk memicu re-render..."
        className="border rounded-lg px-3 py-2 text-sm"
      />
      <p className="text-xs text-gray-500">
        Komponen ini sudah dirender: <strong>{jumlahRender.current}</strong> kali
      </p>
    </div>
  );
}
```

Penjelasan: Setiap kali kamu mengetik 1 huruf, `setTeks` memicu re-render, lalu `useEffect` menambahkan `jumlahRender.current` sebanyak 1 secara diam-diam (tidak memicu render tambahan!).

---

## 4. Studi Kasus Utama: Portal Login & Panduan Panjang ("PortalKampus")

**Situasi:**
Kamu membangun halaman **Login & Panduan Penggunaan** untuk **"PortalKampus"**. Kamu ingin memberikan 3 fitur sekaligus: (1) saat halaman dibuka, kursor **otomatis fokus** ke kolom Email; (2) di bagian atas ada lencana debug yang menampilkan **berapa kali komponen di-render**; dan (3) di bagian paling bawah panduan panjang ada tombol **"⬆️ Kembali ke Atas"** yang langsung menggulir layar secara mulus ke formulir login.

---

### Tahap 1: Versi Paling Dasar

Hanya membuat 1 formulir login dengan `emailRef` dan `useEffect` untuk `.focus()` (seperti Langkah A).

---

### Tahap 2: Versi Lebih Rapi & Lengkap (Siap Tempel ke Vite + Tailwind!)

Kita buat 2 file:
1. `src/components/HalamanPortal.jsx` — menggabungkan auto-fokus (`emailRef` & `passwordRef`), penghitung render (`jumlahRenderRef`), dan tombol scroll ke atas (`atasRef`).
2. `src/App.jsx` — pembungkus utama.

**1. File: `src/components/HalamanPortal.jsx`**
```jsx
import { useState, useRef, useEffect } from "react";

const daftarPanduan = [
  "1. Gunakan email resmi kampus (@kampus.ac.id) untuk masuk.",
  "2. Password minimal terdiri dari 8 karakter kombinasi huruf dan angka.",
  "3. Pastikan sudah melunasi UKT sebelum masa pengisian KRS dibuka.",
  "4. Jika lupa password, hubungi admin prodi dengan membawa KTM.",
  "5. Jangan bagikan akun portalmu kepada orang lain demi keamanan data.",
  "6. Selalu klik tombol Logout jika login menggunakan komputer laboratorium."
];

function HalamanPortal() {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [pesan, setPesan] = useState("");

  // 3 buah useRef dengan tugas masing-masing:
  const atasRef = useRef(null);         // Penunjuk ke bagian paling atas halaman
  const emailRef = useRef(null);        // Penunjuk ke input email (auto-fokus)
  const passwordRef = useRef(null);     // Penunjuk ke input password
  const jumlahRender = useRef(1);       // Laci rahasia penghitung render

  // Auto-fokus ke kolom email sekali saat halaman baru dibuka
  useEffect(() => {
    emailRef.current?.focus();
  }, []);

  // Naikkan penghitung render setiap selesai render (tanpa infinite loop!)
  useEffect(() => {
    jumlahRender.current += 1;
  });

  const handleSubmit = (e) => {
    e.preventDefault();
    if (!email.trim()) {
      setPesan("Email belum diisi!");
      emailRef.current?.focus(); // Arahkan kursor kembali ke email!
      return;
    }
    if (!password.trim()) {
      setPesan("Password belum diisi!");
      passwordRef.current?.focus(); // Arahkan kursor ke password!
      return;
    }
    setPesan(`Berhasil masuk sebagai ${email}!`);
  };

  const handleScrollKeAtas = () => {
    atasRef.current?.scrollIntoView({ behavior: "smooth" });
    emailRef.current?.focus();
  };

  return (
    <div ref={atasRef} className="max-w-md mx-auto space-y-6">
      {/* Lencana Penghitung Render */}
      <div className="p-3 bg-blue-50 border border-blue-200 rounded-xl text-xs text-blue-800 flex justify-between">
        <span>PortalKampus — Demo useRef</span>
        <span>
          Render ke-<strong>{jumlahRender.current}</strong>
        </span>
      </div>

      {/* Form Login dengan Auto-Fokus */}
      <form
        onSubmit={handleSubmit}
        className="bg-white p-6 rounded-2xl border border-gray-200 shadow-sm space-y-4"
      >
        <h1 className="text-xl font-bold text-gray-900">Masuk PortalKampus</h1>

        <div>
          <label className="block text-sm font-medium text-gray-700 mb-1">
            Email Kampus
          </label>
          <input
            ref={emailRef}
            type="email"
            value={email}
            onChange={(e) => setEmail(e.target.value)}
            placeholder="nama@kampus.ac.id"
            className="w-full border border-gray-300 rounded-lg px-3 py-2 text-sm"
          />
        </div>

        <div>
          <label className="block text-sm font-medium text-gray-700 mb-1">
            Password
          </label>
          <input
            ref={passwordRef}
            type="password"
            value={password}
            onChange={(e) => setPassword(e.target.value)}
            placeholder="••••••••"
            className="w-full border border-gray-300 rounded-lg px-3 py-2 text-sm"
          />
        </div>

        {pesan && (
          <p className="text-sm font-medium text-blue-700 bg-blue-50 p-2.5 rounded-lg">
            {pesan}
          </p>
        )}

        <button
          type="submit"
          className="w-full py-2.5 bg-blue-600 text-white font-semibold rounded-xl hover:bg-blue-700"
        >
          Masuk
        </button>
      </form>

      {/* Bagian Panduan Panjang (agar halaman bisa di-scroll ke bawah) */}
      <div className="bg-white p-6 rounded-2xl border border-gray-200 shadow-sm space-y-6">
        <h2 className="font-bold text-gray-900">Panduan Penggunaan Portal</h2>
        {daftarPanduan.map((teks) => (
          <div key={teks} className="p-4 bg-gray-50 rounded-xl text-sm text-gray-700 py-10">
            {teks}
          </div>
        ))}

        <button
          type="button"
          onClick={handleScrollKeAtas}
          className="w-full py-3 bg-gray-900 text-white text-sm font-semibold rounded-xl hover:bg-gray-800"
        >
          ⬆️ Kembali ke Atas & Fokus Login
        </button>
      </div>
    </div>
  );
}

export default HalamanPortal;
```

**2. File: `src/App.jsx`**
```jsx
import HalamanPortal from "./components/HalamanPortal";

function App() {
  return (
    <div className="min-h-screen bg-gray-100 p-6">
      <HalamanPortal />
    </div>
  );
}

export default App;
```

---

### Tebak Dulu!
Sebelum kamu menjalankan kode di atas, coba jawab 2 pertanyaan ini:
1. Kamu mengetik email `"dina@kampus.ac.id"`, lalu langsung menekan tombol **Masuk** tanpa mengisi password. Selain muncul pesan `"Password belum diisi!"`, hal keren apa lagi yang otomatis terjadi?
2. Jika kamu menambahkan tombol biasa yang hanya menjalankan `jumlahRender.current += 1` (tanpa memanggil `setState` apa pun), apakah angka `Render ke-...` di layar langsung ikut naik saat tombol itu diklik?

**Jawaban:**
1. Kursor ketikan **otomatis melompat fokus ke kotak Password** berkat `passwordRef.current?.focus()`!
2. **Tidak!** Karena mengubah `ref.current` **tidak memicu re-render**. Nilai di dalam laci rahasianya memang bertambah, tapi layar tidak digambar ulang sampai ada perubahan `useState`!

**Tampilan & perilaku akhir di layar browser:**
Saat dibuka, kursor langsung berkedip di kolom Email. Setiap ketikan menaikkan angka *Render ke-X* dengan mulus. Scroll sampai ke bawah panduan panjang lalu klik **⬆️ Kembali ke Atas & Fokus Login** -> halaman meluncur halus ke atas dan kursor langsung aktif di kotak Email!

---

## 5. Kesalahan Umum yang Sering Dialami Pemula

### Kesalahan 1: Lupa Menulis `.current`

**Kode yang salah:**
```jsx
const inputRef = useRef(null);
inputRef.focus(); // ❌ Salah!
```

**Gejala di console:** `TypeError: inputRef.focus is not a function`

**Versi yang benar:** `inputRef.current.focus();` (atau lebih aman: `inputRef.current?.focus();`).

---

### Kesalahan 2: Mengakses `ref.current` Langsung Saat Render (Sebelum DOM Terbentuk)

**Kode yang salah:**
```jsx
function Contoh() {
  const inputRef = useRef(null);
  inputRef.current.focus(); // ❌ Masih null! Elemen <input> belum dirender!
  return <input ref={inputRef} />;
}
```

**Gejala di console:** `TypeError: Cannot read properties of null (reading 'focus')`

**Versi yang benar:** Akses `ref.current` hanya di dalam **`useEffect`** atau di dalam **event handler** (`onClick`, `onSubmit`).

---

### Kesalahan 3: Memakai `useRef` untuk Data yang Harus Tampil Berubah di Layar

**Kode yang salah:**
```jsx
function CounterGagal() {
  const angka = useRef(0);
  return (
    <button onClick={() => { angka.current += 1; }}>
      Angka: {angka.current} {/* Layar TETAP 0! */}
    </button>
  );
}
```

**Penyebab:** `useRef` tidak pernah memicu re-render! Untuk data yang harus tampil berubah di layar, wajib pakai **`useState`**.

---

### Kesalahan 4: Memanipulasi Isi Teks/Class DOM Langsung Lewat `ref` Padahal Bisa Pakai State

Jangan menulis `divRef.current.innerHTML = "Halo"` di React—itu melangkahi cara kerja React! Gunakan `ref` DOM hanya untuk hal yang tidak bisa dilakukan lewat state/JSX, seperti `.focus()`, `.scrollIntoView()`, atau mengontrol `<video>`/`<audio>` (`.play()`/`.pause()`).

---

## 6. Hubungan dengan API

Di fase API nanti, `useRef` sering dipakai untuk **dua hal praktis**:
1. Mengarahkan fokus kursor ke kotak pencarian secara otomatis setelah data awal dari API selesai dimuat.
2. Menyimpan referensi pembatal request (`AbortController`) atau ID timer tanpa memicu re-render tambahan saat pengguna mengetik cepat di kolom pencarian.

---

## 7. Latihan Bertingkat

Untuk latihan ini, kita pakai kasus baru: **Halaman Baca Artikel & Lompat Bab ("BacaArtikel")**.

### Level 1 (Mudah — Meniru Contoh)
Buat komponen `KotakKomentar` berisi `<textarea>` dan tombol `"Tulis Komentar"`. Saat tombol `"Tulis Komentar"` diklik, kursor otomatis fokus ke dalam `<textarea>` menggunakan `useRef`.

<details>
<summary>Klik untuk melihat petunjuk Level 1</summary>

Buat `const textareaRef = useRef(null);`, pasang `ref={textareaRef}` di `<textarea>`, lalu panggil `textareaRef.current?.focus()` di `onClick` tombol.

</details>

---

### Level 2 (Sedang — Mengubah dan Menggabungkan)
Buat komponen `DaftarKlikRahasia`:
1. Buat `const jumlahKlik = useRef(0);` (bukan `useState`!).
2. Sediakan tombol `"Klik Diam-Diam"` yang hanya menjalankan `jumlahKlik.current += 1;` (layar tidak re-render!).
3. Sediakan tombol `"Lihat Total Klik"` yang menyalin `jumlahKlik.current` ke sebuah `useState` bernama `tampilKlik` agar baru muncul di layar saat tombol kedua diklik!

<details>
<summary>Klik untuk melihat petunjuk Level 2</summary>

`onClick={() => setTampilKlik(jumlahKlik.current)}`

</details>

---

### Level 3 (Menantang — Memecahkan Masalah Sendiri)
Tanpa kerangka kode, bangun komponen `BacaArtikel` dengan:
1. 3 tombol navigasi cepat di atas: `"Bab 1"`, `"Bab 2"`, dan `"Kolom Komentar"`.
2. Tiga bagian konten panjang (`Bab 1`, `Bab 2`, dan `Kolom Komentar` berisi `<textarea>`), masing-masing diberi `ref` tersendiri.
3. Mengklik `"Bab 1"` atau `"Bab 2"` menggulir halus ke bab tersebut (`scrollIntoView({ behavior: "smooth" })`).
4. Mengklik `"Kolom Komentar"` menggulir halus ke bagian komentar **sekaligus** otomatis mengarahkan kursor fokus ke dalam `<textarea>`!

<details>
<summary>Klik untuk melihat petunjuk Level 3</summary>

Buat `bab1Ref`, `bab2Ref`, dan `komentarRef`. Pada tombol Kolom Komentar, panggil `komentarRef.current?.scrollIntoView({ behavior: "smooth" });` lalu `komentarRef.current?.focus();`.

</details>

---

## 8. Cek Pemahaman

1. **Apa 2 perbedaan paling mendasar antara `useState` dan `useRef`?**
2. **Kenapa kita harus menulis `inputRef.current.focus()` dan bukan `inputRef.focus()`?**
3. **Jika kamu punya tombol yang menjalankan `klikRef.current += 1` lalu menampilkan `{klikRef.current}` di JSX, apa yang terlihat di layar saat tombol diklik 5 kali? Kenapa?**
4. **Kapan waktu yang aman untuk mengakses `ref.current` yang terhubung ke elemen DOM?**
5. **Jelaskan dengan kata-katamu sendiri:**
   Sebutkan 2 contoh nyata kapan kamu **harus** memakai `useRef` dan 1 contoh kapan kamu **tetap harus** memakai `useState`!

---

## 9. Ringkasan Cepat (Cheat Sheet)

1. **`useRef(nilaiAwal)`** mengembalikan object `{ current: nilaiAwal }` yang bertahan antar-render.
2. Mengubah **`ref.current`** **TIDAK memicu re-render** layar (berbeda dengan `useState`).
3. **Kegunaan 1 (DOM):** pasang `ref={namaRef}` di elemen JSX untuk memanggil `.focus()`, `.scrollIntoView({ behavior: "smooth" })`, atau kontrol `<audio>`/`<video>`.
4. **Kegunaan 2 (Data diam-diam):** menyimpan penghitung render, ID timer, atau nilai sebelumnya tanpa memicu re-render.
5. Selalu akses elemen DOM lewat `ref.current` di dalam **`useEffect`** atau **event handler**, jangan langsung di badan komponen.
6. Selalu gunakan optional chaining **`ref.current?.focus()`** agar aman jika elemen belum tampil.
7. Aturan emas: jika perubahan data **harus tampil di layar**, pakai **`useState`**; jika **tidak perlu re-render** atau butuh akses DOM fisik, pakai **`useRef`**.

---

### Materi Berikutnya
Di **Materi 11**, kita akan belajar **`useMemo` dan `useCallback`** (cukup tahu, jangan berlebihan!). Kenapa urutannya begini? Di Materi 10 tadi kamu baru saja memantau sendiri berapa kali komponen melakukan *re-render* setiap kali state berubah; di Materi 11 kamu akan belajar memahami kapan *re-render* itu benar-benar terasa lambat (misalnya memfilter 5.000 data sekaligus) dan kapan optimasi justru tidak perlu dilakukan!

---

## Kunci Jawaban & Penjelasan Latihan

### Kunci Jawaban Level 1
```jsx
import { useRef } from "react";

function KotakKomentar() {
  const textareaRef = useRef(null);

  return (
    <div className="p-6 max-w-sm bg-white border rounded-xl space-y-3">
      <button
        onClick={() => textareaRef.current?.focus()}
        className="px-3 py-1.5 bg-blue-600 text-white text-xs rounded-lg"
      >
        Tulis Komentar
      </button>
      <textarea
        ref={textareaRef}
        rows={3}
        placeholder="Tulis komentarmu di sini..."
        className="w-full border rounded-lg p-2.5 text-sm"
      />
    </div>
  );
}

export default KotakKomentar;
```

---

### Kunci Jawaban Level 2
```jsx
import { useState, useRef } from "react";

function DaftarKlikRahasia() {
  const jumlahKlik = useRef(0);
  const [tampilKlik, setTampilKlik] = useState(0);

  return (
    <div className="p-6 max-w-sm bg-white border rounded-xl space-y-3">
      <p className="text-sm">
        Total klik yang ditampilkan: <strong>{tampilKlik}</strong>
      </p>
      <div className="flex gap-2">
        <button
          onClick={() => {
            jumlahKlik.current += 1;
          }}
          className="px-3 py-2 bg-gray-200 rounded-lg text-xs font-medium"
        >
          Klik Diam-Diam
        </button>
        <button
          onClick={() => setTampilKlik(jumlahKlik.current)}
          className="px-3 py-2 bg-blue-600 text-white rounded-lg text-xs font-medium"
        >
          Lihat Total Klik
        </button>
      </div>
    </div>
  );
}

export default DaftarKlikRahasia;
```

---

### Kunci Jawaban Level 3
```jsx
import { useRef } from "react";

function BacaArtikel() {
  const bab1Ref = useRef(null);
  const bab2Ref = useRef(null);
  const komentarRef = useRef(null);

  const lompatKe = (refTarget, fokus = false) => {
    refTarget.current?.scrollIntoView({ behavior: "smooth" });
    if (fokus) {
      refTarget.current?.focus();
    }
  };

  return (
    <div className="p-6 max-w-md mx-auto space-y-6">
      <div className="sticky top-2 bg-white p-3 border rounded-xl shadow-sm flex gap-2 text-xs">
        <button onClick={() => lompatKe(bab1Ref)} className="px-3 py-1.5 bg-gray-100 rounded-lg">
          Bab 1
        </button>
        <button onClick={() => lompatKe(bab2Ref)} className="px-3 py-1.5 bg-gray-100 rounded-lg">
          Bab 2
        </button>
        <button
          onClick={() => lompatKe(komentarRef, true)}
          className="px-3 py-1.5 bg-blue-600 text-white rounded-lg ml-auto"
        >
          Kolom Komentar
        </button>
      </div>

      <section ref={bab1Ref} className="p-6 bg-white border rounded-xl h-80">
        <h2 className="font-bold text-lg">Bab 1: Pengenalan</h2>
        <p className="text-sm text-gray-600 mt-2">Isi artikel bab pertama yang panjang...</p>
      </section>

      <section ref={bab2Ref} className="p-6 bg-white border rounded-xl h-80">
        <h2 className="font-bold text-lg">Bab 2: Pembahasan</h2>
        <p className="text-sm text-gray-600 mt-2">Isi artikel bab kedua yang panjang...</p>
      </section>

      <section className="p-6 bg-white border rounded-xl space-y-2">
        <h2 className="font-bold text-sm">Tinggalkan Komentar</h2>
        <textarea
          ref={komentarRef}
          rows={4}
          placeholder="Tulis komentarmu..."
          className="w-full border rounded-lg p-3 text-sm"
        />
      </section>
    </div>
  );
}

export default BacaArtikel;
```

---

### Kunci Jawaban Cek Pemahaman (Nomor 1–4)
1. (1) Mengubah `useState` **memicu re-render**, sedangkan mengubah `useRef` **tidak memicu re-render**; (2) `useState` diubah lewat fungsi `setState(...)`, sedangkan `useRef` diubah langsung lewat `ref.current = ...`.
2. Karena `useRef` mengembalikan object `{ current: ... }`; elemen DOM atau nilai yang disimpan berada di dalam properti `.current`.
3. Layar tetap menampilkan **`0`** — karena mengubah `klikRef.current` tidak memicu React melakukan re-render.
4. Di dalam **`useEffect`** (setelah komponen selesai dirender ke DOM) atau di dalam **event handler** (`onClick`, `onSubmit`).
