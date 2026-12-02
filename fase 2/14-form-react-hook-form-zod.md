# Fase 2 — Materi 14: Form — Validasi Manual, lalu React Hook Form + Zod

> **Studi Kasus Utama:** Formulir pendaftaran lomba (nama, email, nomor HP, password, konfirmasi password) — dimulai dari versi validasi manual, lalu diubah ke **React Hook Form + Zod** beserta perbandingan dan penjelasan tiap barisnya.

---

## 1. Gambaran Besar

Di Materi 6, kita sudah membuat form dengan satu state object. Masalahnya, di aplikasi nyata, setiap formulir wajib punya **validasi** yang ketat—misalnya nama minimal 3 huruf, format email benar, nomor HP berupa angka 10–13 digit, password minimal 6 karakter, dan konfirmasi password harus sama. Jika semua itu ditulis manual dengan `if / else` dan state `errors`, kodenya cepat membengkak dan melelahkan untuk dirawat.

**React Hook Form + Zod** adalah standar industri React saat ini untuk menangani formulir panjang dengan kode jauh lebih ringkas, performa lebih ringan, dan pesan error per kolom otomatis. Nanti saat terhubung ke REST API, kamu pun tenang karena data yang masuk ke fungsi `onSubmit` sudah **dijamin 100% lolos validasi** sebelum dikirim ke server!

---

## 2. Analogi Dunia Nyata

Bayangkan **meja verifikasi berkas pendaftaran lomba**:

- **Validasi Manual:** Panitia harus memegang 10 catatan aturan di kepala dan mengecek setiap kolom satu per satu dengan banyak `if / else`. Makin banyak kolom, makin pusing!
- **Zod:** Adalah **buku panduan aturan resmi** yang ditulis rapi sekali saja (*"Nama minimal 3 huruf, Email valid, Konfirmasi Password harus sama dengan Password"*).
- **React Hook Form (`useForm`):** Adalah **petugas loket pintar** yang menghubungkan setiap kotak input lewat **`register`**, menyerahkan berkas ke buku aturan Zod lewat **`zodResolver`**, langsung menandai kolom mana yang salah (`errors`), dan **hanya memanggil `onSubmit` kalau seluruh berkas sudah 100% sah**!

Kita akan terus memakai analogi meja verifikasi dan buku aturan resmi ini sepanjang materi.

---

## 3. Konsep Inti, Langkah demi Langkah

Instal 3 paket pendukungnya di proyek Vite-mu:
```bash
npm install react-hook-form zod @hookform/resolvers
```

Kenali dulu 5 istilah utama yang akan kita pakai:
- **Schema (Skema Zod):** Objek aturan validasi yang kita buat dengan `z.object({ ... })`.
- **`useForm()`:** Custom Hook dari `react-hook-form` yang menyediakan alat `register`, `handleSubmit`, `reset`, dan `formState: { errors, isSubmitting }`.
- **`register("namaKolom")`:** Fungsi yang menghasilkan atribut `name`, `onChange`, `onBlur`, dan `ref` sekaligus—itulah sebabnya kita menempelkannya ke `<input>` memakai **spread `{...register("nama")}`**!
- **`zodResolver(skema)`:** Jembatan penghubung agar React Hook Form memakai aturan dari skema Zod.
- **`.refine(...)`:** Fitur Zod untuk membuat **aturan lintas kolom** (contoh: mengecek `data.password === data.konfirmasiPassword`).

---

### Langkah A: Memahami Setiap Baris Konfigurasi Skema Zod

```js
import { z } from "zod";

const skemaLomba = z
  .object({
    nama: z
      .string()
      .trim()
      .min(3, "Nama minimal 3 karakter"),
    email: z
      .string()
      .email("Format email tidak valid"),
    nomorHp: z
      .string()
      .regex(/^[0-9]{10,13}$/, "Nomor HP harus 10–13 digit angka"),
    password: z
      .string()
      .min(6, "Password minimal 6 karakter"),
    konfirmasiPassword: z.string()
  })
  .refine((data) => data.password === data.konfirmasiPassword, {
    message: "Konfirmasi password tidak cocok!",
    path: ["konfirmasiPassword"] // Arahkan pesan error ke kolom ini!
  });
```

