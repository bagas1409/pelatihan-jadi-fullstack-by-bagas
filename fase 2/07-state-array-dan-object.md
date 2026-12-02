# Fase 2 — Materi 7: State Berupa Array dan Object (Tambah, Hapus, Edit Tanpa Mutasi)

> **Studi Kasus Utama:** Daftar belanja bulanan keluarga (tambah barang, hapus, centang sudah dibeli, ubah jumlah) memakai pola `spread`, `filter`, dan `map` secara immutable.

---

## 1. Gambaran Besar

Di aplikasi nyata, state jarang cuma berupa satu angka atau satu teks—hampir selalu berupa **daftar data (array of object)** seperti keranjang belanja, daftar tugas, atau daftar transaksi. Masalahnya, banyak pemula React yang sudah terbiasa memakai `.push()`, `.splice()`, atau `item.jumlah++` lalu kebingungan karena **layar React diam saja dan tidak mau ter-update**.

Materi ini menghubungkan langsung konsep **Immutability dari Fase 1** ke dalam `useState` React untuk 4 operasi inti aplikasi (*Create, Read, Update, Delete* / **CRUD**). Menguasai pola ini adalah syarat mutlak sebelum kamu menyinkronkan data tambah/edit/hapus dari REST API ke tampilan React nanti.

---

## 2. Analogi Dunia Nyata

Bayangkan **daftar belanja bulanan yang ditempel di pintu kulkas**.

- Ingat dari Materi Immutability Fase 1: React mengecek perubahan dengan membandingkan **nomor stiker lembarnya** (`lama === baru`), bukan membaca isi daftar satu per satu.
- **Mutasi langsung (`.push()`, `item.dibeli = true`)** seperti kamu mencoret-coret lembar yang sama di kulkas—nomor stikernya tetap sama, jadi React mengira *"Tidak ada perubahan!"* dan **tidak menggambar ulang layar**.
- **Update Immutable (`spread`, `filter`, `map`)** seperti mencetak **lembar daftar baru** dengan perubahan terbaru lalu menempelkannya menggantikan lembar lama—React langsung sadar ada lembar baru dan **segera memperbarui layar**!

Kita akan terus memakai analogi lembar daftar belanja di pintu kulkas ini sepanjang materi.

---

## 3. Konsep Inti, Langkah demi Langkah

Sebelum menulis kode, kenali 1 istilah baru yang sangat penting di React:

- **Derived State (Data Turunan):** Nilai yang bisa **dihitung langsung dari state yang sudah ada** saat render (misalnya `totalBarang = daftar.length` atau `sudahDibeli = daftar.filter(b => b.dibeli).length`). **Jangan** membuat `useState` baru untuk data turunan—cukup hitung biasa dengan `const` agar tidak pernah salah sinkron!

Berikut **3 jurus immutable utama** untuk mengelola state array di React:

---

### Langkah A: Menambah Item ke State Array (`[...prev, itemBaru]`)

Ingat **spread array** dari Fase 1 (`[...lama, baru]`)—kita memakainya sebagai pengganti `.push()`.

```jsx
const [daftar, setDaftar] = useState([
  { id: 1, nama: "Beras 5kg", jumlah: 1, dibeli: false }
]);

const tambahBarang = (namaBaru) => {
  const barangBaru = {
    id: crypto.randomUUID(),
    nama: namaBaru,
    jumlah: 1,
    dibeli: false
  };
  // ✅ Membuat array BARU, bukan daftar.push(barangBaru)!
  setDaftar((prev) => [...prev, barangBaru]);
};
```

Penjelasan baris per baris:
- Baris 6–11: Menyusun object barang baru lengkap dengan `id` unik (`crypto.randomUUID()`, Materi 5).
- Baris 13: `[...prev, barangBaru]` menyalin semua item lama ke array baru lalu menaruh `barangBaru` di paling belakang.

