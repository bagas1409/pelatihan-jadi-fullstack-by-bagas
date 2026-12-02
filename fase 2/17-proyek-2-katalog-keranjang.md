# Fase 2 — Materi 17: Proyek 2 — Katalog Produk + Keranjang Global

> **Proyek Wajib 2 (Belum Pakai API):** Membangun toko online multi-halaman **"TokoKampus"** yang memadukan **React Router**, **`useDebounce`**, **filter & sort**, **Zustand** untuk keranjang global, dan **`localStorage`**.

---

## 1. Gambaran Besar

Jika Proyek 1 (Todo App) melatih fondasi Minggu 1 dalam satu halaman, **Proyek 2** ini melatih seluruh arsitektur aplikasi React modern skala menengah: pengguna bisa mencari produk dengan *debounce*, menyaring kategori, mengurutkan harga, membuka halaman detail `/produk/:id`, lalu menambahkannya ke **keranjang belanja global** yang langsung memperbarui angka badge di Navbar dan tetap tersimpan meski browser di-refresh!

Ini adalah cetak biru langsung dari aplikasi e-commerce nyata. Di fase berikutnya nanti, kamu tinggal mengganti file data dummy produk dengan `fetch` ke REST API tanpa perlu mengubah struktur halaman, router, maupun keranjang Zustand-mu.

---

## 2. Analogi Dunia Nyata

Bayangkan sebuah **pusat perbelanjaan (mal) dengan 3 ruangan dan 1 tas belanja yang selalu kamu bawa**:

- **Ruang Katalog (`/`):** Tempat kamu mencari barang (pelayan sabar `useDebounce`), memilih lorong kategori, dan menyusun harga termurah.
- **Ruang Detail (`/produk/:id`):** Saat tertarik pada 1 barang, kamu masuk melihat spesifikasi lengkapnya lalu memasukkannya ke tas belanja.
- **Tas Belanja Global (`useKeranjangStore` Zustand + `localStorage`):** Tas ini ikut ke mana pun kamu berjalan! Begitu 1 barang masuk dari Ruang Katalog atau Ruang Detail, angka di **Navbar** langsung berubah dan saat kamu masuk **Ruang Kasir (`/keranjang`)**, seluruh isi tasmu sudah siap dihitung totalnya!

---

## 3. Konsep Inti & Perancangan Proyek

Pastikan kamu sudah menginstal dua library pendukungnya:
```bash
npm install react-router-dom zustand
```

### A. Daftar Fitur Proyek 2 ("TokoKampus")
1. **Search dengan `useDebounce` (400 ms)** agar penyaringan halus.
2. **Filter Kategori** (`Semua`, `Elektronik`, `Pakaian`, `Aksesoris`).
3. **Sort Harga** (`Termurah` / `Termahal`) tanpa mutasi.
4. **Halaman Detail Produk (`/produk/:id`)** dengan React Router (`useParams`).
5. **Tambah ke Keranjang** (dari halaman Katalog maupun halaman Detail; jika sudah ada -> `qty + 1`).
6. **Ubah Jumlah (`+`/`-`)** & **Hapus Item** di halaman `/keranjang`.
7. **Hitung Total Item & Total Harga** (*derived state*).
8. **Keranjang Global** dengan **Zustand** (badge di Navbar selalu sinkron).
9. **Tersimpan otomatis di `localStorage`** (tidak hilang saat refresh).

---

### B. Rancangan Komponen (Pohon Komponen)

```text
src/App.jsx (BrowserRouter + Routes)
└── src/components/Layout.jsx          <-- Navbar (Link + Badge Keranjang Zustand) + <Outlet />
    ├── src/pages/HalamanKatalog.jsx   <-- Search (useDebounce), Filter, Sort, Grid Kartu Produk
    ├── src/pages/HalamanDetail.jsx    <-- Detail 1 produk (/produk/:id) + tombol "+ Keranjang"
    └── src/pages/HalamanKeranjang.jsx <-- Daftar isi keranjang, +/- qty, hapus, total bayar
```
File pendukung: `src/data/produkData.js`, `src/hooks/useDebounce.js` (dari Materi 13), dan `src/store/useKeranjangStore.js`.

