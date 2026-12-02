# Fase 2 — Materi 1: Component, `props`, dan `children`

> **Studi Kasus Utama:** Kartu profil mahasiswa di aplikasi kampus (komponen yang dipakai berulang dengan data berbeda, termasuk komponen pembungkus `Card` memakai `children`).

---

## 1. Gambaran Besar

Saat membuat tampilan web statis sebelumnya, kamu mungkin sering menyalin-tempel (*copy-paste*) blok kode Tailwind yang sama berkali-kali untuk membuat 3 atau 5 kartu profil yang mirip. Masalahnya, kalau nanti ada perubahan desain kecil—misalnya warna border atau ukuran huruf—kamu harus mengedit satu per satu di banyak tempat.

**Component, `props`, dan `children`** menyelesaikan masalah ini dengan membuat potongan tampilan bisa dipakai ulang (*reusable*) sambil tetap menerima data dan isi yang berbeda-beda. Kalau kamu tidak paham tiga fondasi ini, kamu akan kesulitan memecah halaman aplikasi menjadi rapi dan tidak akan bisa mengalirkan data hasil *fetch* API ke kartu-kartu tampilan di React nanti.

---

## 2. Analogi Dunia Nyata

Bayangkan ruang percetakan **Kartu Tanda Mahasiswa (KTM)** dan **bingkai foto** di kampusmu.

- **Component (Komponen)** adalah **cetakan desain KTM**. Kamu cukup merancang satu cetakan saja, lalu bisa mencetak ratusan kartu tanpa mendesain ulang dari nol.
- **`props` (*Properties*)** adalah **lembar formulir data** yang dimasukkan ke cetakan (Nama, NIM, Jurusan, Angkatan). Cetakan yang sama menghasilkan kartu berbeda-beda tergantung formulir data yang masuk. Dan ingat: **mesin cetak tidak boleh mengubah formulir asli**—ia hanya membacanya (*read-only*).
- **`children`** adalah **bingkai kartu (`Card`)** yang bagian tengahnya sengaja dibiarkan kosong. Kamu bebas memasukkan apa saja ke dalam bingkai itu—bisa teks pengumuman, bisa foto KTM, bisa tombol—tanpa perlu membuat 10 jenis bingkai berbeda.

Kita akan terus memakai analogi cetakan KTM dan bingkai kartu ini sepanjang materi.

---

## 3. Konsep Inti, Langkah demi Langkah

Sebelum menulis kode, mari kenali dulu 6 istilah teknis React yang akan kita pakai:

- **Component (Komponen):** Sebuah fungsi JavaScript yang mengembalikan tampilan UI (JSX).
- **JSX:** Cara menulis sintaks mirip HTML di dalam file JavaScript (`.jsx`).
- **Render:** Proses React menjalankan fungsi komponenmu lalu menerjemahkannya menjadi tampilan nyata di layar browser.
- **Parent & Child Component:** Komponen yang memanggil komponen lain disebut **Parent** (induk, misalnya `App`), sedangkan komponen yang dipanggil di dalamnya disebut **Child** (anak, misalnya `KartuMahasiswa`).
- **`props`:** Paket data (berbentuk object) yang dikirim dari Parent ke Child lewat atribut, seperti `<KartuMahasiswa nama="Dina" />`.
- **`children`:** Prop spesial bawaan React yang otomatis berisi **apa pun yang ditaruh di antara tag buka dan tag tutup** komponen: `<Card> ...ini children... </Card>`.

---

### Langkah A: Aturan Penamaan Komponen & Cara Memecah Halaman

Di React, ada **satu aturan wajib** untuk nama komponen:
- **Wajib diawali huruf besar (*PascalCase*):** contoh `KartuMahasiswa`, `Card`, `Navbar`.
- Mengapa? Karena React membedakan tag HTML bawaan (`<div>`, `<p>`, `<button>` — huruf kecil) dengan komponen buatanmu (`<KartuMahasiswa />` — huruf besar).

**Cara memecah halaman menjadi komponen kecil:**
Lihat tampilan halamanmu, lalu cari bagian yang:
1. **Muncul berulang kali** dengan struktur sama (contoh: kartu profil mahasiswa).
2. **Punya bentuk wadah/bingkai yang sering dipakai** (contoh: kotak putih dengan bayangan bernama `Card`).
3. **Punya satu tugas jelas** (contoh: `Header`, `Footer`, `BadgeStatus`).

