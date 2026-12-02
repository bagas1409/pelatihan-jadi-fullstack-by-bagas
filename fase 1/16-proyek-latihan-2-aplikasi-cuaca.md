# Materi 16: Proyek Latihan 2 — Fungsi `delay` dan `fetch` Data Palsu (Aplikasi Cuaca Tiruan)

> **Studi Kasus Utama:** Membangun aplikasi cuaca tiruan yang menampilkan `"loading"`, lalu data cuaca, atau pesan error—lalu menghubungkannya dengan cara kerja `fetch` asli ke REST API.

---

## 1. Gambaran Besar

Setiap aplikasi modern yang terhubung ke internet—seperti aplikasi cuaca, media sosial, atau toko online—selalu melewati **siklus 3 kondisi layar**: saat sedang mengambil data (**Loading**), saat data berhasil tiba (**Data/Sukses**), dan saat terjadi gangguan atau data tidak ditemukan (**Error**).

Di proyek latihan kedua ini, kita akan membangun simulasi aplikasi cuaca menggunakan fungsi `delay` dan `fetch` palsu sebelum menyentuh API internet sungguhan. Dengan menguasai alur ini terlebih dahulu, kamu tidak akan bingung lagi saat beralih ke `fetch` asli di React, karena struktur kodenya (`async/await`, `try/catch/finally`, dan 3 kondisi state) **persis sama**!

---

## 2. Analogi Dunia Nyata

Bayangkan kamu menelepon **stasiun BMKG** untuk menanyakan cuaca kota tujuan sebelum berangkat jalan-jalan:

1. **Kondisi `loading`:** Telepon sedang berdering dan petugas sedang mengecek layar radar (*"Mohon tunggu sebentar..."*).
2. **Kondisi `data` (Sukses):** Petugas menjawab dengan informasi lengkap (*"Bandung: 24°C, Berawan, Kelembapan 78%"*).
3. **Kondisi `error` (Gagal):** Koneksi telepon terputus atau kota yang kamu sebutkan tidak terdaftar (*"Maaf, data kota 'Atlantis' tidak ditemukan!"*).
4. **Selesai (`finally`):** Baik berhasil mendapat info maupun gagal, panggilan telepon tetap ditutup (status *"Mohon tunggu"* dimatikan).

Kita akan memetakan persis 4 langkah menelepon stasiun BMKG ini ke dalam kode JavaScript!

---

## 3. Konsep Inti, Langkah demi Langkah

Proyek ini menggabungkan **Materi 12 (Asynchronous, Promise, `async/await`, `try/catch/finally`)**, **Materi 8 (Object & Optional Chaining)**, dan **Materi 13 (JSON)**.

---

### Langkah A: Membuat Fungsi `delay(ms)`

Fungsi `delay` adalah tombol "tunggu beberapa detik" untuk meniru jeda jaringan internet:

```js
const delay = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

const contoh = async () => {
  console.log("Mulai menunggu...");
  await delay(1000); // Tunggu 1 detik
  console.log("1 detik berlalu!");
};

contoh();
```

Penjelasan baris per baris:
- Baris 1: `delay(ms)` membuat Promise yang otomatis selesai (`resolve`) setelah `ms` milidetik.
- Baris 5: `await delay(1000)` menahan eksekusi fungsi `contoh` selama 1 detik tanpa membekukan program utama.

Output di console:
```text
Mulai menunggu...
1 detik berlalu!
```

---

### Langkah B: Membuat `fetch` Data Palsu (*Mock API*)

**Mock API** artinya "server tiruan" di dalam kode kita sendiri. Tujuannya agar kita bisa melatih alur loading, sukses, dan error kapan saja tanpa perlu internet atau API key dulu.

