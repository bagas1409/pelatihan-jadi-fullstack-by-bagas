# Fase 2 — Materi 6: Controlled Input (`value` + `onChange`)

> **Studi Kasus Utama:** Form pencarian dan form registrasi akun dengan beberapa kolom (nama, email, kategori, centang setuju, pilihan radio) menggunakan **satu state object** dan **satu handler generik** memakai atribut `name`.

---

## 1. Gambaran Besar

Di aplikasi web nyata, formulir jarang cuma berisi 1 kotak teks—biasanya ada nama, email, dropdown kategori, pilihan radio, dan kotak centang (*checkbox*). Kalau kamu membuat `useState` terpisah untuk 10 kolom, kodemu bakal panjang sekali; sebaliknya kalau kamu tidak mengontrol input dengan React state, kamu akan kesulitan menonaktifkan tombol submit saat kolom kosong atau mereset seluruh form setelah dikirim.

**Controlled input** (`value` + `onChange`) membuat React memegang kendali penuh atas setiap kolom formulir, dan dengan pola **satu state object + satu handler generik**, kamu bisa mengelola 5 atau 15 kolom sekaligus dengan sangat rapi. Pola ini adalah persiapan langsung sebelum mengirim payload JSON form ke REST API (`POST`) di fase berikutnya.

---

## 2. Analogi Dunia Nyata

Bayangkan perbedaan antara **menulis di kertas lepas** dan **mengetik di formulir tablet yang terhubung langsung ke komputer resepsionis (React State)**:

- **Uncontrolled Input (kertas lepas):** Browser sendiri yang menyimpan isi input. React tidak tahu apa yang sedang diketik sampai form disubmit.
- **Controlled Input (tablet tersambung ke komputer React):**
  - Komputer React adalah **satu-satunya sumber kebenaran (*Single Source of Truth*)**.
  - Apa pun yang tampil di kotak input **selalu mengikuti isi state React** (`value={form.nama}`).
  - Setiap ketikan (`onChange`) melapor ke React -> React memperbarui state -> kotak input menampilkan teks terbaru.
  - Karena semua kolom tercatat rapi di satu lembar **state object**, saat tombol **Reset** diklik, React cukup mengosongkan state dan semua kotak input otomatis ikut bersih seketika!

Kita akan terus memakai analogi formulir tablet terhubung ke komputer React ini sepanjang materi.

---

## 3. Konsep Inti, Langkah demi Langkah

Sebelum menulis kode, kenali dulu 3 istilah teknis yang akan kita pakai:

- **Controlled Input:** Elemen `<input>`, `<select>`, atau `<textarea>` yang nilainya **dikendalikan oleh React state** lewat `value` (atau `checked` untuk checkbox/radio) dan diperbarui lewat `onChange`.
- **Single Source of Truth:** Prinsip bahwa hanya ada **satu tempat resmi** penyimpan data form (yaitu React state), bukan tersebar di DOM browser.
- **Computed Property Name (`[name]: nilai`):** Fitur JavaScript untuk memakai **isi variabel** sebagai nama key di dalam object. Contoh: jika `const name = "email"`, maka `{ [name]: "a@b.com" }` sama dengan `{ email: "a@b.com" }`!

---

### Langkah A: Controlled Input Tunggal (Kotak Pencarian + Tombol Bersihkan)

```jsx
import { useState } from "react";

function KotakCari() {
  const [kataKunci, setKataKunci] = useState("");

  return (
    <div className="p-6 max-w-sm space-y-2">
      <div className="flex gap-2">
        <input
          type="text"
          value={kataKunci}
          onChange={(e) => setKataKunci(e.target.value)}
          placeholder="Cari akun atau acara..."
          className="flex-1 border border-gray-300 rounded-lg px-3 py-2 text-sm"
        />
        {kataKunci && (
          <button
            onClick={() => setKataKunci("")}
            className="px-3 py-2 bg-gray-200 rounded-lg text-xs font-medium"
          >
            Bersihkan
          </button>
        )}
      </div>
      <p className="text-xs text-gray-500">
        Sedang mencari: <strong>{kataKunci || "(semua)"}</strong>
      </p>
    </div>
  );
}
```

