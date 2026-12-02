# Fase 2 — Materi 8: Lifting State Up (Mengangkat State ke Parent)

> **Studi Kasus Utama:** Aplikasi pemesanan tiket bioskop dengan 3 komponen terpisah (**Pilih Kursi**, **Ringkasan Pesanan**, dan **Tombol Bayar**) yang semuanya butuh data kursi yang sama — plus pengantar singkat masalah *prop drilling*.

---

## 1. Gambaran Besar

Di Materi 1–7, semua `useState` selalu tinggal di dalam satu komponen yang sama. Tapi di aplikasi nyata yang sudah dipecah menjadi beberapa komponen kecil—misalnya di kiri ada komponen `PilihKursi`, di kanan ada `RingkasanPesanan`, dan di bawah ada `TombolBayar`—semuanya membutuhkan **data yang sama**.

Di React, dua komponen saudara (*sibling*) **tidak bisa saling mengintip state milik saudaranya**. **Lifting State Up** menyelesaikan masalah ini dengan memindahkan state ke **komponen induk (Parent) terdekat** yang membungkus keduanya, lalu membagikan data ke bawah lewat `props` dan menerima aksi ke atas lewat callback. Pola ini juga menjadi cara standar saat satu data hasil *fetch* API di Parent harus ditampilkan sekaligus oleh beberapa komponen anak!

---

## 2. Analogi Dunia Nyata

Bayangkan sebuah **loket tiket bioskop** dengan 3 petugas berbeda: **Petugas Pilih Kursi**, **Petugas Ringkasan Harga**, dan **Petugas Kasir (Tombol Bayar)**.

- **Masalah (State Terpisah):** Kalau Petugas Pilih Kursi mencatat kursi terpilih di buku sakunya sendiri, sementara Petugas Ringkasan punya buku saku terpisah, mereka **tidak sinkron**! Pembeli sudah pilih 2 kursi, tapi di meja Petugas Ringkasan tertulis `"0 kursi — Rp0"`.
- **Solusi (Lifting State Up):** Pindahkan catatan kursi ke **satu papan monitor besar di dinding atas (Parent)** yang bisa dilihat semua petugas!
  - **Data mengalir ke bawah:** Ketiga petugas membaca daftar kursi terbaru dari monitor Parent (`props`).
  - **Aksi melapor ke atas:** Saat pembeli memilih kursi `A2`, Petugas Pilih Kursi melapor ke monitor Parent (memanggil **callback prop** `onToggleKursi("A2")`) -> Parent memperbarui state -> ketiga petugas langsung melihat data terbaru secara bersamaan!

Kita akan terus memakai analogi monitor dinding bioskop ini sepanjang materi.

---

## 3. Konsep Inti, Langkah demi Langkah

Sebelum menulis kode, kenali dulu 3 istilah teknis React yang akan kita pakai:

- **Sibling Component (Komponen Saudara):** Dua atau lebih komponen yang dipanggil sejajar di dalam Parent yang sama (misalnya `<PilihKursi />` dan `<RingkasanPesanan />` sama-sama anak dari `<App />`).
- **Lifting State Up:** Memindahkan `useState` dari komponen anak ke **Parent terdekat** yang menaungi semua komponen yang membutuhkan state tersebut.
- **Prop Drilling:** Kondisi ketika sebuah prop harus dioper melewati beberapa lapisan komponen perantara (`App -> Layout -> Sidebar -> Menu -> Tombol`) padahal komponen di tengah-tengah itu sebenarnya tidak memakai prop tersebut.

---

### Langkah A: Melihat Masalahnya Dulu (State Terpisah = Tidak Sinkron!)

Lihat contoh buruk di bawah ini di mana dua komponen saudara punya state sendiri-sendiri:

```jsx
// ❌ CONTOH BERMASALAH: Dua saudara punya state masing-masing!
function PilihKursi() {
  const [kursiDipilih, setKursiDipilih] = useState([]); // State milik PilihKursi
  return (
    <button onClick={() => setKursiDipilih([...kursiDipilih, "A1"])}>
      Pilih A1 ({kursiDipilih.length} dipilih)
    </button>
  );
}

function RingkasanPesanan() {
  const [kursiDipilih] = useState([]); // State terpisah! Selalu kosong []!
  return <p>Total kursi di ringkasan: {kursiDipilih.length}</p>;
}

function App() {
  return (
    <div>
      <PilihKursi />
      <RingkasanPesanan />
    </div>
  );
}
```