---

### C. Rancangan State

| Nama State | Lokasi | Alasan Penempatan |
| --- | --- | --- |
| `items` + action CRUD + `localStorage` | `useKeranjangStore.js` (Zustand Global) | Dipakai serentak oleh `Layout` (Navbar badge), `HalamanKatalog`, `HalamanDetail`, dan `HalamanKeranjang` |
| `kataKunci`, `kategori`, `urutan` | `HalamanKatalog.jsx` (Lokal) | Hanya dipakai untuk mengontrol tampilan katalog |
| `kataDebounced` | `useDebounce(kataKunci, 400)` | Menunda penyaringan sampai pengguna berhenti mengetik |

> **Apa yang terjadi di balik layar?**
> Pengguna di `/produk/2` klik **+ Tambah ke Keranjang** -> memanggil `tambahItem(produk)` di `useKeranjangStore` -> store membuat array `items` baru secara immutable **dan** menyimpannya ke `localStorage` -> `Navbar` (yang memantau `items`) langsung memperbarui badge keranjang -> pengguna klik `<Link to="/keranjang">` tanpa reload -> `HalamanKeranjang` langsung menampilkan item terbaru!

---

## 4. Studi Kasus Utama: Kerangka Kode Bertahap (`// TODO`)

Kerjakan lewat **4 Milestone**:
- **Milestone 1:** Siapkan `src/data/produkData.js`, `src/hooks/useDebounce.js` (pakai dari Materi 13), dan lengkapi `src/store/useKeranjangStore.js`.
- **Milestone 2:** Buat `src/components/Layout.jsx` dan routing di `src/App.jsx`.
- **Milestone 3:** Lengkapi `src/pages/HalamanKatalog.jsx` (search debounce + filter + sort) dan `src/pages/HalamanDetail.jsx`.
- **Milestone 4:** Lengkapi `src/pages/HalamanKeranjang.jsx` (+ tes refresh browser untuk memastikan keranjang tersimpan di `localStorage`!).

**1. Data Dummy: `src/data/produkData.js`**
```js
export const daftarProduk = [
  { id: 1, nama: "Mouse Wireless Silent", kategori: "Elektronik", harga: 145000, deskripsi: "Mouse ergonomis senyap cocok untuk ngoding di perpustakaan." },
  { id: 2, nama: "Keyboard Mechanical Mini", kategori: "Elektronik", harga: 420000, deskripsi: "Keyboard 65% ringkas dengan switch tactile nyaman." },
  { id: 3, nama: "Kaos Polos Katun Hitam", kategori: "Pakaian", harga: 65000, deskripsi: "Bahan katun combed 30s adem dipakai seharian." },
  { id: 4, nama: "Hoodie Fleece Abu-Abu", kategori: "Pakaian", harga: 185000, deskripsi: "Hangat untuk kelas pagi atau begadang mengerjakan tugas." },
  { id: 5, nama: "Totebag Kanvas Tebal", kategori: "Aksesoris", harga: 45000, deskripsi: "Muat laptop 14 inci beserta charger dan buku catatan." },
  { id: 6, nama: "Tumbler Stainless 500ml", kategori: "Aksesoris", harga: 95000, deskripsi: "Menjaga kopi tetap panas atau dingin hingga 8 jam." }
];
```