Penjelasan alasan tiap baris:
- `z.object({ ... })`: Mendefinisikan bahwa data formulir berbentuk object dengan 5 properti.
- `.string()`: Wajib berupa teks.
- `.trim()`: Menghapus spasi kosong di awal/akhir agar input `"   "` tidak lolos.
- `.min(3, "...")`: Minimal 3 karakter; argumen kedua adalah pesan error bahasa Indonesia yang akan tampil di layar.
- `.email("...")`: Otomatis mengecek format email (`nama@domain.com`).
- `.regex(/^[0-9]{10,13}$/, "...")`: Aturan pola (*regular expression*): hanya boleh angka `0-9` sebanyak `10` sampai `13` digit.
- `.refine((data) => ..., { message, path })`: Mengecek kesamaan `password` dan `konfirmasiPassword`. Baris **`path: ["konfirmasiPassword"]`** sangat penting agar pesan error muncul tepat di bawah kolom Konfirmasi Password!

---

### Langkah B: Memahami `useForm`, `{...register(...)}`, dan `handleSubmit(onSubmit)`

> **Bagian ini memang sering bikin bingung:** Kenapa ada `{...register("email")}` dan `onSubmit={handleSubmit(onSubmit)}`?
> 1. `register("email")` mengembalikan object `{ name: "email", ref: ..., onChange: ..., onBlur: ... }`. Dengan spread `{...register("email")}`, keempat atribut itu langsung tertempel otomatis ke `<input>` tanpa kamu harus membuat `useState` dan `onChange` manual!
> 2. `handleSubmit(onSubmit)` adalah **pembungkus** dari React Hook Form: ia otomatis menjalankan `e.preventDefault()`, mengecek seluruh skema Zod, mengisi `errors` jika ada yang salah, dan **HANYA memanggil fungsi `onSubmit(data)` milikmu jika semua kolom valid!**

> **Apa yang terjadi di balik layar?**
> 1. Pengguna mengetik di 5 input (React Hook Form memakai `ref` di balik layar sehingga **tidak me-render ulang seluruh halaman di setiap 1 huruf ketikan**!).
> 2. Pengguna klik **Daftar Lomba** -> `handleSubmit` mencegah reload, lalu menyuruh `zodResolver` memeriksa 5 kolom.
> 3. Jika ada yang salah -> `errors` terisi -> pesan merah muncul di bawah kolom yang salah (`errors.email?.message`).
> 4. Jika semua valid -> `onSubmit(data)` dipanggil dengan data bersih -> kita tampilkan sukses & panggil `reset()`!

---

## 4. Studi Kasus Utama: Formulir Pendaftaran Lomba ("LombaKode")

**Situasi:**
Kamu diminta membuat formulir pendaftaran lomba hackathon kampus **"LombaKode"** dengan 5 kolom: **Nama**, **Email**, **Nomor HP**, **Password**, dan **Konfirmasi Password**. Mari kita lihat dulu versi **validasi manual**, lalu kita bandingkan langsung dengan versi **React Hook Form + Zod**!

---

### Tahap 1: Versi Validasi Manual (Bandingkan Panjang Kodenya!)

