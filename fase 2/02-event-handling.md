# Fase 2 — Materi 2: Event Handling (`onClick`, `onChange`, `onSubmit`, `e.preventDefault()`)

> **Studi Kasus Utama:** Formulir pendaftaran komunitas yang menampilkan pesan di console saat tombol diklik, input diketik, dan form dikirim *(belum memakai state; fokus pada cara event bekerja, objek event, dan `e.preventDefault()`)*.

---

## 1. Gambaran Besar

Di Materi 1, kamu sudah bisa membuat komponen rapi dengan `props` dan `children`. Tapi tampilan itu masih "bisu"—tombolnya bisa diklik, inputnya bisa diketik, namun tidak terjadi apa-apa karena React belum diberi tahu harus bereaksi bagaimana.

**Event handling** adalah cara React mendengarkan dan merespons setiap aksi pengguna seperti klik tombol (`onClick`), mengetik di kolom input (`onChange`), dan mengirim formulir (`onSubmit`). Kalau kamu tidak paham cara kerja event—terutama `e.preventDefault()` dan cara meneruskan fungsi handler yang benar—halamanmu akan terus-terusan me-reload sendiri saat form dikirim dan proses pengiriman data ke API nanti tidak akan pernah sempat selesai!

---

## 2. Analogi Dunia Nyata

Bayangkan sebuah **meja pendaftaran komunitas di lobi kampus**.

- **Event (Kejadian)** adalah aksi yang dilakukan pengunjung: menekan bel meja (`onClick`), mulai menulis huruf di formulir (`onChange`), atau menyerahkan formulir ke kotak pendaftaran (`onSubmit`).
- **Event Handler** adalah **tugas petugas meja** (ingat *callback* dari Fase 1!) yang **baru dijalankan ketika kejadian itu terjadi**—bukan dijalankan sebelum pengunjung datang!
- **Objek Event (`e`)** adalah **catatan detail kejadian** yang otomatis diberikan ke petugas, misalnya *"kolom mana yang sedang diketik?"* (`e.target`) dan *"apa isi tulisan terbarunya?"* (`e.target.value`).
- **`e.preventDefault()`** adalah perintah kepada browser: *"Hei browser, jangan lakukan kebiasaan lamamu me-refresh seluruh halaman saat formulir diserahkan—biar kode React kami yang mengurusnya!"*

Kita akan terus memakai analogi meja pendaftaran komunitas ini sepanjang materi.

---

## 3. Konsep Inti, Langkah demi Langkah

Sebelum menulis kode, kenali dulu 4 istilah teknis React yang akan kita pakai:

- **Event:** Sinyal yang dikirim browser ketika pengguna melakukan sesuatu (klik, ketik, submit form).
- **Event Handler:** Fungsi (biasanya diawali kata `handle...`, seperti `handleKlik`) yang dipasang pada atribut event JSX (`onClick`, `onChange`, `onSubmit`) menggunakan penulisan **camelCase** (huruf kedua kapital).
- **Objek Event (`e`):** Object informasi yang otomatis dikirim React sebagai parameter pertama ke fungsi event handler. Properti paling sering dipakai: **`e.target.value`** (isi teks input saat ini).
- **`e.preventDefault()`:** Method milik objek `e` untuk **mencegah perilaku bawaan browser**, paling wajib dipakai di `onSubmit` agar halaman tidak me-reload.

---

### Langkah A: `onClick` (Merespons Klik Tombol)

```jsx
function TombolSapa() {
  const handleKlik = () => {
    console.log("Tombol berhasil diklik!");
  };

  const handleSapaNama = (nama) => {
    console.log(`Halo ${nama}, selamat datang di komunitas!`);
  };

  return (
    <div className="p-6 space-x-3">
      {/* Tanpa argumen: cukup kirim nama fungsinya TANPA () */}
      <button
        onClick={handleKlik}
        className="px-4 py-2 bg-blue-600 text-white rounded-lg"
      >
        Klik Saya
      </button>

      {/* Butuh argumen: bungkus dengan arrow function () => ... */}
      <button
        onClick={() => handleSapaNama("Dina")}
        className="px-4 py-2 bg-green-600 text-white rounded-lg"
      >
        Sapa Dina
      </button>
    </div>
  );
}
```