**2. Kerangka Store Global: `src/store/useKeranjangStore.js`**
```js
import { create } from "zustand";

const KUNCI_STORAGE = "tokokampus_keranjang";

const bacaStorage = () => {
  try {
    const tersimpan = localStorage.getItem(KUNCI_STORAGE);
    return tersimpan ? JSON.parse(tersimpan) : [];
  } catch {
    return [];
  }
};

const simpanStorage = (items) => {
  localStorage.setItem(KUNCI_STORAGE, JSON.stringify(items));
};

const useKeranjangStore = create((set) => ({
  items: bacaStorage(),

  tambahItem: (produk) =>
    set((state) => {
      // TODO (Milestone 1):
      // 1. Cek apakah produk.id sudah ada di state.items (pakai .find)
      // 2. Jika ada -> naikkan qty + 1 (pakai .map + spread)
      // 3. Jika belum -> tambahkan { ...produk, qty: 1 } (pakai spread)
      // 4. Panggil simpanStorage(itemsBaru) lalu return { items: itemsBaru }
      return { items: state.items };
    }),

  ubahQty: (id, selisih) =>
    set((state) => {
      // TODO (Milestone 4):
      // Ubah qty sesuai 'selisih' (+1 atau -1). Jika hasil <= 0, hapus item tersebut!
      // Jangan lupa panggil simpanStorage(itemsBaru)!
      return { items: state.items };
    }),

  hapusItem: (id) =>
    set((state) => {
      // TODO (Milestone 4): Hapus item pakai .filter(), simpanStorage, lalu return
      return { items: state.items };
    }),

  kosongkan: () => {
    simpanStorage([]);
    set({ items: [] });
  }
}));

export default useKeranjangStore;
```

**3. Kerangka Layout: `src/components/Layout.jsx`**
```jsx
import { Link, Outlet } from "react-router-dom";
import useKeranjangStore from "../store/useKeranjangStore";

function Layout() {
  const totalQty = useKeranjangStore((s) =>
    s.items.reduce((acc, item) => acc + item.qty, 0)
  );

  return (
    <div className="min-h-screen bg-gray-100 flex flex-col">
      <header className="bg-white border-b border-gray-200 px-6 py-4 sticky top-0 z-10">
        <div className="max-w-4xl mx-auto flex items-center justify-between">
          <Link to="/" className="font-bold text-lg text-blue-700">
            🛍️ TokoKampus
          </Link>
          <nav className="flex items-center gap-5 text-sm font-medium">
            <Link to="/" className="text-gray-600 hover:text-blue-600">Katalog</Link>
            <Link
              to="/keranjang"
              className="px-3 py-1.5 bg-blue-50 text-blue-700 rounded-lg font-semibold"
            >
              🛒 Keranjang ({totalQty})
            </Link>
          </nav>
        </div>
      </header>

      <main className="flex-1 p-6 max-w-4xl w-full mx-auto">
        <Outlet />
      </main>
    </div>
  );
}

export default Layout;
```

**4. Kerangka Katalog: `src/pages/HalamanKatalog.jsx`**
```jsx
import { useState } from "react";
import { Link } from "react-router-dom";
import { daftarProduk } from "../data/produkData";
import useDebounce from "../hooks/useDebounce";
import useKeranjangStore from "../store/useKeranjangStore";

const daftarKategori = ["Semua", "Elektronik", "Pakaian", "Aksesoris"];

function HalamanKatalog() {
  const [kataKunci, setKataKunci] = useState("");
  const [kategori, setKategori] = useState("Semua");
  const [urutan, setUrutan] = useState("termurah");

  const kataDebounced = useDebounce(kataKunci, 400);
  const tambahItem = useKeranjangStore((s) => s.tambahItem);

  // TODO (Milestone 3):
  // 1. Saring daftarProduk berdasarkan 'kategori' (jika bukan "Semua")
  // 2. Saring berdasarkan 'kataDebounced' (abaikan huruf besar/kecil)
  // 3. Salin & urutkan berdasarkan 'urutan' ("termurah" vs "termahal")
  const produkTampil = daftarProduk;

  return (
    <div className="space-y-5">
      {/* Kontrol Search, Filter, & Sort */}
      <div className="bg-white p-4 rounded-2xl border border-gray-200 flex flex-wrap gap-3 items-center">
        <input
          type="text"
          value={kataKunci}
          onChange={(e) => setKataKunci(e.target.value)}
          placeholder="Cari produk..."
          className="flex-1 min-w-48 border border-gray-300 rounded-xl px-3 py-2 text-sm"
        />
        <select
          value={kategori}
          onChange={(e) => setKategori(e.target.value)}
          className="border border-gray-300 rounded-xl px-3 py-2 text-sm bg-white"
        >
          {daftarKategori.map((k) => (
            <option key={k} value={k}>{k}</option>
          ))}
        </select>
        <select
          value={urutan}
          onChange={(e) => setUrutan(e.target.value)}
          className="border border-gray-300 rounded-xl px-3 py-2 text-sm bg-white"
        >
          <option value="termurah">Harga Termurah</option>
          <option value="termahal">Harga Termahal</option>
        </select>
      </div>

      {/* Grid Produk */}
      <div className="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-4">
        {produkTampil.map((produk) => (
          <div key={produk.id} className="bg-white p-4 rounded-2xl border border-gray-200 flex flex-col justify-between space-y-3">
            <div>
              <span className="text-xs px-2 py-0.5 bg-gray-100 text-gray-600 rounded-full">
                {produk.kategori}
              </span>
              <Link to={`/produk/${produk.id}`} className="block font-bold text-gray-900 mt-2 hover:text-blue-600">
                {produk.nama}
              </Link>
              <p className="text-blue-600 font-bold mt-1">
                Rp{produk.harga.toLocaleString("id-ID")}
              </p>
            </div>
            <button
              onClick={() => tambahItem(produk)}
              className="w-full py-2 bg-blue-600 text-white text-xs font-semibold rounded-xl hover:bg-blue-700"
            >
              + Tambah ke Keranjang
            </button>
          </div>
        ))}
      </div>
    </div>
  );
}

export default HalamanKatalog;
```