```js
const databaseCuaca = {
  jakarta: { kota: "Jakarta", suhu: 32, kondisi: "Cerah Berawan", kelembapan: 70 },
  bandung: { kota: "Bandung", suhu: 23, kondisi: "Hujan Ringan", kelembapan: 85 }
};

const fetchCuacaPalsu = async (namaKota) => {
  await delay(1000); // Tiru jeda internet 1 detik

  const kunci = namaKota.trim().toLowerCase();
  const data = databaseCuaca[kunci];

  if (!data) {
    // Lempar error persis seperti server membalas 404 Not Found!
    throw new Error(`Kota "${namaKota}" tidak ditemukan di server cuaca.`);
  }

  return data;
};
```

Penjelasan baris per baris:
- Baris 6: Karena `fetchCuacaPalsu` diberi label `async`, ia otomatis mengembalikan `Promise`.
- Baris 7: Menunggu 1 detik seolah-olah sedang menghubungi server.
- Baris 9–10: Mengambil data kota secara tidak sensitif huruf besar/kecil.
- Baris 12–15: `throw new Error(...)` di dalam fungsi `async` otomatis membuat Promise **gagal (`reject`)** dan langsung ditangkap oleh blok `catch`!

---

### Langkah C: Menghubungkan `fetch` Palsu dengan `fetch` Asli ke REST API

Lihat betapa miripnya `fetchCuacaPalsu` dengan `fetch` asli ke internet:

```js
// VERSI PALSU (Latihan hari ini)
const ambilCuacaPalsu = async (kota) => {
  const data = await fetchCuacaPalsu(kota);
  return data;
};

// VERSI ASLI KE REST API (Nanti di proyek React nyata!)
const ambilCuacaAsli = async (kota) => {
  // 1. Kirim permintaan HTTP GET ke alamat API (pakai template literal!)
  const response = await fetch(`https://api.contoh-cuaca.com/v1/weather?city=${kota}`);

  // 2. Cek apakah status HTTP sukses (200-299). Kalau 404/500, lempar error!
  if (!response.ok) {
    throw new Error(`Gagal memuat cuaca (${response.status})`);
  }

  // 3. Bongkar teks JSON balasan server menjadi object JavaScript!
  const data = await response.json();
  return data;
};
```

> **Poin emas:** Perbedaan antara latihan kita hari ini dan aplikasi API sungguhan **hanya 3 baris** (`fetch(url)`, cek `if (!response.ok)`, dan `await response.json()`). Seluruh alur `loading`, `try/catch/finally`, dan cara menampilkan datanya **100% identik**!

---

## 4. Studi Kasus Utama: Aplikasi Cuaca Tiruan ("CuacaKampus")

**Situasi:**
Kamu sedang membuat aplikasi cuaca **"CuacaKampus"** untuk mengecek cuaca di 5 kota kampus besar (*Jakarta, Bandung, Yogyakarta, Surabaya, Malang*). Setiap kali pengguna mencari kota, aplikasi harus menampilkan status **`Loading...`**, lalu setelah 1 detik menampilkan kartu cuaca lengkap, atau pesan error yang jelas jika kota tidak ditemukan atau koneksi sedang gangguan.

---

### Tahap 1: Kerangka Kode untuk Kamu Lengkapi Sendiri!

Salin kode ini lalu lengkapi 3 bagian **`// TODO`**:

```js
const delay = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

const dataCuacaDummy = {
  jakarta: { kota: "Jakarta", suhu: 32, kondisi: "Cerah Berawan", kelembapan: 70 },
  bandung: { kota: "Bandung", suhu: 23, kondisi: "Hujan Ringan", kelembapan: 85 },
  yogyakarta: { kota: "Yogyakarta", suhu: 29, kondisi: "Cerah", kelembapan: 74 },
  surabaya: { kota: "Surabaya", suhu: 34, kondisi: "Panas Terik", kelembapan: 65 },
  malang: { kota: "Malang", suhu: 21, kondisi: "Sejuk Berkabut", kelembapan: 88 }
};

// LANGKAH 1: Lengkapi fungsi fetchCuacaPalsu(namaKota, simulasiGangguan)
const fetchCuacaPalsu = async (namaKota, simulasiGangguan = false) => {
  // TODO:
  // 1. Tunggu 1000 ms memakai await delay(1000)
  // 2. Jika simulasiGangguan === true, throw new Error("Koneksi internet terputus!")
  // 3. Cari kota di dataCuacaDummy (abaikan spasi & huruf besar/kecil)
  // 4. Jika tidak ketemu, throw new Error(`Kota "${namaKota}" tidak ditemukan.`)
  // 5. Kembalikan object data kota
};

// LANGKAH 2: Lengkapi fungsi tampilkanCuaca(namaKota, simulasiGangguan)
const tampilkanCuaca = async (namaKota, simulasiGangguan = false) => {
  // Simulasi 3 state UI (seperti useState di React)
  let loading = true;
  let data = null;
  let error = null;

  console.log(`\nMencari cuaca untuk "${namaKota}"... (loading: ${loading})`);

  // TODO:
  // Bungkus dengan try / catch / finally:
  // - Di try: panggil await fetchCuacaPalsu(...), simpan ke 'data'
  // - Di catch (err): simpan err.message ke 'error'
  // - Di finally: ubah loading = false, lalu cetak tampilan sesuai kondisi (data atau error)
};
```

---

### Tahap 2: Solusi Lengkap & Rapi (Siap Jalan)

Kamu bisa langsung menjalankan kode lengkap ini di browser console atau Node.js:

```js
// 1. Fungsi delay (meniru waktu tunggu jaringan)
const delay = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

// 2. Database cuaca tiruan
const dataCuacaDummy = {
  jakarta: { kota: "Jakarta", suhu: 32, kondisi: "Cerah Berawan", kelembapan: 70 },
  bandung: { kota: "Bandung", suhu: 23, kondisi: "Hujan Ringan", kelembapan: 85 },
  yogyakarta: { kota: "Yogyakarta", suhu: 29, kondisi: "Cerah", kelembapan: 74 },
  surabaya: { kota: "Surabaya", suhu: 34, kondisi: "Panas Terik", kelembapan: 65 },
  malang: { kota: "Malang", suhu: 21, kondisi: "Sejuk Berkabut", kelembapan: 88 }
};

// 3. Fungsi fetch palsu (Mock API)
const fetchCuacaPalsu = async (namaKota, simulasiGangguan = false) => {
  await delay(800);

  if (simulasiGangguan) {
    throw new Error("Koneksi internet terputus! Silakan coba lagi.");
  }

  const kunci = namaKota.trim().toLowerCase();
  const hasil = dataCuacaDummy[kunci];

  if (!hasil) {
    throw new Error(`Kota "${namaKota}" tidak ditemukan di database.`);
  }

  return hasil;
};

// 4. Fungsi utama penampil UI (mengelola 3 state: loading, data, error)
const tampilkanCuaca = async (namaKota, simulasiGangguan = false) => {
  let loading = true;
  let data = null;
  let error = null;

  console.log(`\n========================================`);
  console.log(`[UI] Loading... Mengambil cuaca "${namaKota}"`);

  try {
    data = await fetchCuacaPalsu(namaKota, simulasiGangguan);
  } catch (err) {
    error = err.message;
  } finally {
    loading = false;
  }

  // Render tampilan akhir berdasarkan state
  if (error) {
    console.log(`[UI - ERROR] ${error}`);
  } else if (data) {
    const { kota, suhu, kondisi, kelembapan } = data;
    console.log(`[UI - DATA]  Kota       : ${kota}`);
    console.log(`             Suhu       : ${suhu}°C`);
    console.log(`             Kondisi    : ${kondisi}`);
    console.log(`             Kelembapan : ${kelembapan}%`);
  }
  console.log(`[Status] loading = ${loading}`);
};

// 5. Jalankan 3 skenario nyata: Sukses, Kota Tidak Ada, dan Koneksi Putus
const jalankanSimulasi = async () => {
  await tampilkanCuaca("Bandung");
  await tampilkanCuaca("Tokyo");
  await tampilkanCuaca("Yogyakarta", true); // Simulasi gangguan jaringan
};

jalankanSimulasi();
```

