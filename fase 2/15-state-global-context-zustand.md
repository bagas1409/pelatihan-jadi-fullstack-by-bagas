# Fase 2 — Materi 15: State Global — Context API, lalu Kenalan Zustand

> **Studi Kasus Utama:** Tema gelap/terang dan data pengguna login (tiruan) yang dipakai di banyak bagian aplikasi — dibuat dengan **Context API** dulu (lengkap dengan `Provider` dan custom hook pembungkus), lalu ditulis ulang dengan **Zustand** beserta perbandingannya.

---

## 1. Gambaran Besar

Di Materi 8 (*Lifting State Up*), kita sudah melihat masalah **prop drilling**: ketika data penting seperti **tema gelap/terang**, **data pengguna yang sedang login**, atau **keranjang belanja** dibutuhkan oleh banyak komponen di lapisan yang dalam, mengoper `props` melewati 4–5 komponen perantara jadi sangat melelahkan.

**State global** menyelesaikan masalah ini dengan menyediakan satu tempat penyimpanan bersama yang bisa langsung diakses dari komponen mana pun tanpa *prop drilling*. Di materi ini kita akan mempelajari dua cara paling populer di React: **Context API** (bawaan React, tanpa instal library) dan **Zustand** (library super ringan dan modern), yang nanti akan sangat berguna untuk menyimpan data user login dari REST API!

---

## 2. Analogi Dunia Nyata

Bayangkan sebuah **gedung kampus 5 lantai**:

- **Prop Drilling:** Untuk memberi tahu mahasiswa di Lantai 5 bahwa tema acara berubah menjadi gelap, kamu harus menitipkan pesan estafet ke Lantai 1 → Lantai 2 → Lantai 3 → Lantai 4 → baru sampai Lantai 5.
- **Context API:** Seperti memasang **pemancar WiFi di atap gedung (`<Provider>`)**. Ruangan mana pun di dalam jangkauan pemancar tinggal langsung menangkap sinyalnya (`useAppContext()`) tanpa merepotkan lantai-lantai di tengah!
- **Zustand:** Seperti **gudang data pusat (*Store*)** yang bahkan **tidak butuh `<Provider>` pembungkus**. Komponen mana pun tinggal memanggil `useAppStore((s) => s.tema)` untuk mengambil **hanya bagian yang ia perlukan**!

Kita akan terus memakai analogi pemancar WiFi (Context) dan gudang pusat (Zustand) ini sepanjang materi.

---

## 3. Konsep Inti, Langkah demi Langkah

Kenali dulu 4 istilah utama di materi ini:

- **State Global:** State yang bisa dibaca dan diubah langsung dari berbagai komponen/halaman berbeda tanpa perlu dioper manual lewat `props`.
- **Context API (`createContext`, `Provider`, `useContext`):** Fitur bawaan React untuk membagikan data ke seluruh pohon komponen di bawah `<Provider>`.
- **Custom Hook Pembungkus Context (`useAppContext`):** Kebiasaan terbaik agar komponen tidak perlu meng-import `useContext` dan `AppContext` secara terpisah, sekaligus memberi pesan error jelas jika lupa membungkus dengan `<Provider>`.
- **Zustand (`create`, Store, Selector):** Library state management populer yang sangat ringkas (`npm install zustand`). **Selector** (`(state) => state.tema`) artinya memilih **hanya 1 potongan state** agar komponen tidak ikut re-render saat potongan state lain berubah!

---

### Langkah A: Cara Kerja Context API (3 Langkah)