**5. Kerangka Detail & Keranjang + `App.jsx`:**
- Di `src/pages/HalamanDetail.jsx`: baca `{ id } = useParams()`, cari produk dengan `Number(id)`, tampilkan deskripsi + tombol `+ Tambah ke Keranjang`.
- Di `src/pages/HalamanKeranjang.jsx`: ambil `items`, `ubahQty`, `hapusItem`, `kosongkan` dari `useKeranjangStore`, hitung `totalHarga` dengan `.reduce()`, tampilkan tombol `+`, `-`, `Hapus`, dan `Kosongkan`.
- Di `src/App.jsx`: daftarkan `<Route path="/" element={<Layout />}>` dengan anak `index` (`HalamanKatalog`), `produk/:id` (`HalamanDetail`), dan `keranjang` (`HalamanKeranjang`).

---

### Tebak Dulu!
1. Mengapa di `Layout.jsx` kita menulis `useKeranjangStore((s) => s.items.reduce((acc, i) => acc + i.qty, 0))` dan bukan `s.items.length`?
2. Jika kamu menambah 2 barang ke keranjang, lalu menekan **F5 (Refresh)** di halaman `/keranjang`, apakah kedua barang itu tetap muncul?

**Jawaban:**
1. Jika seseorang membeli 1 jenis barang sebanyak `3 pcs`, `s.items.length` cuma menampilkan `1`, padahal total barang di tasnya adalah **`3`**! Memakai `.reduce()` menghitung total kuantitas sebenarnya.
2. **Ya, tetap muncul!** Karena setiap action di `useKeranjangStore` langsung memanggil `simpanStorage(itemsBaru)`, dan saat halaman dimuat ulang `bacaStorage()` langsung mengambilnya kembali!

---

## 5. Kesalahan Umum Saat Membangun Proyek Katalog + Keranjang

1. **Lupa `Number(id)` di `HalamanDetail.jsx`:** `useParams()` selalu string, sehingga `.find((p) => p.id === id)` selalu gagal!
2. **Lupa `[...hasil].sort(...)` di `HalamanKatalog.jsx`:** Memutasi array asli `daftarProduk` secara langsung.
3. **Lupa memanggil `simpanStorage(itemsBaru)` di salah satu action (`ubahQty` / `hapusItem`):** Akibatnya saat browser di-refresh, item yang sudah dihapus muncul lagi!
4. **Menaruh state `kataKunci` di store global Zustand padahal cuma dipakai di `HalamanKatalog`:** Tidak perlu—biarkan tetap state lokal!

---

## 6. Hubungan dengan API