Penjelasan baris per baris:
- Baris 4: Nilai awal wajib string kosong `""` (bukan `undefined`!).
- Baris 11–12: Pasangan wajib controlled input: `value={kataKunci}` + `onChange={(e) => setKataKunci(e.target.value)}`.
- Baris 18: Karena input dikontrol state, memanggil `setKataKunci("")` langsung mengosongkan isi kotak input di layar!

**Yang muncul di layar browser:**
Kotak input pencarian. Begitu kamu mengetik `"React"`, tombol **Bersihkan** otomatis muncul di sebelah kanan dan teks di bawah menampilkan `Sedang mencari: React`. Klik **Bersihkan** -> kotak input langsung kosong lagi!

> **Apa yang terjadi di balik layar?**
> 1. Pengguna klik tombol **Bersihkan** -> `setKataKunci("")` mengubah state menjadi `""`.
> 2. React melakukan **re-render**.
> 3. `<input value={kataKunci} />` menerima `""` -> kotak input di layar otomatis kosong, dan tombol **Bersihkan** menghilang!

---

### Langkah B: Satu State Object + Satu Handler Generik (`[name]`)

> **Bagian ini memang sering bikin bingung.** Perhatikan kurung siku `[name]` di dalam `setForm` di bawah ini—kurung siku itulah rahasia agar **satu fungsi `handleChange` bisa melayani 10 input berbeda**!

Ingat **spread object** (`{ ...prev, ... }`) dari Fase 1—kita memakainya untuk memperbarui 1 properti di state object tanpa menghilangkan properti lainnya.

```jsx
const [form, setForm] = useState({
  nama: "",
  email: "",
  kategori: "Mahasiswa",
  paket: "Reguler",
  setuju: false
});

const handleChange = (e) => {
  const { name, value, type, checked } = e.target;

  setForm((prev) => ({
    ...prev,
    // Jika inputnya checkbox, ambil 'checked' (true/false); selain itu ambil 'value'
    [name]: type === "checkbox" ? checked : value
  }));
};
```

Penjelasan baris per baris:
- Baris 1–7: Semua 5 kolom form disimpan rapi dalam **satu state object** `form`.
- Baris 10: Membongkar informasi dari `e.target` (elemen input yang baru saja disentuh pengguna).
- Baris 12–16: Menyalin seluruh isi `prev` dengan `...prev`, lalu hanya menimpa properti sesuai atribut `name` milik input tersebut (`[name]`).
  - Jika pengguna mengetik di `<input name="email" />` -> `[name]` berubah menjadi `email: value`.
  - Jika pengguna mencentang `<input type="checkbox" name="setuju" />` -> `type === "checkbox"` bernilai `true`, sehingga disimpan `setuju: checked` (`true`/`false`)!

---

### Langkah C: Aturan Khusus untuk `<select>`, Radio, dan Checkbox

- **Teks & Dropdown (`<select>`):** pakai `value={form.kategori}` dan `onChange={handleChange}`.
- **Checkbox:** pakai **`checked={form.setuju}`** (BUKAN `value`!) dan `onChange={handleChange}`.
- **Radio Button:** semua radio dalam 1 grup punya **`name` yang sama** (misalnya `name="paket"`), `value` berbeda (`"Reguler"` vs `"VIP"`), dan **`checked={form.paket === "Reguler"}`**!

---

## 4. Studi Kasus Utama: Form Pencarian & Registrasi Akun ("DaftarEvent")

**Situasi:**
Kamu diminta membuat halaman **Pendaftaran Peserta Seminar Kampus ("DaftarEvent")**. Di bagian atas ada **kotak pencarian cepat** untuk mengecek daftar peserta yang sudah terdaftar, dan di bagian bawah ada **form registrasi lengkap** (nama, email, dropdown kategori, pilihan radio paket tiket, dan checkbox setuju syarat) yang memakai **1 state object + 1 handler generik**.

---

### Tahap 1: Versi Paling Dasar

Membuat 1 controlled input pencarian dulu (seperti Langkah A) untuk memastikan siklus `value` + `onChange` berjalan mulus.