**Yang muncul di layar browser:**
Saat kamu klik tombol `"Pilih A1"`, tombol berubah menjadi `Pilih A1 (1 dipilih)`, tetapi tulisan di `RingkasanPesanan` tetap **`Total kursi di ringkasan: 0`** selamanya karena mereka memegang dua papan skor yang berbeda!

---

### Langkah B: Solusinya — Lifting State Up ke Parent

Kita hapus `useState` dari kedua anak, lalu **angkat ke `App`**!

```jsx
// ✅ SOLUSI: State berada di Parent (App)
function PilihKursi({ kursiDipilih, onPilihA1 }) {
  return (
    <button
      onClick={onPilihA1}
      className="px-4 py-2 bg-blue-600 text-white rounded-lg text-sm"
    >
      Pilih A1 ({kursiDipilih.length} dipilih)
    </button>
  );
}

function RingkasanPesanan({ kursiDipilih }) {
  return <p className="text-sm font-medium">Total kursi: {kursiDipilih.length}</p>;
}

function App() {
  const [kursiDipilih, setKursiDipilih] = useState([]);

  const handlePilihA1 = () => {
    setKursiDipilih((prev) => [...prev, "A1"]);
  };

  return (
    <div className="p-6 space-y-3">
      {/* Data turun lewat props, aksi naik lewat callback prop */}
      <PilihKursi kursiDipilih={kursiDipilih} onPilihA1={handlePilihA1} />
      <RingkasanPesanan kursiDipilih={kursiDipilih} />
    </div>
  );
}
```

Penjelasan baris per baris:
- Baris 17: State `kursiDipilih` sekarang hanya ada **satu** di `App` (*Single Source of Truth*).
- Baris 25: `PilihKursi` menerima data `kursiDipilih` **dan** fungsi callback `onPilihA1`.
- Baris 26: `RingkasanPesanan` menerima data `kursiDipilih` yang sama persis.

> **Apa yang terjadi di balik layar?**
> 1. Pengguna klik tombol di komponen anak `PilihKursi`.
> 2. `PilihKursi` memanggil `onPilihA1()` -> yang sebenarnya adalah `handlePilihA1` milik `App`!
> 3. `setKursiDipilih` mengubah state di `App`.
> 4. `App` melakukan **re-render**, lalu mengirim prop `kursiDipilih` terbaru ke **kedua anaknya sekaligus** (`PilihKursi` dan `RingkasanPesanan`).
> 5. Kedua komponen di layar langsung berubah secara **100% sinkron**!

---

### Langkah C: Pengantar Singkat — Kapan Muncul Masalah *Prop Drilling*?

Lifting State Up itu super bagus untuk 1–2 tingkat komponen. Tapi bayangkan nanti aplikasimu besar dan punya 5 lapisan:
`App` (pegang data `userLogin`) -> `Layout` -> `Header` -> `MenuKanan` -> `AvatarUser`.

Jika kamu harus menuliskan `user={user}` melewati `Layout`, `Header`, dan `MenuKanan` padahal ketiganya tidak pernah memakai `user`, itulah yang disebut **Prop Drilling** (mengebor prop menembus banyak lapisan). Tenang—itu normal untuk pemula, dan di **Materi 15** nanti kita akan belajar solusi resminya menggunakan **Context API** dan **Zustand**!

---

## 4. Studi Kasus Utama: Aplikasi Pemesanan Tiket Bioskop ("BioskopKampus")

**Situasi:**
Kamu membangun halaman pemesanan tiket **"BioskopKampus"** untuk film *Orbit Terakhir*. Halaman ini dipecah menjadi **3 komponen anak**: `PilihKursi` (grid 8 kursi A1–B4, beberapa kursi sudah terjual), `RingkasanPesanan` (daftar kursi terpilih & total harga Rp45.000/kursi), dan `TombolBayar` (tombol bayar + tombol bersihkan pilihan). Ketiganya berbagi state `kursiDipilih` yang diangkat ke `App.jsx`.

---

### Tahap 1: Versi Paling Dasar

Membuat 2 komponen anak dengan 1 tombol pilih kursi (seperti Langkah B) untuk membuktikan sinkronisasi lewat Parent.

---

### Tahap 2: Versi Lebih Rapi & Lengkap (Siap Tempel ke Vite + Tailwind!)