Ketika beralih ke fase REST API nanti, kamu cukup mengganti import `daftarProduk` di `HalamanKatalog` dan `HalamanDetail` dengan `useEffect` + `fetch("/api/produk")` dan `fetch("/api/produk/" + id)`. Seluruh keranjang global Zustand, `useDebounce`, dan React Router tetap bekerja tanpa perubahan besar!

---

## 7. Latihan Bertingkat (Pengembangan Mandiri)

Gunakan kasus pengembangan pada **TokoKampus** (atau terapkan pada kasus baru **Kantin Online "KantinKu"**):

### Level 1 (Mudah)
Tambahkan pesan konfirmasi kecil (*toast* / teks sementara) `"✓ Ditambahkan ke keranjang!"` di `HalamanDetail` selama 2 detik (memakai `setTimeout`) setelah tombol tambah diklik.

### Level 2 (Sedang)
Di `HalamanKeranjang`, tambahkan input **Kode Promo**: jika pengguna mengetik `"KAMPUS10"` lalu klik Terapkan, potong total bayar sebesar **10%** dan tampilkan rincian Subtotal, Diskon, dan Total Akhir!

### Level 3 (Menantang — Tanpa Kerangka Kode)
Buat store Zustand baru `useWishlistStore.js` (tersimpan di `localStorage`) berisi daftar ID produk favorit (`wishlistIds`), lalu tambahkan tombol ikon `❤️ / 🤍` pada setiap kartu di `HalamanKatalog` untuk toggle favorit!

---

## 8. Cek Pemahaman

1. **Mengapa state `items` keranjang ditaruh di Zustand (global), sedangkan `kataKunci` pencarian tetap di `useState` lokal `HalamanKatalog`?**
2. **Apa yang terjadi jika di `ubahQty(id, -1)` kita mengurangi item yang `qty`-nya sedang `1`?**
3. **Di `HalamanKatalog`, kenapa penyaringan memakai `kataDebounced` dan bukan `kataKunci` langsung?**
4. **Mengapa kita tetap perlu membungkus `JSON.parse` di dalam `try / catch` pada fungsi `bacaStorage()`?**
5. **Jelaskan dengan kata-katamu sendiri:**
   Jelaskan alur kerja lengkap saat pengguna mengklik tombol **"+ Tambah ke Keranjang"** di halaman `/produk/2` sampai angka badge di Navbar berubah dan data tersimpan di `localStorage`!

---

## 9. Ringkasan Cepat (Cheat Sheet)

1. Pisahkan dengan tegas: **state global** (keranjang di Zustand) vs **state lokal** (input search, filter, sort di halaman katalog).
2. Di Zustand + `localStorage`: baca di nilai awal store (`bacaStorage()`), dan panggil `simpanStorage(itemsBaru)` di setiap action.
3. Di `HalamanKatalog`: gabungkan **`useDebounce`** -> **`filter`** -> **`[...].sort()`**.
4. Di `HalamanDetail`: gunakan **`useParams()`** + **`Number(id)`** + tangani kondisi produk tidak ditemukan.
5. Di `Layout`: pasang **`<Outlet />`** agar Navbar + Badge keranjang selalu tampil konsisten di semua halaman.
6. Selalu gunakan **selector** di Zustand (`useKeranjangStore((s) => s.tambahItem)`) agar performa tetap ringan.
7. Hitung total item dan total harga sebagai **derived state** memakai `.reduce()`.

---

### Materi Berikutnya
Di **Materi 18 (Proyek 3: Form Multi-Step dengan Validasi)**, kita akan membangun proyek terakhir sebelum Ujian Akhir: **formulir 4 langkah (Data Diri → Alamat → Pembayaran → Ringkasan)** menggunakan **React Hook Form + Zod** di mana data tidak hilang saat pindah langkah maju/mundur dan setiap langkah divalidasi sebelum boleh lanjut!

---

## Jawaban Lengkap Proyek 2 (Terpisah)