> **Apa yang terjadi di balik layar?**
> Pengguna submit nama barang baru -> `tambahBarang` dijalankan -> `setDaftar` menerima **array baru** dengan referensi berbeda -> React mendeteksi perubahan -> **re-render** -> baris barang baru muncul di layar!

---

### Langkah B: Menghapus Item dari State Array (`.filter()`)

Ingat `.filter()` dari Fase 1—ia selalu menghasilkan array baru berisi semua item *kecuali* yang ID-nya mau dihapus.

```jsx
const hapusBarang = (idTarget) => {
  setDaftar((prev) => prev.filter((item) => item.id !== idTarget));
};
```

Penjelasan: `item.id !== idTarget` artinya *"pertahankan semua barang yang ID-nya BUKAN `idTarget`"*. Array asli tidak tersentuh!

> **Apa yang terjadi di balik layar?**
> Pengguna klik tombol **Hapus** -> `hapusBarang(id)` dijalankan -> `.filter()` mengembalikan array baru tanpa item tersebut -> React re-render -> baris barang langsung lenyap dari layar!

---

### Langkah C: Mengedit 1 Item di Dalam State Array (`.map()` + Spread Object)

Untuk mencentang `dibeli` atau mengubah `jumlah` pada **1 barang tertentu**, kita pakai `.map()` untuk membuat array baru, lalu pakai `{ ...item, ... }` untuk membuat object baru **khusus pada barang yang cocok ID-nya**:

```jsx
// 1. Toggle status centang 'dibeli'
const toggleDibeli = (idTarget) => {
  setDaftar((prev) =>
    prev.map((item) =>
      item.id === idTarget ? { ...item, dibeli: !item.dibeli } : item
    )
  );
};

// 2. Ubah jumlah (+1 atau -1, minimal 1)
const ubahJumlah = (idTarget, perubahan) => {
  setDaftar((prev) =>
    prev.map((item) => {
      if (item.id !== idTarget) return item;
      const jumlahBaru = item.jumlah + perubahan;
      return { ...item, jumlah: jumlahBaru < 1 ? 1 : jumlahBaru };
    })
  );
};
```

Penjelasan baris per baris:
- Baris 4–6: Jika `item.id === idTarget`, buat object salinan baru dengan `dibeli` dibalik (`!item.dibeli`). Barang lain langsung dikembalikan apa adanya (`: item`).
- Baris 14–16: Hanya barang yang cocok ID-nya yang dibuatkan object baru dengan `jumlah` diperbarui (dengan batas minimal `1`).

> **Apa yang terjadi di balik layar?**
> Pengguna klik checkbox atau tombol `+` -> `.map()` menghasilkan array baru + 1 object baru -> React re-render -> hanya tampilan barang tersebut (coretan teks atau angka jumlah) yang berubah di layar!

---

## 4. Studi Kasus Utama: Daftar Belanja Bulanan Keluarga ("BelanjaRumah")

**Situasi:**
Kamu membuat aplikasi **Daftar Belanja Bulanan Keluarga ("BelanjaRumah")** agar ibu dan anggota keluarga bisa mencatat kebutuhan bulanan di HP. Pengguna bisa **menambah barang baru**, **mencentang barang yang sudah dibeli**, **menaikkan/menurunkan jumlah** barang, **menghapus barang**, serta melihat ringkasan progres belanja secara otomatis.

---

### Tahap 1: Versi Paling Dasar

Hanya membuat input tambah barang dan menampilkannya sebagai list sederhana (menggabungkan Materi 5 & 6).

---

### Tahap 2: Versi Lebih Rapi & Lengkap (Siap Tempel ke Vite + Tailwind!)

Kita buat 2 file:
1. `src/components/DaftarBelanja.jsx` — seluruh fitur CRUD immutable + derived state progres belanja.
2. `src/App.jsx` — pembungkus utama.