---

### Tahap 2: Versi Lebih Rapi & Lengkap (Siap Tempel ke Vite + Tailwind!)

Kita buat 2 file:
1. `src/components/FormRegistrasi.jsx` — kotak pencarian cepat + form registrasi lengkap 5 tipe input + pratinjau hasil submit.
2. `src/App.jsx` — pembungkus utama.

**1. File: `src/components/FormRegistrasi.jsx`**
```jsx
import { useState } from "react";

const formAwal = {
  nama: "",
  email: "",
  kategori: "Mahasiswa",
  paket: "Reguler",
  setuju: false
};

const pesertaTerdaftar = ["Dina Kartika", "Raka Pratama", "Budi Santoso", "Siti Rahma"];

function FormRegistrasi() {
  const [cari, setCari] = useState("");
  const [form, setForm] = useState(formAwal);
  const [hasilSubmit, setHasilSubmit] = useState(null);

  // Satu handler generik untuk SEMUA 5 input!
  const handleChange = (e) => {
    const { name, value, type, checked } = e.target;
    setForm((prev) => ({
      ...prev,
      [name]: type === "checkbox" ? checked : value
    }));
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    setHasilSubmit(form);
    setForm(formAwal); // Langsung reset semua 5 input ke kondisi awal!
  };

  const pesertaCocok = pesertaTerdaftar.filter((nama) =>
    nama.toLowerCase().includes(cari.trim().toLowerCase())
  );

  const bisaKirim = form.nama.trim() !== "" && form.email.trim() !== "" && form.setuju;

  return (
    <div className="space-y-6">
      {/* BAGIAN 1: Form Pencarian Cepat */}
      <div className="bg-white p-5 rounded-2xl border border-gray-200 shadow-sm space-y-3">
        <h2 className="font-bold text-gray-900">Cek Peserta Terdaftar</h2>
        <div className="flex gap-2">
          <input
            type="text"
            value={cari}
            onChange={(e) => setCari(e.target.value)}
            placeholder="Cari nama peserta..."
            className="flex-1 border border-gray-300 rounded-lg px-3 py-2 text-sm"
          />
          {cari && (
            <button
              type="button"
              onClick={() => setCari("")}
              className="px-3 py-2 bg-gray-100 hover:bg-gray-200 rounded-lg text-xs font-medium"
            >
              Reset
            </button>
          )}
        </div>
        <div className="flex flex-wrap gap-2">
          {pesertaCocok.length > 0 ? (
            pesertaCocok.map((nama) => (
              <span key={nama} className="px-2.5 py-1 bg-blue-50 text-blue-700 text-xs rounded-full">
                {nama}
              </span>
            ))
          ) : (
            <p className="text-xs text-gray-400">Nama "{cari}" belum terdaftar.</p>
          )}
        </div>
      </div>

      {/* BAGIAN 2: Form Registrasi Lengkap (1 State Object + 1 Handler Generik) */}
      <form
        onSubmit={handleSubmit}
        className="bg-white p-6 rounded-2xl border border-gray-200 shadow-sm space-y-4"
      >
        <h2 className="text-lg font-bold text-gray-900">Registrasi DaftarEvent</h2>

        {/* 1. Input Teks: Nama */}
        <div>
          <label className="block text-sm font-medium text-gray-700 mb-1">Nama Lengkap</label>
          <input
            type="text"
            name="nama"
            value={form.nama}
            onChange={handleChange}
            placeholder="Contoh: Andi Saputra"
            className="w-full border border-gray-300 rounded-lg px-3 py-2 text-sm"
          />
        </div>

        {/* 2. Input Email */}
        <div>
          <label className="block text-sm font-medium text-gray-700 mb-1">Email</label>
          <input
            type="email"
            name="email"
            value={form.email}
            onChange={handleChange}
            placeholder="andi@kampus.ac.id"
            className="w-full border border-gray-300 rounded-lg px-3 py-2 text-sm"
          />
        </div>

        {/* 3. Dropdown Select: Kategori */}
        <div>
          <label className="block text-sm font-medium text-gray-700 mb-1">Kategori</label>
          <select
            name="kategori"
            value={form.kategori}
            onChange={handleChange}
            className="w-full border border-gray-300 rounded-lg px-3 py-2 text-sm bg-white"
          >
            <option value="Mahasiswa">Mahasiswa</option>
            <option value="Umum">Umum</option>
            <option value="Dosen">Dosen</option>
          </select>
        </div>

        {/* 4. Radio Button: Paket Tiket */}
        <div>
          <p className="text-sm font-medium text-gray-700 mb-1.5">Paket Tiket</p>
          <div className="flex gap-4 text-sm">
            <label className="flex items-center gap-2 cursor-pointer">
              <input
                type="radio"
                name="paket"
                value="Reguler"
                checked={form.paket === "Reguler"}
                onChange={handleChange}
              />
              Reguler (Gratis)
            </label>
            <label className="flex items-center gap-2 cursor-pointer">
              <input
                type="radio"
                name="paket"
                value="VIP"
                checked={form.paket === "VIP"}
                onChange={handleChange}
              />
              VIP (Sertifikat + Snack)
            </label>
          </div>
        </div>

        {/* 5. Checkbox: Setuju Syarat */}
        <label className="flex items-center gap-2 text-sm text-gray-700 cursor-pointer pt-1">
          <input
            type="checkbox"
            name="setuju"
            checked={form.setuju}
            onChange={handleChange}
          />
          Saya menyetujui syarat & ketentuan acara.
        </label>

        <button
          type="submit"
          disabled={!bisaKirim}
          className="w-full py-2.5 bg-blue-600 text-white font-semibold rounded-xl hover:bg-blue-700 disabled:bg-gray-300 disabled:cursor-not-allowed"
        >
          Daftar Sekarang
        </button>
      </form>

      {/* Ringkasan Hasil Submit */}
      {hasilSubmit && (
        <div className="p-4 bg-green-50 border border-green-200 rounded-xl text-sm text-green-800 space-y-1">
          <p className="font-bold">✅ Pendaftaran Berhasil Disimpan!</p>
          <p>Nama: {hasilSubmit.nama} ({hasilSubmit.email})</p>
          <p>Kategori: {hasilSubmit.kategori} | Paket: {hasilSubmit.paket}</p>
        </div>
      )}
    </div>
  );
}

export default FormRegistrasi;
```