---

### Langkah B: Membuat Komponen & Mengirim `props`

Ingat **object destructuring** dari Fase 1 (`const { nama, nim } = obj`)—kita langsung memakainya di parameter komponen agar tidak perlu menulis `props.nama` berulang-ulang.

**File: `src/components/KartuMahasiswa.jsx`**
```jsx
function KartuMahasiswa({ nama, nim, jurusan, angkatan = 2022 }) {
  return (
    <div className="p-4 border rounded-lg bg-white shadow-sm">
      <h3 className="text-lg font-bold text-gray-800">{nama}</h3>
      <p className="text-sm text-gray-500">NIM: {nim}</p>
      <p className="text-sm text-blue-600 mt-1">
        {jurusan} — Angkatan {angkatan}
      </p>
    </div>
  );
}

export default KartuMahasiswa;
```

**File: `src/App.jsx`**
```jsx
import KartuMahasiswa from "./components/KartuMahasiswa";

function App() {
  return (
    <div className="p-6 space-y-4 bg-gray-100 min-h-screen">
      <KartuMahasiswa
        nama="Dina Kartika"
        nim="2105101001"
        jurusan="Teknik Informatika"
        angkatan={2021}
      />
      <KartuMahasiswa
        nama="Raka Pratama"
        nim="2205101042"
        jurusan="Sistem Informasi"
      />
    </div>
  );
}

export default App;
```

Penjelasan baris per baris:
- `KartuMahasiswa.jsx` Baris 1: Menerima `props` lalu langsung membongkarnya (`{ nama, nim, jurusan, angkatan = 2022 }`). Jika `angkatan` tidak dikirim, nilai default `2022` otomatis dipakai.
- `KartuMahasiswa.jsx` Baris 4–8: Tanda kurung kurawal `{nama}` di dalam JSX artinya *"tampilkan isi variabel JavaScript ini ke layar"*.
- `App.jsx` Baris 6–11: Memanggil komponen pertama. Perhatikan: teks memakai kutip (`nama="Dina Kartika"`), sedangkan angka memakai kurung kurawal (`angkatan={2021}`).
- `App.jsx` Baris 12–16: Memanggil cetakan yang sama untuk mahasiswa kedua tanpa mengirim `angkatan`, sehingga ia otomatis memakai nilai default `2022`.

**Yang muncul di layar browser:**
Dua kotak putih rapi tersusun ke bawah. Kartu pertama menampilkan **Dina Kartika**, `NIM: 2105101001`, dan `Teknik Informatika — Angkatan 2021`. Kartu kedua menampilkan **Raka Pratama**, `NIM: 2205101042`, dan `Sistem Informasi — Angkatan 2022`.

> **Apa yang terjadi di balik layar?**
> 1. Browser membuka aplikasi -> React menjalankan fungsi `App()` (**render** pertama).
> 2. Di dalam `App`, React menemukan dua `<KartuMahasiswa />`.
> 3. React membungkus atribut kartu pertama menjadi object `{ nama: "Dina Kartika", nim: "2105101001", ... }`, lalu memanggil fungsi `KartuMahasiswa(props)`.
> 4. Hasil JSX dari kedua kartu digabungkan, diubah menjadi elemen HTML nyata, lalu ditampilkan ke layar!

---

### Langkah C: Komponen Pembungkus Menggunakan `children`

Bagaimana kalau kamu ingin membuat komponen kotak pembungkus (`Card`) yang bisa diisi **apa saja** di dalamnya? Di sinilah **`children`** bersinar!

**File: `src/components/Card.jsx`**
```jsx
function Card({ judul, children }) {
  return (
    <div className="p-5 bg-white border border-gray-200 rounded-xl shadow-sm">
      {judul && (
        <h2 className="text-sm font-semibold uppercase tracking-wide text-gray-500 mb-3">
          {judul}
        </h2>
      )}
      <div>{children}</div>
    </div>
  );
}

export default Card;
```

Cara memakainya di `App.jsx`:
```jsx
import Card from "./components/Card";

function App() {
  return (
    <div className="p-6 space-y-4 bg-gray-100">
      <Card judul="Pengumuman Kampus">
        <p className="text-gray-700">Batas pengisian KRS hari Jumat pukul 17.00.</p>
      </Card>

      <Card judul="Aksi Cepat">
        <button className="px-4 py-2 bg-blue-600 text-white rounded-lg">
          Unduh Jadwal Kuliah
        </button>
      </Card>
    </div>
  );
}

export default App;
```

