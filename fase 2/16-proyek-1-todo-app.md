# Fase 2 — Materi 16: Proyek 1 — Todo App (+ `localStorage`)

> **Proyek Wajib 1 (Belum Pakai API):** Membangun aplikasi **Todo App ("TugasKu")** secara bertahap (4 milestone) lengkap dengan tambah, hapus, edit, tandai selesai, filter (*semua/aktif/selesai*), hitung sisa tugas, dan tersimpan permanen di `localStorage`.

---

## 1. Gambaran Besar

Di 15 materi sebelumnya, kamu sudah mempelajari setiap potongan puzzle React secara terpisah: komponen, props, event, `useState`, conditional rendering, list & key, controlled input, immutability, lifting state up, dan `useEffect`. Sekarang saatnya merakit semuanya menjadi **aplikasi nyata pertama** yang benar-benar bisa kamu pakai sehari-hari!

Proyek **Todo App** ini melatih seluruh siklus **CRUD (*Create, Read, Update, Delete*)** secara immutable plus penyimpanan permanen di browser menggunakan `localStorage`. Kalau kamu berhasil membangun proyek ini tanpa menyontek dulu, struktur komponen dan alur datanya adalah **cetakan yang sama persis** dengan aplikasi Todo yang terhubung ke REST API di fase berikutnya!

---

## 2. Analogi Dunia Nyata

Bayangkan sebuah **papan jadwal tugas di kamar kos** yang terhubung dengan **buku arsip cadangan (`localStorage`)**:

- **Papan jadwal (`state todos`):** Tempat kamu menambah tugas baru, mencoret tugas yang selesai, menghapus, menyaring mana yang belum beres, atau mengedit tulisannya.
- **Membuka buku arsip di pagi hari (*Lazy Initial State*):** Tepat saat kamar baru dibuka (render pertama), kamu mengecek buku arsip dulu untuk menyalin daftar tugas kemarin ke papan—**cukup sekali di pagi hari**, bukan membuka buku arsip tiap kali kamu berkedip!
- **Menyalin ke buku arsip setiap ada perubahan (`useEffect`):** Setiap kali daftar di papan berubah, asisten `useEffect` otomatis menyalin daftar terbaru ke buku arsip dalam bentuk teks JSON (`JSON.stringify`) agar besok (setelah browser di-refresh) tidak ada satu pun tugas yang hilang!

---

## 3. Konsep Inti & Perancangan Proyek

### A. Pola Wajib `localStorage` + *Lazy Initial State*

> **Bagian ini memang sering bikin bingung.** Mengapa kita menulis `useState(() => ...)` (mengirim **fungsi** ke `useState`), bukan `useState(JSON.parse(...))` langsung?
> - Jika menulis `useState(JSON.parse(localStorage.getItem(...)))`, JavaScript **tetap menjalankan `localStorage.getItem` dan `JSON.parse` di SETIAP kali re-render** (meskipun hasilnya dibuang oleh React!).
> - Jika menulis **`useState(() => ...)`** (*Lazy Initial State*), fungsi di dalamnya **HANYA dijalankan 1 kali** saat komponen pertama kali muncul (*mount*)!

```jsx
const KUNCI_STORAGE = "tugasku_todos";

const [todos, setTodos] = useState(() => {
  try {
    const tersimpan = localStorage.getItem(KUNCI_STORAGE);
    return tersimpan ? JSON.parse(tersimpan) : [];
  } catch {
    return [];
  }
});

// Simpan otomatis setiap kali 'todos' berubah
useEffect(() => {
  localStorage.setItem(KUNCI_STORAGE, JSON.stringify(todos));
}, [todos]);
```

> **Apa yang terjadi di balik layar?**
> 1. Halaman dibuka -> fungsi *lazy initial state* membaca `localStorage`, mem-parse JSON, lalu mengisi `todos`.
> 2. Pengguna menambah tugas -> `setTodos((prev) => [...prev, baru])` -> React re-render -> tugas baru tampil di layar.
> 3. `useEffect(..., [todos])` mendeteksi `todos` berubah -> langsung menjalankan `localStorage.setItem(..., JSON.stringify(todos))`.
> 4. Halaman di-refresh -> kembali ke langkah 1 -> seluruh tugas langsung muncul kembali utuh!

