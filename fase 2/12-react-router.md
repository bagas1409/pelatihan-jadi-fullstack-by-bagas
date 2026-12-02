# Fase 2 — Materi 12: React Router (`Routes`, `Link`, `useParams`, `useNavigate`)

> **Studi Kasus Utama:** Situs perpustakaan kampus dengan halaman beranda, daftar buku, detail buku (`/buku/:id`), halaman tidak ditemukan (404), nested routes dengan `Outlet`, query string (`useSearchParams`), dan redirect setelah form peminjaman.

---

## 1. Gambaran Besar

Sampai Materi 11, seluruh aplikasi React kita masih hidup di satu halaman dan satu URL yang sama. Padahal aplikasi nyata selalu punya banyak halaman dengan alamat URL masing-masing—seperti `/` (Beranda), `/buku` (Daftar Buku), `/buku/2` (Detail Buku), hingga halaman `404` jika alamat tidak ditemukan.

**React Router** (`react-router-dom`) memungkinkan kita berpindah halaman secara instan **tanpa me-reload browser**, membaca parameter ID dari URL (`/buku/:id`), membaca filter dari query string (`?kategori=...`), serta mengarahkan pengguna (*redirect*) setelah form disubmit. Nanti di fase API, `id` dari URL inilah yang akan langsung kamu kirim ke `GET /api/buku/${id}`!

---

## 2. Analogi Dunia Nyata

Bayangkan sebuah **gedung Perpustakaan Kampus**:

- **Tag `<a href="...">` biasa** ibarat **keluar dulu dari gedung, lalu masuk lagi dari gerbang utama** setiap kali mau pindah ruang—browser me-reload seluruh halaman dan semua state di memori ikut hilang!
- **`<Link to="...">` React Router** ibarat **berjalan lewat koridor dalam gedung**—pindah halaman instan dalam sepersekian detik tanpa reload, dan state tetap utuh!
- **Nested Routes + `<Outlet />`** ibarat **bingkai gedung (Navbar di atas & Footer di bawah) yang tetap sama**, sementara isi ruangan di bagian tengah (`<Outlet />`) berganti-ganti sesuai halaman yang dikunjungi.
- **`useParams()`** membaca **nomor ruangan di alamat URL** (`/buku/2` -> `"2"`), **`useSearchParams()`** membaca **filter tambahan di URL** (`/buku?kategori=Pemrograman`), dan **`useNavigate()`** adalah **petugas pengantar** yang memindahkan pengunjung ke halaman lain lewat kode (misalnya setelah selesai mengisi form peminjaman).

Kita akan terus memakai analogi gedung perpustakaan kampus ini sepanjang materi.

---

## 3. Konsep Inti, Langkah demi Langkah

Pertama, instal library resmi React Router di proyek Vite-mu:
```bash
npm install react-router-dom
```

Kenali dulu istilah-istilah utamanya:
- **SPA (*Single Page Application*):** Aplikasi web yang sebenarnya hanya memuat 1 file HTML, lalu React mengganti-ganti komponennya sesuai URL tanpa reload halaman.
- **`<BrowserRouter>`:** Pembungkus paling luar yang mengaktifkan fitur routing di seluruh aplikasi.
- **`<Routes>` & `<Route>`:** Peta alamat yang mencocokkan `path` URL dengan komponen `element` yang harus ditampilkan. `path="*"` menangkap semua URL nyasar (**halaman 404**).
- **`<Outlet />`:** "Lubang konten" di dalam komponen `Layout` tempat halaman anak (*nested route*) akan dirender.
- **`useParams()`:** Hook untuk mengambil nilai dinamis dari URL (misal `:id` pada `/buku/:id`). **Hasilnya SELALU berupa string!**
- **`useSearchParams()`:** Hook untuk membaca dan mengubah *query string* di URL (seperti `?kategori=Pemrograman`).
- **`useNavigate()`:** Hook untuk berpindah halaman secara terprogram di dalam fungsi (misal `navigate("/sukses")` setelah submit form).