```jsx
import { useState } from "react";

const awal = { nama: "", email: "", nomorHp: "", password: "", konfirmasiPassword: "" };

function FormLombaManual() {
  const [form, setForm] = useState(awal);
  const [errors, setErrors] = useState({});

  const handleChange = (e) => {
    const { name, value } = e.target;
    setForm((prev) => ({ ...prev, [name]: value }));
  };

  const validasi = () => {
    const errBaru = {};
    if (form.nama.trim().length < 3) errBaru.nama = "Nama minimal 3 karakter";
    if (!form.email.includes("@")) errBaru.email = "Format email tidak valid";
    if (!/^[0-9]{10,13}$/.test(form.nomorHp)) errBaru.nomorHp = "Nomor HP harus 10–13 digit angka";
    if (form.password.length < 6) errBaru.password = "Password minimal 6 karakter";
    if (form.konfirmasiPassword !== form.password) errBaru.konfirmasiPassword = "Konfirmasi password tidak cocok!";
    return errBaru;
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    const hasilError = validasi();
    setErrors(hasilError);
    if (Object.keys(hasilError).length === 0) {
      alert(`Berhasil mendaftar: ${form.nama}`);
      setForm(awal);
    }
  };

  return (
    <form onSubmit={handleSubmit} className="bg-white p-6 rounded-2xl border space-y-3">
      <h2 className="font-bold text-lg">Daftar Lomba (Manual)</h2>
      <div>
        <input name="nama" value={form.nama} onChange={handleChange} placeholder="Nama" className="w-full border rounded-lg px-3 py-2 text-sm" />
        {errors.nama && <p className="text-xs text-red-600 mt-1">{errors.nama}</p>}
      </div>
      <div>
        <input name="email" value={form.email} onChange={handleChange} placeholder="Email" className="w-full border rounded-lg px-3 py-2 text-sm" />
        {errors.email && <p className="text-xs text-red-600 mt-1">{errors.email}</p>}
      </div>
      {/* ... dan seterusnya harus mengulang value, onChange, dan errors untuk 3 kolom lainnya ... */}
      <button type="submit" className="w-full py-2.5 bg-blue-600 text-white rounded-xl font-semibold text-sm">
        Daftar
      </button>
    </form>
  );
}
```

Perhatikan betapa banyaknya pekerjaan manualnya: harus buat state `form`, state `errors`, `handleChange`, fungsi `validasi` penuh `if`, `e.preventDefault()`, dan setiap ketikan memicu re-render seluruh form.

---

### Tahap 2: Versi React Hook Form + Zod (Rapi & Siap Tempel ke Vite + Tailwind!)