Kita buat **4 file rapi**:
1. `src/components/PilihKursi.jsx`
2. `src/components/RingkasanPesanan.jsx`
3. `src/components/TombolBayar.jsx`
4. `src/App.jsx` (Parent yang memegang state!)

**1. File: `src/components/PilihKursi.jsx`**
```jsx
const daftarKursi = ["A1", "A2", "A3", "A4", "B1", "B2", "B3", "B4"];
const kursiTerjual = ["A2", "B3"];

function PilihKursi({ kursiDipilih, onToggleKursi }) {
  return (
    <div className="bg-white p-5 rounded-2xl border border-gray-200 shadow-sm space-y-4">
      <div className="text-center py-2 bg-gray-800 text-white text-xs font-semibold tracking-widest rounded-lg">
        LAYAR BIOSKOP
      </div>

      <div className="grid grid-cols-4 gap-2.5">
        {daftarKursi.map((kode) => {
          const sudahTerjual = kursiTerjual.includes(kode);
          const sedangDipilih = kursiDipilih.includes(kode);

          return (
            <button
              key={kode}
              disabled={sudahTerjual}
              onClick={() => onToggleKursi(kode)}
              className={`py-3 rounded-lg text-sm font-bold border transition ${
                sudahTerjual
                  ? "bg-gray-200 text-gray-400 border-gray-200 cursor-not-allowed"
                  : sedangDipilih
                  ? "bg-blue-600 text-white border-blue-600"
                  : "bg-white text-gray-800 border-gray-300 hover:border-blue-500"
              }`}
            >
              {kode}
            </button>
          );
        })}
      </div>

      <div className="flex justify-center gap-4 text-xs text-gray-500 pt-1">
        <span>⬜ Tersedia</span>
        <span className="text-blue-600 font-semibold">🟦 Dipilih</span>
        <span className="text-gray-400">⬛ Terjual</span>
      </div>
    </div>
  );
}

export default PilihKursi;
```

**2. File: `src/components/RingkasanPesanan.jsx`**
```jsx
function RingkasanPesanan({ kursiDipilih, hargaPerKursi }) {
  const totalHarga = kursiDipilih.length * hargaPerKursi;

  return (
    <div className="bg-white p-5 rounded-2xl border border-gray-200 shadow-sm space-y-2 text-sm">
      <h2 className="font-bold text-gray-900">Ringkasan Pesanan</h2>
      <div className="flex justify-between text-gray-600">
        <span>Kursi dipilih</span>
        <span className="font-semibold text-gray-900">
          {kursiDipilih.length > 0 ? kursiDipilih.join(", ") : "-"}
        </span>
      </div>
      <div className="flex justify-between text-gray-600">
        <span>Jumlah tiket</span>
        <span>{kursiDipilih.length} tiket</span>
      </div>
      <div className="flex justify-between pt-2 border-t text-base font-bold text-blue-700">
        <span>Total Bayar</span>
        <span>Rp{totalHarga.toLocaleString("id-ID")}</span>
      </div>
    </div>
  );
}

export default RingkasanPesanan;
```

**3. File: `src/components/TombolBayar.jsx`**
```jsx
function TombolBayar({ jumlahKursi, onBayar, onReset }) {
  return (
    <div className="flex gap-2">
      <button
        onClick={onReset}
        disabled={jumlahKursi === 0}
        className="px-4 py-3 bg-gray-200 text-gray-700 font-semibold rounded-xl text-sm disabled:opacity-40"
      >
        Reset
      </button>
      <button
        onClick={onBayar}
        disabled={jumlahKursi === 0}
        className="flex-1 py-3 bg-blue-600 text-white font-semibold rounded-xl text-sm hover:bg-blue-700 disabled:bg-gray-300 disabled:cursor-not-allowed"
      >
        {jumlahKursi > 0
          ? `Bayar ${jumlahKursi} Tiket Sekarang`
          : "Pilih Kursi Terlebih Dahulu"}
      </button>
    </div>
  );
}

export default TombolBayar;
```