Output di console (muncul bertahap tiap 0,8 detik):
```text

========================================
[UI] Loading... Mengambil cuaca "Bandung"
[UI - DATA]  Kota       : Bandung
             Suhu       : 23°C
             Kondisi    : Hujan Ringan
             Kelembapan : 85%
[Status] loading = false

========================================
[UI] Loading... Mengambil cuaca "Tokyo"
[UI - ERROR] Kota "Tokyo" tidak ditemukan di database.
[Status] loading = false

========================================
[UI] Loading... Mengambil cuaca "Yogyakarta"
[UI - ERROR] Koneksi internet terputus! Silakan coba lagi.
[Status] loading = false
```

---

## 5. Kesalahan Umum Saat Menangani `loading`, `data`, `error`, dan `fetch`

### Kesalahan 1: Lupa Mereset `error` ke `null` Sebelum Pencarian Baru

**Bagian ini memang sering bikin bingung.** Bayangkan pengguna pertama kali mencari `"Tokyo"` -> muncul pesan error merah. Lalu pengguna mencari `"Bandung"` -> data Bandung berhasil tampil, **tapi pesan error merah `"Tokyo tidak ditemukan"` masih nongol di layar** karena lupa di-reset!

**Versi yang benar:**
Setiap memulai request baru, selalu reset:
```js
setLoading(true);
setError(null);
```

---

### Kesalahan 2: Mematikan `loading` Hanya di Dalam `try`, Bukan di `finally`

**Kode yang salah:**
```js
try {
  const data = await fetchCuacaPalsu("Tokyo"); // Error di sini!
  setData(data);
  setLoading(false); // Baris ini TIDAK PERNAH JALAN kalau error!
} catch (err) {
  setError(err.message);
}
```
Akibatnya layar stuck menampilkan `"Loading..."` selamanya saat terjadi error!

**Versi yang benar:**
Selalu taruh `setLoading(false)` di dalam blok **`finally`**.

---

### Kesalahan 3: Lupa `await` pada `response.json()` Saat Memakai `fetch` Asli

**Kode yang salah:**
```js
const response = await fetch("https://api.contoh.com/cuaca");
const data = response.json(); // Lupa await! Hasilnya Promise { <pending> }!
```

**Versi yang benar:**
`response.json()` juga bersifat asinkron, jadi **wajib** memakai `await`:
```js
const data = await response.json();
```

---

### Kesalahan 4: Tidak Mengecek `if (!response.ok)` pada `fetch` Asli

Di `fetch` bawaan browser, status HTTP `404` atau `500` **tidak otomatis loncat ke `catch`**. Selalu tambahkan pengecekan:
```js
if (!response.ok) {
  throw new Error(`HTTP Error: ${response.status}`);
}
```

---

## 6. Hubungan dengan React dan API

Lihat bagaimana seluruh proyek latihan ini langsung berubah menjadi komponen **Aplikasi Cuaca React** yang siap pakai:

```jsx
import { useState } from "react";

function AplikasiCuaca() {
  const [kotaInput, setKotaInput] = useState("");
  const [cuaca, setCuaca] = useState(null);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);

  const handleCari = async () => {
    setLoading(true);
    setError(null);
    setCuaca(null);

    try {
      // Nanti tinggal ganti 1 baris ini menjadi fetch("https://api...")!
      const hasil = await fetchCuacaPalsu(kotaInput);
      setCuaca(hasil);
    } catch (err) {
      setError(err.message);
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="p-4 max-w-md space-y-3">
      <div className="flex gap-2">
        <input
          value={kotaInput}
          onChange={(e) => setKotaInput(e.target.value)}
          placeholder="Ketik nama kota..."
          className="border p-2 rounded flex-1"
        />
        <button onClick={handleCari} className="px-4 py-2 bg-blue-600 text-white rounded">
          Cek
        </button>
      </div>

      {loading && <p className="text-gray-500">Sedang memuat data cuaca...</p>}
      {error && <p className="text-red-600">{error}</p>}
      {cuaca && (
        <div className="p-4 border rounded bg-blue-50">
          <h3 className="font-bold text-lg">{cuaca.kota}</h3>
          <p>{`Suhu: ${cuaca.suhu}°C — ${cuaca.kondisi}`}</p>
        </div>
      )}
    </div>
  );
}
```