**2. File: `src/App.jsx`**
```jsx
import FormRegistrasi from "./components/FormRegistrasi";

function App() {
  return (
    <div className="min-h-screen bg-gray-100 p-6">
      <div className="max-w-md mx-auto">
        <FormRegistrasi />
      </div>
    </div>
  );
}

export default App;
```

---

### Tebak Dulu!
Sebelum kamu menjalankan kode di atas, coba jawab 2 pertanyaan ini:
1. Jika kamu sudah mengisi Nama dan Email, tapi **belum mencentang** *"Saya menyetujui syarat & ketentuan"*, apakah tombol **Daftar Sekarang** bisa diklik?
2. Jika kamu menghapus `onChange={handleChange}` pada `<input name="nama" value={form.nama} />`, apa yang terjadi saat kamu mencoba mengetik di kotak Nama?

**Jawaban:**
1. **Tidak bisa diklik!** Karena `bisaKirim` mensyaratkan `form.setuju === true`, sehingga tombol otomatis dalam keadaan `disabled` (abu-abu).
2. Kotak Nama akan **terkunci mati**! Kamu mengetik apa pun di keyboard, hurufnya tidak akan muncul karena `value` tetap terkunci pada `form.nama` (`""`) yang tidak pernah berubah.

**Tampilan & perilaku akhir di layar browser:**
Di atas ada kotak pencarian peserta yang menyaring badge nama secara *live*. Di bawahnya ada form registrasi lengkap: tombol biru aktif otomatis begitu Nama, Email, dan Checkbox terisi. Setelah disubmit, muncul kotak hijau ringkasan pendaftaran dan seluruh 5 kolom form otomatis kembali bersih seperti semula!

---

## 5. Kesalahan Umum yang Sering Dialami Pemula