1. Buat Context & Provider + Custom Hook pembungkusnya di **`src/context/AppContext.jsx`**:
```jsx
import { createContext, useContext, useState } from "react";

const AppContext = createContext(null);

export function AppProvider({ children }) {
  const [tema, setTema] = useState("terang");
  const [user, setUser] = useState(null);

  const toggleTema = () => setTema((prev) => (prev === "terang" ? "gelap" : "terang"));
  const login = (nama) => setUser({ nama, role: "Mahasiswa" });
  const logout = () => setUser(null);

  return (
    <AppContext.Provider value={{ tema, user, toggleTema, login, logout }}>
      {children}
    </AppContext.Provider>
  );
}

// Custom hook pembungkus (plus pengaman jika dipakai di luar AppProvider!)
export function useAppContext() {
  const ctx = useContext(AppContext);
  if (!ctx) {
    throw new Error("useAppContext harus dipakai di dalam <AppProvider>!");
  }
  return ctx;
}
```
2. Bungkus aplikasi di `App.jsx` dengan `<AppProvider>...</AppProvider>`.
3. Di komponen mana pun (sedalam apa pun!), tinggal panggil:
   `const { tema, user, toggleTema, login, logout } = useAppContext();`

> **Apa yang terjadi di balik layar?**
> Pengguna klik tombol **Ganti Tema** di `Navbar` -> memanggil `toggleTema()` milik `AppProvider` -> state `tema` di `AppProvider` berubah -> semua komponen yang memakai `useAppContext()` (`Navbar`, `HalamanProfil`, dll.) otomatis **re-render** dengan tema baru!

---

### Langkah B: Cara Kerja Zustand (Lebih Ringkas, Tanpa `<Provider>`!)

Instal Zustand dulu:
```bash
npm install zustand
```

Cukup buat **1 file store** di **`src/store/useAppStore.js`**:
```js
import { create } from "zustand";

const useAppStore = create((set) => ({
  // 1. State
  tema: "terang",
  user: null,

  // 2. Aksi (Actions) untuk mengubah state secara immutable
  toggleTema: () =>
    set((state) => ({ tema: state.tema === "terang" ? "gelap" : "terang" })),
  login: (nama) => set({ user: { nama, role: "Mahasiswa" } }),
  logout: () => set({ user: null })
}));

export default useAppStore;
```

Penjelasan baris per baris:
- Baris 3: `create((set) => ({ ... }))` membuat sebuah *store* yang langsung berbentuk Custom Hook (`useAppStore`)!
- Baris 9–12: Fungsi `set(...)` otomatis menggabungkan (*merge*) perubahan properti ke state store tanpa perlu menulis `...state` di lapisan teratas!
- Cara membacanya di komponen mana pun (langsung, tanpa `<Provider>`!):
  ```jsx
  const tema = useAppStore((state) => state.tema);
  const toggleTema = useAppStore((state) => state.toggleTema);
  ```

---

### Langkah C: Panduan Memilih — State Lokal vs Context API vs Zustand

| Kapan dipakai? | Pilihan Terbaik | Contoh Nyata |
| --- | --- | --- |
| Hanya dipakai 1 komponen (atau 1–2 anak terdekat) | **State Lokal (`useState`)** | Isi input form, buka-tutup modal, tab aktif |
| Data global yang **jarang berubah** & tidak mau tambah library | **Context API** | Tema gelap/terang, bahasa (ID/EN), info user login sederhana |
| Data global yang **sering berubah** & dipakai di banyak halaman | **Zustand** | Keranjang belanja e-commerce, notifikasi real-time, filter global kompleks |

---

## 4. Studi Kasus Utama: Tema & User Login Global ("KampusHub")

**Situasi:**
Kamu membangun aplikasi **"KampusHub"** yang terdiri dari `Navbar` (menampilkan nama user login + tombol ganti tema), `HalamanProfil` (menampilkan status login + form login tiruan), dan `Footer` (ikut berubah warna mengikuti tema). Di bawah ini adalah **versi Zustand** yang super rapi dan siap langsung ditempel ke proyek Vite + Tailwind (kamu juga sudah memiliki file `AppContext.jsx` di Langkah A untuk membandingkannya!).

---

### Tahap 1: Versi Context API