---

## 7. Latihan Bertingkat

Untuk latihan ini, kita pakai kasus baru: **Aplikasi Cek Kurs Mata Uang Tiruan ("KursCepat")**.

### Level 1 (Mudah — Meniru Contoh)
Buat fungsi `delay(ms)` dan fungsi `async` bernama `cekKoneksi()` yang mencetak `"Menghubungi server kurs..."`, menunggu `500` ms, lalu mencetak `"Terhubung!"`.

<details>
<summary>Klik untuk melihat petunjuk Level 1</summary>

Gunakan `const delay = (ms) => new Promise((resolve) => setTimeout(resolve, ms));` lalu `await delay(500);`.

</details>

---

### Level 2 (Sedang — Mengubah dan Menggabungkan)
Diberikan data kurs terhadap Rupiah:
```js
const dataKurs = {
  USD: { mataUang: "Dolar AS", rupiah: 15800 },
  EUR: { mataUang: "Euro", rupiah: 17100 },
  JPY: { mataUang: "Yen Jepang", rupiah: 105 }
};
```
Buat fungsi `fetchKursPalsu(kode)` yang:
1. Menunggu `600` ms dengan `delay`.
2. Mengubah `kode` menjadi huruf besar (`.trim().toUpperCase()`).
3. Jika ada di `dataKurs`, kembalikan object-nya. Jika tidak ada, `throw new Error("Kode mata uang tidak dikenal.")`.
4. Uji dengan `"usd"` (berhasil) dan `"ABC"` (gagal) di dalam `try / catch`.

<details>
<summary>Klik untuk melihat petunjuk Level 2</summary>

`const hasil = dataKurs[kode.trim().toUpperCase()];` lalu cek `if (!hasil) throw new Error(...);`.

</details>

---

### Level 3 (Menantang — Memecahkan Masalah Sendiri)
Buat fungsi `konversiKeRupiah(kode, jumlahAsing)` yang:
1. Mengelola 3 kondisi: `loading`, `hasil`, dan `error`.
2. Memanggil `await fetchKursPalsu(kode)` di dalam `try / catch / finally`.
3. Jika berhasil, hitung `totalRupiah = data.rupiah * jumlahAsing` lalu cetak:
   `"100 USD (Dolar AS) = Rp1.580.000"`
4. Jika gagal, cetak pesan errornya, dan di `finally` cetak `"Proses cek kurs selesai."`.

<details>
<summary>Klik untuk melihat petunjuk Level 3</summary>

Gunakan `totalRupiah.toLocaleString("id-ID")` (Materi 14) agar format rupiahnya rapi bertitik ribuan.

</details>

---

## 8. Cek Pemahaman

1. **Mengapa kita perlu mengelola 3 state (`loading`, `data`, `error`) sekaligus saat mengambil data dari API?**
2. **Apa akibatnya jika `setLoading(false)` diletakkan di akhir blok `try` (bukan di `finally`)?**
3. **Di dalam fungsi `async`, apa efek dari menulis `throw new Error("Kota tidak ditemukan")`?**
4. **Saat beralih dari `fetch` palsu ke `fetch(url)` asli, sebutkan 2 langkah tambahan yang wajib dilakukan terhadap `response`!**
5. **Jelaskan dengan kata-katamu sendiri:**
   Apa keuntungan berlatih memakai *mock API* (`delay` + `fetch` palsu) sebelum menghubungkan aplikasi ke REST API sungguhan?