### Kesalahan 1: Lupa Kurung Siku `[name]` di Dalam `setForm`

**Bagian ini memang sering bikin bingung.**

**Kode yang salah:**
```jsx
const handleChange = (e) => {
  const { name, value } = e.target;
  // SALAH: tanpa [ ], ini membuat properti literal bernama "name"!
  setForm((prev) => ({ ...prev, name: value }));
};
```

**Gejala di layar:**
Kotak input `email` tidak bisa diketik, dan di dalam object `form` malah muncul key baru aneh `name: "a@b.com"`.

**Versi yang benar:**
Bungkus dengan kurung siku: `setForm((prev) => ({ ...prev, [name]: value }));`.

---

### Kesalahan 2: Memakai `value` pada Checkbox Bukannya `checked`

**Kode yang salah:**
```jsx
<input type="checkbox" name="setuju" value={form.setuju} onChange={handleChange} />
```

**Gejala di layar / state:**
Centang tidak sinkron dengan state, dan jika handler hanya membaca `e.target.value`, nilai yang masuk adalah string `"on"` (bukan boolean `true`/`false`).

**Versi yang benar:**
Di JSX gunakan **`checked={form.setuju}`**, dan di handler cek **`type === "checkbox" ? checked : value`**.

---

### Kesalahan 3: Nilai Awal State `undefined` atau `null`

**Kode yang salah:**
```jsx
const [nama, setNama] = useState(); // undefined!
<input value={nama} onChange={(e) => setNama(e.target.value)} />
```

**Gejala di console:**
Warning merah: `A component is changing an uncontrolled input to be controlled.`

**Versi yang benar:** Selalu beri nilai awal string kosong **`useState("")`** untuk input teks!

---

### Kesalahan 4: Nama Atribut `name` di `<input>` Tidak Sama dengan Key di State Object

Jika di state key-nya `namaLengkap`, tapi di `<input>` kamu menulis `name="nama"`, maka `handleChange` akan memperbarui key `nama` (bukan `namaLengkap`), sehingga kotak input terkunci tidak bisa diketik! Pastikan **`name` di JSX 100% sama persis** dengan key di state `form`.

---

## 6. Hubungan dengan API

Saat form registrasi ini siap disambungkan ke REST API nanti, semua datanya sudah terkumpul rapi dalam **satu object `form`** yang tinggal langsung dibungkus `JSON.stringify(form)`:

```jsx
const handleSubmit = async (e) => {
  e.preventDefault();
  // Di fase berikutnya, object 'form' ini langsung dikirim sebagai body POST!
  const payload = JSON.stringify(form);
  console.log("Siap kirim ke POST /api/registrasi:", payload);
};
```

---

## 7. Latihan Bertingkat

Untuk latihan ini, kita pakai kasus baru: **Form Pengaduan Fasilitas Kampus ("LaporKampus")**.

### Level 1 (Mudah — Meniru Contoh)
Buat komponen `InputLaporan` dengan 1 state `judul` (`useState("")`), sebuah `<input type="text" />` terkontrol, penghitung karakter (`0 / 50 karakter`), dan tombol `"Kosongkan"` yang mereset input menjadi `""`.

<details>
<summary>Klik untuk melihat petunjuk Level 1</summary>

Tampilkan `{judul.length} / 50 karakter` di bawah input, dan tambahkan atribut `maxLength={50}` pada `<input>` jika mau membatasi ketikan.

</details>

---

### Level 2 (Sedang — Mengubah dan Menggabungkan)
Buat komponen `FormLapor` menggunakan **1 state object** `{ judul: "", gedung: "Gedung A", anonim: false }` dan **1 handler generik `handleChange`**:
- Input teks `name="judul"`
- Dropdown `name="gedung"` (`"Gedung A"`, `"Gedung B"`, `"Perpustakaan"`)
- Checkbox `name="anonim"` (*"Kirim laporan sebagai anonim"*)
- Tampilkan pratinjau langsung di bawah form: `"Laporan: [judul] di [gedung] (Anonim: Ya/Tidak)"`.

<details>
<summary>Klik untuk melihat petunjuk Level 2</summary>

