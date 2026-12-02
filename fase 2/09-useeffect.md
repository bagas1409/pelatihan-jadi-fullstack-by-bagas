# Fase 2 — Materi 9: `useEffect` (Kapan Jalan, Dependency Array, dan Cleanup)

> **Studi Kasus Utama:** Stopwatch dan pengatur waktu belajar (Pomodoro), plus judul tab browser yang otomatis berubah mengikuti state.

---

## 1. Gambaran Besar

Sampai Materi 8, seluruh kode di dalam komponen React hanya melakukan satu hal: mengubah `props` dan `state` menjadi tampilan JSX. Tapi di aplikasi nyata, komponen sering perlu berinteraksi dengan **"dunia luar" React**—misalnya menyalakan timer (`setInterval`), mengubah judul tab browser (`document.title`), mendengarkan event `window` (seperti *resize* layar), atau menyimpan data ke `localStorage`.

**`useEffect`** adalah Hook khusus untuk menjalankan tugas-tugas "dunia luar" tersebut (**side effect**) di waktu yang tepat dan membersihkannya saat tidak dibutuhkan lagi. Kalau kamu tidak paham cara kerja *dependency array* dan *cleanup* di `useEffect`, kamu akan sangat mudah membuat *infinite loop* (browser hang) dan kebingungan saat mengambil data otomatis dari REST API di fase berikutnya!

---

## 2. Analogi Dunia Nyata

Bayangkan seorang **asisten pribadi di ruang belajar** yang bertugas mengurus segala pekerjaan di luar menulis di papan tulis (JSX):

- **Side Effect:** Tugas di luar menggambar tampilan, seperti menyalakan stopwatch (`setInterval`), mengganti tulisan di papan nama pintu (`document.title`), atau memasang sensor suara (`addEventListener`).
- **Dependency Array (`[...]`):** **Jadwal kerja sang asisten**—kapan saja ia harus menjalankan tugasnya.
- **Cleanup Function (`return () => { ... }`):** **Tugas beres-beres sang asisten**—mematikan stopwatch lama (`clearInterval`) atau mencabut sensor (`removeEventListener`) sebelum menyalakan yang baru atau sebelum ruangan ditutup! Tanpa beres-beres, stopwatch lama tetap berdetak di belakang layar dan akhirnya bertumpuk 2x, 3x lebih cepat!

Kita akan terus memakai analogi asisten ruang belajar dan tugas beres-beres ini sepanjang materi.

---

## 3. Konsep Inti, Langkah demi Langkah

Sebelum masuk ke kode, kenali dulu 4 istilah teknis React di materi ini:

- **Mount & Unmount:** **Mount** adalah momen komponen **pertama kali muncul** di layar; **Unmount** adalah momen komponen **dihapus/hilang** dari layar (misal pindah halaman atau disembunyikan lewat conditional rendering).
- **Dependency Array:** Argumen kedua pada `useEffect(fn, [...])` yang memberi tahu React **kapan** effect harus dijalankan ulang.
- **Cleanup Function:** Fungsi yang kamu `return` dari dalam `useEffect`. React menjalankannya tepat **sebelum effect berjalan ulang** dan saat komponen **unmount**.
- **`<StrictMode>`:** Pembungkus bawaan Vite di `src/main.jsx` yang aktif **hanya saat development** (bukan di produksi) untuk membantu mendeteksi bug cleanup dengan cara menjalankan *mount -> cleanup -> mount lagi* (total 2 kali!).

---

### Langkah A: Tiga Bentuk Dependency Array & Akibat Masing-Masing