---

### B. Daftar Fitur Proyek 1 ("TugasKu")
1. **Tambah** tugas baru (tidak boleh kosong).
2. **Tandai selesai / aktif** lewat checkbox (teks dicoret jika selesai).
3. **Edit** judul tugas langsung di barisnya (*inline edit*) dengan tombol Simpan & Batal.
4. **Hapus** tugas tertentu.
5. **Filter** tampilan: `Semua`, `Aktif`, atau `Selesai`.
6. **Hitung sisa tugas** (jumlah tugas yang belum selesai — *derived state*).
7. **Tersimpan otomatis di `localStorage`** (tahan refresh browser).

---

### C. Rancangan Komponen (Pohon Komponen)

```text
src/App.jsx                     <-- Pemegang state utama 'todos' & 'filter' + localStorage
├── src/components/FormTodo.jsx <-- Input teks & tombol "Tambah" (state lokal 'teks')
├── src/components/FilterTodo.jsx <-- Tombol Semua / Aktif / Selesai + info sisa tugas
└── src/components/ItemTodo.jsx <-- 1 baris tugas (checkbox, mode edit lokal, tombol hapus)
```

---

### D. Rancangan State (Apa yang Disimpan & di Mana?)

| Nama State | Tipe Data | Lokasi Komponen | Alasan Penempatan |
| --- | --- | --- | --- |
| `todos` | Array of Object `{ id, judul, selesai }` | `App.jsx` | Dipakai oleh `FormTodo`, `FilterTodo`, dan `ItemTodo` (*Lifting State Up*) |
| `filter` | String (`"semua"` / `"aktif"` / `"selesai"`) | `App.jsx` | Menentukan daftar `todos` mana yang dirender di `App.jsx` |
| `teks` | String | `FormTodo.jsx` | Hanya dipakai untuk controlled input di dalam `FormTodo` |
| `sedangEdit` & `teksEdit` | Boolean & String | `ItemTodo.jsx` | Hanya dipakai oleh 1 baris tugas yang sedang diedit |
| `sisaTugas` & `todosTampil` | *(Derived State — bukan `useState`!)* | `App.jsx` | Dihitung langsung dari `todos` dan `filter` |

---

## 4. Studi Kasus Utama: Kerangka Kode Bertahap (`// TODO`)

Kerjakan secara berurutan lewat **4 Milestone**:
- **Milestone 1:** Lengkapi `FormTodo.jsx` + `handleTambah` di `App.jsx` (coba tambah & tampilkan list).
- **Milestone 2:** Lengkapi `handleToggle`, `handleHapus`, `handleEdit`, dan mode edit di `ItemTodo.jsx`.
- **Milestone 3:** Lengkapi `FilterTodo.jsx` + derived state `todosTampil` dan `sisaTugas`.
- **Milestone 4:** Lengkapi *lazy initial state* dan `useEffect` `localStorage` di `App.jsx` lalu tes refresh browser!

Salin kerangka berikut dan lengkapi semua bagian **`// TODO`** sebelum mengintip kunci jawaban di bagian paling bawah:

**1. Kerangka: `src/components/FormTodo.jsx`**
```jsx
import { useState } from "react";

function FormTodo({ onTambah }) {
  const [teks, setTeks] = useState("");

  const handleSubmit = (e) => {
    e.preventDefault();
    // TODO (Milestone 1):
    // 1. Jika teks.trim() kosong, berhenti (return)
    // 2. Panggil onTambah(teks.trim())
    // 3. Kosongkan kembali input teks menjadi ""
  };

  return (
    <form onSubmit={handleSubmit} className="flex gap-2">
      <input
        type="text"
        value={teks}
        onChange={(e) => setTeks(e.target.value)}
        placeholder="Tulis tugas baru..."
        className="flex-1 border border-gray-300 rounded-xl px-3.5 py-2.5 text-sm"
      />
      <button
        type="submit"
        className="px-4 py-2.5 bg-blue-600 text-white text-sm font-semibold rounded-xl hover:bg-blue-700"
      >
        Tambah
      </button>
    </form>
  );
}

export default FormTodo;
```