---

### Langkah A: `<BrowserRouter>`, `<Routes>`, `<Route>`, dan `<Link>` vs `<a>`

```jsx
import { BrowserRouter, Routes, Route, Link } from "react-router-dom";

function App() {
  return (
    <BrowserRouter>
      <nav className="p-4 bg-white border-b flex gap-4">
        {/* ✅ Pakai <Link>, BUKAN <a href="..."> agar tidak reload! */}
        <Link to="/" className="text-blue-600 font-medium">Beranda</Link>
        <Link to="/buku" className="text-blue-600 font-medium">Daftar Buku</Link>
      </nav>

      <Routes>
        <Route path="/" element={<p className="p-6">Ini Halaman Beranda</p>} />
        <Route path="/buku" element={<p className="p-6">Ini Daftar Buku</p>} />
        <Route path="*" element={<p className="p-6 text-red-600">404 - Halaman Tidak Ditemukan</p>} />
      </Routes>
    </BrowserRouter>
  );
}
```

> **Apa yang terjadi di balik layar?**
> 1. Pengguna klik `<Link to="/buku">Daftar Buku</Link>`.
> 2. React Router **mencegah reload browser**, lalu mengubah URL di address bar menjadi `/buku`.
> 3. `<Routes>` mencocokkan `/buku` -> React langsung mengganti konten dari Beranda menjadi Daftar Buku secara instan!

---

### Langkah B: Nested Routes dengan Layout Bersama (`<Outlet />`)

Daripada mengulang `<Navbar />` dan `<Footer />` di setiap halaman, kita buat satu komponen `Layout` yang memiliki **`<Outlet />`**:

```jsx
import { Link, Outlet } from "react-router-dom";

function Layout() {
  return (
    <div className="min-h-screen bg-gray-100 flex flex-col">
      <nav className="bg-white border-b px-6 py-4 flex gap-6">
        <Link to="/" className="font-bold text-blue-700">PustakaKampus</Link>
        <Link to="/buku" className="text-sm text-gray-600 hover:text-blue-600">Katalog Buku</Link>
      </nav>

      {/* Isi halaman anak (Beranda, DaftarBuku, DetailBuku) muncul tepat di sini! */}
      <main className="flex-1 p-6 max-w-3xl w-full mx-auto">
        <Outlet />
      </main>
    </div>
  );
}
```

---

### Langkah C: `useParams()`, `useSearchParams()`, dan `useNavigate()`

- **Membaca ID dari `/buku/:id`:**
  ```jsx
  const { id } = useParams(); // Jika URL /buku/2 -> id === "2" (string!)
  const buku = daftarBuku.find((b) => b.id === Number(id));
  ```
- **Membaca & mengubah Query String (`/buku?kategori=Pemrograman`):**
  ```jsx
  const [searchParams, setSearchParams] = useSearchParams();
  const kategori = searchParams.get("kategori") || "Semua";
  // Untuk mengubah URL jadi /buku?kategori=Desain:
  setSearchParams({ kategori: "Desain" });
  ```
- **Redirect setelah form disubmit:**
  ```jsx
  const navigate = useNavigate();
  const handleSubmit = (e) => {
    e.preventDefault();
    navigate("/sukses"); // Pindah otomatis ke halaman /sukses!
  };
  ```

---

## 4. Studi Kasus Utama: Situs Perpustakaan Kampus ("PustakaKampus")

**Situasi:**
Kamu diminta membangun situs web multi-halaman untuk **Perpustakaan Kampus ("PustakaKampus")** yang memiliki Beranda (`/`), Daftar Buku (`/buku`) dengan filter kategori di URL (`?kategori=...`), Detail Buku (`/buku/:id`) dengan formulir peminjaman yang me-redirect ke `/sukses`, serta halaman 404 jika URL tidak valid—semuanya dibungkus dalam satu `Layout` bersama memakai `<Outlet />`.