**1. File: `src/components/DaftarBelanja.jsx`**
```jsx
import { useState } from "react";

const belanjaAwal = [
  { id: "b-1", nama: "Beras 5 kg", jumlah: 1, dibeli: true },
  { id: "b-2", nama: "Minyak Goreng 2L", jumlah: 2, dibeli: false },
  { id: "b-3", nama: "Telur Ayam 1 kg", jumlah: 1, dibeli: false }
];

function DaftarBelanja() {
  const [daftar, setDaftar] = useState(belanjaAwal);
  const [namaInput, setNamaInput] = useState("");
  const [jumlahInput, setJumlahInput] = useState(1);

  // 1. TAMBAH barang secara immutable
  const handleTambah = (e) => {
    e.preventDefault();
    if (!namaInput.trim()) return;

    const barangBaru = {
      id: crypto.randomUUID(),
      nama: namaInput.trim(),
      jumlah: Number(jumlahInput) || 1,
      dibeli: false
    };

    setDaftar((prev) => [...prev, barangBaru]);
    setNamaInput("");
    setJumlahInput(1);
  };

  // 2. CENTANG sudah dibeli secara immutable
  const handleToggleDibeli = (idTarget) => {
    setDaftar((prev) =>
      prev.map((item) =>
        item.id === idTarget ? { ...item, dibeli: !item.dibeli } : item
      )
    );
  };

  // 3. UBAH JUMLAH secara immutable (minimal 1)
  const handleUbahJumlah = (idTarget, selisih) => {
    setDaftar((prev) =>
      prev.map((item) => {
        if (item.id !== idTarget) return item;
        const baru = item.jumlah + selisih;
        return { ...item, jumlah: baru < 1 ? 1 : baru };
      })
    );
  };

  // 4. HAPUS barang secara immutable
  const handleHapus = (idTarget) => {
    setDaftar((prev) => prev.filter((item) => item.id !== idTarget));
  };

  // DERIVED STATE: Hitung langsung dari 'daftar', TIDAK perlu useState baru!
  const totalBarang = daftar.length;
  const sudahDibeli = daftar.filter((item) => item.dibeli).length;
  const totalUnit = daftar.reduce((acc, item) => acc + item.jumlah, 0);

  return (
    <div className="bg-white p-6 rounded-2xl border border-gray-200 shadow-sm space-y-5">
      {/* Header & Ringkasan Progres */}
      <div className="flex items-center justify-between">
        <div>
          <h1 className="text-xl font-bold text-gray-900">BelanjaRumah</h1>
          <p className="text-xs text-gray-500">
            Sudah dibeli: <strong>{sudahDibeli} / {totalBarang}</strong> jenis ({totalUnit} unit)
          </p>
        </div>
      </div>

      {/* Form Tambah Barang */}
      <form onSubmit={handleTambah} className="flex gap-2">
        <input
          type="text"
          value={namaInput}
          onChange={(e) => setNamaInput(e.target.value)}
          placeholder="Nama barang (misal: Gula 1kg)..."
          className="flex-1 border border-gray-300 rounded-lg px-3 py-2 text-sm"
        />
        <input
          type="number"
          min={1}
          value={jumlahInput}
          onChange={(e) => setJumlahInput(e.target.value)}
          className="w-16 border border-gray-300 rounded-lg px-2 py-2 text-sm text-center"
        />
        <button
          type="submit"
          className="px-4 py-2 bg-blue-600 text-white text-sm font-semibold rounded-lg hover:bg-blue-700"
        >
          Tambah
        </button>
      </form>

      {/* Daftar Barang */}
      {daftar.length === 0 ? (
        <p className="text-center text-sm text-gray-400 py-6">
          Daftar belanja masih kosong. Tambahkan barang di atas!
        </p>
      ) : (
        <ul className="space-y-2">
          {daftar.map((item) => (
            <li
              key={item.id}
              className={`p-3 border rounded-xl flex items-center justify-between gap-3 ${
                item.dibeli ? "bg-green-50/60 border-green-200" : "bg-white border-gray-200"
              }`}
            >
              {/* Checkbox & Nama */}
              <label className="flex items-center gap-3 flex-1 cursor-pointer">
                <input
                  type="checkbox"
                  checked={item.dibeli}
                  onChange={() => handleToggleDibeli(item.id)}
                />
                <span
                  className={`text-sm font-medium ${
                    item.dibeli ? "line-through text-gray-400" : "text-gray-800"
                  }`}
                >
                  {item.nama}
                </span>
              </label>

              {/* Tombol - / Jumlah / + */}
              <div className="flex items-center gap-1.5">
                <button
                  type="button"
                  onClick={() => handleUbahJumlah(item.id, -1)}
                  className="w-7 h-7 bg-gray-100 hover:bg-gray-200 rounded font-bold text-sm"
                >
                  -
                </button>
                <span className="w-6 text-center text-sm font-semibold">
                  {item.jumlah}
                </span>
                <button
                  type="button"
                  onClick={() => handleUbahJumlah(item.id, +1)}
                  className="w-7 h-7 bg-gray-100 hover:bg-gray-200 rounded font-bold text-sm"
                >
                  +
                </button>
              </div>

              {/* Tombol Hapus */}
              <button
                type="button"
                onClick={() => handleHapus(item.id)}
                className="text-xs text-red-500 hover:text-red-700 font-medium px-2"
              >
                Hapus
              </button>
            </li>
          ))}
        </ul>
      )}
    </div>
  );
}

export default DaftarBelanja;
```