**2. Kerangka: `src/components/FilterTodo.jsx`**
```jsx
const opsiFilter = ["semua", "aktif", "selesai"];

function FilterTodo({ filterAktif, onGantiFilter, sisaTugas }) {
  return (
    <div className="flex flex-wrap items-center justify-between gap-2 text-xs">
      <span className="text-gray-500">
        Sisa tugas aktif: <strong>{sisaTugas}</strong>
      </span>
      <div className="flex gap-1.5">
        {opsiFilter.map((opsi) => (
          <button
            key={opsi}
            onClick={() => onGantiFilter(opsi)}
            className={`px-3 py-1.5 rounded-lg capitalize font-medium border ${
              filterAktif === opsi
                ? "bg-blue-600 text-white border-blue-600"
                : "bg-white text-gray-600 border-gray-200 hover:bg-gray-50"
            }`}
          >
            {opsi}
          </button>
        ))}
      </div>
    </div>
  );
}

export default FilterTodo;
```

**3. Kerangka: `src/components/ItemTodo.jsx`**
```jsx
import { useState } from "react";

function ItemTodo({ todo, onToggle, onHapus, onEdit }) {
  const [sedangEdit, setSedangEdit] = useState(false);
  const [teksEdit, setTeksEdit] = useState(todo.judul);

  const handleSimpan = (e) => {
    e.preventDefault();
    // TODO (Milestone 2):
    // 1. Jika teksEdit.trim() kosong, return
    // 2. Panggil onEdit(todo.id, teksEdit.trim())
    // 3. Ubah sedangEdit menjadi false
  };

  if (sedangEdit) {
    return (
      <form onSubmit={handleSimpan} className="p-3 bg-blue-50 border border-blue-200 rounded-xl flex gap-2">
        <input
          type="text"
          value={teksEdit}
          onChange={(e) => setTeksEdit(e.target.value)}
          className="flex-1 border rounded-lg px-2.5 py-1 text-sm bg-white"
        />
        <button type="submit" className="px-3 py-1 bg-blue-600 text-white text-xs rounded-lg">
          Simpan
        </button>
        <button
          type="button"
          onClick={() => {
            setTeksEdit(todo.judul);
            setSedangEdit(false);
          }}
          className="px-2.5 py-1 bg-gray-200 text-gray-700 text-xs rounded-lg"
        >
          Batal
        </button>
      </form>
    );
  }

  return (
    <li className="p-3 bg-white border border-gray-200 rounded-xl flex items-center justify-between gap-3">
      <label className="flex items-center gap-3 flex-1 cursor-pointer">
        <input
          type="checkbox"
          checked={todo.selesai}
          onChange={() => onToggle(todo.id)}
        />
        <span className={`text-sm ${todo.selesai ? "line-through text-gray-400" : "text-gray-800"}`}>
          {todo.judul}
        </span>
      </label>

      <div className="flex gap-2 text-xs">
        <button onClick={() => setSedangEdit(true)} className="text-blue-600 font-medium">
          Edit
        </button>
        <button onClick={() => onHapus(todo.id)} className="text-red-500 font-medium">
          Hapus
        </button>
      </div>
    </li>
  );
}

export default ItemTodo;
```