**1. File: `src/components/FormLomba.jsx`**
```jsx
import { useState } from "react";
import { useForm } from "react-hook-form";
import { z } from "zod";
import { zodResolver } from "@hookform/resolvers/zod";

// 1. Buku Aturan Validasi (Zod Schema)
const skemaLomba = z
  .object({
    nama: z.string().trim().min(3, "Nama minimal 3 karakter"),
    email: z.string().email("Format email tidak valid"),
    nomorHp: z
      .string()
      .regex(/^[0-9]{10,13}$/, "Nomor HP harus 10–13 digit angka"),
    password: z.string().min(6, "Password minimal 6 karakter"),
    konfirmasiPassword: z.string()
  })
  .refine((data) => data.password === data.konfirmasiPassword, {
    message: "Konfirmasi password tidak cocok!",
    path: ["konfirmasiPassword"]
  });

function FormLomba() {
  const [pesertaSukses, setPesertaSukses] = useState(null);

  // 2. Menghubungkan React Hook Form dengan Skema Zod
  const {
    register,
    handleSubmit,
    reset,
    formState: { errors }
  } = useForm({
    resolver: zodResolver(skemaLomba)
  });

  // 3. Fungsi ini HANYA jalan jika SEMUA aturan Zod lolos 100%!
  const onSubmit = (data) => {
    setPesertaSukses(data);
    reset(); // Otomatis mengosongkan semua 5 input!
  };

  return (
    <div className="space-y-4">
      <form
        onSubmit={handleSubmit(onSubmit)}
        className="bg-white p-6 rounded-2xl border border-gray-200 shadow-sm space-y-4"
      >
        <div>
          <h1 className="text-xl font-bold text-gray-900">🏆 Daftar LombaKode</h1>
          <p className="text-xs text-gray-500">Validasi otomatis dengan React Hook Form + Zod</p>
        </div>

        {/* Nama */}
        <div>
          <label className="block text-sm font-medium text-gray-700 mb-1">Nama Lengkap</label>
          <input
            type="text"
            {...register("nama")}
            placeholder="Minimal 3 karakter"
            className="w-full border border-gray-300 rounded-lg px-3 py-2 text-sm"
          />
          {errors.nama && <p className="text-xs text-red-600 mt-1">{errors.nama.message}</p>}
        </div>

        {/* Email */}
        <div>
          <label className="block text-sm font-medium text-gray-700 mb-1">Email</label>
          <input
            type="email"
            {...register("email")}
            placeholder="nama@kampus.ac.id"
            className="w-full border border-gray-300 rounded-lg px-3 py-2 text-sm"
          />
          {errors.email && <p className="text-xs text-red-600 mt-1">{errors.email.message}</p>}
        </div>

        {/* Nomor HP */}
        <div>
          <label className="block text-sm font-medium text-gray-700 mb-1">Nomor HP</label>
          <input
            type="tel"
            {...register("nomorHp")}
            placeholder="081234567890"
            className="w-full border border-gray-300 rounded-lg px-3 py-2 text-sm"
          />
          {errors.nomorHp && <p className="text-xs text-red-600 mt-1">{errors.nomorHp.message}</p>}
        </div>

        {/* Password */}
        <div>
          <label className="block text-sm font-medium text-gray-700 mb-1">Password</label>
          <input
            type="password"
            {...register("password")}
            placeholder="Minimal 6 karakter"
            className="w-full border border-gray-300 rounded-lg px-3 py-2 text-sm"
          />
          {errors.password && <p className="text-xs text-red-600 mt-1">{errors.password.message}</p>}
        </div>

        {/* Konfirmasi Password */}
        <div>
          <label className="block text-sm font-medium text-gray-700 mb-1">Konfirmasi Password</label>
          <input
            type="password"
            {...register("konfirmasiPassword")}
            placeholder="Ulangi password"
            className="w-full border border-gray-300 rounded-lg px-3 py-2 text-sm"
          />
          {errors.konfirmasiPassword && (
            <p className="text-xs text-red-600 mt-1">{errors.konfirmasiPassword.message}</p>
          )}
        </div>

        <button
          type="submit"
          className="w-full py-2.5 bg-blue-600 text-white font-semibold rounded-xl hover:bg-blue-700"
        >
          Daftar Sekarang
        </button>
      </form>

      {pesertaSukses && (
        <div className="p-4 bg-green-50 border border-green-200 rounded-xl text-sm text-green-800">
          <p className="font-bold">✅ Pendaftaran LombaKode Berhasil!</p>
          <p>Peserta: {pesertaSukses.nama} ({pesertaSukses.email} • {pesertaSukses.nomorHp})</p>
        </div>
      )}
    </div>
  );
}

export default FormLomba;
```

**2. File: `src/App.jsx`**
```jsx
import FormLomba from "./components/FormLomba";

function App() {
  return (
    <div className="min-h-screen bg-gray-100 p-6">
      <div className="max-w-md mx-auto">
        <FormLomba />
      </div>
    </div>
  );
}

export default App;
```

### Perbandingan Manual vs React Hook Form + Zod

| Aspek | Validasi Manual | React Hook Form + Zod |
| --- | --- | --- |
| State & handler | Harus buat `form`, `errors`, `handleChange`, `e.preventDefault()` | Cukup 1 baris `useForm({ resolver: zodResolver(skema) })` |
| Aturan validasi | Tersebar di banyak `if / else` | Terpusat, rapi, mudah dibaca di 1 skema Zod |
| Fokus error otomatis | Harus atur `useRef` sendiri | **Otomatis fokus** ke kolom pertama yang error! |
| Performa re-render | Re-render tiap ketik 1 huruf | Sangat ringan (berbasis `ref`, minim re-render) |

---

### Tebak Dulu!
Sebelum menjalankan kode di atas, coba jawab 2 pertanyaan ini:
1. Kamu langsung klik **Daftar Sekarang** saat semua 5 kolom masih kosong. Selain muncul 4 pesan error merah, ke mana kursor keyboard otomatis diarahkan oleh React Hook Form?
2. Apakah fungsi `onSubmit(data)` akan berjalan jika Password `123456` dan Konfirmasi Password `123457`?

**Jawaban:**
1. Kursor **otomatis melompat fokus ke kolom `Nama Lengkap`** (kolom pertama yang error)!
2. **Tidak!** `handleSubmit` menahan `onSubmit`, dan pesan merah `"Konfirmasi password tidak cocok!"` langsung muncul tepat di bawah kolom Konfirmasi Password.