---

### Tahap 1: Versi Paling Dasar

Membuat 2 route sederhana (`/` dan `/buku`) memakai `<Link>` (seperti Langkah A).

---

### Tahap 2: Versi Lebih Rapi & Lengkap (Siap Tempel ke Vite + Tailwind!)

Buat struktur file berikut (pastikan sudah menjalankan `npm install react-router-dom`):
1. `src/data/bukuData.js`
2. `src/components/Layout.jsx`
3. `src/pages/Beranda.jsx`
4. `src/pages/DaftarBuku.jsx`
5. `src/pages/DetailBuku.jsx`
6. `src/pages/SuksesPinjam.jsx`
7. `src/pages/NotFound.jsx`
8. `src/App.jsx`

**1. File: `src/data/bukuData.js`**
```js
export const daftarBuku = [
  { id: 1, judul: "Dasar JavaScript Modern", penulis: "Raka Pratama", kategori: "Pemrograman", rak: "A-01" },
  { id: 2, judul: "React Interaktif dari Nol", penulis: "Dina Kartika", kategori: "Pemrograman", rak: "A-02" },
  { id: 3, judul: "Desain Antarmuka Praktis", penulis: "Siti Rahma", kategori: "Desain", rak: "B-04" },
  { id: 4, judul: "Manajemen Waktu Mahasiswa", penulis: "Budi Santoso", kategori: "Umum", rak: "C-01" }
];
```

**2. File: `src/components/Layout.jsx`**
```jsx
import { Link, Outlet } from "react-router-dom";

function Layout() {
  return (
    <div className="min-h-screen bg-gray-100 flex flex-col">
      <header className="bg-white border-b border-gray-200 px-6 py-4">
        <div className="max-w-3xl mx-auto flex items-center justify-between">
          <Link to="/" className="font-bold text-lg text-blue-700">
            📚 PustakaKampus
          </Link>
          <nav className="flex gap-5 text-sm font-medium text-gray-600">
            <Link to="/" className="hover:text-blue-600">Beranda</Link>
            <Link to="/buku" className="hover:text-blue-600">Daftar Buku</Link>
          </nav>
        </div>
      </header>

      <main className="flex-1 p-6 max-w-3xl w-full mx-auto">
        <Outlet />
      </main>

      <footer className="bg-white border-t py-4 text-center text-xs text-gray-400">
        © 2026 PustakaKampus — Layanan Perpustakaan Digital
      </footer>
    </div>
  );
}

export default Layout;
```

**3. File: `src/pages/Beranda.jsx`**
```jsx
import { Link } from "react-router-dom";

function Beranda() {
  return (
    <div className="bg-white p-8 rounded-2xl border border-gray-200 shadow-sm text-center space-y-4">
      <h1 className="text-2xl font-bold text-gray-900">
        Selamat Datang di PustakaKampus
      </h1>
      <p className="text-sm text-gray-600 max-w-md mx-auto">
        Cari referensi kuliah, cek lokasi rak, dan ajukan peminjaman buku secara
        online tanpa antre!
      </p>
      <Link
        to="/buku"
        className="inline-block px-5 py-2.5 bg-blue-600 text-white text-sm font-semibold rounded-xl hover:bg-blue-700"
      >
        Lihat Katalog Buku →
      </Link>
    </div>
  );
}

export default Beranda;
```