Memakai `src/context/AppContext.jsx` dari Langkah A, lalu membungkus `<App />` dengan `<AppProvider>` dan memanggil `useAppContext()` di `Navbar` serta `HalamanProfil`.

---

### Tahap 2: Versi Zustand (Siap Tempel ke Vite + Tailwind!)

Buat 4 file:
1. `src/store/useAppStore.js` (dari Langkah B di atas)
2. `src/components/Navbar.jsx`
3. `src/components/HalamanProfil.jsx`
4. `src/App.jsx` (perhatikan: **tidak butuh `<Provider>` sama sekali!**)

**2. File: `src/components/Navbar.jsx`**
```jsx
import useAppStore from "../store/useAppStore";

function Navbar() {
  // Pakai selector: hanya mengambil bagian yang benar-benar dipakai
  const tema = useAppStore((state) => state.tema);
  const user = useAppStore((state) => state.user);
  const toggleTema = useAppStore((state) => state.toggleTema);

  return (
    <header
      className={`px-6 py-4 border-b flex items-center justify-between ${
        tema === "gelap"
          ? "bg-gray-900 border-gray-700 text-white"
          : "bg-white border-gray-200 text-gray-900"
      }`}
    >
      <span className="font-bold text-lg text-blue-500">🏫 KampusHub</span>

      <div className="flex items-center gap-3 text-sm">
        <span>{user ? `Halo, ${user.nama}` : "Belum login"}</span>
        <button
          onClick={toggleTema}
          className={`px-3 py-1.5 rounded-lg text-xs font-semibold border ${
            tema === "gelap"
              ? "bg-gray-800 border-gray-600 text-yellow-300"
              : "bg-gray-100 border-gray-300 text-gray-700"
          }`}
        >
          {tema === "gelap" ? "☀️ Terang" : "🌙 Gelap"}
        </button>
      </div>
    </header>
  );
}

export default Navbar;
```

**3. File: `src/components/HalamanProfil.jsx`**
```jsx
import { useState } from "react";
import useAppStore from "../store/useAppStore";

function HalamanProfil() {
  const [namaInput, setNamaInput] = useState("");
  const tema = useAppStore((state) => state.tema);
  const user = useAppStore((state) => state.user);
  const login = useAppStore((state) => state.login);
  const logout = useAppStore((state) => state.logout);

  const handleLogin = (e) => {
    e.preventDefault();
    if (!namaInput.trim()) return;
    login(namaInput.trim());
    setNamaInput("");
  };

  return (
    <div
      className={`p-6 rounded-2xl border shadow-sm space-y-4 ${
        tema === "gelap"
          ? "bg-gray-800 border-gray-700 text-white"
          : "bg-white border-gray-200 text-gray-900"
      }`}
    >
      <h1 className="text-xl font-bold">Area Pengguna</h1>

      {user ? (
        <div className="space-y-3">
          <p className="text-sm">
            Kamu sedang login sebagai <strong>{user.nama}</strong> ({user.role}).
          </p>
          <button
            onClick={logout}
            className="px-4 py-2 bg-red-600 text-white text-sm font-semibold rounded-lg hover:bg-red-700"
          >
            Logout
          </button>
        </div>
      ) : (
        <form onSubmit={handleLogin} className="flex gap-2">
          <input
            type="text"
            value={namaInput}
            onChange={(e) => setNamaInput(e.target.value)}
            placeholder="Ketik namamu untuk login tiruan..."
            className={`flex-1 border rounded-lg px-3 py-2 text-sm ${
              tema === "gelap"
                ? "bg-gray-700 border-gray-600 text-white"
                : "bg-gray-50 border-gray-300 text-gray-900"
            }`}
          />
          <button
            type="submit"
            className="px-4 py-2 bg-blue-600 text-white text-sm font-semibold rounded-lg"
          >
            Login
          </button>
        </form>
      )}
    </div>
  );
}

export default HalamanProfil;
```