---

## 5. Kesalahan Umum yang Sering Dialami Pemula

### Kesalahan 1: Lupa Tanda Spread `{...register("nama")}`

**Kode yang salah:** `<input register="nama" />` atau `<input {register("nama")} />`
**Versi yang benar:** `<input {...register("nama")} />` (wajib memakai titik tiga `...` di dalam `{ }`).

---

### Kesalahan 2: Lupa `path: ["konfirmasiPassword"]` di `.refine()` Zod

**Bagian ini memang sering bikin bingung.** Tanpa `path: ["konfirmasiPassword"]`, error dari `.refine()` tidak menempel ke `errors.konfirmasiPassword`, sehingga pesan errornya **tidak muncul di layar** padahal form gagal disubmit!

---

### Kesalahan 3: Menulis `onSubmit={onSubmit}` Tanpa Pembungkus `handleSubmit`

**Kode yang salah:** `<form onSubmit={onSubmit}>` -> halaman me-reload dan Zod tidak pernah mengecek!
**Versi yang benar:** `<form onSubmit={handleSubmit(onSubmit)}>`.

---

### Kesalahan 4: Input Angka (`type="number"`) Divalidasi dengan `z.number()` Tanpa `z.coerce`

Di HTML, nilai dari `<input type="number" />` tetap dikirim sebagai **string** (misal `"25"`), sehingga `z.number()` akan selalu menolak dengan error *"Expected number, received string"*!
**Versi yang benar:** Gunakan **`z.coerce.number()`** agar Zod otomatis mengubah `"25"` menjadi angka `25` sebelum dicek `.min()`/`.max()`!

---

## 6. Hubungan dengan API

Di fase API nanti, `onSubmit` langsung menjadi `async`, dan `formState.isSubmitting` otomatis berubah menjadi `true` selama `await fetch(...)` berjalan (tidak perlu buat `useState` loading terpisah untuk form!):

```jsx
const { register, handleSubmit, formState: { errors, isSubmitting } } = useForm({
  resolver: zodResolver(skemaLomba)
});

const onSubmit = async (data) => {
  // Data sudah 100% valid! Tinggal kirim POST ke REST API:
  // await fetch("/api/lomba", { method: "POST", body: JSON.stringify(data) });
};

// Di tombol:
// <button disabled={isSubmitting}>{isSubmitting ? "Mengirim..." : "Daftar"}</button>
```

---

## 7. Latihan Bertingkat

Untuk latihan ini, kita pakai kasus baru: **Form Pengajuan Peminjaman Ruang Kampus ("PinjamRuang")**.

### Level 1 (Mudah — Meniru Contoh)
Buat skema Zod `skemaRuang` untuk 2 kolom:
- `namaPeminjam`: string, trim, minimal 3 karakter.
- `keperluan`: string, trim, minimal 10 karakter.
Pasang dengan `useForm` + `zodResolver` dan tampilkan pesan error merah di bawah masing-masing input.

<details>
<summary>Klik untuk melihat petunjuk Level 1</summary>

`const skemaRuang = z.object({ namaPeminjam: z.string().trim().min(3, "..."), keperluan: z.string().trim().min(10, "...") });`

</details>

---

### Level 2 (Sedang — Mengubah dan Menggabungkan)
Tambahkan 2 kolom lagi ke `skemaRuang`:
- `nim`: wajib tepat **10 digit angka** (`/^[0-9]{10}$/`).
- `jumlahPeserta`: angka antara **5 sampai 100** (ingat Kesalahan 4: pakai **`z.coerce.number()`**!).

<details>
<summary>Klik untuk melihat petunjuk Level 2</summary>

```js
jumlahPeserta: z.coerce
  .number({ invalid_type_error: "Wajib berupa angka" })
  .min(5, "Minimal 5 peserta")
  .max(100, "Maksimal 100 peserta")
```

</details>

---