Penjelasan baris per baris:
- Baris 2–4: Mendefinisikan fungsi handler `handleKlik`.
- Baris 6–8: Mendefinisikan fungsi `handleSapaNama` yang membutuhkan parameter `nama`.
- Baris 14: `onClick={handleKlik}` meneruskan fungsinya (tanpa tanda kurung `()`), persis seperti konsep callback di Fase 1.
- Baris 22: `onClick={() => handleSapaNama("Dina")}` membungkus pemanggilan di dalam arrow function agar baru dijalankan *saat* tombol diklik.

**Yang muncul di layar browser:**
Dua tombol berdampingan: biru (*Klik Saya*) dan hijau (*Sapa Dina*). Saat tombol biru diklik, di browser console muncul `"Tombol berhasil diklik!"`. Saat tombol hijau diklik, muncul `"Halo Dina, selamat datang di komunitas!"`.

> **Apa yang terjadi di balik layar?**
> 1. Pengguna mengklik tombol biru -> browser mengirim sinyal event `click`.
> 2. React menangkap sinyal itu dan mencari fungsi yang dipasang di `onClick`.
> 3. React menjalankan `handleKlik()` -> pesan tercetak di console. *(Layar belum berubah karena kita belum memakai state—itu di Materi 3!)*

---

### Langkah B: `onChange` dan `e.target.value` (Merespons Ketikan Input)

Setiap kali kamu mengetik **satu huruf saja** di dalam `<input>`, `<textarea>`, atau memilih opsi di `<select>`, event `onChange` langsung terpanggil!

```jsx
function InputNama() {
  const handleKetik = (e) => {
    console.log("Isi input sekarang:", e.target.value);
  };

  return (
    <div className="p-6">
      <input
        type="text"
        placeholder="Ketik namamu..."
        onChange={handleKetik}
        className="border border-gray-300 rounded-lg px-3 py-2 w-64"
      />
    </div>
  );
}
```

Penjelasan baris per baris:
- Baris 2: Parameter `e` adalah objek event yang otomatis dikirim React.
- Baris 3: `e.target` adalah elemen `<input>` yang sedang diketik, dan `e.target.value` adalah seluruh teks yang ada di dalamnya saat itu.
- Baris 11: Memasang `handleKetik` ke `onChange`.

**Yang muncul di layar browser:**
Satu kotak input kosong. Jika kamu mengetik kata `"Raka"` (4 huruf), di browser console langsung muncul 4 baris berurutan:
- `Isi input sekarang: R`
- `Isi input sekarang: Ra`
- `Isi input sekarang: Rak`
- `Isi input sekarang: Raka`

> **Apa yang terjadi di balik layar?**
> 1. Pengguna menekan satu tombol keyboard di dalam kotak input.
> 2. Browser memicu event `change` dan membawa objek `e` berisi teks terbaru (`e.target.value`).
> 3. React menjalankan `handleKetik(e)` -> isi teks terbaru tercetak di console.

---

### Langkah C: `onSubmit` dan `e.preventDefault()` (Mengirim Form Tanpa Reload)

> **Bagian ini memang sering bikin bingung.** Secara bawaan sejak zaman HTML lama (tahun 1990-an), setiap kali `<form>` disubmit, **browser otomatis me-reload (memuat ulang) seluruh halaman**!

Di aplikasi React modern (*Single Page Application*), reload halaman akan **menghapus semua data yang sedang aktif** dan memutus proses kirim data ke API. Itulah sebabnya baris pertama di `handleSubmit` **WAJIB** memanggil `e.preventDefault()`!