**2. File: `src/App.jsx`**
```jsx
import DaftarBelanja from "./components/DaftarBelanja";

function App() {
  return (
    <div className="min-h-screen bg-gray-100 p-6">
      <div className="max-w-lg mx-auto">
        <DaftarBelanja />
      </div>
    </div>
  );
}

export default App;
```

---

### Tebak Dulu!
Sebelum kamu menjalankan kode di atas, coba jawab 2 pertanyaan ini:
1. Jika di `handleTambah` kita ganti `setDaftar((prev) => [...prev, barangBaru])` menjadi `daftar.push(barangBaru); setDaftar(daftar);`, apa yang terlihat di layar saat tombol **Tambah** diklik?
2. Saat kamu mencentang *Minyak Goreng 2L*, apakah kita perlu memanggil fungsi tambahan untuk memperbarui tulisan `"Sudah dibeli: 1 / 3"` menjadi `"Sudah dibeli: 2 / 3"`?

**Jawaban:**
1. **Tidak muncul apa-apa di layar!** Karena `.push()` memutasi array lama, sehingga `daftar === daftar` tetap `true` dan React mengabaikan pembaruan!
2. **Tidak perlu!** Karena `sudahDibeli` dan `totalUnit` adalah *derived state*—setiap kali `daftar` berubah dan komponen re-render, angka ringkasan otomatis dihitung ulang dengan akurat!

**Tampilan & perilaku akhir di layar browser:**
Aplikasi daftar belanja rapi: mengetik `"Sabun Cuci"` lalu klik **Tambah** langsung memunculkan baris baru di bawah; mencentang barang langsung mencoret namanya dan mengubah background menjadi hijau muda; tombol `+` dan `-` menaikkan/menurunkan angka jumlah secara mulus; dan klik **Hapus** langsung menghilangkan baris tersebut.

---

## 5. Kesalahan Umum yang Sering Dialami Pemula

### Kesalahan 1: Memakai `.push()` Lalu `setState(arrayLama)`

**Kode yang salah:**
```jsx
const handleTambah = () => {
  daftar.push({ id: 9, nama: "Gula" });
  setDaftar(daftar); // Referensi sama -> React TIDAK re-render!
};
```

**Gejala di layar:**
Di `console.log(daftar)` barang bertambah, tetapi **tampilan di layar tidak berubah sama sekali**.