**4. File: `src/App.jsx`**
```jsx
import useAppStore from "./store/useAppStore";
import Navbar from "./components/Navbar";
import HalamanProfil from "./components/HalamanProfil";

function App() {
  const tema = useAppStore((state) => state.tema);

  return (
    <div
      className={`min-h-screen transition-colors ${
        tema === "gelap" ? "bg-gray-950 text-white" : "bg-gray-100 text-gray-900"
      }`}
    >
      <Navbar />
      <main className="p-6 max-w-md mx-auto">
        <HalamanProfil />
      </main>
    </div>
  );
}

export default App;
```

---

### Tebak Dulu!
Sebelum menjalankan kode di atas, coba jawab 2 pertanyaan ini:
1. Perhatikan `App.jsx` di atas—kita **tidak mengirim satu pun `props`** ke `<Navbar />` maupun `<HalamanProfil />`. Ketika kamu mengetik `"Dina"` dan klik **Login** di `HalamanProfil`, apakah tulisan `"Belum login"` di `Navbar` langsung berubah menjadi `"Halo, Dina"`?
2. Kenapa `namaInput` di `HalamanProfil` tetap disimpan di `useState` lokal (bukan dimasukkan ke `useAppStore` Zustand)?

**Jawaban:**
1. **Ya, langsung berubah seketika!** Karena `Navbar` dan `HalamanProfil` sama-sama terhubung ke `useAppStore` yang sama!
2. Karena `namaInput` **hanya dipakai di dalam form `HalamanProfil` saja**—tidak dibutuhkan oleh `Navbar` atau halaman lain. Jangan menaruh state lokal ke state global!

---

## 5. Kesalahan Umum yang Sering Dialami Pemula

### Kesalahan 1: Memakai `useAppContext()` di Luar `<AppProvider>`

**Gejala di console:** Crash `Cannot destructure property 'tema' of 'useContext(...)' as it is null`.
**Versi yang benar:** Pastikan `<AppProvider>` membungkus komponen yang memakainya (biasanya di `src/main.jsx` atau paling luar `App.jsx`), dan pasang pengaman `if (!ctx) throw new Error(...)` di custom hook pembungkusnya!

---

### Kesalahan 2: Mengambil Seluruh Store Zustand Tanpa Selector

**Bagian ini memang sering bikin bingung.**

**Kode yang kurang optimal:**
```jsx
// ❌ Mengambil seluruh store: komponen ikut re-render saat state APA PUN di store berubah!
const { tema } = useAppStore();
```

**Versi yang benar (pakai selector):**
```jsx
// ✅ Hanya ikut re-render ketika 'tema' berubah!
const tema = useAppStore((state) => state.tema);
```

---

### Kesalahan 3: Menaruh Semua State ke State Global

Input teks sementara, status hover, atau modal kecil lokal tetap jauh lebih bersih disimpan di `useState` lokal!

---

### Kesalahan 4: Memutasi Array di Dalam Action Zustand

Sama seperti `useState`, jika di store Zustand ada array `keranjang`, tetap wajib update secara **immutable**:
`set((state) => ({ keranjang: [...state.keranjang, itemBaru] }))`!

---

## 6. Hubungan dengan API

Di aplikasi nyata, setelah `POST /api/login` berhasil dan mengembalikan `{ user, token }`, kamu langsung menyimpannya ke Context/Zustand (`login(data.user, data.token)`). Dengan begitu, seluruh halaman (Navbar, Profil, Pengaturan, Checkout) langsung mengetahui identitas user yang sedang login!

---

## 7. Latihan Bertingkat

Untuk latihan ini, kita pakai kasus baru: **Keranjang Global Mini ("WarungStore")** menggunakan **Zustand**.

### Level 1 (Mudah — Meniru Contoh)
Buat store `src/store/useKeranjangStore.js` dengan state `items: []` dan 1 action `tambahItem(produk)` yang menambahkan produk ke `items` secara immutable (`[...state.items, produk]`).