```jsx
function FormSederhana() {
  const handleSubmit = (e) => {
    e.preventDefault(); // WAJIB! Mencegah browser me-reload halaman!
    console.log("Formulir berhasil dikirim tanpa reload!");
  };

  return (
    <form onSubmit={handleSubmit} className="p-6 space-y-3">
      <input
        type="text"
        placeholder="Nama lengkap"
        className="border rounded-lg px-3 py-2 block"
      />
      <button
        type="submit"
        className="px-4 py-2 bg-indigo-600 text-white rounded-lg"
      >
        Kirim
      </button>
    </form>
  );
}
```

Penjelasan baris per baris:
- Baris 3: `e.preventDefault()` menghentikan perilaku reload bawaan browser.
- Baris 8: Event `onSubmit` dipasang di tag **`<form>`** (bukan di `<button>`!). Keuntungannya: form akan terkirim baik saat pengguna mengklik tombol **Kirim** MAUPUN saat pengguna menekan tombol **Enter** di keyboard!
- Baris 15: `type="submit"` menandai tombol ini sebagai pemicu submit form.

**Yang muncul di layar browser:**
Kotak input dan tombol ungu *Kirim*. Saat tombol *Kirim* diklik (atau kamu menekan **Enter** di dalam input), halaman **tidak berkedip/reload**, dan di console muncul `"Formulir berhasil dikirim tanpa reload!"`.

> **Apa yang terjadi di balik layar?**
> 1. Pengguna klik tombol `type="submit"` atau tekan Enter -> browser memicu event `submit` pada `<form>`.
> 2. React menjalankan `handleSubmit(e)`.
> 3. `e.preventDefault()` membatalkan reload halaman bawaan browser.
> 4. `console.log(...)` dijalankan dengan aman!

---

## 4. Studi Kasus Utama: Formulir Pendaftaran Komunitas

**Situasi:**
Kamu diminta membuat prototipe **Formulir Pendaftaran Komunitas Coding Kampus ("DevKampus")**. Sebelum memakai state di materi berikutnya, kamu ingin memastikan seluruh interaksi—mengetik nama, memilih divisi, mengklik tombol info syarat, dan mengirim formulir—sudah tertangkap dengan rapi di browser console tanpa membuat halaman me-reload.

---

### Tahap 1: Versi Paling Dasar

Hanya satu `<form>` dengan satu `<input>` dan tombol submit untuk menguji `onChange` dan `onSubmit` + `e.preventDefault()`.

---

### Tahap 2: Versi Lebih Rapi & Lengkap (Siap Tempel ke Vite + Tailwind!)

Kita buat 2 file:
1. `src/components/FormPendaftaran.jsx` — komponen formulir pendaftaran lengkap dengan `onClick`, `onChange` (input teks & dropdown `<select>`), dan `onSubmit`.
2. `src/App.jsx` — halaman utama pembungkusnya.