**Versi yang benar:**
```jsx
setDaftar((prev) => [...prev, { id: 9, nama: "Gula" }]);
```

---

### Kesalahan 2: Memutasi Object di Dalam `.map()`

**Bagian ini memang sering bikin bingung.**

**Kode yang salah:**
```jsx
setDaftar((prev) =>
  prev.map((item) => {
    if (item.id === idTarget) {
      item.dibeli = !item.dibeli; // ❌ Tetap memutasi object lama!
    }
    return item;
  })
);
```

**Versi yang benar:**
Buat object baru dengan spread:
```jsx
setDaftar((prev) =>
  prev.map((item) =>
    item.id === idTarget ? { ...item, dibeli: !item.dibeli } : item
  )
);
```

---

### Kesalahan 3: Membuat State Duplikat untuk Data Turunan (*Derived State*)

**Kode yang kurang baik:**
```jsx
const [daftar, setDaftar] = useState([]);
const [totalItem, setTotalItem] = useState(0); // ❌ Tidak perlu! Gampang lupa update!
```

**Versi yang benar:**
Hitung langsung dari state sumbernya: `const totalItem = daftar.length;`.

---

### Kesalahan 4: Lupa Spread Lapisan Dalam Saat Update State Nested Object

```jsx
// ❌ SALAH: menimpa seluruh object 'alamat' sehingga 'kodePos' hilang!
setUser((prev) => ({ ...prev, alamat: { kota: "Bandung" } }));

// ✅ BENAR: spread juga lapisan 'prev.alamat'!
setUser((prev) => ({
  ...prev,
  alamat: { ...prev.alamat, kota: "Bandung" }
}));
```

---

## 6. Hubungan dengan API

Saat nanti aplikasimu terhubung ke REST API, pola immutable ini dipakai untuk **langsung memperbarui tampilan layar** setelah server mengonfirmasi aksi `POST`, `PATCH`, atau `DELETE`:

```jsx
// Setelah POST /api/belanja sukses mengembalikan 'barangDariServer':
setDaftar((prev) => [...prev, barangDariServer]);

// Setelah DELETE /api/belanja/:id sukses:
setDaftar((prev) => prev.filter((item) => item.id !== idHapus));

// Setelah PATCH /api/belanja/:id sukses mengembalikan 'barangTerupdate':
setDaftar((prev) =>
  prev.map((item) => (item.id === barangTerupdate.id ? barangTerupdate : item))
);
```

---

## 7. Latihan Bertingkat

Untuk latihan ini, kita pakai kasus baru: **Rak Buku Bacaan Pribadi ("RakBukuKu")**.

### Level 1 (Mudah — Meniru Contoh)
Buat komponen `RakBukuKu` dengan state awal 2 buku:
```js
const bukuAwal = [
  { id: "1", judul: "Atomic Habits", halamanDibaca: 40, selesai: false },
  { id: "2", judul: "Filosofi Teras", halamanDibaca: 120, selesai: true }
];
```
Buat form sederhana (1 input judul + tombol `"Tambah Buku"`) yang menambahkan buku baru ke state secara **immutable** (`halamanDibaca: 0, selesai: false`).

<details>
<summary>Klik untuk melihat petunjuk Level 1</summary>

`setBuku((prev) => [...prev, { id: crypto.randomUUID(), judul: inputJudul, halamanDibaca: 0, selesai: false }]);`

</details>

---

### Level 2 (Sedang — Mengubah dan Menggabungkan)
Tambahkan 2 aksi pada setiap buku di `RakBukuKu`:
1. Tombol `"+10 Hal"` yang menambah `halamanDibaca` sebesar `10` secara immutable (pakai `map` + spread).
2. Tombol `"Hapus"` yang menghapus buku tersebut secara immutable (pakai `filter`).

<details>
<summary>Klik untuk melihat petunjuk Level 2</summary>