### Level 3 (Menantang — Memecahkan Masalah Sendiri)
Tanpa kerangka kode, lengkapi **PinjamRuang** dengan:
- Dropdown `<select {...register("ruang")}>` (`"Aula Utama"`, `"Lab Komputer 1"`, `"Ruang Rapat"`).
- Checkbox `<input type="checkbox" {...register("setujuJagaKebersihan")} />` yang **wajib dicentang** memakai `z.literal(true, { errorMap: () => ({ message: "Wajib menyetujui aturan kebersihan" }) })` (atau `z.boolean().refine((v) => v === true, "Wajib dicentang")`).
- Saat valid dan disubmit, tampilkan kartu ringkasan pengajuan dan panggil `reset()`.

<details>
<summary>Klik untuk melihat petunjuk Level 3</summary>

Cara paling simpel untuk checkbox wajib centang di Zod:
`setujuJagaKebersihan: z.boolean().refine((v) => v === true, "Wajib menyetujui aturan kebersihan")`

</details>

---

## 8. Cek Pemahaman

1. **Apa fungsi `{...register("email")}` pada `<input>` di React Hook Form?**
2. **Kenapa kita menulis `<form onSubmit={handleSubmit(onSubmit)}>` dan bukan `<form onSubmit={onSubmit}>`?**
3. **Kenapa input `<input type="number" />` sebaiknya divalidasi dengan `z.coerce.number()` dan bukan `z.number()` saja?**
4. **Apa gunanya properti `path: ["konfirmasiPassword"]` di dalam `.refine(...)` Zod?**
5. **Jelaskan dengan kata-katamu sendiri:**
   Apa peran masing-masing antara **React Hook Form** dan **Zod**? Mengapa keduanya sering dipasangkan bersama?

---

## 9. Ringkasan Cepat (Cheat Sheet)

1. Instal 3 paket: `npm install react-hook-form zod @hookform/resolvers`.
2. **Zod** mendefinisikan aturan validasi dalam `z.object({ ... })`, termasuk validasi silang dengan `.refine(..., { message, path })`.
3. Hubungkan keduanya lewat `useForm({ resolver: zodResolver(skema) })`.
4. Pasang tiap input dengan **`{...register("namaKey")}`** (tanpa perlu `value` dan `onChange` manual!).
5. Pasang submit dengan **`onSubmit={handleSubmit(onSubmit)}`** — `onSubmit` hanya jalan jika semua aturan valid.
6. Tampilkan pesan error tiap kolom lewat **`errors.namaKey?.message`**, dan kosongkan form lewat **`reset()`**.
7. Untuk `<input type="number" />`, selalu pakai **`z.coerce.number()`** agar string angka dikonversi dulu ke number.

---

### Materi Berikutnya
Di **Materi 15** (materi teori terakhir sebelum masuk 3 Proyek Wajib!), kita akan belajar **State Global: Context API, lalu kenalan Zustand**. Kenapa urutannya begini? Kamu sekarang sudah menguasai hampir seluruh fitur React (komponen, hooks, router, form); tinggal satu tantangan besar lagi—bagaimana berbagi state seperti **tema gelap/terang** dan **data pengguna yang sedang login** ke semua halaman tanpa *prop drilling*?

---

## Kunci Jawaban & Penjelasan Latihan