**1. File: `src/components/FormPendaftaran.jsx`**
```jsx
function FormPendaftaran() {
  const handleInfoKlik = () => {
    console.log("[INFO] Syarat gabung DevKampus: Mahasiswa aktif & semangat belajar!");
  };

  const handleNamaChange = (e) => {
    console.log(`[KETIK NAMA] -> "${e.target.value}"`);
  };

  const handleDivisiChange = (e) => {
    console.log(`[PILIH DIVISI] -> "${e.target.value}"`);
  };

  const handleSubmit = (e) => {
    e.preventDefault(); // Mencegah reload halaman!

    // Membaca nilai langsung dari form saat submit (cara native sebelum pakai state)
    const formData = new FormData(e.target);
    const nama = formData.get("nama");
    const divisi = formData.get("divisi");

    console.log("=== FORMULIR DIKIRIM ===");
    console.log(`Nama   : ${nama || "(kosong)"}`);
    console.log(`Divisi : ${divisi}`);
  };

  return (
    <div className="bg-white p-6 rounded-xl border border-gray-200 shadow-sm space-y-5">
      <div className="flex items-center justify-between">
        <div>
          <h2 className="text-xl font-bold text-gray-900">Daftar DevKampus</h2>
          <p className="text-sm text-gray-500">Buka Console (F12) untuk melihat log event</p>
        </div>

        {/* Penting: tombol non-submit di dalam halaman diberi type="button" */}
        <button
          type="button"
          onClick={handleInfoKlik}
          className="px-3 py-1.5 text-xs font-medium bg-gray-100 text-gray-700 rounded-lg hover:bg-gray-200"
        >
          Lihat Syarat
        </button>
      </div>

      <form onSubmit={handleSubmit} className="space-y-4">
        <div>
          <label className="block text-sm font-medium text-gray-700 mb-1">
            Nama Lengkap
          </label>
          <input
            type="text"
            name="nama"
            placeholder="Contoh: Dina Kartika"
            onChange={handleNamaChange}
            className="w-full border border-gray-300 rounded-lg px-3 py-2 text-sm"
          />
        </div>

        <div>
          <label className="block text-sm font-medium text-gray-700 mb-1">
            Pilihan Divisi
          </label>
          <select
            name="divisi"
            onChange={handleDivisiChange}
            className="w-full border border-gray-300 rounded-lg px-3 py-2 text-sm bg-white"
          >
            <option value="Frontend">Frontend (React & UI)</option>
            <option value="Backend">Backend (API & Database)</option>
            <option value="UI/UX">UI/UX Design</option>
          </select>
        </div>

        <button
          type="submit"
          className="w-full py-2.5 bg-blue-600 text-white font-semibold rounded-lg hover:bg-blue-700"
        >
          Kirim Pendaftaran
        </button>
      </form>
    </div>
  );
}

export default FormPendaftaran;
```

**2. File: `src/App.jsx`**
```jsx
import FormPendaftaran from "./components/FormPendaftaran";

function App() {
  return (
    <div className="min-h-screen bg-gray-100 flex items-center justify-center p-6">
      <div className="w-full max-w-md">
        <FormPendaftaran />
      </div>
    </div>
  );
}

export default App;
```

---

### Tebak Dulu!
Sebelum menjalankan kode di atas, coba jawab 2 pertanyaan ini:
1. Menurutmu apa yang terjadi kalau kita **menghapus baris `e.preventDefault()`** di `handleSubmit`, lalu menekan tombol **Kirim Pendaftaran**?
2. Kalau tombol `"Lihat Syarat"` ditaruh **di dalam `<form>`** dan kita lupa memberi `type="button"`, apa yang akan terjadi saat tombol `"Lihat Syarat"` diklik?

**Jawaban:**
1. Browser akan **langsung me-reload halaman**! Pesan console sempat berkedip sepersekian detik lalu langsung hilang, dan teks di kotak input ikut terhapus kembali kosong.
2. Secara default, `<button>` di dalam `<form>` dianggap **`type="submit"`** oleh browser! Jadi mengklik `"Lihat Syarat"` malah ikut memicu `onSubmit` formulir. Itulah sebabnya tombol biasa di dalam form wajib diberi `type="button"`.

**Tampilan & perilaku akhir di layar browser:**
Kotak putih rapi di tengah layar berisi judul *Daftar DevKampus*, tombol *Lihat Syarat*, kolom *Nama Lengkap*, dropdown *Pilihan Divisi*, dan tombol biru *Kirim Pendaftaran*. Setiap ketikan nama, pergantian dropdown, klik *Lihat Syarat*, dan submit form langsung mencetak log rapi di browser console tanpa reload halaman.

---

## 5. Kesalahan Umum yang Sering Dialami Pemula

### Kesalahan 1: Memanggil Fungsi dengan `()` di Dalam `onClick`!