```jsx
import { useState, useEffect } from "react";

function DemoDependency() {
  const [detik, setDetik] = useState(0);

  // 1. TANPA dependency array -> jalan di SETIAP render (jarang dipakai!)
  useEffect(() => {
    console.log("1. Jalan di SETIAP render!");
  });

  // 2. Array KOSONG [] -> jalan HANYA SEKALI saat pertama muncul (mount)
  useEffect(() => {
    console.log("2. Jalan SEKALI saat komponen pertama kali muncul!");
  }, []);

  // 3. Array BERISI NILAI [detik] -> jalan saat mount + setiap kali 'detik' berubah
  useEffect(() => {
    document.title = `Detik ke-${detik} | Belajar React`;
    console.log(`3. Judul tab diubah menjadi Detik ke-${detik}`);
  }, [detik]);

  return (
    <div className="p-6">
      <button
        onClick={() => setDetik((prev) => prev + 1)}
        className="px-4 py-2 bg-blue-600 text-white rounded-lg"
      >
        Tambah Detik ({detik})
      </button>
    </div>
  );
}
```

Penjelasan baris per baris:
- Baris 7–9: Tanpa argumen kedua -> asisten bekerja ulang setiap kali komponen render karena alasan apa pun.
- Baris 12–14: Dengan `[]` -> asisten hanya bekerja **1 kali** saat komponen pertama kali muncul di layar (sangat sering dipakai untuk *fetch* data awal dari API nanti!).
- Baris 17–20: Dengan `[detik]` -> asisten memperbarui judul tab browser (`document.title`) di awal **dan** setiap kali nilai `detik` berubah.

**Yang muncul di layar browser:**
Sebuah tombol biru `Tambah Detik (0)`. Perhatikan **judul tab browser** di bagian paling atas: awalnya tertulis `"Detik ke-0 | Belajar React"`. Setiap kali tombol diklik, baik teks tombol maupun judul tab browser langsung berubah menjadi `1`, `2`, `3`, dst.!

> **Apa yang terjadi di balik layar?**
> 1. Pengguna klik tombol -> `setDetik` ubah state `0` menjadi `1`.
> 2. React melakukan **re-render** dan memperbarui layar menjadi `Tambah Detik (1)`.
> 3. **Setelah layar selesai digambar**, React mengecek dependency `[detik]`: nilainya berubah (`0 !== 1`) -> `useEffect` nomor 3 dijalankan -> judul tab browser berubah!

---

### Langkah B: Cleanup Function (`setInterval` dan `addEventListener`)

> **Bagian ini memang sering bikin bingung.** Setiap kali kamu menyalakan sesuatu yang terus berjalan (`setInterval`) atau menempelkan pendengar global (`window.addEventListener`), kamu **WAJIB** mematikannya di dalam `return () => { ... }`!

#### 1. Cleanup pada `setInterval` (Timer):
```jsx
useEffect(() => {
  if (!berjalan) return; // Jangan nyalakan timer jika sedang dijeda

  const idInterval = setInterval(() => {
    setDetik((prev) => prev + 1); // Wajib functional update!
  }, 1000);

  // CLEANUP: Matikan interval saat 'berjalan' berubah atau komponen unmount!
  return () => {
    clearInterval(idInterval);
  };
}, [berjalan]);
```

#### 2. Cleanup pada `window.addEventListener` (Contoh: tombol `Escape`):
```jsx
useEffect(() => {
  const handleKeyDown = (e) => {
    if (e.key === "Escape") {
      console.log("Tombol Escape ditekan!");
    }
  };

  window.addEventListener("keydown", handleKeyDown);

  // CLEANUP: Cabut listener agar tidak menumpuk di memori!
  return () => {
    window.removeEventListener("keydown", handleKeyDown);
  };
}, []);
```

> **Kenapa di proyek Vite `useEffect(..., [])` tercetak 2 kali di console?**
> **Bagian ini memang sering bikin bingung.** Jika kamu melihat `src/main.jsx` di proyek Vite, komponen `<App />` dibungkus oleh `<StrictMode>`. Di mode *development*, React sengaja menjalankan **mount -> cleanup -> mount lagi** untuk membuktikan bahwa **cleanup function**-mu bekerja dengan benar (tidak ada timer atau listener yang bocor!). Saat aplikasi di-build untuk pengguna nyata (*production*), `useEffect(..., [])` hanya berjalan **1 kali**!