**4. File: `src/pages/DaftarBuku.jsx` (dengan `useSearchParams`)**
```jsx
import { Link, useSearchParams } from "react-router-dom";
import { daftarBuku } from "../data/bukuData";

const daftarKategori = ["Semua", "Pemrograman", "Desain", "Umum"];

function DaftarBuku() {
  const [searchParams, setSearchParams] = useSearchParams();
  const kategoriAktif = searchParams.get("kategori") || "Semua";

  const bukuTampil =
    kategoriAktif === "Semua"
      ? daftarBuku
      : daftarBuku.filter((b) => b.kategori === kategoriAktif);

  const handlePilihKategori = (kat) => {
    if (kat === "Semua") {
      setSearchParams({}); // Hapus query string -> kembali ke /buku
    } else {
      setSearchParams({ kategori: kat }); // URL menjadi /buku?kategori=...
    }
  };

  return (
    <div className="space-y-4">
      <h1 className="text-xl font-bold text-gray-900">Katalog Buku</h1>

      {/* Filter kategori yang tersimpan di URL query string! */}
      <div className="flex flex-wrap gap-2">
        {daftarKategori.map((kat) => (
          <button
            key={kat}
            onClick={() => handlePilihKategori(kat)}
            className={`px-3 py-1.5 rounded-lg text-xs font-semibold border ${
              kategoriAktif === kat
                ? "bg-blue-600 text-white border-blue-600"
                : "bg-white text-gray-700 border-gray-300"
            }`}
          >
            {kat}
          </button>
        ))}
      </div>

      <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
        {bukuTampil.map((buku) => (
          <div key={buku.id} className="bg-white p-4 rounded-xl border border-gray-200 space-y-2">
            <span className="text-xs px-2 py-0.5 bg-blue-50 text-blue-700 rounded-full font-medium">
              {buku.kategori}
            </span>
            <h2 className="font-bold text-gray-900">{buku.judul}</h2>
            <p className="text-xs text-gray-500">Penulis: {buku.penulis}</p>
            <Link
              to={`/buku/${buku.id}`}
              className="inline-block text-xs font-semibold text-blue-600 hover:underline pt-1"
            >
              Lihat Detail & Pinjam →
            </Link>
          </div>
        ))}
      </div>
    </div>
  );
}

export default DaftarBuku;
```

**5. File: `src/pages/DetailBuku.jsx` (dengan `useParams` & `useNavigate`)**
```jsx
import { useState } from "react";
import { useParams, useNavigate, Link } from "react-router-dom";
import { daftarBuku } from "../data/bukuData";

function DetailBuku() {
  const { id } = useParams(); // Selalu bertipe string!
  const navigate = useNavigate();
  const [namaPeminjam, setNamaPeminjam] = useState("");

  const buku = daftarBuku.find((b) => b.id === Number(id));

  if (!buku) {
    return (
      <div className="bg-white p-6 rounded-xl border text-center space-y-3">
        <p className="text-red-600 font-semibold">Buku dengan ID "{id}" tidak ditemukan.</p>
        <Link to="/buku" className="text-sm text-blue-600 underline">
          Kembali ke Daftar Buku
        </Link>
      </div>
    );
  }

  const handlePinjam = (e) => {
    e.preventDefault();
    if (!namaPeminjam.trim()) return;
    // Redirect otomatis ke halaman /sukses sambil mengirim pesan lewat state router!
    navigate("/sukses", {
      state: { nama: namaPeminjam.trim(), judulBuku: buku.judul }
    });
  };

  return (
    <div className="bg-white p-6 rounded-2xl border border-gray-200 shadow-sm space-y-5">
      <button
        onClick={() => navigate(-1)} // Kembali 1 langkah seperti tombol Back browser
        className="text-xs text-gray-500 hover:text-gray-800"
      >
        ← Kembali
      </button>

      <div>
        <span className="text-xs px-2.5 py-0.5 bg-blue-50 text-blue-700 rounded-full font-medium">
          {buku.kategori} • Rak {buku.rak}
        </span>
        <h1 className="text-2xl font-bold text-gray-900 mt-2">{buku.judul}</h1>
        <p className="text-sm text-gray-500">Penulis: {buku.penulis}</p>
      </div>

      <form onSubmit={handlePinjam} className="pt-4 border-t space-y-3">
        <h2 className="font-semibold text-sm text-gray-800">Ajukan Peminjaman</h2>
        <input
          type="text"
          value={namaPeminjam}
          onChange={(e) => setNamaPeminjam(e.target.value)}
          placeholder="Masukkan nama lengkapmu..."
          className="w-full border border-gray-300 rounded-lg px-3 py-2 text-sm"
        />
        <button
          type="submit"
          className="px-5 py-2.5 bg-green-600 text-white text-sm font-semibold rounded-xl hover:bg-green-700"
        >
          Konfirmasi Pinjam Buku
        </button>
      </form>
    </div>
  );
}

export default DetailBuku;
```