**Bagian ini memang sering bikin bingung.** Ini kesalahan nomor 1 paling sering terjadi saat belajar event di React!

**Kode yang salah:**
```jsx
function App() {
  const handleKlik = () => {
    console.log("Tombol diklik!");
  };

  // SALAH: ada tanda () di belakang handleKlik!
  return <button onClick={handleKlik()}>Klik</button>;
}
```

**Gejala di layar / console:**
Pesan `"Tombol diklik!"` **langsung muncul sendiri saat halaman baru dibuka** (padahal tombol belum diklik!), dan ketika tombol benar-benar diklik, **tidak terjadi apa-apa**!

**Penyebab:**
`handleKlik()` langsung dieksekusi saat render, lalu hasil kembaliannya (`undefined`) dipasang ke `onClick`.

**Versi yang benar:**
```jsx
<button onClick={handleKlik}>Klik</button>
// Atau jika butuh mengirim argumen:
<button onClick={() => handleKlik("Dina")}>Klik</button>
```

---

### Kesalahan 2: Lupa `e.preventDefault()` pada `onSubmit`

**Kode yang salah:**
```jsx
const handleSubmit = () => {
  console.log("Terkirim!");
};
```

**Gejala di layar:**
Halaman berkedip/me-reload setiap kali tombol submit diklik, URL browser berubah jadi `/?nama=...`, dan log console langsung hilang.

**Versi yang benar:**
```jsx
const handleSubmit = (e) => {
  e.preventDefault();
  console.log("Terkirim!");
};
```

---

### Kesalahan 3: Menulis Nama Event dengan Huruf Kecil Semua (Gaya HTML Lama)

**Kode yang salah:**
```jsx
<button onclick={handleKlik}>Klik</button>
```

**Gejala di console:**
Peringatan React: `Invalid event handler property 'onclick'. Did you mean 'onClick'?` dan klik tidak berfungsi.

**Versi yang benar:**
Di JSX, semua nama event memakai **camelCase**: `onClick`, `onChange`, `onSubmit`.

---

### Kesalahan 4: Memasang `onClick` di Tombol Submit Alih-Alih `onSubmit` di `<form>`

Jika kamu menaruh `onClick={handleSubmit}` di `<button>` (bukan `onSubmit` di `<form>`), ketika pengguna menekan tombol **Enter** di dalam kotak input, form tetap me-reload halaman dan handler-mu tidak berjalan! Selalu pasang **`onSubmit={handleSubmit}` pada tag `<form>`**.

---

## 6. Hubungan dengan API

Nanti saat terhubung ke REST API, event handler adalah **pemicu utama** permintaan ke server. Polanya selalu seperti ini:

```jsx
function FormLogin() {
  const handleSubmit = async (e) => {
    e.preventDefault(); // 1. Tahan reload agar request API sempat berjalan!
    // 2. Di fase berikutnya, di sinilah kita memanggil API POST /login
    console.log("Siap mengirim data login ke REST API...");
  };

  return (
    <form onSubmit={handleSubmit}>
      <button type="submit">Masuk</button>
    </form>
  );
}
```

Tanpa `onSubmit` dan `e.preventDefault()`, browser akan me-reload halaman sebelum data sempat dikirim ke server API!

---

## 7. Latihan Bertingkat

Untuk latihan ini, kita pakai kasus baru: **Panel Reservasi Meja Restoran ("PesanMeja")** *(belum memakai state—cukup cetak log ke console!)*.

### Level 1 (Mudah — Meniru Contoh)
Buat komponen `TombolMeja` yang memiliki 2 tombol: `"Meja 1"` dan `"Meja 2"`. Saat masing-masing tombol diklik, cetak ke console: `"Kamu memilih Meja 1"` atau `"Kamu memilih Meja 2"` menggunakan **satu fungsi handler** `handlePilihMeja(nomorMeja)`.

<details>
<summary>Klik untuk melihat petunjuk Level 1</summary>