---

## 4. Studi Kasus Utama: Stopwatch & Timer Pomodoro ("FokusTimer")

**Situasi:**
Kamu membuat aplikasi pengatur waktu belajar **"FokusTimer"** yang memiliki 2 mode: **Pomodoro** (hitung mundur 25 menit untuk fokus belajar) dan **Stopwatch** (hitung maju dari `00:00`). Selama timer berjalan, **judul tab browser (`document.title`)** ikut menampilkan sisa waktu secara *real-time* sehingga kamu tetap bisa melihat waktunya meski sedang membuka tab lain!

---

### Tahap 1: Versi Paling Dasar

Membuat 1 stopwatch maju sederhana dengan `setInterval` + `clearInterval` di cleanup (seperti Langkah B).

---

### Tahap 2: Versi Lebih Rapi & Lengkap (Siap Tempel ke Vite + Tailwind!)

Kita buat 2 file:
1. `src/components/PomodoroTimer.jsx` — memiliki mode Pomodoro (25:00 mundur) & Stopwatch (00:00 maju), tombol Mulai/Jeda/Reset, plus 2 `useEffect` terpisah (satu untuk `setInterval` dengan cleanup, satu untuk `document.title` dengan cleanup!).
2. `src/App.jsx` — pembungkus utama.

**1. File: `src/components/PomodoroTimer.jsx`**
```jsx
import { useState, useEffect } from "react";

const DURASI_POMODORO = 25 * 60; // 25 menit = 1500 detik

const formatWaktu = (totalDetik) => {
  const menit = Math.floor(totalDetik / 60);
  const detik = totalDetik % 60;
  return `${String(menit).padStart(2, "0")}:${String(detik).padStart(2, "0")}`;
};

function PomodoroTimer() {
  const [mode, setMode] = useState("pomodoro"); // "pomodoro" atau "stopwatch"
  const [detik, setDetik] = useState(DURASI_POMODORO);
  const [berjalan, setBerjalan] = useState(false);

  // EFFECT 1: Menjalankan & membersihkan setInterval
  useEffect(() => {
    if (!berjalan) return;

    const idInterval = setInterval(() => {
      setDetik((prev) => {
        if (mode === "pomodoro") {
          if (prev <= 1) {
            setBerjalan(false); // Berhenti otomatis saat mencapai 00:00
            return 0;
          }
          return prev - 1;
        }
        return prev + 1; // Mode stopwatch: hitung maju
      });
    }, 1000);

    // CLEANUP: WAJIB matikan interval sebelum effect jalan ulang / unmount!
    return () => {
      clearInterval(idInterval);
    };
  }, [berjalan, mode]);

  // EFFECT 2: Sinkronisasi judul tab browser dengan state waktu
  useEffect(() => {
    if (berjalan) {
      document.title = `(${formatWaktu(detik)}) FokusTimer`;
    } else {
      document.title = "FokusTimer — Pengatur Waktu Belajar";
    }

    return () => {
      document.title = "FokusTimer";
    };
  }, [detik, berjalan]);

  const handleGantiMode = (modeBaru) => {
    setBerjalan(false);
    setMode(modeBaru);
    setDetik(modeBaru === "pomodoro" ? DURASI_POMODORO : 0);
  };

  const handleReset = () => {
    setBerjalan(false);
    setDetik(mode === "pomodoro" ? DURASI_POMODORO : 0);
  };

  return (
    <div className="bg-white p-6 rounded-2xl border border-gray-200 shadow-sm text-center space-y-6">
      {/* Pilihan Mode */}
      <div className="flex bg-gray-100 p-1 rounded-xl">
        <button
          onClick={() => handleGantiMode("pomodoro")}
          className={`flex-1 py-2 text-sm font-semibold rounded-lg ${
            mode === "pomodoro" ? "bg-white text-blue-600 shadow-sm" : "text-gray-500"
          }`}
        >
          🍅 Pomodoro (25m)
        </button>
        <button
          onClick={() => handleGantiMode("stopwatch")}
          className={`flex-1 py-2 text-sm font-semibold rounded-lg ${
            mode === "stopwatch" ? "bg-white text-blue-600 shadow-sm" : "text-gray-500"
          }`}
        >
          ⏱️ Stopwatch
        </button>
      </div>

      {/* Layar Waktu */}
      <div>
        <p className="text-xs uppercase tracking-widest text-gray-400 font-semibold">
          {mode === "pomodoro" ? "Waktu Fokus Tersisa" : "Waktu Berjalan"}
        </p>
        <p className="text-6xl font-mono font-bold text-gray-900 mt-2">
          {formatWaktu(detik)}
        </p>
        {mode === "pomodoro" && detik === 0 && (
          <p className="text-sm text-green-600 font-semibold mt-2">
            🎉 Sesi fokus selesai! Waktunya istirahat 5 menit.
          </p>
        )}
      </div>

      {/* Tombol Kontrol */}
      <div className="flex gap-3">
        <button
          onClick={() => setBerjalan((prev) => !prev)}
          disabled={mode === "pomodoro" && detik === 0}
          className={`flex-1 py-3 text-white font-semibold rounded-xl disabled:bg-gray-300 ${
            berjalan
              ? "bg-yellow-500 hover:bg-yellow-600"
              : "bg-blue-600 hover:bg-blue-700"
          }`}
        >
          {berjalan ? "⏸️ Jeda" : "▶️ Mulai"}
        </button>
        <button
          onClick={handleReset}
          className="px-5 py-3 bg-gray-100 text-gray-700 font-semibold rounded-xl hover:bg-gray-200"
        >
          Reset
        </button>
      </div>
    </div>
  );
}

export default PomodoroTimer;
```