`setBuku((prev) => prev.map((b) => b.id === id ? { ...b, halamanDibaca: b.halamanDibaca + 10 } : b));`

</details>

---

### Level 3 (Menantang — Memecahkan Masalah Sendiri)
Tanpa kerangka kode, lengkapi `RakBukuKu` dengan:
1. Tombol toggle `"Tandai Selesai / Belum"` pada tiap buku.
2. **Derived state** di header yang menampilkan: total buku, jumlah buku selesai, dan total seluruh halaman yang sudah dibaca (`reduce`).
3. Tombol `"Hapus Semua yang Sudah Selesai"` yang sekaligus membuang semua buku berstatus `selesai === true` dalam satu klik secara immutable!

<details>
<summary>Klik untuk melihat petunjuk Level 3</summary>

Untuk menghapus semua buku selesai:
`setBuku((prev) => prev.filter((b) => !b.selesai));`

</details>

---

## 8. Cek Pemahaman

1. **Mengapa `daftar.push(itemBaru); setDaftar(daftar);` gagal memperbarui layar di React?**
2. **Tulis 1 baris kode immutable untuk menghapus item dengan `id === 5` dari state `daftar`!**
3. **Tulis kode immutable untuk mengubah `aktif` menjadi `false` hanya pada item dengan `id === 3` di dalam state `users`!**
4. **Apa itu *derived state*, dan kenapa kita sebaiknya tidak membuat `useState` terpisah untuk `totalHarga` keranjang belanja?**
5. **Jelaskan dengan kata-katamu sendiri:**
   Sebutkan pasangan method immutable untuk 3 operasi array di React: **Tambah**, **Hapus**, dan **Edit 1 item**!

---

## 9. Ringkasan Cepat (Cheat Sheet)

1. Jangan pernah memutasi state array/object secara langsung (`.push()`, `.pop()`, `.splice()`, `obj.x = ...`).
2. **Tambah item array:** `setList((prev) => [...prev, itemBaru])`.
3. **Hapus item array:** `setList((prev) => prev.filter((x) => x.id !== idTarget))`.
4. **Edit 1 item array:** `setList((prev) => prev.map((x) => x.id === idTarget ? { ...x, field: baru } : x))`.
5. **Edit object:** `setObj((prev) => ({ ...prev, field: baru }))` (spread juga nested object jika ada!).
6. Gunakan **derived state** (`const total = list.length;`) daripada membuat `useState` duplikat.
7. Selalu pakai **functional update `prev => ...`** saat pembaruan bergantung pada isi array/object sebelumnya.

---

### Materi Berikutnya
Di **Materi 8**, kita akan belajar **Lifting State Up** (mengangkat state ke komponen induk). Kenapa urutannya begini? Sampai Materi 7, semua state masih hidup sendirian di dalam **satu** komponen. Di aplikasi nyata (seperti pemesanan tiket bioskop: komponen pilih kursi, ringkasan pesanan, dan tombol bayar), **beberapa komponen yang berbeda** perlu berbagi dan mengubah state yang sama—dan di situlah teknik *Lifting State Up* dibutuhkan!

---

## Kunci Jawaban & Penjelasan Latihan