Penjelasan baris per baris:
- `Card.jsx` Baris 1: Menerima `judul` (opsional) dan prop spesial `children`.
- `Card.jsx` Baris 9: `{children}` adalah "lubang bingkai" tempat seluruh elemen di antara `<Card> ... </Card>` akan diletakkan.
- `App.jsx` Baris 6–8: `<p>...</p>` otomatis masuk ke `children` untuk Card pertama.
- `App.jsx` Baris 10–14: `<button>...</button>` otomatis masuk ke `children` untuk Card kedua.

**Yang muncul di layar browser:**
Dua kotak putih dengan desain bingkai yang seragam, tetapi isinya benar-benar berbeda: kotak pertama berisi paragraf pengumuman, kotak kedua berisi tombol biru.

> **Apa yang terjadi di balik layar?**
> 1. React melihat `<Card judul="Pengumuman Kampus"><p>...</p></Card>`.
> 2. React otomatis memasukkan elemen `<p>...</p>` ke dalam properti khusus bernama `children` pada object `props`.
> 3. Fungsi `Card` dijalankan dan meletakkan `children` tepat di dalam `<div>{children}</div>`.
> 4. Layar menampilkan bingkai yang seragam dengan isi yang fleksibel!

---

## 4. Studi Kasus Utama: Kartu Profil Mahasiswa di Aplikasi Kampus

**Situasi:**
Kamu diminta membangun halaman **Direktori Mahasiswa** untuk portal kampus **"SIAKAD Mini"**. Halaman ini harus menampilkan ringkasan informasi kampus serta 3 kartu profil mahasiswa dengan data berbeda (nama, NIM, jurusan, IPK, dan status aktif) yang dibungkus secara rapi menggunakan komponen pembungkus `Card` agar desain seluruh halaman konsisten.

---

### Tahap 1: Versi Paling Dasar

Membuat `KartuMahasiswa` sederhana tanpa pembungkus `Card` terlebih dahulu (seperti contoh Langkah B). Ini sudah berjalan, tetapi kalau nanti ada bagian lain (seperti kotak Pengumuman atau Profil Dosen) yang butuh desain kotak yang sama, kita masih harus mengulang class `p-4 border rounded-lg bg-white shadow-sm`.

---

### Tahap 2: Versi Lebih Rapi & Lengkap (Siap Tempel ke Vite + Tailwind!)

Kita pecah halaman menjadi **3 file rapi** (menggunakan ES Modules dari Fase 1):
1. `src/components/Card.jsx` — komponen pembungkus serbaguna dengan `children`.
2. `src/components/KartuMahasiswa.jsx` — komponen khusus menampilkan profil satu mahasiswa (yang di dalamnya memakai `Card`).
3. `src/App.jsx` — halaman utama yang merangkai semuanya.

**1. File: `src/components/Card.jsx`**
```jsx
function Card({ judul, children }) {
  return (
    <div className="p-5 bg-white border border-gray-200 rounded-xl shadow-sm">
      {judul && (
        <h2 className="text-xs font-semibold uppercase tracking-wider text-gray-400 mb-3">
          {judul}
        </h2>
      )}
      {children}
    </div>
  );
}

export default Card;
```

**2. File: `src/components/KartuMahasiswa.jsx`**
```jsx
import Card from "./Card";

function KartuMahasiswa({ nama, nim, jurusan, ipk = 0, aktif = true }) {
  return (
    <Card judul="Profil Mahasiswa">
      <div className="flex items-start justify-between">
        <div>
          <h3 className="text-lg font-bold text-gray-900">{nama}</h3>
          <p className="text-sm text-gray-500">NIM: {nim}</p>
          <p className="text-sm text-blue-600 font-medium mt-1">{jurusan}</p>
        </div>

        <span
          className={`px-2.5 py-1 text-xs font-semibold rounded-full ${
            aktif
              ? "bg-green-100 text-green-700"
              : "bg-gray-200 text-gray-600"
          }`}
        >
          {aktif ? "Aktif" : "Cuti"}
        </span>
      </div>

      <div className="mt-4 pt-3 border-t border-gray-100 flex justify-between text-sm">
        <span className="text-gray-500">IPK Sementara</span>
        <span className="font-bold text-gray-800">{ipk.toFixed(2)}</span>
      </div>
    </Card>
  );
}

export default KartuMahasiswa;
```