**4. File: `src/App.jsx` (Parent — Pemegang State)**
```jsx
import { useState } from "react";
import PilihKursi from "./components/PilihKursi";
import RingkasanPesanan from "./components/RingkasanPesanan";
import TombolBayar from "./components/TombolBayar";

const HARGA_TIKET = 45000;

function App() {
  const [kursiDipilih, setKursiDipilih] = useState([]);
  const [sudahBayar, setSudahBayar] = useState(false);

  // Jika kursi sudah dipilih -> hapus (batal pilih); jika belum -> tambahkan
  const handleToggleKursi = (kode) => {
    setKursiDipilih((prev) =>
      prev.includes(kode)
        ? prev.filter((k) => k !== kode)
        : [...prev, kode]
    );
  };

  const handleReset = () => {
    setKursiDipilih([]);
  };

  const handleBayar = () => {
    if (kursiDipilih.length > 0) {
      setSudahBayar(true);
    }
  };

  const handlePesanLagi = () => {
    setKursiDipilih([]);
    setSudahBayar(false);
  };

  if (sudahBayar) {
    return (
      <div className="min-h-screen bg-gray-100 flex items-center justify-center p-6">
        <div className="bg-white p-8 rounded-2xl border border-green-200 max-w-md w-full text-center space-y-3">
          <p className="text-4xl">🎟️</p>
          <h2 className="text-xl font-bold text-green-700">Tiket Berhasil Dipesan!</h2>
          <p className="text-sm text-gray-600">
            Kursi kamu: <strong>{kursiDipilih.join(", ")}</strong>
          </p>
          <button
            onClick={handlePesanLagi}
            className="px-5 py-2 bg-green-600 text-white rounded-lg text-sm font-semibold"
          >
            Pesan Tiket Lain
          </button>
        </div>
      </div>
    );
  }

  return (
    <div className="min-h-screen bg-gray-100 p-6">
      <div className="max-w-md mx-auto space-y-4">
        <header>
          <h1 className="text-xl font-bold text-gray-900">BioskopKampus</h1>
          <p className="text-xs text-gray-500">Film: Orbit Terakhir — Studio 1</p>
        </header>

        <PilihKursi
          kursiDipilih={kursiDipilih}
          onToggleKursi={handleToggleKursi}
        />
        <RingkasanPesanan
          kursiDipilih={kursiDipilih}
          hargaPerKursi={HARGA_TIKET}
        />
        <TombolBayar
          jumlahKursi={kursiDipilih.length}
          onBayar={handleBayar}
          onReset={handleReset}
        />
      </div>
    </div>
  );
}

export default App;
```

---

### Tebak Dulu!
Sebelum menjalankan kode di atas, coba jawab 2 pertanyaan ini:
1. Kamu klik kursi `A1`, lalu klik kursi `A3`, lalu klik kursi **`A1` sekali lagi**. Apa yang tampil di komponen `RingkasanPesanan`?
2. Jika kamu mengklik tombol **Reset** di komponen `TombolBayar`, apakah warna biru kursi di komponen `PilihKursi` otomatis kembali menjadi putih?

**Jawaban:**
1. Klik `A1` lagi memicu `prev.includes("A1")` -> `true`, sehingga `"A1"` dihapus dari array. Di `RingkasanPesanan` langsung tampil **`A3`**, **`1 tiket`**, dan **`Rp45.000`**!
2. **Ya, otomatis kembali putih!** Karena tombol Reset memanggil `handleReset` di `App` -> `setKursiDipilih([])` -> `App` re-render -> ketiga komponen anak (`PilihKursi`, `RingkasanPesanan`, `TombolBayar`) semuanya menerima `[]` secara serentak!

**Tampilan & perilaku akhir di layar browser:**
Halaman pemesanan bioskop yang terasa seperti aplikasi sungguhan: klik kursi mana pun yang tersedia -> langsung berubah biru -> ringkasan harga dan teks tombol bayar langsung ikut berubah secara *real-time*!

---

## 5. Kesalahan Umum yang Sering Dialami Pemula

### Kesalahan 1: Menyalin `props` ke `useState` Baru di Dalam Komponen Anak!

**Bagian ini memang sering bikin bingung.**

**Kode yang salah:**
```jsx
function RingkasanPesanan({ kursiDipilih }) {
  // ❌ JANGAN menyalin prop ke state lokal!
  const [kursi, setKursi] = useState(kursiDipilih);
  return <p>Jumlah: {kursi.length}</p>;
}
```

**Gejala di layar:**
Saat Parent mengubah `kursiDipilih`, `RingkasanPesanan` **tetap menampilkan `0`** karena nilai awal `useState(...)` hanya dibaca **sekali** saat komponen pertama kali muncul!