**4. Kerangka: `src/App.jsx`**
```jsx
import { useState, useEffect } from "react";
import FormTodo from "./components/FormTodo";
import FilterTodo from "./components/FilterTodo";
import ItemTodo from "./components/ItemTodo";

const KUNCI_STORAGE = "tugasku_todos";

function App() {
  // TODO (Milestone 4): Ganti [] dengan lazy initial state membaca localStorage!
  const [todos, setTodos] = useState([]);
  const [filter, setFilter] = useState("semua");

  // TODO (Milestone 4): Tambah useEffect untuk menyimpan 'todos' ke localStorage

  const handleTambah = (judul) => {
    // TODO (Milestone 1): Tambah object { id: crypto.randomUUID(), judul, selesai: false } secara immutable
  };

  const handleToggle = (id) => {
    // TODO (Milestone 2): Balik nilai 'selesai' untuk todo dengan id cocok (pakai map + spread)
  };

  const handleHapus = (id) => {
    // TODO (Milestone 2): Hapus todo dengan id cocok (pakai filter)
  };

  const handleEdit = (id, judulBaru) => {
    // TODO (Milestone 2): Ubah 'judul' untuk todo dengan id cocok (pakai map + spread)
  };

  // TODO (Milestone 3): Hitung derived state 'sisaTugas' dan 'todosTampil' berdasarkan 'filter'
  const sisaTugas = 0;
  const todosTampil = todos;

  return (
    <div className="min-h-screen bg-gray-100 p-6">
      <div className="max-w-lg mx-auto bg-white p-6 rounded-2xl border border-gray-200 shadow-sm space-y-5">
        <h1 className="text-2xl font-bold text-gray-900">✅ TugasKu</h1>
        <FormTodo onTambah={handleTambah} />
        <FilterTodo filterAktif={filter} onGantiFilter={setFilter} sisaTugas={sisaTugas} />

        {todosTampil.length === 0 ? (
          <p className="text-center text-sm text-gray-400 py-8">
            Tidak ada tugas di kategori ini.
          </p>
        ) : (
          <ul className="space-y-2">
            {todosTampil.map((todo) => (
              <ItemTodo
                key={todo.id}
                todo={todo}
                onToggle={handleToggle}
                onHapus={handleHapus}
                onEdit={handleEdit}
              />
            ))}
          </ul>
        )}
      </div>
    </div>
  );
}

export default App;
```

---

### Tebak Dulu!
Sebelum kamu mengecek kunci jawaban di bagian paling bawah:
1. Mengapa state `sedangEdit` ditaruh di dalam **`ItemTodo.jsx`**, bukan di `App.jsx`?
2. Jika kamu sedang berada di filter **"Aktif"**, lalu kamu mencentang 1 tugas agar menjadi selesai, apa yang langsung terjadi pada baris tugas itu di layar?

**Jawaban:**
1. Karena setiap baris tugas punya mode edit sendiri yang independen; menaruhnya di `ItemTodo` membuat `App.jsx` jauh lebih bersih!
2. Baris tugas itu **langsung menghilang dari tab "Aktif"** dan berpindah ke tab "Selesai", serta angka **Sisa tugas aktif** otomatis berkurang 1!

---

## 5. Kesalahan Umum Saat Membuat Todo App

1. **Mengisi `useState([])` lalu membaca `localStorage` di `useEffect` kedua:** Akibatnya di render pertama, `useEffect` penyimpan langsung menimpa data lama di `localStorage` menjadi `[]`! Selalu baca `localStorage` lewat **lazy initial state `useState(() => ...)`**.
2. **Menyimpan `todosTampil` (hasil filter) ke `useState` baru:** Sangat rawan tidak sinkron saat ada tugas ditambah atau dihapus. Cukup hitung langsung sebagai *derived state*!
3. **Lupa `try / catch` saat `JSON.parse(localStorage.getItem(...))`:** Jika suatu saat data di browser rusak, aplikasi langsung layar putih.
4. **Menaruh `type="submit"` atau lupa `type="button"` pada tombol "Batal" di mode edit:** Klik Batal malah ikut menyimpan perubahan!

---

## 6. Hubungan dengan API

Saat nanti berpindah ke REST API, struktur 4 komponen (`App`, `FormTodo`, `FilterTodo`, `ItemTodo`) **tidak berubah sama sekali**! Kamu cukup mengganti `localStorage` dengan `GET /api/todos`, `handleTambah` dengan `POST`, `handleToggle`/`handleEdit` dengan `PATCH`, dan `handleHapus` dengan `DELETE`.

---

## 7. Latihan Bertingkat (Pengembangan Mandiri)

Untuk latihan ini, kita pakai kasus baru: **Checklist Persiapan Sidang Skripsi ("SiapSidang")** (kamu bisa membangun di atas pola Todo App yang baru kamu selesaikan!):

### Level 1 (Mudah)
Tambahkan tombol **"Bersihkan yang Selesai"** yang hanya muncul jika ada minimal 1 item berstatus `selesai === true` (pakai `.some()`), dan ketika diklik menghapus semua item yang sudah selesai sekaligus.