**3. File: `src/App.jsx`**
```jsx
import Card from "./components/Card";
import KartuMahasiswa from "./components/KartuMahasiswa";

function App() {
  return (
    <div className="min-h-screen bg-gray-100 p-6">
      <div className="max-w-3xl mx-auto space-y-6">
        <header>
          <h1 className="text-2xl font-bold text-gray-900">
            Direktori Mahasiswa — SIAKAD Mini
          </h1>
          <p className="text-sm text-gray-500">
            Semester Ganjil 2026/2027
          </p>
        </header>

        {/* Memakai Card untuk pengumuman (children berisi paragraf) */}
        <Card judul="Info Akademik">
          <p className="text-sm text-gray-700">
            Mahasiswa berstatus <strong>Aktif</strong> wajib mengisi KRS paling
            lambat tanggal 10 bulan ini.
          </p>
        </Card>

        {/* Memakai KartuMahasiswa berulang dengan props berbeda */}
        <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
          <KartuMahasiswa
            nama="Dina Kartika"
            nim="2105101001"
            jurusan="Teknik Informatika"
            ipk={3.85}
            aktif={true}
          />
          <KartuMahasiswa
            nama="Raka Pratama"
            nim="2105101042"
            jurusan="Sistem Informasi"
            ipk={3.4}
            aktif={false}
          />
          <KartuMahasiswa
            nama="Siti Rahma"
            nim="2205101088"
            jurusan="Ilmu Komputer"
          />
        </div>
      </div>
    </div>
  );
}

export default App;
```

---

### Tebak Dulu!
Sebelum kamu membayangkan atau menjalankan hasilnya, coba jawab 2 pertanyaan ini:
1. Pada kartu ketiga (**Siti Rahma**), kita tidak mengirim prop `ipk` dan `aktif`. Menurutmu apa yang akan tampil untuk status dan IPK-nya?
2. Kalau di `App.jsx` kamu menulis `<Card judul="Info Akademik" />` (tag tutup langsung tanpa isi di dalamnya), apakah aplikasi akan error?

**Jawaban:**
1. Karena kita sudah memberi nilai default `ipk = 0, aktif = true` di parameter `KartuMahasiswa`, Siti Rahma otomatis tampil dengan badge hijau **"Aktif"** dan IPK **`0.00`** (`0..toFixed(2)`).
2. **Tidak error!** `children` hanya bernilai `undefined`, sehingga di dalam kotak hanya tampil judul `"INFO AKADEMIK"` dengan bagian bawah kosong.

**Tampilan akhir di layar browser:**
Halaman abu-abu terang yang rapi: di atas ada judul *Direktori Mahasiswa — SIAKAD Mini*, di bawahnya ada satu kotak putih *Info Akademik*, lalu di bawahnya lagi ada grid 2 kolom berisi 3 kartu mahasiswa dengan desain bingkai seragam—Dina (hijau *Aktif*, IPK 3.85), Raka (abu-abu *Cuti*, IPK 3.40), dan Siti (hijau *Aktif*, IPK 0.00).

---

## 5. Kesalahan Umum yang Sering Dialami Pemula

### Kesalahan 1: Menamai Komponen dengan Huruf Kecil

**Kode yang salah:**
```jsx
function kartuMahasiswa({ nama }) {
  return <p>{nama}</p>;
}

// Di App.jsx:
<kartuMahasiswa nama="Dina" />
```

**Gejala di layar / console:**
Tidak ada apa-apa yang tampil di layar, dan di console muncul peringatan: `Warning: The tag <kartuMahasiswa> is unrecognized in this browser`.

**Penyebab:**
React menganggap semua tag berawalan huruf kecil sebagai tag HTML bawaan browser, bukan komponen buatanmu!

**Versi yang benar:**
Selalu awali nama komponen dengan **huruf besar**: `function KartuMahasiswa(...)` dan `<KartuMahasiswa nama="Dina" />`.

---

### Kesalahan 2: Lupa Kurung Kurawal `{ }` Saat Destructuring `props`

**Bagian ini memang sering bikin bingung.**

**Kode yang salah:**
```jsx
// SALAH: tidak pakai { }!
function KartuMahasiswa(nama, nim) {
  return <p>{nama} - {nim}</p>;
}
```

**Gejala di layar / console:**
Error di layar atau muncul pesan `Objects are not valid as a React child`!