**Versi yang benar:**
Langsung gunakan `kursiDipilih` dari `props` tanpa `useState`:
```jsx
function RingkasanPesanan({ kursiDipilih }) {
  return <p>Jumlah: {kursiDipilih.length}</p>;
}
```

---

### Kesalahan 2: Mengangkat Semua State ke `App.jsx` Padahal Tidak Perlu

Kalau sebuah state (misalnya toggle *"Tampilkan Password"* di dalam `FormLogin`) hanya dipakai oleh 1 komponen saja, **biarkan tetap di komponen itu**. Hanya angkat state ketika **minimal 2 komponen berbeda** membutuhkannya.

---

### Kesalahan 3: Lupa Membungkus Callback Prop dengan `() =>` Saat Mengirim Argumen

Di `PilihKursi.jsx`:
- ❌ `onClick={onToggleKursi(kode)}` -> langsung jalan saat render!
- ✅ `onClick={() => onToggleKursi(kode)}` -> baru jalan saat kursi diklik!

---

### Kesalahan 4: Tidak Konsisten Menamai Prop Callback

Biasakan pola penamaan resmi komunitas React:
- Di **Parent**, fungsi handler diawali **`handle...`** (contoh: `handleToggleKursi`).
- Di **Child**, nama prop callback diawali **`on...`** (contoh: `onToggleKursi={handleToggleKursi}`).

---

## 6. Hubungan dengan API

Saat terhubung ke REST API nanti, Parent adalah tempat ideal untuk menyimpan state data hasil *fetch* (misalnya `daftarKursi` dari `GET /api/studio/1`), lalu membagikannya ke beberapa komponen anak sekaligus (`PilihKursi` dan `RingkasanPesanan`) sehingga kamu tidak perlu memanggil API dua kali di dua komponen berbeda!

---

## 7. Latihan Bertingkat

Untuk latihan ini, kita pakai kasus baru: **Aplikasi Kasir Mini Kafe ("KopiOrder")** dengan 2 komponen saudara yang saling terhubung lewat Parent.

### Level 1 (Mudah — Meniru Contoh)
Buat 2 komponen sederhana di dalam `App.jsx`:
- `TombolTambah({ onTambah })`: tombol `"+1 Kopi Susu (Rp20.000)"`.
- `InfoTagihan({ jumlah })`: menampilkan `"Total: [jumlah] gelas — Rp[jumlah * 20000]"`.
Angkat state `jumlah` ke `App` agar klik tombol di `TombolTambah` langsung memperbarui `InfoTagihan`.

<details>
<summary>Klik untuk melihat petunjuk Level 1</summary>

Taruh `const [jumlah, setJumlah] = useState(0);` di `App`, lalu kirim `onTambah={() => setJumlah((prev) => prev + 1)}` ke `TombolTambah` dan `jumlah={jumlah}` ke `InfoTagihan`.

</details>

---

### Level 2 (Sedang — Mengubah dan Menggabungkan)
Tambahkan tombol `"-1"` (minimal `0`) di komponen `TombolTambah` (ubah namanya menjadi `KontrolPesanan`) dan tombol `"Reset Pesanan"` di dalam komponen `InfoTagihan`, keduanya menerima callback prop dari `App`!

<details>
<summary>Klik untuk melihat petunjuk Level 2</summary>

Kirim `onKurang` ke `KontrolPesanan` dan `onReset={() => setJumlah(0)}` ke `InfoTagihan`.

</details>

---

### Level 3 (Menantang — Memecahkan Masalah Sendiri)
Tanpa kerangka kode, pecah **KopiOrder** menjadi 3 file (`DaftarMenu.jsx`, `RingkasanTagihan.jsx`, `App.jsx`):
1. Di `App.jsx`, simpan state `pesanan` (array of object `{ id, nama, harga, qty }`).
2. `DaftarMenu.jsx` menampilkan 3 menu (`Kopi Susu 20000`, `Matcha 25000`, `Croissant 18000`) dengan tombol `"+ Tambah"` yang memanggil `onTambahMenu(menu)`.
3. `RingkasanTagihan.jsx` menampilkan daftar item yang sudah dipesan, total harga (`reduce`), dan tombol `"Hapus"` per item yang memanggil `onHapusItem(id)`.

<details>
<summary>Klik untuk melihat petunjuk Level 3</summary>