<details>
<summary>Klik untuk melihat petunjuk Level 1</summary>

```js
const useKeranjangStore = create((set) => ({
  items: [],
  tambahItem: (produk) => set((state) => ({ items: [...state.items, produk] }))
}));
```

</details>

---

### Level 2 (Sedang — Mengubah dan Menggabungkan)
Tambahkan action `hapusItem(id)` dan `kosongkan()` ke `useKeranjangStore.js`. Buat 2 komponen terpisah tanpa `props`:
- `HeaderKeranjang`: menampilkan badge `"🛒 Keranjang (X)"` dari `useKeranjangStore((s) => s.items.length)`.
- `DaftarMenu`: 2 tombol tambah produk yang memanggil `tambahItem(...)`.

<details>
<summary>Klik untuk melihat petunjuk Level 2</summary>

`hapusItem: (id) => set((state) => ({ items: state.items.filter((i) => i.id !== id) }))`

</details>

---

### Level 3 (Menantang — Memecahkan Masalah Sendiri)
Tanpa kerangka kode, sempurnakan `tambahItem(produk)` di `useKeranjangStore.js` agar jika produk dengan `id` yang sama sudah ada di `items`, ia **menaikkan `qty` + 1** (bukan menambah baris duplikat), lalu buat komponen `PanelKeranjang` yang menampilkan daftar item, tombol hapus per item, tombol kosongkan, dan total harga!

<details>
<summary>Klik untuk melihat petunjuk Level 3</summary>

Di dalam `tambahItem`: cek `const ada = state.items.find((i) => i.id === produk.id);`. Jika ada -> `.map(...)`, jika belum -> `[...state.items, { ...produk, qty: 1 }]`.

</details>

---

## 8. Cek Pemahaman

1. **Apa masalah utama yang diselesaikan oleh Context API dan Zustand?**
2. **Kenapa kita dianjurkan membuat custom hook pembungkus (seperti `useAppContext`) di atas `useContext`?**
3. **Sebutkan 2 perbedaan praktis antara Context API dan Zustand!**
4. **Mengapa di Zustand kita disarankan menulis `useAppStore((s) => s.tema)` daripada `useAppStore()`?**
5. **Jelaskan dengan kata-katamu sendiri:**
   Kapan kamu memilih **state lokal (`useState`)**, kapan memilih **Context API**, dan kapan memilih **Zustand**?

---

## 9. Ringkasan Cepat (Cheat Sheet)

1. **State Global** menghilangkan *prop drilling* untuk data yang dipakai di banyak halaman (tema, user login, keranjang).
2. **Context API** (bawaan React): `createContext()` -> bungkus dengan `<Provider>` -> baca lewat custom hook `useAppContext()`.
3. **Zustand** (`npm install zustand`): buat store dengan `create((set) => ({ ... }))`, **tanpa butuh `<Provider>`**.
4. Di Zustand, selalu gunakan **selector** (`useAppStore((s) => s.tema)`) agar komponen hanya re-render saat potongan state yang dipakainya berubah.
5. Di action Zustand, tetap wajib memperbarui array/object secara **immutable**.
6. **Jangan menaruh state lokal** (seperti input form sementara) ke dalam state global.
7. Panduan singkat: 1 komponen -> `useState`; global jarang berubah -> Context API; global sering berubah/kompleks -> Zustand.

---

### Materi Berikutnya
Selamat—seluruh **15 materi teori Fase 2** sudah tuntas! Sekarang kita masuk ke bagian paling seru: **3 Proyek Wajib (Belum Pakai API)** dimulai dari **Materi 16 — Proyek 1: Todo App** lengkap dengan filter, edit, hitung sisa tugas, dan penyimpanan permanen di `localStorage`!

---

## Kunci Jawaban & Penjelasan Latihan