**2. File: `src/App.jsx`**
```jsx
import PomodoroTimer from "./components/PomodoroTimer";

function App() {
  return (
    <div className="min-h-screen bg-gray-100 flex items-center justify-center p-6">
      <div className="w-full max-w-sm">
        <PomodoroTimer />
      </div>
    </div>
  );
}

export default App;
```

---

### Tebak Dulu!
Sebelum menjalankan kode di atas, coba jawab 2 pertanyaan ini:
1. Apa yang terjadi jika kita **menghapus bagian `return () => { clearInterval(idInterval); };`** di Effect 1, lalu kamu menekan **Mulai -> Jeda -> Mulai** beberapa kali?
2. Mengapa di dalam `setInterval` kita menulis `setDetik((prev) => prev + 1)` dan bukan `setDetik(detik + 1)`?

**Jawaban:**
1. Interval lama **tidak pernah mati**! Saat kamu menekan **Jeda**, timer tetap berjalan sendiri di belakang layar; dan saat kamu menekan **Mulai** lagi, interval kedua ikut menyala sehingga angkanya meloncat **2 detik per detik, lalu 3 detik per detik**!
2. Karena `detik` tidak ada di dependency array `[berjalan, mode]`. Jika menulis `setDetik(detik + 1)`, interval akan terus memakai nilai `detik` lama (`0 + 1` selamanya) sehingga timer macet di angka `1`! Dengan `prev => prev + 1`, ia selalu memakai nilai paling baru.

**Tampilan & perilaku akhir di layar browser:**
Kartu timer bersih dengan tab *🍅 Pomodoro* dan *⏱️ Stopwatch*. Klik **Mulai** -> angka berdetak mulus tiap 1 detik dan judul tab browser langsung berubah menjadi `(24:59) FokusTimer`, `(24:58) FokusTimer`, dst. Klik **Jeda** -> berhenti presisi tanpa kebocoran interval!

---

## 5. Kesalahan Umum yang Sering Dialami Pemula