**Penyebab:**
React **selalu** hanya mengirim **SATU argumen** ke fungsi komponen, yaitu satu object `props`. Tanpa `{ }`, parameter `nama` malah berisi seluruh object `{ nama: "Dina", nim: "123" }`, sedangkan `nim` bernilai `undefined`!

**Versi yang benar:**
Bungkus dengan `{ }`:
```jsx
function KartuMahasiswa({ nama, nim }) {
  return <p>{nama} - {nim}</p>;
}
```

---

### Kesalahan 3: Mencoba Mengubah Nilai `props` di Dalam Komponen Anak

**Kode yang salah:**
```jsx
function KartuMahasiswa(props) {
  props.nama = "Budi"; // DILARANG! Props bersifat read-only!
  return <p>{props.nama}</p>;
}
```

**Gejala di console:**
`TypeError: Cannot assign to read only property 'nama' of object`

**Penyebab:**
Di React, aliran data adalah **satu arah (dari Parent ke Child)**. Komponen anak hanya boleh membaca `props`, tidak boleh memodifikasinya. (Kalau data memang perlu berubah, nanti kita pakai `state` di Materi 3!)

**Versi yang benar:**
Jika ingin mengubah tampilan teksnya, buat variabel baru tanpa menyentuh `props`:
```jsx
function KartuMahasiswa({ nama }) {
  const namaKapital = nama.toUpperCase();
  return <p>{namaKapital}</p>;
}
```

---

### Kesalahan 4: Mengirim Boolean atau Angka Memakai Tanda Kutip

**Kode yang salah:**
```jsx
<KartuMahasiswa nama="Raka" ipk="3.4" aktif="false" />
```

**Gejala di layar:**
1. `ipk.toFixed(2)` langsung **crash** karena `"3.4"` adalah string, bukan number!
2. Badge Raka malah tampil **"Aktif"** (hijau), padahal kamu menulis `"false"`—karena di JavaScript, string tidak kosong `"false"` dianggap **`true`**!

**Versi yang benar:**
Angka dan boolean **wajib memakai kurung kurawal `{ }`**:
```jsx
<KartuMahasiswa nama="Raka" ipk={3.4} aktif={false} />
```

---

## 6. Hubungan dengan API

Nanti saat datamu datang dari REST API (berupa array of object), kamu tinggal memadukan `.map()` dari Fase 1 dengan komponen `KartuMahasiswa` yang baru saja kamu buat!

```jsx
function HalamanDirektori({ daftarDariApi }) {
  return (
    <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
      {daftarDariApi.map((mhs) => (
        <KartuMahasiswa
          key={mhs.id}
          nama={mhs.nama}
          nim={mhs.nim}
          jurusan={mhs.jurusan}
          ipk={mhs.ipk}
          aktif={mhs.aktif}
        />
      ))}
    </div>
  );
}
```

Lihat polanya: komponen `KartuMahasiswa` tidak peduli apakah datanya diketik manual atau datang dari server API—tugasnya tetap satu: menerima `props` dan menampilkannya dengan rapi!

---

## 7. Latihan Bertingkat

Untuk latihan ini, kita pakai kasus baru: **Katalog Kursus Online ("BelajarYuk")**.

### Level 1 (Mudah — Meniru Contoh)
Buat komponen `KartuKursus` di `src/components/KartuKursus.jsx` yang menerima props `judul`, `instruktur`, dan `harga` (angka), lalu menampilkannya dalam kotak Tailwind rapi. Panggil `KartuKursus` sebanyak 2 kali di `App.jsx` dengan data kursus berbeda (misalnya `"Dasar React"` dan `"Tailwind Praktis"`).

<details>
<summary>Klik untuk melihat petunjuk Level 1</summary>

Ingat: destructuring di parameter `function KartuKursus({ judul, instruktur, harga })` dan kirim `harga` memakai kurung kurawal `harga={150000}`.

</details>

---

### Level 2 (Sedang — Mengubah dan Menggabungkan)
Buat komponen pembungkus `BoxInfo` di `src/components/BoxInfo.jsx` yang menerima prop `warna` (default `"blue"`) dan `children`.
- Jika `warna === "blue"`, background-nya `bg-blue-50 border-blue-200`.
- Jika `warna === "yellow"`, background-nya `bg-yellow-50 border-yellow-200`.
Lalu bungkus 2 blok konten berbeda di `App.jsx` menggunakan `<BoxInfo>...</BoxInfo>` (satu berisi pengumuman promo kursus warna kuning, satu berisi tips belajar warna biru).