Gunakan pola `tambahKeKeranjang` immutable dari Fase 1 Materi 15 di dalam `handleTambahMenu` di `App.jsx`!

</details>

---

## 8. Cek Pemahaman

1. **Mengapa dua komponen saudara (*sibling*) tidak bisa langsung saling membaca state satu sama lain di React?**
2. **Ke mana sebuah state harus dipindahkan saat 2 komponen berbeda membutuhkannya?**
3. **Apa bahayanya menulis `const [nilai, setNilai] = useState(props.nilai)` di komponen anak?**
4. **Apa yang dimaksud dengan *Prop Drilling*?**
5. **Jelaskan dengan kata-katamu sendiri:**
   Apa arti kalimat *"Di React, data mengalir ke bawah, dan aksi mengalir ke atas"* dalam konsep Lifting State Up?

---

## 9. Ringkasan Cepat (Cheat Sheet)

1. Jika 2+ komponen butuh data yang sama, **angkat statenya ke Parent terdekat** (*Lifting State Up*).
2. **Data mengalir ke bawah** dari Parent ke Child lewat `props`.
3. **Aksi mengalir ke atas** dari Child ke Parent lewat **callback prop** (`onPilih`, `onHapus`).
4. Konvensi penamaan: **`handle...`** di Parent, **`on...`** pada nama prop Child.
5. **Jangan menyalin `props` ke `useState` baru** di komponen anak—langsung pakai prop-nya agar selalu sinkron!
6. Jangan mengangkat state yang hanya dipakai oleh 1 komponen saja.
7. Jika prop harus dioper melewati terlalu banyak lapisan (*prop drilling*), itu tanda nanti kita bisa memakai **Context API** atau **Zustand** (Materi 15).

---

### Materi Berikutnya
Selamat—kamu sudah menuntaskan seluruh **Minggu 1: Konsep Inti React**! Di **Materi 9 (Minggu 2)**, kita akan masuk ke **`useEffect` (kapan jalan, dependency array, cleanup)**. Kenapa urutannya begini? Sampai sekarang semua perubahan di komponen hanya dipicu langsung oleh klik/ketikan pengguna; di Materi 9 kamu akan belajar cara menyinkronkan komponen dengan "dunia luar" seperti timer (`setInterval`), judul tab browser, `localStorage`, dan (di fase berikutnya) memanggil REST API secara otomatis saat halaman dibuka!

---

## Kunci Jawaban & Penjelasan Latihan

### Kunci Jawaban Level 1 & 2
```jsx
import { useState } from "react";

function KontrolPesanan({ jumlah, onTambah, onKurang }) {
  return (
    <div className="p-4 bg-white border rounded-xl flex items-center justify-between">
      <div>
        <p className="font-semibold text-sm">Es Kopi Susu</p>
        <p className="text-xs text-gray-500">Rp20.000 / gelas</p>
      </div>
      <div className="flex items-center gap-2">
        <button onClick={onKurang} className="w-8 h-8 bg-gray-200 rounded-lg font-bold">
          -
        </button>
        <span className="w-6 text-center font-semibold">{jumlah}</span>
        <button onClick={onTambah} className="w-8 h-8 bg-blue-600 text-white rounded-lg font-bold">
          +
        </button>
      </div>
    </div>
  );
}

function InfoTagihan({ jumlah, onReset }) {
  const total = jumlah * 20000;
  return (
    <div className="p-4 bg-blue-50 border border-blue-200 rounded-xl flex items-center justify-between">
      <div className="text-sm">
        <p className="text-gray-600">Total: {jumlah} gelas</p>
        <p className="font-bold text-blue-800 text-base">Rp{total.toLocaleString("id-ID")}</p>
      </div>
      <button
        onClick={onReset}
        disabled={jumlah === 0}
        className="px-3 py-1.5 bg-white border rounded-lg text-xs font-medium disabled:opacity-40"
      >
        Reset Pesanan
      </button>
    </div>
  );
}

function App() {
  const [jumlah, setJumlah] = useState(0);

  return (
    <div className="p-6 max-w-sm mx-auto space-y-3">
      <KontrolPesanan
        jumlah={jumlah}
        onTambah={() => setJumlah((prev) => prev + 1)}
        onKurang={() => setJumlah((prev) => (prev > 0 ? prev - 1 : 0))}
      />
      <InfoTagihan jumlah={jumlah} onReset={() => setJumlah(0)} />
    </div>
  );
}

export default App;
```