### Kesalahan 1: Loop Tak Berujung (*Infinite Loop*) di `useEffect`!

**Bagian ini memang sering bikin bingung — dan paling sering membuat tab browser nge-hang!**

**Kode yang salah:**
```jsx
function BahayaLoop() {
  const [angka, setAngka] = useState(0);

  // ❌ SALAH: mengubah 'angka' di dalam useEffect yang memantau [angka] (atau tanpa array)!
  useEffect(() => {
    setAngka(angka + 1);
  }, [angka]);

  return <p>{angka}</p>;
}
```

**Gejala di layar / browser:**
Angka meloncat ribuan kali per detik, kipas laptop berputar kencang, atau browser membeku!

**Penyebab:**
Render -> `useEffect` jalan -> `setAngka` ubah `angka` -> memicu render baru -> karena `angka` berubah, `useEffect` jalan lagi -> tak pernah berhenti!

**Versi yang benar:**
Jangan mengubah state yang sama yang menjadi dependency-nya tanpa syarat berhenti yang jelas, atau pindahkan perubahan state ke event handler (`onClick`) / `setInterval` dengan cleanup.

---

### Kesalahan 2: Lupa Cleanup pada `setInterval` atau `window.addEventListener`

Tanpa `return () => clearInterval(id)` atau `return () => window.removeEventListener(...)`, proses lama menumpuk terus di memori (*memory leak*) dan menyebabkan bug aneh.

---

### Kesalahan 3: Menjadikan Callback `useEffect` Langsung `async`

**Kode yang salah:**
```jsx
// ❌ DILARANG! Callback useEffect tidak boleh langsung async!
useEffect(async () => {
  await sesuatu();
}, []);
```

**Gejala di console:**
Warning React karena fungsi `async` mengembalikan `Promise`, sedangkan `useEffect` hanya mengharapkan `undefined` atau **cleanup function**.

**Versi yang benar:**
Buat fungsi `async` **di dalam** `useEffect`, lalu panggil:
```jsx
useEffect(() => {
  const jalankan = async () => {
    await sesuatu();
  };
  jalankan();
}, []);
```

---

### Kesalahan 4: Memakai `useEffect` Padahal Tidak Perlu (untuk *Derived State*)

Jika kamu hanya ingin menghitung `totalHarga` dari state `keranjang`, **jangan** pakai `useEffect` + `setTotalHarga`! Langsung hitung saja `const totalHarga = keranjang.reduce(...)` saat render (lebih cepat dan bebas bug!).

---

## 6. Hubungan dengan API

Di fase berikutnya, `useEffect` dengan array kosong `[]` (atau `[kataKunci]` / `[id]`) adalah tempat utama untuk memanggil REST API secara otomatis saat halaman dibuka:

```jsx
function HalamanDetailProduk({ idProduk }) {
  const [produk, setProduk] = useState(null);
  const [loading, setLoading] = useState(true);

  // Jalan saat komponen muncul pertama kali DAN setiap kali idProduk berubah
  useEffect(() => {
    const ambilData = async () => {
      setLoading(true);
      // Di fase berikutnya, di sinilah kita memanggil fetch(`/api/produk/${idProduk}`)
      setLoading(false);
    };

    ambilData();
  }, [idProduk]);

  return <p>{loading ? "Memuat..." : produk?.nama}</p>;
}
```

---

## 7. Latihan Bertingkat

Untuk latihan ini, kita pakai kasus baru: **Monitor Ukuran Layar & Catatan Otomatis ("InfoLayar")**.

### Level 1 (Mudah — Meniru Contoh)
Buat komponen `JudulDinamis` dengan 1 input teks `namaTab` (nilai awal `"Beranda"`). Gunakan `useEffect` dengan dependency `[namaTab]` agar **judul tab browser (`document.title`)** selalu berubah mengikuti apa yang diketik pengguna!

<details>
<summary>Klik untuk melihat petunjuk Level 1</summary>