### 1. `src/store/useKeranjangStore.js` (Lengkap)
```js
import { create } from "zustand";

const KUNCI_STORAGE = "tokokampus_keranjang";

const bacaStorage = () => {
  try {
    const tersimpan = localStorage.getItem(KUNCI_STORAGE);
    return tersimpan ? JSON.parse(tersimpan) : [];
  } catch {
    return [];
  }
};

const simpanStorage = (items) => {
  localStorage.setItem(KUNCI_STORAGE, JSON.stringify(items));
};

const useKeranjangStore = create((set) => ({
  items: bacaStorage(),

  tambahItem: (produk) =>
    set((state) => {
      const ada = state.items.find((i) => i.id === produk.id);
      const itemsBaru = ada
        ? state.items.map((i) => (i.id === produk.id ? { ...i, qty: i.qty + 1 } : i))
        : [...state.items, { ...produk, qty: 1 }];
      simpanStorage(itemsBaru);
      return { items: itemsBaru };
    }),

  ubahQty: (id, selisih) =>
    set((state) => {
      const itemsBaru = state.items
        .map((i) => (i.id === id ? { ...i, qty: i.qty + selisih } : i))
        .filter((i) => i.qty > 0);
      simpanStorage(itemsBaru);
      return { items: itemsBaru };
    }),

  hapusItem: (id) =>
    set((state) => {
      const itemsBaru = state.items.filter((i) => i.id !== id);
      simpanStorage(itemsBaru);
      return { items: itemsBaru };
    }),

  kosongkan: () => {
    simpanStorage([]);
    set({ items: [] });
  }
}));

export default useKeranjangStore;
```

### 2. Bagian Olah Data di `src/pages/HalamanKatalog.jsx`
```jsx
const produkTampil = [...daftarProduk]
  .filter((p) => kategori === "Semua" || p.kategori === kategori)
  .filter((p) => p.nama.toLowerCase().includes(kataDebounced.trim().toLowerCase()))
  .sort((a, b) => (urutan === "termahal" ? b.harga - a.harga : a.harga - b.harga));
```

### 3. `src/pages/HalamanDetail.jsx`
```jsx
import { useParams, useNavigate, Link } from "react-router-dom";
import { daftarProduk } from "../data/produkData";
import useKeranjangStore from "../store/useKeranjangStore";

function HalamanDetail() {
  const { id } = useParams();
  const navigate = useNavigate();
  const tambahItem = useKeranjangStore((s) => s.tambahItem);

  const produk = daftarProduk.find((p) => p.id === Number(id));

  if (!produk) {
    return (
      <div className="bg-white p-6 rounded-2xl border text-center space-y-3">
        <p className="text-red-600 font-semibold">Produk tidak ditemukan.</p>
        <Link to="/" className="text-sm text-blue-600 underline">Kembali ke Katalog</Link>
      </div>
    );
  }

  return (
    <div className="bg-white p-6 rounded-2xl border border-gray-200 shadow-sm space-y-4 max-w-xl mx-auto">
      <button onClick={() => navigate(-1)} className="text-xs text-gray-500 hover:text-gray-800">
        ← Kembali
      </button>
      <div>
        <span className="text-xs px-2.5 py-0.5 bg-blue-50 text-blue-700 rounded-full font-medium">
          {produk.kategori}
        </span>
        <h1 className="text-2xl font-bold text-gray-900 mt-2">{produk.nama}</h1>
        <p className="text-xl font-bold text-blue-600 mt-1">
          Rp{produk.harga.toLocaleString("id-ID")}
        </p>
        <p className="text-sm text-gray-600 mt-3">{produk.deskripsi}</p>
      </div>
      <button
        onClick={() => tambahItem(produk)}
        className="w-full py-3 bg-blue-600 text-white font-semibold rounded-xl hover:bg-blue-700"
      >
        + Tambah ke Keranjang
      </button>
    </div>
  );
}

export default HalamanDetail;
```