<details>
<summary>Klik untuk melihat petunjuk Level 1</summary>

`setTodos((prev) => prev.filter((t) => !t.selesai));`

</details>

---

### Level 2 (Sedang)
Tambahkan pilihan **Prioritas** (`"Normal"` / `"Penting"`) pada form tambah checklist, simpan di properti `prioritas`, dan tampilkan badge merah kecil untuk item `"Penting"`.

<details>
<summary>Klik untuk melihat petunjuk Level 2</summary>

Tambah `<select value={prioritas} onChange={...}>` di `FormTodo` lalu kirim `onTambah(teks.trim(), prioritas)`.

</details>

---

### Level 3 (Menantang — Tanpa Kerangka Kode)
Tambahkan **Progress Bar persentase kesiapan sidang** (misalnya `67% siap`) yang lebarnya mengikuti persentase item selesai (`Math.round((jumlahSelesai / total) * 100)`), lengkap dengan tombol **"Tandai Semua Selesai"**.

<details>
<summary>Klik untuk melihat petunjuk Level 3</summary>

Hitung `persen = todos.length === 0 ? 0 : Math.round((selesai / todos.length) * 100)` dan pasang `style={{ width: `${persen}%` }}` pada `<div>` bar hijau!

</details>

---

## 8. Cek Pemahaman

1. **Apa bedanya `useState(bacaStorage())` dengan `useState(() => bacaStorage())`?**
2. **Kenapa kita memakai `crypto.randomUUID()` sebagai `id` tugas, bukan `todos.length + 1`?**
3. **Jika kamu menghapus 1 tugas saat sedang di filter `"selesai"`, apakah state `todos` asli ikut terhapus?**
4. **Mengapa `sisaTugas` tidak perlu dibuatkan `useState` tersendiri?**
5. **Jelaskan dengan kata-katamu sendiri:**
   Jelaskan alur lengkap bagaimana sebuah tugas baru yang baru saja diketik pengguna bisa tetap ada setelah browser di-refresh!

---

## 9. Ringkasan Cepat (Cheat Sheet)

1. Selalu rancang **Pohon Komponen** dan **Penempatan State** sebelum mulai menulis kode.
2. Gunakan **Lazy Initial State (`useState(() => ...)`)** + `try/catch` + `JSON.parse` untuk membaca `localStorage` sekali di awal.
3. Gunakan **`useEffect(..., [todos])`** + `JSON.stringify` untuk menyimpan perubahan otomatis ke `localStorage`.
4. Simpan state **sedekat mungkin** dengan komponen yang membutuhkannya (`sedangEdit` di `ItemTodo`, `teks` di `FormTodo`, `todos` di `App`).
5. Semua operasi CRUD array wajib **immutable**: tambah (`[...prev, baru]`), hapus (`filter`), toggle & edit (`map` + spread).
6. Hitung `sisaTugas` dan `todosTampil` sebagai **derived state** (jangan buat `useState` duplikat).
7. Selalu beri `type="button"` pada tombol non-submit (seperti tombol **Batal**) di dalam `<form>`.

---

### Materi Berikutnya
Di **Materi 17 (Proyek 2: Katalog Produk + Keranjang Global)**, kita akan menggabungkan hampir semua ilmu Minggu 2 sekaligus: **React Router** (halaman katalog + halaman detail `/produk/:id`), **Custom Hook `useDebounce`** untuk pencarian, **Zustand** untuk keranjang belanja global, dan **`localStorage`**!

---

## Jawaban Lengkap Proyek 1 (Terpisah)

> Buka bagian ini hanya setelah kamu mencoba melengkapi kerangka `// TODO` di atas ya!

### 1. `src/components/FormTodo.jsx`
```jsx
import { useState } from "react";

function FormTodo({ onTambah }) {
  const [teks, setTeks] = useState("");

  const handleSubmit = (e) => {
    e.preventDefault();
    if (!teks.trim()) return;
    onTambah(teks.trim());
    setTeks("");
  };

  return (
    <form onSubmit={handleSubmit} className="flex gap-2">
      <input
        type="text"
        value={teks}
        onChange={(e) => setTeks(e.target.value)}
        placeholder="Tulis tugas baru..."
        className="flex-1 border border-gray-300 rounded-xl px-3.5 py-2.5 text-sm"
      />
      <button
        type="submit"
        className="px-4 py-2.5 bg-blue-600 text-white text-sm font-semibold rounded-xl hover:bg-blue-700"
      >
        Tambah
      </button>
    </form>
  );
}

export default FormTodo;
```