**6. File: `src/pages/SuksesPinjam.jsx`**
```jsx
import { Link, useLocation } from "react-router-dom";

function SuksesPinjam() {
  const location = useLocation();
  const info = location.state;

  return (
    <div className="bg-white p-8 rounded-2xl border border-green-200 text-center space-y-3">
      <p className="text-4xl">✅</p>
      <h1 className="text-xl font-bold text-green-700">Peminjaman Berhasil!</h1>
      {info && (
        <p className="text-sm text-gray-600">
          Terima kasih <strong>{info.nama}</strong>, buku{" "}
          <strong>"{info.judulBuku}"</strong> siap diambil di meja pustakawan.
        </p>
      )}
      <Link
        to="/buku"
        className="inline-block px-4 py-2 bg-blue-600 text-white text-sm rounded-lg"
      >
        Kembali ke Katalog
      </Link>
    </div>
  );
}

export default SuksesPinjam;
```

**7. File: `src/pages/NotFound.jsx`**
```jsx
import { Link } from "react-router-dom";

function NotFound() {
  return (
    <div className="bg-white p-8 rounded-2xl border text-center space-y-3">
      <h1 className="text-4xl font-bold text-gray-800">404</h1>
      <p className="text-sm text-gray-500">Halaman yang kamu cari tidak ditemukan.</p>
      <Link to="/" className="inline-block px-4 py-2 bg-blue-600 text-white text-sm rounded-lg">
        Kembali ke Beranda
      </Link>
    </div>
  );
}

export default NotFound;
```

**8. File: `src/App.jsx`**
```jsx
import { BrowserRouter, Routes, Route } from "react-router-dom";
import Layout from "./components/Layout";
import Beranda from "./pages/Beranda";
import DaftarBuku from "./pages/DaftarBuku";
import DetailBuku from "./pages/DetailBuku";
import SuksesPinjam from "./pages/SuksesPinjam";
import NotFound from "./pages/NotFound";

function App() {
  return (
    <BrowserRouter>
      <Routes>
        {/* Nested Routes: semua halaman di dalam ini otomatis memakai Layout! */}
        <Route path="/" element={<Layout />}>
          <Route index element={<Beranda />} />
          <Route path="buku" element={<DaftarBuku />} />
          <Route path="buku/:id" element={<DetailBuku />} />
          <Route path="sukses" element={<SuksesPinjam />} />
          <Route path="*" element={<NotFound />} />
        </Route>
      </Routes>
    </BrowserRouter>
  );
}

export default App;
```

---

### Tebak Dulu!
Sebelum menjalankan kode di atas, coba jawab 2 pertanyaan ini:
1. Di `DaftarBuku.jsx`, saat kamu mengklik filter `"Pemrograman"`, URL berubah menjadi `/buku?kategori=Pemrograman`. Kalau kamu menyalin URL itu lalu membukanya di tab baru, apakah filter `"Pemrograman"` langsung aktif?
2. Apa yang terjadi kalau di `DetailBuku.jsx` kita lupa menulis `Number(id)` dan langsung menulis `daftarBuku.find((b) => b.id === id)`?

**Jawaban:**
1. **Ya, langsung aktif!** Itulah kehebatan `useSearchParams`—filter tersimpan di URL sehingga bisa dibagikan (*shareable*) atau di-bookmark!
2. Buku **tidak pernah ditemukan**! Karena `useParams()` selalu mengembalikan `id` sebagai **string** (`"2"`), sedangkan di data `b.id` adalah **number** (`2`), dan `2 === "2"` bernilai `false`!