---

## 9. Ringkasan Cepat (Cheat Sheet)

1. Setiap pemanggilan data asinkron punya **3 kondisi UI wajib:** `loading`, `data`, dan `error`.
2. **`delay(ms)`** (`new Promise((resolve) => setTimeout(resolve, ms))`) berguna untuk mensimulasikan jeda jaringan.
3. **`throw new Error("pesan")`** di dalam fungsi `async` otomatis melempar error ke blok **`catch`**.
4. Selalu **reset `error = null`** dan nyalakan **`loading = true`** sebelum memulai request baru.
5. Selalu matikan **`loading = false`** di dalam blok **`finally`** agar tidak pernah macet saat error.
6. Di `fetch(url)` asli: wajib cek **`if (!response.ok)`** dan wajib **`await response.json()`**.
7. Struktur `try / catch / finally` antara `fetch` palsu dan `fetch` asli **100% sama**!

---

## Kunci Jawaban & Penjelasan Latihan

### Kunci Jawaban Level 1
```js
const delay = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

const cekKoneksi = async () => {
  console.log("Menghubungi server kurs...");
  await delay(500);
  console.log("Terhubung!");
};

cekKoneksi();
```

### Kunci Jawaban Level 2
```js
const delay = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

const dataKurs = {
  USD: { mataUang: "Dolar AS", rupiah: 15800 },
  EUR: { mataUang: "Euro", rupiah: 17100 },
  JPY: { mataUang: "Yen Jepang", rupiah: 105 }
};

const fetchKursPalsu = async (kode) => {
  await delay(600);
  const kunci = kode.trim().toUpperCase();
  const hasil = dataKurs[kunci];
  if (!hasil) {
    throw new Error(`Kode mata uang "${kode}" tidak dikenal.`);
  }
  return hasil;
};

const uji = async () => {
  try {
    console.log(await fetchKursPalsu("usd"));
  } catch (err) {
    console.log("Error:", err.message);
  }

  try {
    console.log(await fetchKursPalsu("ABC"));
  } catch (err) {
    console.log("Error:", err.message);
  }
};

uji();
```

### Kunci Jawaban Level 3
```js
const konversiKeRupiah = async (kode, jumlahAsing) => {
  let loading = true;
  console.log(`\nLoading... Mengambil kurs ${kode}`);

  try {
    const data = await fetchKursPalsu(kode);
    const totalRupiah = data.rupiah * jumlahAsing;
    console.log(
      `${jumlahAsing} ${kode.toUpperCase()} (${data.mataUang}) = Rp${totalRupiah.toLocaleString("id-ID")}`
    );
  } catch (err) {
    console.log("Gagal:", err.message);
  } finally {
    loading = false;
    console.log("Proses cek kurs selesai.");
  }
};

const jalankan = async () => {
  await konversiKeRupiah("USD", 100);
  await konversiKeRupiah("XYZ", 50);
};

jalankan();
```

### Kunci Jawaban Cek Pemahaman (Nomor 1–4)
1. Agar pengguna selalu mendapat kejelasan visual: tahu aplikasi sedang bekerja (`loading`), melihat hasil ketika sukses (`data`), dan mendapat pesan ramah ketika gagal (`error`).
2. Jika terjadi error di baris atasnya, `setLoading(false)` dilewati sehingga aplikasi akan terjebak menampilkan `"Loading..."` selamanya.
3. Promise dari fungsi `async` tersebut menjadi `rejected`, sehingga eksekusi langsung loncat ke blok `catch (err)` dengan `err.message` berisi `"Kota tidak ditemukan"`.
4. (1) Mengecek `if (!response.ok)` untuk menangkap error HTTP seperti 404/500, dan (2) memanggil `await response.json()` untuk mengubah teks JSON menjadi object/array JS.