---

### Kunci Jawaban Level 3

**`src/components/DaftarMenu.jsx`**
```jsx
const menuKafe = [
  { id: 1, nama: "Kopi Susu", harga: 20000 },
  { id: 2, nama: "Matcha Latte", harga: 25000 },
  { id: 3, nama: "Croissant", harga: 18000 }
];

function DaftarMenu({ onTambahMenu }) {
  return (
    <div className="bg-white p-4 border rounded-xl space-y-2">
      <h2 className="font-bold text-sm">Menu KopiOrder</h2>
      {menuKafe.map((menu) => (
        <div key={menu.id} className="flex justify-between items-center py-1.5 border-b last:border-0">
          <div className="text-sm">
            <p className="font-medium">{menu.nama}</p>
            <p className="text-xs text-gray-500">Rp{menu.harga.toLocaleString("id-ID")}</p>
          </div>
          <button
            onClick={() => onTambahMenu(menu)}
            className="px-3 py-1 bg-blue-600 text-white text-xs rounded-lg"
          >
            + Tambah
          </button>
        </div>
      ))}
    </div>
  );
}

export default DaftarMenu;
```

**`src/components/RingkasanTagihan.jsx`**
```jsx
function RingkasanTagihan({ pesanan, onHapusItem }) {
  const total = pesanan.reduce((acc, item) => acc + item.harga * item.qty, 0);

  return (
    <div className="bg-white p-4 border rounded-xl space-y-2">
      <h2 className="font-bold text-sm">Ringkasan Tagihan</h2>
      {pesanan.length === 0 ? (
        <p className="text-xs text-gray-400">Belum ada menu dipilih.</p>
      ) : (
        pesanan.map((item) => (
          <div key={item.id} className="flex justify-between items-center text-sm">
            <span>
              {item.nama} × {item.qty}
            </span>
            <div className="flex items-center gap-2">
              <span className="font-medium">
                Rp{(item.harga * item.qty).toLocaleString("id-ID")}
              </span>
              <button
                onClick={() => onHapusItem(item.id)}
                className="text-xs text-red-500"
              >
                Hapus
              </button>
            </div>
          </div>
        ))
      )}
      <div className="pt-2 border-t flex justify-between font-bold text-blue-700 text-sm">
        <span>Total</span>
        <span>Rp{total.toLocaleString("id-ID")}</span>
      </div>
    </div>
  );
}

export default RingkasanTagihan;
```

**`src/App.jsx`**
```jsx
import { useState } from "react";
import DaftarMenu from "./components/DaftarMenu";
import RingkasanTagihan from "./components/RingkasanTagihan";

function App() {
  const [pesanan, setPesanan] = useState([]);

  const handleTambahMenu = (menu) => {
    setPesanan((prev) => {
      const ada = prev.find((item) => item.id === menu.id);
      if (ada) {
        return prev.map((item) =>
          item.id === menu.id ? { ...item, qty: item.qty + 1 } : item
        );
      }
      return [...prev, { ...menu, qty: 1 }];
    });
  };

  const handleHapusItem = (id) => {
    setPesanan((prev) => prev.filter((item) => item.id !== id));
  };

  return (
    <div className="min-h-screen bg-gray-100 p-6">
      <div className="max-w-md mx-auto space-y-4">
        <DaftarMenu onTambahMenu={handleTambahMenu} />
        <RingkasanTagihan pesanan={pesanan} onHapusItem={handleHapusItem} />
      </div>
    </div>
  );
}

export default App;
```

---

### Kunci Jawaban Cek Pemahaman (Nomor 1–4)
1. Karena aliran data di React hanya **satu arah (dari Parent ke Child)**; komponen saudara tidak punya akses ke state lokal saudaranya.
2. Ke **Parent (induk) terdekat** yang membungkus semua komponen yang membutuhkan state tersebut.
3. Nilai awal `useState` hanya dibaca **sekali** saat komponen pertama kali muncul; ketika prop dari Parent berubah nanti, state lokal anak tersebut tidak ikut berubah (jadi tidak sinkron!).
4. Kondisi mengoper `props` melewati beberapa lapisan komponen perantara yang sebenarnya tidak membutuhkan prop tersebut, hanya demi menyampaikannya ke komponen paling dalam.