<details>
<summary>Klik untuk melihat petunjuk Level 2</summary>

Gunakan ternary operator di `className`:
`const warnaClass = warna === "yellow" ? "bg-yellow-50 border-yellow-200" : "bg-blue-50 border-blue-200";`

</details>

---

### Level 3 (Menantang — Memecahkan Masalah Sendiri)
Tanpa kerangka kode, bangun tampilan mini halaman **BelajarYuk** yang terdiri dari 3 komponen terpisah:
1. `BadgeLevel` — menerima prop `level` (`"Pemula"`, `"Menengah"`, atau `"Mahir"`) dan menampilkan label warna berbeda untuk tiap level.
2. `KartuKursus` — menerima props `judul`, `instruktur`, `harga`, `level`, dan **`children`** (untuk menaruh tombol/catatan tambahan di bagian bawah kartu!). Di dalamnya, `KartuKursus` harus memanggil `<BadgeLevel level={level} />`.
3. `App` — menampilkan 2 kursus: satu kursus punya tombol `"Daftar Sekarang"` di dalam `children`-nya, satu lagi punya teks `"Kuota Penuh"`.

<details>
<summary>Klik untuk melihat petunjuk Level 3</summary>

Di `KartuKursus({ judul, instruktur, harga, level, children })`, letakkan `<BadgeLevel level={level} />` di bagian atas dan `<div className="mt-4">{children}</div>` di bagian bawah.

</details>

---

## 8. Cek Pemahaman

1. **Apa yang akan terjadi jika kamu menulis `<KartuMahasiswa nama="Budi" aktif="false" />` lalu di dalamnya mengecek `aktif ? "Aktif" : "Cuti"`? Kenapa?**
2. **Kenapa nama fungsi komponen React wajib dimulai dengan huruf kapital (`Card`, bukan `card`)?**
3. **Apa yang salah dengan fungsi komponen `function Profil(nama, umur) { ... }`?**
4. **Di dalam kode `<Card><p>Halo</p></Card>`, prop apa yang otomatis menampung `<p>Halo</p>`?**
5. **Jelaskan dengan kata-katamu sendiri:**
   Apa bedanya mengirim data lewat **`props` biasa** dengan mengirim konten lewat **`children`**, dan kapan sebaiknya memakai masing-masing?

---

## 9. Ringkasan Cepat (Cheat Sheet)

1. **Komponen** adalah fungsi JavaScript yang mengembalikan tampilan JSX; namanya **wajib diawali huruf besar (*PascalCase*)**.
2. **`props`** mengirim data dari Parent ke Child lewat atribut, dan di dalam komponen anak dibongkar memakai `{ ... }`.
3. **`props` bersifat *read-only*** (hanya baca)—komponen anak tidak boleh mengubah nilai `props`.
4. Di JSX: kirim string pakai `"..."`, sedangkan **angka, boolean, array, dan object wajib pakai `{...}`**.
5. Beri **nilai default** langsung di parameter destructuring: `function Kartu({ aktif = true })`.
6. **`children`** adalah prop spesial yang berisi apa pun di antara tag buka dan tutup komponen (`<Card>...</Card>`), cocok untuk komponen pembungkus/layout.
7. Pecah halaman besar menjadi komponen kecil yang punya satu tugas jelas agar mudah dipakai ulang dan siap menerima data dari API.

---

### Materi Berikutnya
Di **Materi 2**, kita akan belajar **Event Handling (`onClick`, `onChange`, `onSubmit`, `e.preventDefault()`)**. Kenapa urutannya begini? Karena sekarang kamu sudah bisa menyusun komponen dan mengalirkan data ke layar secara statis; langkah berikutnya adalah membuat komponenmu **mendengarkan aksi pengguna** (klik tombol, ketikan keyboard, dan pengiriman form) sebelum kita menghubungkannya ke `useState` di Materi 3!

---

## Kunci Jawaban & Penjelasan Latihan

### Kunci Jawaban Level 1