---

## 5. Kesalahan Umum yang Sering Dialami Pemula

### Kesalahan 1: Memakai `<a href="/buku">` Bukannya `<Link to="/buku">`

**Gejala di layar:** Browser berkedip memuat ulang seluruh halaman setiap kali pindah menu, dan semua state React ter-reset ke awal!
**Versi yang benar:** Selalu pakai `<Link to="/buku">` untuk navigasi internal. (Tag `<a>` hanya dipakai untuk link ke website *eksternal*, misalnya `https://google.com`.)

---

### Kesalahan 2: Lupa Bahwa `useParams()` Selalu Mengembalikan String

**Bagian ini memang sering bikin bingung.** Jika ID di datamu bertipe angka (`1, 2, 3`), selalu konversi dengan `Number(id)` saat membandingkan dengan `===`.

---

### Kesalahan 3: Lupa Menaruh `<Outlet />` di Komponen `Layout`

**Gejala di layar:** Navbar dan Footer tampil rapi, tapi bagian tengah halaman selalu kosong putih di semua URL!
**Versi yang benar:** Pastikan ada `<Outlet />` di dalam `Layout.jsx`.

---

### Kesalahan 4: Lupa Membungkus Aplikasi dengan `<BrowserRouter>`

**Gejala di console:** Crash dengan error `useRoutes() may be used only in the context of a <Router> component`.
**Versi yang benar:** Pastikan `<BrowserRouter>` membungkus `<Routes>` (atau membungkus `<App />` di `src/main.jsx`).

---

## 6. Hubungan dengan API

Di fase API nanti, `useParams()` dan `useSearchParams()` terhubung langsung dengan URL endpoint REST API:

```jsx
function DetailBukuApi() {
  const { id } = useParams(); // Misal dari /buku/42
  // Di fase berikutnya:
  // useEffect(() => { fetch(`https://api.perpus.com/buku/${id}`)... }, [id]);
  return <p>Memuat detail buku #{id} dari API...</p>;
}
```

---

## 7. Latihan Bertingkat

Untuk latihan ini, kita pakai kasus baru: **Portal Lowongan Magang Mahasiswa ("MagangYuk")**.

### Level 1 (Mudah — Meniru Contoh)
Buat 2 halaman sederhana (`Beranda` di `/` dan `DaftarLowongan` di `/lowongan`) dengan `<BrowserRouter>`, `<Routes>`, `<Route>`, dan navigasi `<Link>` di atasnya, plus halaman `404` (`path="*"`).

<details>
<summary>Klik untuk melihat petunjuk Level 1</summary>

Gunakan `<Route path="/" element={<Beranda />} />`, `<Route path="/lowongan" element={<DaftarLowongan />} />`, dan `<Route path="*" element={<NotFound />} />`.

</details>

---

### Level 2 (Sedang — Mengubah dan Menggabungkan)
Tambahkan halaman `DetailLowongan` di path `/lowongan/:id`:
- Data dummy 3 lowongan (`{ id: 1, posisi: "Frontend Intern", perusahaan: "TechID", tipe: "Remote" }`, dst.).
- Di `DaftarLowongan`, klik judul lowongan menuju `/lowongan/${item.id}`.
- Di `DetailLowongan`, baca `id` memakai `useParams()`, cari datanya dengan `Number(id)`, dan tampilkan tombol `"← Kembali"` memakai `navigate(-1)`.

<details>
<summary>Klik untuk melihat petunjuk Level 2</summary>

`const { id } = useParams();` dan `const lowongan = dataLowongan.find((l) => l.id === Number(id));`.

</details>

---

### Level 3 (Menantang — Memecahkan Masalah Sendiri)
Tanpa kerangka kode, tambahkan 3 peningkatan pada **MagangYuk**:
1. Bungkus semua halaman dengan `Layout` bersama memakai **`<Outlet />`**.
2. Di `DaftarLowongan`, tambahkan filter tipe kerja (`"Semua"`, `"Remote"`, `"Onsite"`) menggunakan **`useSearchParams`** (`/lowongan?tipe=Remote`).
3. Di `DetailLowongan`, tambahkan tombol `"Lamar Sekarang"` yang langsung me-redirect ke `/terima-kasih` memakai **`useNavigate()`**!

<details>
<summary>Klik untuk melihat petunjuk Level 3</summary>

Di `App.jsx`, jadikan `<Route path="/" element={<Layout />}>` sebagai pembungkus route `index`, `lowongan`, `lowongan/:id`, `terima-kasih`, dan `*`.

</details>

---

## 8. Cek Pemahaman

1. **Apa perbedaan mendasar antara `<a href="/buku">` dan `<Link to="/buku">` di aplikasi React?**
2. **Jika URL browser adalah `/buku/7`, apa tipe data `id` yang dikembalikan oleh `const { id } = useParams()`?**
3. **Apa fungsi tag `<Outlet />` di dalam komponen `Layout`?**
4. **Route dengan `path="*"` digunakan untuk halaman apa?**
5. **Jelaskan dengan kata-katamu sendiri:**
   Kapan kamu memakai `<Link>` dan kapan kamu memakai `useNavigate()` untuk berpindah halaman?

---

## 9. Ringkasan Cepat (Cheat Sheet)

1. Bungkus aplikasi dengan **`<BrowserRouter>`**, lalu daftarkan rute di dalam **`<Routes>`** dan **`<Route>`**.
2. Pindah halaman lewat tombol/menu selalu pakai **`<Link to="...">`** (tanpa reload browser), bukan `<a href>`.
3. **Nested Routes + `<Outlet />`** membuat Navbar & Footer dipakai bersama tanpa ditulis ulang di tiap halaman.
4. **Dynamic Route (`/buku/:id`)** dibaca dengan **`useParams()`** — ingat hasilnya **selalu `string`** (`Number(id)` jika butuh angka).
5. **Query String (`?kategori=...`)** dibaca dan diubah dengan **`useSearchParams()`**.
6. **Redirect lewat kode** (misal setelah submit form) memakai **`const navigate = useNavigate(); navigate("/sukses");`** (`navigate(-1)` untuk kembali).
7. Tangkap semua URL yang tidak dikenal dengan **`<Route path="*" element={<NotFound />} />`**.

---

### Materi Berikutnya
Di **Materi 13**, kita akan belajar **Custom Hook (`useToggle` dan `useDebounce`)**. Kenapa urutannya begini? Sekarang aplikasimu sudah punya banyak halaman, dan kamu akan sering menemukan logika Hooks yang berulang-ulang di berbagai halaman (seperti buka-tutup modal atau menunda pencarian sampai pengguna berhenti mengetik). Dengan **Custom Hook**, kamu bisa membungkus logika itu sekali lalu memakainya di halaman mana pun!

---

## Kunci Jawaban & Penjelasan Latihan

### Kunci Jawaban Level 1, 2, & 3 (Ringkas Siap Pakai di `src/App.jsx`)
```jsx
import {
  BrowserRouter,
  Routes,
  Route,
  Link,
  Outlet,
  useParams,
  useNavigate,
  useSearchParams
} from "react-router-dom";

const dataLowongan = [
  { id: 1, posisi: "Frontend Intern", perusahaan: "TechID", tipe: "Remote" },
  { id: 2, posisi: "UI/UX Intern", perusahaan: "KreasiWeb", tipe: "Onsite" },
  { id: 3, posisi: "React Developer Intern", perusahaan: "StartKampus", tipe: "Remote" }
];