### Kunci Jawaban Level 1, 2, & 3 (`src/components/FormPinjamRuang.jsx`)
```jsx
import { useState } from "react";
import { useForm } from "react-hook-form";
import { z } from "zod";
import { zodResolver } from "@hookform/resolvers/zod";

const skemaRuang = z.object({
  namaPeminjam: z.string().trim().min(3, "Nama minimal 3 karakter"),
  nim: z.string().regex(/^[0-9]{10}$/, "NIM harus tepat 10 digit angka"),
  ruang: z.string().min(1, "Pilih ruang terlebih dahulu"),
  jumlahPeserta: z.coerce
    .number()
    .min(5, "Minimal 5 peserta")
    .max(100, "Maksimal 100 peserta"),
  keperluan: z.string().trim().min(10, "Keperluan minimal 10 karakter"),
  setujuJagaKebersihan: z
    .boolean()
    .refine((v) => v === true, "Wajib menyetujui aturan kebersihan")
});

function FormPinjamRuang() {
  const [hasil, setHasil] = useState(null);

  const {
    register,
    handleSubmit,
    reset,
    formState: { errors }
  } = useForm({
    resolver: zodResolver(skemaRuang),
    defaultValues: { ruang: "Aula Utama", jumlahPeserta: 10, setujuJagaKebersihan: false }
  });

  const onSubmit = (data) => {
    setHasil(data);
    reset();
  };

  return (
    <div className="p-6 max-w-md mx-auto space-y-4">
      <form onSubmit={handleSubmit(onSubmit)} className="bg-white p-6 border rounded-2xl space-y-3">
        <h2 className="font-bold text-lg">PinjamRuang Kampus</h2>

        <div>
          <input {...register("namaPeminjam")} placeholder="Nama peminjam" className="w-full border rounded-lg px-3 py-2 text-sm" />
          {errors.namaPeminjam && <p className="text-xs text-red-600 mt-1">{errors.namaPeminjam.message}</p>}
        </div>

        <div>
          <input {...register("nim")} placeholder="NIM (10 digit angka)" className="w-full border rounded-lg px-3 py-2 text-sm" />
          {errors.nim && <p className="text-xs text-red-600 mt-1">{errors.nim.message}</p>}
        </div>

        <div>
          <select {...register("ruang")} className="w-full border rounded-lg px-3 py-2 text-sm bg-white">
            <option value="Aula Utama">Aula Utama</option>
            <option value="Lab Komputer 1">Lab Komputer 1</option>
            <option value="Ruang Rapat">Ruang Rapat</option>
          </select>
        </div>

        <div>
          <input type="number" {...register("jumlahPeserta")} placeholder="Jumlah peserta (5-100)" className="w-full border rounded-lg px-3 py-2 text-sm" />
          {errors.jumlahPeserta && <p className="text-xs text-red-600 mt-1">{errors.jumlahPeserta.message}</p>}
        </div>

        <div>
          <textarea {...register("keperluan")} rows={3} placeholder="Keperluan peminjaman (min 10 karakter)" className="w-full border rounded-lg p-3 text-sm" />
          {errors.keperluan && <p className="text-xs text-red-600 mt-1">{errors.keperluan.message}</p>}
        </div>

        <div>
          <label className="flex items-center gap-2 text-sm">
            <input type="checkbox" {...register("setujuJagaKebersihan")} />
            Saya bersedia menjaga kebersihan ruangan.
          </label>
          {errors.setujuJagaKebersihan && (
            <p className="text-xs text-red-600 mt-1">{errors.setujuJagaKebersihan.message}</p>
          )}
        </div>

        <button type="submit" className="w-full py-2.5 bg-blue-600 text-white font-semibold rounded-xl text-sm">
          Ajukan Peminjaman
        </button>
      </form>

      {hasil && (
        <div className="p-4 bg-green-50 border border-green-200 rounded-xl text-sm text-green-800">
          <p className="font-bold">✅ Pengajuan Ruang Diterima!</p>
          <p>{hasil.namaPeminjam} ({hasil.nim}) — {hasil.ruang} ({hasil.jumlahPeserta} orang)</p>
        </div>
      )}
    </div>
  );
}

export default FormPinjamRuang;
```

---

### Kunci Jawaban Cek Pemahaman (Nomor 1–4)
1. Menghubungkan `<input>` ke React Hook Form secara otomatis (menyebarkan properti `name`, `ref`, `onChange`, dan `onBlur`) tanpa perlu `useState` manual.
2. Karena `handleSubmit` dari React Hook Form bertugas menjalankan `e.preventDefault()`, memvalidasi seluruh input ke skema Zod, dan hanya memanggil `onSubmit(data)` jika semua kolom valid.
3. Karena nilai `<input type="number" />` di HTML tetap berbentuk **string**; `z.coerce.number()` otomatis mengonversinya menjadi `number` sebelum dicek `.min()`/`.max()`.
4. Untuk memberi tahu React Hook Form di bawah kolom mana pesan error lintas-kolom (`.refine()`) harus ditempelkan (`errors.konfirmasiPassword`).