**`src/components/KartuKursus.jsx`**
```jsx
function KartuKursus({ judul, instruktur, harga }) {
  return (
    <div className="p-4 bg-white border rounded-lg shadow-sm">
      <h3 className="font-bold text-gray-900">{judul}</h3>
      <p className="text-sm text-gray-500">Instruktur: {instruktur}</p>
      <p className="text-blue-600 font-semibold mt-2">
        Rp{harga.toLocaleString("id-ID")}
      </p>
    </div>
  );
}

export default KartuKursus;
```

**`src/App.jsx`**
```jsx
import KartuKursus from "./components/KartuKursus";

function App() {
  return (
    <div className="p-6 space-y-4 bg-gray-100 min-h-screen">
      <KartuKursus judul="Dasar React" instruktur="Pak Hendra" harga={150000} />
      <KartuKursus judul="Tailwind Praktis" instruktur="Kak Dina" harga={120000} />
    </div>
  );
}

export default App;
```

---

### Kunci Jawaban Level 2

**`src/components/BoxInfo.jsx`**
```jsx
function BoxInfo({ warna = "blue", children }) {
  const warnaClass =
    warna === "yellow"
      ? "bg-yellow-50 border-yellow-200 text-yellow-900"
      : "bg-blue-50 border-blue-200 text-blue-900";

  return (
    <div className={`p-4 border rounded-lg ${warnaClass}`}>
      {children}
    </div>
  );
}

export default BoxInfo;
```

**Pemakaian di `src/App.jsx`:**
```jsx
<BoxInfo warna="yellow">
  <p className="font-semibold">Promo Akhir Semester: Diskon 50% semua kelas!</p>
</BoxInfo>
<BoxInfo>
  <p>Tips: Praktikkan kode langsung di VS Code setiap selesai 1 materi.</p>
</BoxInfo>
```

---

### Kunci Jawaban Level 3

**`src/components/BadgeLevel.jsx`**
```jsx
function BadgeLevel({ level }) {
  const warna =
    level === "Pemula"
      ? "bg-green-100 text-green-700"
      : level === "Menengah"
      ? "bg-yellow-100 text-yellow-700"
      : "bg-red-100 text-red-700";

  return (
    <span className={`px-2 py-0.5 text-xs font-semibold rounded-full ${warna}`}>
      {level}
    </span>
  );
}

export default BadgeLevel;
```

**`src/components/KartuKursus.jsx`**
```jsx
import BadgeLevel from "./BadgeLevel";

function KartuKursus({ judul, instruktur, harga, level, children }) {
  return (
    <div className="p-5 bg-white border rounded-xl shadow-sm">
      <div className="flex justify-between items-center">
        <h3 className="font-bold text-gray-900">{judul}</h3>
        <BadgeLevel level={level} />
      </div>
      <p className="text-sm text-gray-500 mt-1">Instruktur: {instruktur}</p>
      <p className="text-blue-600 font-bold mt-2">
        Rp{harga.toLocaleString("id-ID")}
      </p>
      {children && <div className="mt-4 pt-3 border-t">{children}</div>}
    </div>
  );
}

export default KartuKursus;
```

**`src/App.jsx`**
```jsx
import KartuKursus from "./components/KartuKursus";

function App() {
  return (
    <div className="p-6 max-w-2xl mx-auto space-y-4 bg-gray-100 min-h-screen">
      <KartuKursus
        judul="React Interaktif dari Nol"
        instruktur="Pak Hendra"
        harga={199000}
        level="Pemula"
      >
        <button className="w-full py-2 bg-blue-600 text-white rounded-lg text-sm font-medium">
          Daftar Sekarang
        </button>
      </KartuKursus>

      <KartuKursus
        judul="Arsitektur Frontend Lanjutan"
        instruktur="Kak Raka"
        harga={350000}
        level="Mahir"
      >
        <p className="text-sm text-red-500 font-medium text-center">Kuota Penuh</p>
      </KartuKursus>
    </div>
  );
}

export default App;
```

---

### Kunci Jawaban Cek Pemahaman (Nomor 1–4)
1. Akan tampil **"Aktif"** — karena `"false"` dibungkus tanda kutip sehingga berupa **string**, dan string yang tidak kosong selalu dianggap `true` di JavaScript. Seharusnya `aktif={false}`.
2. Agar React tahu itu adalah **komponen buatanmu**, bukan tag HTML bawaan browser (seperti `<div>` atau `<p>`).
3. Lupa tanda kurung kurawal `{ }` untuk membongkar `props`. React hanya mengirim 1 object `props`, sehingga seharusnya `function Profil({ nama, umur })`.
4. Prop **`children`**.