Gunakan inline arrow function agar bisa mengirim argumen: `onClick={() => handlePilihMeja(1)}`.

</details>

---

### Level 2 (Sedang — Mengubah dan Menggabungkan)
Buat komponen `InputTamu` berisi:
- Input teks nama pemesan (`onChange` mencetak `"Nama sedang diketik: [nilai]"`).
- Input angka jumlah orang (`type="number"`, `onChange` mencetak `"Jumlah orang: [nilai]"`).
- Tombol `"Cek Jam Buka"` (`onClick` mencetak `"Buka setiap hari pukul 10.00 - 22.00"`).

<details>
<summary>Klik untuk melihat petunjuk Level 2</summary>

Di handler `onChange`, ambil nilai terbaru dari `e.target.value`.

</details>

---

### Level 3 (Menantang — Memecahkan Masalah Sendiri)
Tanpa kerangka kode, buat komponen `FormPesanMeja` lengkap dengan:
1. `<form onSubmit={handleSubmit}>` yang **tidak me-reload halaman**.
2. Input `name="pemesan"` (teks), dropdown `name="area"` (`"Indoor"` / `"Outdoor"`), dan tombol `type="submit"` bertuliskan `"Konfirmasi Meja"`.
3. Sebuah tombol `"Reset Catatan"` dengan `type="button"` **di dalam `<form>`** yang ketika diklik hanya mencetak `"Tombol bantuan diklik"` **tanpa** ikut men-submit form!
4. Saat form disubmit, baca nilai `pemesan` dan `area` menggunakan `new FormData(e.target)` lalu cetak ringkasannya di console.

<details>
<summary>Klik untuk melihat petunjuk Level 3</summary>

Ingat: tombol non-submit di dalam `<form>` wajib punya `type="button"`, dan `handleSubmit` wajib diawali `e.preventDefault()`.

</details>

---

## 8. Cek Pemahaman

1. **Apa yang akan terjadi di console saat halaman baru dibuka (sebelum tombol diklik) pada kode `<button onClick={alert("Halo")}>Klik</button>`? Kenapa?**
2. **Kenapa kita wajib menulis `e.preventDefault()` di dalam fungsi `handleSubmit`?**
3. **Apa isi dari `e.target.value` di dalam handler `onChange` sebuah `<input type="text" />`?**
4. **Mengapa lebih baik memasang `onSubmit` di tag `<form>` daripada `onClick` di `<button type="submit">`?**
5. **Jelaskan dengan kata-katamu sendiri:**
   Apa perbedaan `onClick={handleKlik}` dengan `onClick={() => handleKlik("Dina")}`, dan kapan kamu memakai masing-masing?

---

## 9. Ringkasan Cepat (Cheat Sheet)

1. Nama event di React wajib **camelCase**: `onClick`, `onChange`, `onSubmit`.
2. **Jangan pakai `()`** saat meneruskan handler tanpa argumen: `onClick={handleKlik}` (bukan `handleKlik()`).
3. Jika handler butuh **argumen**, bungkus dengan arrow function: `onClick={() => handlePilih(id)}`.
4. Di `onChange`, baca isi input terbaru lewat **`e.target.value`**.
5. Pasang **`onSubmit`** pada tag `<form>`, bukan `onClick` di tombol submit.
6. Selalu tulis **`e.preventDefault()`** di baris pertama `handleSubmit` agar halaman tidak me-reload.
7. Tombol biasa di dalam `<form>` wajib diberi **`type="button"`** agar tidak ikut men-submit form.

---

### Materi Berikutnya
Di **Materi 3**, kita akan belajar **`useState` (counter, toggle, input teks)**. Kenapa urutannya begini? Karena sekarang komponenmu sudah bisa menangkap klik dan ketikan di console, tapi **layar browser masih diam saja**. Dengan `useState`, setiap kali event terjadi, kamu bisa mengubah data komponen dan membuat React otomatis memperbarui tampilan di layar!