```jsx
useEffect(() => {
  document.title = namaTab || "Aplikasi React";
}, [namaTab]);
```

</details>

---

### Level 2 (Sedang — Mengubah dan Menggabungkan)
Buat komponen `PantauLebarLayar` yang:
1. Menyimpan lebar layar saat ini di `useState(window.innerWidth)`.
2. Menggunakan `useEffect(..., [])` untuk memasang `window.addEventListener("resize", handleResize)` yang memperbarui state setiap kali jendela browser diperkecil/diperbesar.
3. **Wajib** menyertakan cleanup `window.removeEventListener("resize", handleResize)`.
4. Tampilkan di layar: lebar dalam `px` dan keterangan `"Tampilan Mobile"` jika `< 768` atau `"Tampilan Desktop"` jika `>= 768`.

<details>
<summary>Klik untuk melihat petunjuk Level 2</summary>

```jsx
useEffect(() => {
  const handleResize = () => setLebar(window.innerWidth);
  window.addEventListener("resize", handleResize);
  return () => window.removeEventListener("resize", handleResize);
}, []);
```

</details>

---

### Level 3 (Menantang — Memecahkan Masalah Sendiri)
Tanpa kerangka kode, buat komponen `CatatanAutoSave` berisi `<textarea>` yang:
1. Membaca isi awal catatan dari `localStorage.getItem("catatan_draft") ?? ""` saat pertama kali dibuka.
2. Menggunakan `useEffect` dengan dependency `[catatan]` untuk **otomatis menyimpan** isi catatan ke `localStorage.setItem("catatan_draft", catatan)` setiap kali pengguna mengetik!
3. Menampilkan indikator `"Tersimpan otomatis di browser (X karakter)"` — coba refresh halaman browsermu dan pastikan catatannya tidak hilang!

<details>
<summary>Klik untuk melihat petunjuk Level 3</summary>

Gunakan lazy initial state `useState(() => localStorage.getItem("catatan_draft") ?? "")` lalu `useEffect(() => { localStorage.setItem("catatan_draft", catatan); }, [catatan]);`.

</details>

---

## 8. Cek Pemahaman

1. **Apa perbedaan kapan `useEffect` dijalankan antara: (a) tanpa dependency array, (b) `[]`, dan (c) `[userId]`?**
2. **Mengapa kode di bawah ini menyebabkan *infinite loop*?**
   ```jsx
   const [x, setX] = useState(0);
   useEffect(() => {
     setX(x + 1);
   });
   ```
3. **Kapan fungsi cleanup (`return () => { ... }`) di dalam `useEffect` dijalankan oleh React?**
4. **Mengapa di proyek Vite (mode development), `console.log` di dalam `useEffect(..., [])` sering tercetak 2 kali?**
5. **Jelaskan dengan kata-katamu sendiri:**
   Apa yang dimaksud dengan *side effect* di React, dan berikan 2 contoh nyata kapan kita memang butuh `useEffect`!

---

## 9. Ringkasan Cepat (Cheat Sheet)

1. **`useEffect`** menjalankan tugas "dunia luar" (*side effect*) **setelah** React selesai menggambar layar.
2. **Tanpa array:** jalan tiap render (hindari!). **`[]`:** jalan **sekali** saat mount. **`[a, b]`:** jalan saat mount + tiap `a` atau `b` berubah.
3. **Wajib beri cleanup (`return () => ...`)** untuk `setInterval`, `setTimeout`, dan `window.addEventListener`.
4. **Jangan bikin infinite loop:** hati-hati memanggil `setState` untuk nilai yang ada di dependency array-nya sendiri.
5. **Jangan menulis `useEffect(async () => ...)`** — buat fungsi `async` di dalamnya lalu panggil.
6. Di mode development, `<StrictMode>` sengaja menjalankan effect 2 kali untuk menguji cleanup-mu (di production cuma 1 kali).
7. Jangan pakai `useEffect` untuk menghitung data turunan (*derived state*) yang bisa dihitung langsung saat render.