Ingat: untuk checkbox pakai `checked={form.anonim}`, dan di `handleChange` pakai `[name]: type === "checkbox" ? checked : value`.

</details>

---

### Level 3 (Menantang — Memecahkan Masalah Sendiri)
Tanpa kerangka kode, kembangkan `FormLapor` dari Level 2 dengan menambahkan:
1. **Radio button** `name="prioritas"` dengan pilihan `"Biasa"` (default) dan `"Darurat"`.
2. **Textarea** `name="deskripsi"` untuk menjelaskan detail kerusakan.
3. Saat form disubmit (`onSubmit` + `e.preventDefault()`): simpan laporan ke state `laporanTerkirim`, reset form ke kondisi awal, dan tampilkan banner konfirmasi berwarna merah jika prioritasnya `"Darurat"` atau biru jika `"Biasa"`!

<details>
<summary>Klik untuk melihat petunjuk Level 3</summary>

`<textarea>` cara pakainya persis sama dengan `<input type="text">`: cukup pasang `name="deskripsi"`, `value={form.deskripsi}`, dan `onChange={handleChange}`!

</details>

---

## 8. Cek Pemahaman

1. **Apa yang terjadi jika kamu menulis `<input type="text" value={nama} />` tanpa memasang `onChange`?**
2. **Kenapa di `handleChange` kita harus menulis `[name]: value` (memakai kurung siku), bukan `name: value`?**
3. **Apa perbedaan atribut yang dipakai untuk mengontrol `<input type="text" />` vs `<input type="checkbox" />`?**
4. **Mengapa nilai awal state untuk input teks harus `useState("")` dan bukan `useState()` (`undefined`)?**
5. **Jelaskan dengan kata-katamu sendiri:**
   Apa keuntungan memakai **satu state object + satu handler generik** dibandingkan membuat `useState` dan fungsi `handleChange` terpisah untuk tiap kolom form?

---

## 9. Ringkasan Cepat (Cheat Sheet)

1. **Controlled input** selalu berpasangan: **`value`** (atau **`checked`**) + **`onChange`**.
2. Nilai awal state input teks wajib **`""`** (jangan `undefined` atau `null`).
3. Untuk banyak input, simpan semuanya dalam **satu state object** dan pakai **satu handler generik** dengan **`[name]`**.
4. Pastikan atribut **`name="..."`** di setiap input **sama persis** dengan nama key di state object.
5. **Checkbox** memakai `checked={form.setuju}` dan membaca `e.target.checked` (boolean).
6. **Radio button** dalam 1 grup memakai `name` sama, `value` berbeda, dan `checked={form.pilihan === "opsiA"}`.
7. Untuk mereset seluruh form setelah submit, cukup panggil **`setForm(formAwal)`**!

---

### Materi Berikutnya
Di **Materi 7**, kita akan belajar **State berupa Array dan Object (Tambah, Hapus, Edit Tanpa Mutasi)**. Kenapa urutannya begini? Karena sekarang kamu sudah jago mengambil data dari formulir lewat controlled input; langkah berikutnya adalah **menyimpan hasil input tersebut ke dalam state array** (menambah item, menghapus, mencentang selesai, dan mengubah jumlah) secara immutable agar React selalu memperbarui layar!

---

## Kunci Jawaban & Penjelasan Latihan

### Kunci Jawaban Level 1
```jsx
import { useState } from "react";

function InputLaporan() {
  const [judul, setJudul] = useState("");

  return (
    <div className="p-6 max-w-sm bg-white border rounded-xl space-y-2">
      <input
        type="text"
        maxLength={50}
        value={judul}
        onChange={(e) => setJudul(e.target.value)}
        placeholder="Tulis judul laporan..."
        className="w-full border rounded-lg px-3 py-2 text-sm"
      />
      <div className="flex justify-between items-center text-xs text-gray-500">
        <span>{judul.length} / 50 karakter</span>
        <button
          type="button"
          onClick={() => setJudul("")}
          className="text-blue-600 hover:underline"
        >
          Kosongkan
        </button>
      </div>
    </div>
  );
}

export default InputLaporan;
```

---