function Layout() {
  return (
    <div className="min-h-screen bg-gray-100">
      <nav className="bg-white border-b px-6 py-4 flex gap-5 text-sm font-medium">
        <Link to="/" className="font-bold text-blue-700">MagangYuk</Link>
        <Link to="/lowongan">Daftar Lowongan</Link>
      </nav>
      <main className="p-6 max-w-2xl mx-auto">
        <Outlet />
      </main>
    </div>
  );
}

function Beranda() {
  return (
    <div className="bg-white p-6 rounded-xl border text-center space-y-3">
      <h1 className="text-xl font-bold">Portal MagangYuk</h1>
      <Link to="/lowongan" className="inline-block px-4 py-2 bg-blue-600 text-white rounded-lg text-sm">
        Cari Lowongan
      </Link>
    </div>
  );
}

function DaftarLowongan() {
  const [searchParams, setSearchParams] = useSearchParams();
  const tipeAktif = searchParams.get("tipe") || "Semua";

  const hasil =
    tipeAktif === "Semua"
      ? dataLowongan
      : dataLowongan.filter((l) => l.tipe === tipeAktif);

  return (
    <div className="space-y-4">
      <div className="flex gap-2">
        {["Semua", "Remote", "Onsite"].map((t) => (
          <button
            key={t}
            onClick={() => setSearchParams(t === "Semua" ? {} : { tipe: t })}
            className={`px-3 py-1 rounded text-xs font-semibold border ${
              tipeAktif === t ? "bg-blue-600 text-white" : "bg-white"
            }`}
          >
            {t}
          </button>
        ))}
      </div>
      {hasil.map((item) => (
        <div key={item.id} className="bg-white p-4 rounded-xl border flex justify-between items-center">
          <div>
            <p className="font-bold text-sm">{item.posisi}</p>
            <p className="text-xs text-gray-500">{item.perusahaan} • {item.tipe}</p>
          </div>
          <Link to={`/lowongan/${item.id}`} className="text-xs text-blue-600 font-semibold">
            Detail →
          </Link>
        </div>
      ))}
    </div>
  );
}

function DetailLowongan() {
  const { id } = useParams();
  const navigate = useNavigate();
  const lowongan = dataLowongan.find((l) => l.id === Number(id));

  if (!lowongan) return <p className="text-red-600">Lowongan tidak ditemukan.</p>;

  return (
    <div className="bg-white p-6 rounded-xl border space-y-4">
      <button onClick={() => navigate(-1)} className="text-xs text-gray-500">← Kembali</button>
      <h1 className="text-xl font-bold">{lowongan.posisi}</h1>
      <p className="text-sm text-gray-600">{lowongan.perusahaan} ({lowongan.tipe})</p>
      <button
        onClick={() => navigate("/terima-kasih")}
        className="px-4 py-2 bg-green-600 text-white rounded-lg text-sm font-semibold"
      >
        Lamar Sekarang
      </button>
    </div>
  );
}

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Layout />}>
          <Route index element={<Beranda />} />
          <Route path="lowongan" element={<DaftarLowongan />} />
          <Route path="lowongan/:id" element={<DetailLowongan />} />
          <Route path="terima-kasih" element={<p className="bg-white p-6 rounded-xl font-bold text-green-700">Lamaran terkirim! Terima kasih.</p>} />
          <Route path="*" element={<p className="text-red-600">404 - Halaman tidak ditemukan.</p>} />
        </Route>
      </Routes>
    </BrowserRouter>
  );
}

export default App;
```

---

### Kunci Jawaban Cek Pemahaman (Nomor 1–4)
1. `<a href>` memicu **reload penuh browser** sehingga semua state React hilang, sedangkan `<Link to>` berpindah halaman secara instan di sisi client tanpa reload.
2. **`string`** (`"7"`).
3. Sebagai tempat (*placeholder*) di dalam `Layout` di mana komponen halaman anak (*nested route*) akan dirender.
4. Untuk **halaman 404 (Not Found)** — menangkap semua URL yang tidak cocok dengan rute mana pun.