---

### Materi Berikutnya
Di **Materi 10**, kita akan belajar **`useRef`**. Kenapa urutannya begini? Setelah mengenal `useState` (data yang memicu re-render) dan `useEffect` (side effect setelah render), ada dua kebutuhan yang belum terjawab: bagaimana cara **menyentuh elemen HTML asli** (misalnya otomatis mengarahkan kursor ke kotak input login atau scroll halaman ke atas), dan bagaimana cara menyimpan data yang **tidak boleh memicu re-render**? Jawabannya adalah `useRef`!

---

## Kunci Jawaban & Penjelasan Latihan

### Kunci Jawaban Level 1
```jsx
import { useState, useEffect } from "react";

function JudulDinamis() {
  const [namaTab, setNamaTab] = useState("Beranda");

  useEffect(() => {
    document.title = namaTab || "Aplikasi React";
  }, [namaTab]);

  return (
    <div className="p-6 max-w-sm">
      <input
        type="text"
        value={namaTab}
        onChange={(e) => setNamaTab(e.target.value)}
        placeholder="Ketik judul tab..."
        className="w-full border rounded-lg px-3 py-2 text-sm"
      />
    </div>
  );
}

export default JudulDinamis;
```

---

### Kunci Jawaban Level 2
```jsx
import { useState, useEffect } from "react";

function PantauLebarLayar() {
  const [lebar, setLebar] = useState(window.innerWidth);

  useEffect(() => {
    const handleResize = () => setLebar(window.innerWidth);
    window.addEventListener("resize", handleResize);

    return () => {
      window.removeEventListener("resize", handleResize);
    };
  }, []);

  return (
    <div className="p-6 max-w-sm bg-white border rounded-xl text-center space-y-1">
      <p className="text-2xl font-bold text-blue-600">{lebar}px</p>
      <p className="text-sm text-gray-600">
        {lebar < 768 ? "📱 Tampilan Mobile" : "💻 Tampilan Desktop"}
      </p>
    </div>
  );
}

export default PantauLebarLayar;
```

---

### Kunci Jawaban Level 3
```jsx
import { useState, useEffect } from "react";

function CatatanAutoSave() {
  const [catatan, setCatatan] = useState(
    () => localStorage.getItem("catatan_draft") ?? ""
  );

  useEffect(() => {
    localStorage.setItem("catatan_draft", catatan);
  }, [catatan]);

  return (
    <div className="p-6 max-w-md bg-white border rounded-xl space-y-2">
      <h2 className="font-bold text-sm">Catatan Auto-Save</h2>
      <textarea
        rows={5}
        value={catatan}
        onChange={(e) => setCatatan(e.target.value)}
        placeholder="Tulis catatan lalu coba refresh browser..."
        className="w-full border rounded-lg p-3 text-sm"
      />
      <p className="text-xs text-green-600">
        ✓ Tersimpan otomatis di browser ({catatan.length} karakter)
      </p>
    </div>
  );
}

export default CatatanAutoSave;
```

---

### Kunci Jawaban Cek Pemahaman (Nomor 1–4)
1. **(a) Tanpa array:** jalan setiap kali komponen render; **(b) `[]`:** jalan sekali saja saat komponen pertama muncul (mount); **(c) `[userId]`:** jalan saat mount dan setiap kali nilai `userId` berubah.
2. Karena tidak ada dependency array, `useEffect` jalan di setiap render -> memanggil `setX(x + 1)` -> memicu render lagi -> `useEffect` jalan lagi tanpa henti!
3. Tepat **sebelum effect dijalankan ulang** pada render berikutnya, dan ketika komponen **dihapus dari layar (unmount)**.
4. Karena fitur **`<StrictMode>`** di mode development yang sengaja menjalankan *mount -> cleanup -> mount lagi* untuk mengetes apakah cleanup function-mu sudah bersih (di production hanya jalan 1 kali).