### Kunci Jawaban Level 2 & 3
```jsx
import { useState } from "react";

const formAwal = {
  judul: "",
  gedung: "Gedung A",
  prioritas: "Biasa",
  deskripsi: "",
  anonim: false
};

function FormLapor() {
  const [form, setForm] = useState(formAwal);
  const [laporanTerkirim, setLaporanTerkirim] = useState(null);

  const handleChange = (e) => {
    const { name, value, type, checked } = e.target;
    setForm((prev) => ({
      ...prev,
      [name]: type === "checkbox" ? checked : value
    }));
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    if (!form.judul.trim()) return;
    setLaporanTerkirim(form);
    setForm(formAwal);
  };

  return (
    <div className="p-6 max-w-md mx-auto space-y-4">
      <form onSubmit={handleSubmit} className="bg-white p-5 border rounded-xl space-y-3">
        <h2 className="font-bold text-lg">LaporKampus</h2>

        <input
          type="text"
          name="judul"
          value={form.judul}
          onChange={handleChange}
          placeholder="Judul kerusakan (misal: AC Mati)"
          className="w-full border rounded-lg px-3 py-2 text-sm"
        />

        <select
          name="gedung"
          value={form.gedung}
          onChange={handleChange}
          className="w-full border rounded-lg px-3 py-2 text-sm bg-white"
        >
          <option value="Gedung A">Gedung A</option>
          <option value="Gedung B">Gedung B</option>
          <option value="Perpustakaan">Perpustakaan</option>
        </select>

        <div className="flex gap-4 text-sm">
          <label className="flex items-center gap-1.5">
            <input
              type="radio"
              name="prioritas"
              value="Biasa"
              checked={form.prioritas === "Biasa"}
              onChange={handleChange}
            />
            Biasa
          </label>
          <label className="flex items-center gap-1.5">
            <input
              type="radio"
              name="prioritas"
              value="Darurat"
              checked={form.prioritas === "Darurat"}
              onChange={handleChange}
            />
            Darurat
          </label>
        </div>

        <textarea
          name="deskripsi"
          rows={3}
          value={form.deskripsi}
          onChange={handleChange}
          placeholder="Detail lokasi & kerusakan..."
          className="w-full border rounded-lg px-3 py-2 text-sm"
        />

        <label className="flex items-center gap-2 text-sm">
          <input
            type="checkbox"
            name="anonim"
            checked={form.anonim}
            onChange={handleChange}
          />
          Kirim laporan sebagai anonim
        </label>

        <button
          type="submit"
          className="w-full py-2 bg-blue-600 text-white font-semibold rounded-lg text-sm"
        >
          Kirim Laporan
        </button>
      </form>

      {laporanTerkirim && (
        <div
          className={`p-4 border rounded-xl text-sm ${
            laporanTerkirim.prioritas === "Darurat"
              ? "bg-red-50 border-red-200 text-red-800"
              : "bg-blue-50 border-blue-200 text-blue-800"
          }`}
        >
          <p className="font-bold">
            Laporan ({laporanTerkirim.prioritas}) Terkirim!
          </p>
          <p>
            {laporanTerkirim.judul} — {laporanTerkirim.gedung} (Anonim:{" "}
            {laporanTerkirim.anonim ? "Ya" : "Tidak"})
          </p>
        </div>
      )}
    </div>
  );
}

export default FormLapor;
```

---

### Kunci Jawaban Cek Pemahaman (Nomor 1–4)
1. Kotak input akan **terkunci (read-only)**—tidak bisa diketik karena `value` terus mengacu ke state `nama` yang tidak pernah berubah.
2. Kurung siku `[name]` mengambil **isi variabel `name`** (seperti `"email"` atau `"kategori"`) sebagai key object. Tanpa `[ ]`, ia hanya membuat key literal bernama `"name"`.
3. `<input type="text" />` memakai **`value`** (string), sedangkan `<input type="checkbox" />` memakai **`checked`** (boolean `true`/`false`).
4. Karena jika awalnya `undefined`, React menganggapnya *uncontrolled*, lalu saat pengguna mengetik nilainya berubah jadi string (*controlled*) sehingga memicu peringatan React.