---

## Kunci Jawaban & Penjelasan Latihan

### Kunci Jawaban Level 1
```jsx
function TombolMeja() {
  const handlePilihMeja = (nomorMeja) => {
    console.log(`Kamu memilih Meja ${nomorMeja}`);
  };

  return (
    <div className="p-6 space-x-3">
      <button
        onClick={() => handlePilihMeja(1)}
        className="px-4 py-2 bg-blue-600 text-white rounded-lg"
      >
        Meja 1
      </button>
      <button
        onClick={() => handlePilihMeja(2)}
        className="px-4 py-2 bg-blue-600 text-white rounded-lg"
      >
        Meja 2
      </button>
    </div>
  );
}

export default TombolMeja;
```

---

### Kunci Jawaban Level 2
```jsx
function InputTamu() {
  const handleNama = (e) => console.log(`Nama sedang diketik: ${e.target.value}`);
  const handleJumlah = (e) => console.log(`Jumlah orang: ${e.target.value}`);
  const handleJamBuka = () => console.log("Buka setiap hari pukul 10.00 - 22.00");

  return (
    <div className="p-6 space-y-3 max-w-sm">
      <input
        type="text"
        placeholder="Nama pemesan"
        onChange={handleNama}
        className="border rounded-lg px-3 py-2 w-full"
      />
      <input
        type="number"
        placeholder="Jumlah orang"
        onChange={handleJumlah}
        className="border rounded-lg px-3 py-2 w-full"
      />
      <button
        type="button"
        onClick={handleJamBuka}
        className="px-4 py-2 bg-gray-800 text-white rounded-lg text-sm"
      >
        Cek Jam Buka
      </button>
    </div>
  );
}

export default InputTamu;
```

---

### Kunci Jawaban Level 3
```jsx
function FormPesanMeja() {
  const handleSubmit = (e) => {
    e.preventDefault();
    const formData = new FormData(e.target);
    const pemesan = formData.get("pemesan");
    const area = formData.get("area");
    console.log(`Reservasi diterima: ${pemesan || "(tanpa nama)"} — Area ${area}`);
  };

  const handleBantuan = () => {
    console.log("Tombol bantuan diklik");
  };

  return (
    <form onSubmit={handleSubmit} className="p-6 max-w-sm bg-white border rounded-xl space-y-4">
      <h2 className="font-bold text-lg">PesanMeja</h2>
      <input
        type="text"
        name="pemesan"
        placeholder="Nama pemesan"
        className="border rounded-lg px-3 py-2 w-full"
      />
      <select name="area" className="border rounded-lg px-3 py-2 w-full bg-white">
        <option value="Indoor">Indoor</option>
        <option value="Outdoor">Outdoor</option>
      </select>
      <div className="flex gap-2">
        <button
          type="button"
          onClick={handleBantuan}
          className="px-3 py-2 bg-gray-100 rounded-lg text-sm"
        >
          Reset Catatan
        </button>
        <button
          type="submit"
          className="flex-1 py-2 bg-green-600 text-white font-semibold rounded-lg text-sm"
        >
          Konfirmasi Meja
        </button>
      </div>
    </form>
  );
}

export default FormPesanMeja;
```

---

### Kunci Jawaban Cek Pemahaman (Nomor 1–4)
1. Popup `alert("Halo")` akan **langsung muncul sendiri** saat halaman baru dirender, karena `alert("Halo")` langsung dieksekusi (memakai `()`) bukannya dibungkus dalam arrow function `() => alert("Halo")`.
2. Untuk mencegah perilaku bawaan browser yang otomatis me-reload halaman setiap kali `<form>` disubmit.
3. Teks terbaru yang sedang berada di dalam kotak `<input>` tersebut (berupa string).
4. Karena `onSubmit` di `<form>` bisa menangkap pengiriman baik lewat klik tombol submit **maupun** menekan tombol **Enter** di keyboard.