### Kunci Jawaban Level 1, 2, & 3 (`src/store/useKeranjangStore.js`)
```js
import { create } from "zustand";

const useKeranjangStore = create((set) => ({
  items: [],

  tambahItem: (produk) =>
    set((state) => {
      const sudahAda = state.items.find((i) => i.id === produk.id);
      if (sudahAda) {
        return {
          items: state.items.map((i) =>
            i.id === produk.id ? { ...i, qty: i.qty + 1 } : i
          )
        };
      }
      return { items: [...state.items, { ...produk, qty: 1 }] };
    }),

  hapusItem: (id) =>
    set((state) => ({
      items: state.items.filter((i) => i.id !== id)
    })),

  kosongkan: () => set({ items: [] })
}));

export default useKeranjangStore;
```

**Contoh pemakaian di `App.jsx`:**
```jsx
import useKeranjangStore from "./store/useKeranjangStore";

const menu = [
  { id: 1, nama: "Nasi Goreng", harga: 18000 },
  { id: 2, nama: "Es Teh Manis", harga: 5000 }
];

function HeaderKeranjang() {
  const totalQty = useKeranjangStore((s) =>
    s.items.reduce((acc, item) => acc + item.qty, 0)
  );
  return <div className="font-bold text-blue-700">🛒 Keranjang ({totalQty})</div>;
}

function DaftarMenu() {
  const tambahItem = useKeranjangStore((s) => s.tambahItem);
  return (
    <div className="space-y-2">
      {menu.map((m) => (
        <div key={m.id} className="p-3 bg-white border rounded-xl flex justify-between items-center">
          <span className="text-sm font-medium">
            {m.nama} — Rp{m.harga.toLocaleString("id-ID")}
          </span>
          <button
            onClick={() => tambahItem(m)}
            className="px-3 py-1 bg-blue-600 text-white text-xs rounded-lg"
          >
            + Tambah
          </button>
        </div>
      ))}
    </div>
  );
}

function PanelKeranjang() {
  const items = useKeranjangStore((s) => s.items);
  const hapusItem = useKeranjangStore((s) => s.hapusItem);
  const kosongkan = useKeranjangStore((s) => s.kosongkan);
  const total = items.reduce((acc, i) => acc + i.harga * i.qty, 0);

  return (
    <div className="p-4 bg-white border rounded-xl space-y-2">
      <div className="flex justify-between items-center">
        <h3 className="font-bold text-sm">Isi Keranjang</h3>
        {items.length > 0 && (
          <button onClick={kosongkan} className="text-xs text-red-600">
            Kosongkan
          </button>
        )}
      </div>
      {items.map((i) => (
        <div key={i.id} className="flex justify-between text-xs">
          <span>{i.nama} × {i.qty}</span>
          <button onClick={() => hapusItem(i.id)} className="text-red-500">Hapus</button>
        </div>
      ))}
      <p className="pt-2 border-t font-bold text-sm text-blue-700">
        Total: Rp{total.toLocaleString("id-ID")}
      </p>
    </div>
  );
}

function App() {
  return (
    <div className="p-6 max-w-md mx-auto space-y-4">
      <HeaderKeranjang />
      <DaftarMenu />
      <PanelKeranjang />
    </div>
  );
}

export default App;
```

---

### Kunci Jawaban Cek Pemahaman (Nomor 1–4)
1. Menghilangkan **prop drilling** dan menyediakan satu sumber state global yang bisa langsung diakses dari komponen mana pun.
2. Supaya lebih singkat (cukup 1 import) dan kita bisa menambahkan pengecekan error yang jelas jika lupa membungkus komponen di dalam `<Provider>`.
3. (1) Context API bawaan React & butuh pembungkus `<Provider>`, sedangkan Zustand library tambahan & **tanpa `<Provider>`**; (2) Zustand mendukung **selector** bawaan agar komponen hanya re-render saat potongan state yang dipakainya berubah.
4. Agar komponen hanya ikut *re-render* ketika `tema` berubah, bukan ketika state lain (seperti `user`) berubah.