### Kunci Jawaban Level 1, 2, & 3 (Tergabung Lengkap)
```jsx
import { useState } from "react";

const bukuAwal = [
  { id: "1", judul: "Atomic Habits", halamanDibaca: 40, selesai: false },
  { id: "2", judul: "Filosofi Teras", halamanDibaca: 120, selesai: true }
];

function RakBukuKu() {
  const [buku, setBuku] = useState(bukuAwal);
  const [judulInput, setJudulInput] = useState("");

  const handleTambah = (e) => {
    e.preventDefault();
    if (!judulInput.trim()) return;
    setBuku((prev) => [
      ...prev,
      { id: crypto.randomUUID(), judul: judulInput.trim(), halamanDibaca: 0, selesai: false }
    ]);
    setJudulInput("");
  };

  const handleTambahHalaman = (id) => {
    setBuku((prev) =>
      prev.map((b) => (b.id === id ? { ...b, halamanDibaca: b.halamanDibaca + 10 } : b))
    );
  };

  const handleToggleSelesai = (id) => {
    setBuku((prev) =>
      prev.map((b) => (b.id === id ? { ...b, selesai: !b.selesai } : b))
    );
  };

  const handleHapus = (id) => {
    setBuku((prev) => prev.filter((b) => b.id !== id));
  };

  const handleHapusSelesai = () => {
    setBuku((prev) => prev.filter((b) => !b.selesai));
  };

  // Derived state
  const jumlahSelesai = buku.filter((b) => b.selesai).length;
  const totalHalaman = buku.reduce((acc, b) => acc + b.halamanDibaca, 0);

  return (
    <div className="p-6 max-w-md mx-auto bg-white border rounded-2xl space-y-4">
      <div className="flex justify-between items-start">
        <div>
          <h2 className="font-bold text-lg">RakBukuKu</h2>
          <p className="text-xs text-gray-500">
            Selesai: {jumlahSelesai}/{buku.length} | Total dibaca: {totalHalaman} hal
          </p>
        </div>
        {jumlahSelesai > 0 && (
          <button
            onClick={handleHapusSelesai}
            className="text-xs text-red-600 hover:underline"
          >
            Bersihkan Selesai
          </button>
        )}
      </div>

      <form onSubmit={handleTambah} className="flex gap-2">
        <input
          type="text"
          value={judulInput}
          onChange={(e) => setJudulInput(e.target.value)}
          placeholder="Judul buku baru..."
          className="flex-1 border rounded-lg px-3 py-1.5 text-sm"
        />
        <button type="submit" className="px-3 py-1.5 bg-blue-600 text-white rounded-lg text-sm">
          Tambah
        </button>
      </form>

      <ul className="space-y-2">
        {buku.map((b) => (
          <li key={b.id} className="p-3 border rounded-xl space-y-2">
            <div className="flex justify-between items-center">
              <span className={`text-sm font-semibold ${b.selesai ? "line-through text-gray-400" : ""}`}>
                {b.judul}
              </span>
              <span className="text-xs text-gray-500">{b.halamanDibaca} hal</span>
            </div>
            <div className="flex gap-2 text-xs">
              <button
                onClick={() => handleTambahHalaman(b.id)}
                className="px-2 py-1 bg-blue-50 text-blue-700 rounded"
              >
                +10 Hal
              </button>
              <button
                onClick={() => handleToggleSelesai(b.id)}
                className="px-2 py-1 bg-green-50 text-green-700 rounded"
              >
                {b.selesai ? "Tandai Belum" : "Tandai Selesai"}
              </button>
              <button
                onClick={() => handleHapus(b.id)}
                className="px-2 py-1 bg-red-50 text-red-600 rounded ml-auto"
              >
                Hapus
              </button>
            </div>
          </li>
        ))}
      </ul>
    </div>
  );
}

export default RakBukuKu;
```

---

### Kunci Jawaban Cek Pemahaman (Nomor 1–4)
1. Karena `.push()` mengubah array lama di memori yang sama; React membandingkan `daftarLama === daftarBaru` yang bernilai `true`, sehingga menganggap tidak ada perubahan dan tidak melakukan *re-render*.
2. `setDaftar((prev) => prev.filter((item) => item.id !== 5));`
3. `setUsers((prev) => prev.map((u) => (u.id === 3 ? { ...u, aktif: false } : u)));`
4. *Derived state* adalah nilai yang bisa dihitung langsung dari state yang sudah ada (misal `totalHarga` dihitung dari `keranjang.reduce(...)`). Jika dibuat `useState` terpisah, kita harus mengingat untuk meng-updatenya di setiap tempat keranjang berubah—sangat rawan tidak sinkron!