### 2. `src/components/ItemTodo.jsx` (bagian `handleSimpan`)
```jsx
const handleSimpan = (e) => {
  e.preventDefault();
  if (!teksEdit.trim()) return;
  onEdit(todo.id, teksEdit.trim());
  setSedangEdit(false);
};
```

### 3. `src/App.jsx` (Lengkap)
```jsx
import { useState, useEffect } from "react";
import FormTodo from "./components/FormTodo";
import FilterTodo from "./components/FilterTodo";
import ItemTodo from "./components/ItemTodo";

const KUNCI_STORAGE = "tugasku_todos";

function App() {
  const [todos, setTodos] = useState(() => {
    try {
      const tersimpan = localStorage.getItem(KUNCI_STORAGE);
      return tersimpan ? JSON.parse(tersimpan) : [];
    } catch {
      return [];
    }
  });
  const [filter, setFilter] = useState("semua");

  useEffect(() => {
    localStorage.setItem(KUNCI_STORAGE, JSON.stringify(todos));
  }, [todos]);

  const handleTambah = (judul) => {
    setTodos((prev) => [
      ...prev,
      { id: crypto.randomUUID(), judul, selesai: false }
    ]);
  };

  const handleToggle = (id) => {
    setTodos((prev) =>
      prev.map((t) => (t.id === id ? { ...t, selesai: !t.selesai } : t))
    );
  };

  const handleHapus = (id) => {
    setTodos((prev) => prev.filter((t) => t.id !== id));
  };

  const handleEdit = (id, judulBaru) => {
    setTodos((prev) =>
      prev.map((t) => (t.id === id ? { ...t, judul: judulBaru } : t))
    );
  };

  // Derived state
  const sisaTugas = todos.filter((t) => !t.selesai).length;
  const todosTampil = todos.filter((t) => {
    if (filter === "aktif") return !t.selesai;
    if (filter === "selesai") return t.selesai;
    return true;
  });

  return (
    <div className="min-h-screen bg-gray-100 p-6">
      <div className="max-w-lg mx-auto bg-white p-6 rounded-2xl border border-gray-200 shadow-sm space-y-5">
        <h1 className="text-2xl font-bold text-gray-900">✅ TugasKu</h1>
        <FormTodo onTambah={handleTambah} />
        <FilterTodo filterAktif={filter} onGantiFilter={setFilter} sisaTugas={sisaTugas} />

        {todosTampil.length === 0 ? (
          <p className="text-center text-sm text-gray-400 py-8">
            Tidak ada tugas di kategori ini.
          </p>
        ) : (
          <ul className="space-y-2">
            {todosTampil.map((todo) => (
              <ItemTodo
                key={todo.id}
                todo={todo}
                onToggle={handleToggle}
                onHapus={handleHapus}
                onEdit={handleEdit}
              />
            ))}
          </ul>
        )}
      </div>
    </div>
  );
}

export default App;
```

### Kunci Jawaban Cek Pemahaman (Nomor 1–4)
1. `useState(bacaStorage())` menjalankan `bacaStorage()` di **setiap render**, sedangkan `useState(() => bacaStorage())` (*lazy initial state*) hanya menjalankannya **1 kali saat mount**.
2. Jika memakai `todos.length + 1`, saat item tengah dihapus lalu ditambah item baru, ID bisa **duplikat** (tabrakan `key`!). `crypto.randomUUID()` menjamin ID selalu unik.
3. **Ya**, karena `handleHapus` menghapus langsung dari state utama `todos`, lalu `todosTampil` otomatis ikut terhitung ulang.
4. Karena `sisaTugas` adalah *derived state* yang bisa langsung dihitung dari `todos.filter((t) => !t.selesai).length` sehingga selalu 100% sinkron.