### 4. `src/pages/HalamanKeranjang.jsx`
```jsx
import { Link } from "react-router-dom";
import useKeranjangStore from "../store/useKeranjangStore";

function HalamanKeranjang() {
  const items = useKeranjangStore((s) => s.items);
  const ubahQty = useKeranjangStore((s) => s.ubahQty);
  const hapusItem = useKeranjangStore((s) => s.hapusItem);
  const kosongkan = useKeranjangStore((s) => s.kosongkan);

  const totalHarga = items.reduce((acc, i) => acc + i.harga * i.qty, 0);

  if (items.length === 0) {
    return (
      <div className="bg-white p-8 rounded-2xl border text-center space-y-3 max-w-lg mx-auto">
        <p className="text-gray-500 text-sm">🛒 Keranjang belanjamu masih kosong.</p>
        <Link to="/" className="inline-block px-4 py-2 bg-blue-600 text-white text-sm rounded-xl">
          Mulai Belanja
        </Link>
      </div>
    );
  }

  return (
    <div className="bg-white p-6 rounded-2xl border border-gray-200 shadow-sm max-w-2xl mx-auto space-y-4">
      <div className="flex justify-between items-center">
        <h1 className="text-xl font-bold text-gray-900">Keranjang Belanja</h1>
        <button onClick={kosongkan} className="text-xs text-red-600 hover:underline font-medium">
          Kosongkan Semua
        </button>
      </div>

      <ul className="divide-y">
        {items.map((item) => (
          <li key={item.id} className="py-3 flex items-center justify-between gap-4">
            <div className="flex-1">
              <p className="font-semibold text-sm text-gray-900">{item.nama}</p>
              <p className="text-xs text-gray-500">Rp{item.harga.toLocaleString("id-ID")} / pcs</p>
            </div>
            <div className="flex items-center gap-2">
              <button onClick={() => ubahQty(item.id, -1)} className="w-7 h-7 bg-gray-100 rounded font-bold">-</button>
              <span className="w-6 text-center text-sm font-semibold">{item.qty}</span>
              <button onClick={() => ubahQty(item.id, +1)} className="w-7 h-7 bg-gray-100 rounded font-bold">+</button>
            </div>
            <p className="w-24 text-right font-bold text-sm text-gray-800">
              Rp{(item.harga * item.qty).toLocaleString("id-ID")}
            </p>
            <button onClick={() => hapusItem(item.id)} className="text-xs text-red-500">Hapus</button>
          </li>
        ))}
      </ul>

      <div className="pt-4 border-t flex justify-between items-center">
        <span className="font-semibold text-gray-700">Total Bayar</span>
        <span className="text-xl font-bold text-blue-700">
          Rp{totalHarga.toLocaleString("id-ID")}
        </span>
      </div>
    </div>
  );
}

export default HalamanKeranjang;
```

### 5. `src/App.jsx`
```jsx
import { BrowserRouter, Routes, Route } from "react-router-dom";
import Layout from "./components/Layout";
import HalamanKatalog from "./pages/HalamanKatalog";
import HalamanDetail from "./pages/HalamanDetail";
import HalamanKeranjang from "./pages/HalamanKeranjang";

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Layout />}>
          <Route index element={<HalamanKatalog />} />
          <Route path="produk/:id" element={<HalamanDetail />} />
          <Route path="keranjang" element={<HalamanKeranjang />} />
          <Route path="*" element={<p className="text-center text-red-600">404 - Halaman tidak ditemukan</p>} />
        </Route>
      </Routes>
    </BrowserRouter>
  );
}

export default App;
```

### Kunci Jawaban Cek Pemahaman (Nomor 1–4)
1. Karena `items` keranjang dipakai oleh **4 komponen/halaman berbeda** (`Layout`, `HalamanKatalog`, `HalamanDetail`, `HalamanKeranjang`), sedangkan `kataKunci` hanya dipakai di dalam `HalamanKatalog`.
2. `qty` berubah menjadi `0`, lalu `.filter((i) => i.qty > 0)` otomatis **menghapus** item tersebut dari keranjang!
3. Agar penyaringan baru dijalankan setelah pengguna berhenti mengetik selama `400` ms, sehingga tidak menyaring berulang-ulang di setiap huruf.
4. Untuk mencegah aplikasi crash (*SyntaxError*) jika suatu saat isi `localStorage` terpotong atau rusak.
