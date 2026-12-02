# Materi 12: Asynchronous (`callback`, `Promise`, `async/await`, `try/catch`)

> **Studi Kasus Utama:** Memesan makanan di restoran (menunggu pesanan, bisa berhasil atau gagal karena stok habis) — lengkap dengan evolusi dari *callback hell* ke *Promise*, lalu ke *async/await*.

---

## 1. Gambaran Besar

Di materi-materi sebelumnya, semua data sudah langsung tersedia di dalam file kode kita sehingga langsung selesai dalam sekejap. Tapi di dunia nyata, data disimpan di **server (REST API)** yang berada di komputer lain lewat internet—butuh waktu tunggu (misalnya 0,5 sampai 3 detik) untuk mengambilnya, dan proses itu bisa berhasil atau gagal jika koneksi putus.

Konsep **Asynchronous** (`Promise`, `async/await`, dan `try/catch`) menyelesaikan masalah menunggu proses yang lama **tanpa membuat aplikasi web membeku (*freeze*)**, sekaligus menangani kondisi berhasil maupun error dengan rapi. Kalau kamu tidak paham materi ini, kamu tidak akan bisa mengambil data dari API menggunakan `fetch` di React dan akan sering melihat tulisan aneh `Promise { <pending> }` di console.

---

## 2. Analogi Dunia Nyata

Bayangkan kamu sedang **memesan makanan di sebuah restoran cepat saji**.

- **Cara Synchronous (Saling Tunggu / Antre Kaku):** Kamu memesan ayam bakar di kasir, lalu kamu **berdiri mematung di depan kasir selama 15 menit** sampai ayamnya matang. Selama 15 menit itu, kasir tidak bisa melayani pelanggan lain di belakangmu—restoran jadi macet total (aplikasi nge-freeze!).
- **Cara Asynchronous (Tidak Saling Menghentikan):** Setelah memesan, kasir memberimu sebuah **buzzer (alat getar nomor antrean)** lalu kamu duduk manis sambil main HP. Kasir pun tetap bisa melayani pelanggan lain!
- **Buzzer nomor antrean itulah `Promise` (Janji).** Ia punya 3 kemungkinan status:
  1. **Pending (Menunggu):** Buzzer masih diam karena makanan sedang dimasak di dapur.
  2. **Resolved / Fulfilled (Berhasil):** Buzzer berbunyi, makanan matang dan diantar ke mejamu!
  3. **Rejected (Gagal):** Pelayan datang dan minta maaf, *"Maaf kak, stok ayamnya barusan habis!"*
- **`try / catch`** adalah rencana cadanganmu: kamu mencoba (`try`) menikmati pesanan di restoran itu; kalau ternyata gagal karena stok habis (`catch`), kamu menanganinya dengan tenang (misalnya tampilkan pesan error ramah), bukan panik atau crash!

Kita akan terus memakai analogi memesan makanan di restoran ini sepanjang materi.

---

## 3. Konsep Inti, Langkah demi Langkah

> **Bagian ini memang sering bikin bingung.** Asynchronous adalah lompatan cara berpikir pertama yang agak berbeda dari kode biasa. Baca pelan-pelan—begitu kamu paham alurnya, `fetch` API di React nanti akan terasa sangat mudah!

Sebelum menulis kode, kenali dulu 4 istilah teknis yang akan kita pakai:

- **`setTimeout(fungsi, milidetik)`:** Fungsi bawaan JavaScript untuk menunda eksekusi selama waktu tertentu (`1000` milidetik = `1` detik). Kita memakainya untuk mensimulasikan waktu tunggu dapur/server.
- **Callback Hell:** Kondisi saat beberapa proses asinkron berbasis callback (Materi 10) ditulis bersarang bertumpuk ke dalam sehingga bentuknya miring seperti piramida dan susah dibaca.
- **Promise:** Object "janji" yang memiliki dua tombol hasil: `resolve(data)` jika berhasil, dan `reject(pesanError)` jika gagal.
- **`async` & `await`:** Cara modern memakai Promise agar bisa ditulis lurus baris per baris (tidak bersarang). `await` artinya *"tunggu Promise ini selesai dulu"*, dan **hanya boleh ditulis di dalam fungsi berlabel `async`**.

---

### Langkah A: Melihat Sifat Asynchronous dengan `setTimeout`

Coba tebak urutan `console.log` di bawah ini sebelum melihat outputnya:

```js
console.log("1. Pelanggan memesan makanan");

setTimeout(() => {
  console.log("2. Makanan matang dan diantar! (setelah 2 detik)");
}, 2000);

console.log("3. Pelanggan main HP sambil menunggu");
```

Penjelasan baris per baris:
- Baris 1: Langsung tercetak pertama.
- Baris 3–5: `setTimeout` menitipkan callback ke "dapur" dengan timer 2 detik (`2000` ms). JavaScript **tidak berhenti mematung** di sini; ia langsung lanjut ke baris berikutnya!
- Baris 7: Langsung tercetak kedua, sebelum makanan matang.
- Setelah 2 detik berlalu, barulah Baris 4 tercetak!

Output di console:
```text
1. Pelanggan memesan makanan
3. Pelanggan main HP sambil menunggu
2. Makanan matang dan diantar! (setelah 2 detik)
```

---

### Langkah B: Evolusi 1 — Cara Lama Pakai Callback (dan Kenapa Muncul *Callback Hell*)

Bayangkan proses di restoran ada 3 langkah yang **harus berurutan**:
1. Terima pesanan (1 detik) -> 2. Masak makanan (1 detik) -> 3. Antar ke meja (1 detik).

Jika kita pakai callback biasa (Materi 10), kodenya akan bersarang seperti ini:

```js
// CONTOH CALLBACK HELL (susah dibaca jika makin banyak langkah!)
setTimeout(() => {
  console.log("1. Pesanan diterima kasir...");

  setTimeout(() => {
    console.log("2. Koki selesai memasak...");

    setTimeout(() => {
      console.log("3. Pelayan mengantar makanan ke meja!");
    }, 1000);
  }, 1000);
}, 1000);
```

Output di console (muncul bertahap tiap 1 detik):
```text
1. Pesanan diterima kasir...
2. Koki selesai memasak...
3. Pelayan mengantar makanan ke meja!
```

Lihat bentuknya: baru 3 langkah saja sudah menjorok ke kanan! Bayangkan kalau ada 6 langkah ditambah penanganan error di tiap langkah—itulah yang disebut **Callback Hell**!

---

### Langkah C: Evolusi 2 — `Promise` dengan `.then()` dan `.catch()`

Untuk mengatasi *callback hell*, JavaScript memperkenalkan **Promise** (buzzer nomor antrean):

```js
// Fungsi yang mengembalikan sebuah Promise (buzzer)
const pesanMakanan = (namaMenu, stokTersedia) => {
  return new Promise((resolve, reject) => {
    console.log(`Memproses pesanan: ${namaMenu}...`);

    setTimeout(() => {
      if (stokTersedia) {
        resolve(`${namaMenu} sudah matang dan siap disantap!`); // Berhasil!
      } else {
        reject(`Maaf, stok ${namaMenu} sedang habis!`); // Gagal!
      }
    }, 1500);
  });
};

// Memakai Promise dengan .then() (berhasil) dan .catch() (gagal)
pesanMakanan("Nasi Goreng Spesial", true)
  .then((hasil) => {
    console.log("BERHASIL:", hasil);
  })
  .catch((error) => {
    console.log("GAGAL:", error);
  });
```

Penjelasan baris per baris:
- Baris 2–13: `pesanMakanan` membuat dan mengembalikan `new Promise((resolve, reject) => { ... })`.
- Baris 8: Jika `stokTersedia` bernilai `true`, kita panggil `resolve(...)` untuk mengirim hasil sukses.
- Baris 10: Jika `false`, kita panggil `reject(...)` untuk mengirim pesan kegagalan.
- Baris 18–20: `.then((hasil) => ...)` otomatis berjalan jika Promise memanggil `resolve`.
- Baris 21–23: `.catch((error) => ...)` otomatis berjalan jika Promise memanggil `reject`.

Output di console:
```text
Memproses pesanan: Nasi Goreng Spesial...
BERHASIL: Nasi Goreng Spesial sudah matang dan siap disantap!
```
*(Kalau argumen kedua diubah menjadi `false`, yang muncul adalah `GAGAL: Maaf, stok Nasi Goreng Spesial sedang habis!`.)*

---

### Langkah D: Evolusi 3 — `async/await` + `try/catch/finally` (Cara Paling Modern!)

Di proyek React modern, kita hampir selalu memakai **`async/await`** karena cara membacanya jauh lebih manusiawi (lurus dari atas ke bawah) dibandingkan rantai `.then().then().catch()`.

```js
// Menggunakan fungsi pesanMakanan yang sama dari Langkah C
const pesanMakanan = (namaMenu, stokTersedia) => {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      if (stokTersedia) {
        resolve(`${namaMenu} sudah matang!`);
      } else {
        reject(`Maaf, stok ${namaMenu} habis!`);
      }
    }, 1000);
  });
};

// Wajib beri kata 'async' sebelum parameter agar boleh memakai 'await' di dalamnya!
const jalankanPesanan = async () => {
  console.log("Status: Loading... (menunggu dapur)");

  try {
    // 'await' menunggu sampai Promise selesai lalu langsung mengambil hasilnya!
    const hasil = await pesanMakanan("Ayam Bakar", false);
    console.log("BERHASIL:", hasil);
  } catch (error) {
    // Jika Promise gagal (reject), kode langsung loncat ke blok catch ini!
    console.log("GAGAL:", error);
  } finally {
    // Blok finally SELALU jalan, entah berhasil maupun gagal!
    console.log("Status: Selesai memuat (Loading dimatikan).");
  }
};

jalankanPesanan();
```

Penjelasan baris per baris:
- Baris 15: Kata kunci `async` menandai bahwa fungsi ini mengandung proses asinkron.
- Baris 18–21: Di dalam `try`, `await pesanMakanan(...)` menunggu 1 detik. Jika berhasil, hasilnya langsung masuk ke `const hasil`. Jika gagal (`reject`), Baris 21 dilewati dan langsung loncat ke `catch`.
- Baris 22–24: `catch (error)` menangkap pesan error dari `reject(...)` agar program tidak crash.
- Baris 25–27: `finally` selalu dieksekusi di akhir—sangat cocok di React untuk mematikan spinner `"Loading..."`!

Output di console:
```text
Status: Loading... (menunggu dapur)
GAGAL: Maaf, stok Ayam Bakar habis!
Status: Selesai memuat (Loading dimatikan).
```

---

## 4. Studi Kasus Utama: Evolusi Sistem Pesanan Restoran

**Situasi:**
Kamu sedang membuat simulasi alur pemesanan restoran **"WarungNusantara"** yang memiliki 3 tahap berurutan: **1) Cek Stok Menu**, **2) Masak di Dapur**, dan **3) Antar ke Meja**. Jika stok menu habis, proses harus berhenti di Tahap 1 dan menampilkan pesan gagal yang ramah. Mari lihat evolusi cara menyelesaikannya dari Promise berantai hingga versi paling rapi dengan `async/await` + `try/catch`.

---

### Tahap 1: Versi Promise Berantai (`.then` & `.catch`)

```js
const stokDapur = {
  "Nasi Goreng": 3,
  "Sate Ayam": 0
};

const cekStok = (menu) =>
  new Promise((resolve, reject) => {
    setTimeout(() => {
      if (stokDapur[menu] > 0) {
        resolve(`Stok ${menu} tersedia (${stokDapur[menu]} porsi).`);
      } else {
        reject(`Maaf, stok ${menu} sudah habis!`);
      }
    }, 800);
  });

const masakMenu = (menu) =>
  new Promise((resolve) => {
    setTimeout(() => {
      resolve(`${menu} selesai dimasak koki.`);
    }, 800);
  });

// Pemanggilan dengan Promise .then() berantai
cekStok("Nasi Goreng")
  .then((infoStok) => {
    console.log("1.", infoStok);
    return masakMenu("Nasi Goreng");
  })
  .then((infoMasak) => {
    console.log("2.", infoMasak);
  })
  .catch((err) => {
    console.log("ERROR:", err);
  });
```

---

### Tahap 2: Versi Lebih Rapi & Lengkap dengan `async/await` + `try/catch` (Siap Jalan)

Sekarang bandingkan betapa jauh lebih bersih dan mudah dibacanya saat kita menulis alur 3 tahap tersebut (plus menangani sukses & gagal) dengan **`async/await`**.

Kamu bisa langsung menjalankan kode ini di browser console atau Node.js:

```js
// 1. Database stok restoran
const stokDapur = {
  "Nasi Goreng": 3,
  "Sate Ayam": 0,
  "Es Teh Manis": 10
};

// 2. Tiga fungsi asinkron (masing-masing mengembalikan Promise)
const cekStok = (menu) => {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      const jumlahStok = stokDapur[menu] ?? 0;
      if (jumlahStok > 0) {
        resolve(`Stok ${menu} aman (${jumlahStok} porsi).`);
      } else {
        reject(`Maaf, stok ${menu} sedang habis!`);
      }
    }, 600);
  });
};

const masakMenu = (menu) => {
  return new Promise((resolve) => {
    setTimeout(() => {
      resolve(`${menu} sudah matang dan harum!`);
    }, 600);
  });
};

const antarKeMeja = (menu, nomorMeja) => {
  return new Promise((resolve) => {
    setTimeout(() => {
      resolve(`${menu} berhasil diantar ke Meja ${nomorMeja}. Selamat makan!`);
    }, 600);
  });
};

// 3. Fungsi utama dengan async/await + try/catch/finally (SUPER RAPI!)
const prosesPesanan = async (menu, nomorMeja) => {
  console.log(`\n=== Memesan "${menu}" untuk Meja ${nomorMeja} ===`);
  let sedangLoading = true;
  console.log(`Loading: ${sedangLoading}`);

  try {
    const tahap1 = await cekStok(menu);
    console.log("Tahap 1:", tahap1);

    const tahap2 = await masakMenu(menu);
    console.log("Tahap 2:", tahap2);

    const tahap3 = await antarKeMeja(menu, nomorMeja);
    console.log("Tahap 3:", tahap3);
  } catch (pesanError) {
    console.log("[PESANAN DIBATALKAN]", pesanError);
  } finally {
    sedangLoading = false;
    console.log(`Loading: ${sedangLoading} (proses selesai)`);
  }
};

// 4. Jalankan simulasi: 1 berhasil (Nasi Goreng), lalu 1 gagal (Sate Ayam)
const mulaiSimulasi = async () => {
  await prosesPesanan("Nasi Goreng", 5);
  await prosesPesanan("Sate Ayam", 7);
};

mulaiSimulasi();
```

Output di console (muncul bertahap):
```text

=== Memesan "Nasi Goreng" untuk Meja 5 ===
Loading: true
Tahap 1: Stok Nasi Goreng aman (3 porsi).
Tahap 2: Nasi Goreng sudah matang dan harum!
Tahap 3: Nasi Goreng berhasil diantar ke Meja 5. Selamat makan!
Loading: false (proses selesai)

=== Memesan "Sate Ayam" untuk Meja 7 ===
Loading: true
[PESANAN DIBATALKAN] Maaf, stok Sate Ayam sedang habis!
Loading: false (proses selesai)
```

Perhatikan betapa jelasnya alur `Sate Ayam`: begitu Tahap 1 (`cekStok`) gagal, Tahap 2 (`masakMenu`) dan Tahap 3 (`antarKeMeja`) **otomatis dilewati** dan langsung masuk ke `catch`, lalu `finally` tetap mematikan `Loading`!

---

## 5. Kesalahan Umum yang Sering Dialami Pemula

### Kesalahan 1: Lupa Menulis `await` Saat Memanggil Fungsi Promise

**Bagian ini memang sering bikin bingung.**

**Kode yang salah:**
```js
const ambilData = async () => {
  return "Nasi Goreng";
};

const jalankan = async () => {
  const makanan = ambilData(); // Lupa await!
  console.log("Hasil:", makanan);
};

jalankan();
```

**Hasil yang keliru:**
```text
Hasil: Promise { 'Nasi Goreng' }
```

**Penyebab:**
Setiap fungsi `async` selalu mengembalikan **Promise** (buzzernya), bukan langsung datanya. Tanpa `await`, kamu cuma mencetak buzzernya!

**Versi yang benar:**
Tambahkan `await` di depannya:
```js
const jalankan = async () => {
  const makanan = await ambilData();
  console.log("Hasil:", makanan); // Output: Hasil: Nasi Goreng
};
```

---

### Kesalahan 2: Memakai `await` Tapi Lupa Menulis `async` di Fungsinya

**Kode yang salah:**
```js
const ambilMenu = () => {
  const data = await cekStok("Nasi Goreng"); // Lupa async sebelum ()!
  console.log(data);
};
```

**Hasil error:**
```text
SyntaxError: await is only valid in async functions
```

**Versi yang benar:**
Selalu tambahkan kata `async` di depan parameter fungsi:
```js
const ambilMenu = async () => {
  const data = await cekStok("Nasi Goreng");
  console.log(data);
};
```

---

### Kesalahan 3: Lupa `try / catch` Saat Memakai `await`

**Kode yang salah:**
```js
const pesan = async () => {
  const hasil = await cekStok("Sate Ayam"); // Reject! Tapi tidak ada catch!
  console.log(hasil);
};
```

**Hasil error:**
```text
UnhandledPromiseRejection: Maaf, stok Sate Ayam sedang habis!
```

**Penyebab:**
Kalau Promise gagal dan tidak ada `try/catch`, error-nya lepas liar dan bisa menghentikan program.

**Versi yang benar:**
Selalu bungkus `await` dengan `try { ... } catch (error) { ... }`.

---

### Kesalahan 4: Lupa Mengecek `response.ok` Saat Memakai `fetch` API

*(Bekal penting untuk REST API nanti!)* Saat memakai `fetch(url)`, jika server membalas status `404 Not Found`, `fetch` **tidak otomatis loncat ke `catch`**. Biasakan mengecek `if (!response.ok) throw new Error("Gagal mengambil data");` di dalam `try`.

---

## 6. Hubungan dengan React dan API

Inilah pola nyata yang akan kamu tulis berkali-kali di React saat mengambil data dari REST API menggunakan `fetch`, `async/await`, dan `try/catch/finally`:

```jsx
import { useState } from "react";

function DaftarMenuRestoran() {
  const [menu, setMenu] = useState([]);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);

  const ambilMenuDariApi = async () => {
    setLoading(true);
    setError(null);

    try {
      const response = await fetch("https://api.contoh-restoran.com/menu");
      if (!response.ok) {
        throw new Error("Gagal mengambil daftar menu dari server.");
      }

      const data = await response.json(); // Tunggu proses ubah JSON menjadi data JS
      setMenu(data);
    } catch (err) {
      setError(err.message);
    } finally {
      // Berhasil maupun gagal, matikan status loading!
      setLoading(false);
    }
  };

  return (
    <div className="p-4 space-y-2">
      <button onClick={ambilMenuDariApi} className="px-3 py-1 bg-blue-600 text-white rounded">
        Muat Menu
      </button>
      {loading && <p>Sedang memuat menu...</p>}
      {error && <p className="text-red-500">{error}</p>}
      <ul>
        {menu.map((item) => (
          <li key={item.id}>{item.nama}</li>
        ))}
      </ul>
    </div>
  );
}
```

Semua yang kamu pelajari hari ini (`async`, `await`, `try`, `catch`, `finally`) langsung menjadi tulang punggung integrasi API di React!

---

## 7. Latihan Bertingkat

Untuk latihan ini, kita pakai kasus baru: **Aplikasi Dompet Digital ("DompetKilat")** untuk proses top-up dan pembayaran saldo.

Coba kerjakan sendiri dulu di console browser atau Node.js sebelum membuka petunjuk dan kunci jawaban di bawah!

### Level 1 (Mudah — Meniru Contoh)
Buat fungsi `delay(ms)` yang mengembalikan `Promise` dan selesai (`resolve`) setelah `ms` milidetik (menggunakan `setTimeout`).
Lalu buat fungsi `async` bernama `mulaiAplikasi()` yang mencetak:
1. `"Membuka DompetKilat..."`
2. Tunggu `1000` ms (`await delay(1000)`)
3. `"Selamat datang di DompetKilat!"`

<details>
<summary>Klik untuk melihat petunjuk Level 1</summary>

```js
const delay = (ms) => new Promise((resolve) => setTimeout(resolve, ms));
```
Lalu panggil `await delay(1000);` di dalam `const mulaiAplikasi = async () => { ... };`.

</details>

---

### Level 2 (Sedang — Mengubah dan Menggabungkan)
Buat fungsi `bayarTagihan(saldo, nominal)` yang mengembalikan `Promise` (dengan jeda `1000` ms):
- Jika `saldo >= nominal`, panggil `resolve` dengan pesan: `"Pembayaran Rp[nominal] berhasil! Sisa saldo: Rp[saldo - nominal]"`.
- Jika `saldo < nominal`, panggil `reject` dengan pesan: `"Gagal! Saldo tidak cukup."`.

Panggil fungsi tersebut menggunakan **`async/await` + `try/catch`** untuk dua kasus:
1. `bayarTagihan(100000, 45000)` (berhasil)
2. `bayarTagihan(20000, 50000)` (gagal)

<details>
<summary>Klik untuk melihat petunjuk Level 2</summary>

Di dalam `new Promise((resolve, reject) => { setTimeout(() => { if (saldo >= nominal) { resolve(...); } else { reject(...); } }, 1000); })`. Bungkus pemanggilannya dengan `try { ... } catch (err) { ... }`.

</details>

---

### Level 3 (Menantang — Memecahkan Masalah Sendiri)
Kembangkan **DompetKilat** menjadi 2 tahap berurutan:
1. `verifikasiPin(pin)`: mengembalikan Promise (500 ms). Jika `pin === "1234"`, `resolve("PIN benar.")`. Jika salah, `reject("PIN salah! Transaksi dibatalkan.")`.
2. `transferDana(tujuan, nominal)`: mengembalikan Promise (500 ms). Jika `nominal > 0`, `resolve("Berhasil transfer Rp[nominal] ke [tujuan].")`. Jika tidak, `reject("Nominal transfer tidak valid.")`.
3. Buat fungsi `async` bernama `prosesTransfer(pin, tujuan, nominal)` dengan `try / catch / finally` yang menjalankan `verifikasiPin` dulu, baru `transferDana`, lalu di `finally` selalu mencetak `"Sesi transaksi ditutup."`.
4. Uji dengan PIN benar (`"1234"`, `"Dina"`, `50000`) dan PIN salah (`"0000"`, `"Dina"`, `50000`).

<details>
<summary>Klik untuk melihat petunjuk Level 3</summary>

Di dalam `try`:
```js
const hasilPin = await verifikasiPin(pin);
console.log(hasilPin);
const hasilTransfer = await transferDana(tujuan, nominal);
console.log(hasilTransfer);
```
Jika PIN salah, `transferDana` otomatis tidak akan dijalankan dan langsung loncat ke `catch`.

</details>

---

## 8. Cek Pemahaman

Jawablah 5 pertanyaan berikut tanpa menjalankan kodenya terlebih dahulu:

1. **Apa urutan angka yang akan tercetak di console?**
   ```js
   console.log("A");
   setTimeout(() => console.log("B"), 0);
   console.log("C");
   ```

2. **Apa yang akan tercetak jika kita lupa menulis `await` pada kode di bawah ini?**
   ```js
   const sapa = async () => "Halo!";
   console.log(sapa());
   ```

3. **Sebutkan 3 status yang dimiliki oleh sebuah `Promise`!**

4. **Kapan blok `finally` di dalam `try / catch / finally` dijalankan, dan apa gunanya di React?**

5. **Jelaskan dengan kata-katamu sendiri:**
   Mengapa kita beralih dari *callback bersarang (callback hell)* ke `Promise` dan `async/await`?

---

## 9. Ringkasan Cepat (Cheat Sheet)

1. **Asynchronous** memungkinkan proses yang butuh waktu (timer, ambil data API) berjalan tanpa membekukan aplikasi.
2. **Promise** adalah "janji" hasil proses asinkron dengan 3 status: **`pending`** (menunggu), **`fulfilled/resolved`** (berhasil), dan **`rejected`** (gagal).
3. Cara lama pakai callback bersarang menimbulkan **callback hell** yang sulit dibaca.
4. **`async/await`** adalah cara paling bersih untuk memakai Promise agar terbaca lurus baris per baris.
5. **`await`** hanya boleh dipakai di dalam fungsi berlabel **`async`**.
6. Selalu bungkus `await` dengan **`try { ... } catch (error) { ... }`** untuk menangkap kegagalan secara aman.
7. Blok **`finally`** selalu berjalan di akhir (baik sukses maupun gagal)—ideal untuk mematikan status `loading` di React.

---

## Kunci Jawaban & Penjelasan Latihan

> Pastikan kamu sudah mencoba mengerjakan sendiri sebelum melihat bagian ini ya!

### Kunci Jawaban Level 1
```js
const delay = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

const mulaiAplikasi = async () => {
  console.log("Membuka DompetKilat...");
  await delay(1000);
  console.log("Selamat datang di DompetKilat!");
};

mulaiAplikasi();
```
**Penjelasan:** `delay(1000)` mengembalikan Promise yang baru `resolve` setelah 1 detik. Dengan `await`, baris ketiga menunggu tepat 1 detik sebelum dicetak.

---

### Kunci Jawaban Level 2
```js
const bayarTagihan = (saldo, nominal) => {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      if (saldo >= nominal) {
        resolve(`Pembayaran Rp${nominal} berhasil! Sisa saldo: Rp${saldo - nominal}`);
      } else {
        reject("Gagal! Saldo tidak cukup.");
      }
    }, 1000);
  });
};

const ujiPembayaran = async () => {
  try {
    const sukses = await bayarTagihan(100000, 45000);
    console.log(sukses);
  } catch (err) {
    console.log(err);
  }

  try {
    const gagal = await bayarTagihan(20000, 50000);
    console.log(gagal);
  } catch (err) {
    console.log(err);
  }
};

ujiPembayaran();
// Output:
// Pembayaran Rp45000 berhasil! Sisa saldo: Rp55000
// Gagal! Saldo tidak cukup.
```
**Penjelasan:** Transaksi pertama masuk `resolve` dan tercetak di `try`, sedangkan transaksi kedua masuk `reject` dan tertangkap dengan aman di `catch`.

---

### Kunci Jawaban Level 3
```js
const verifikasiPin = (pin) => {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      if (pin === "1234") {
        resolve("PIN benar.");
      } else {
        reject("PIN salah! Transaksi dibatalkan.");
      }
    }, 500);
  });
};

const transferDana = (tujuan, nominal) => {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      if (nominal > 0) {
        resolve(`Berhasil transfer Rp${nominal} ke ${tujuan}.`);
      } else {
        reject("Nominal transfer tidak valid.");
      }
    }, 500);
  });
};

const prosesTransfer = async (pin, tujuan, nominal) => {
  console.log(`\n--- Transfer ke ${tujuan} (Rp${nominal}) ---`);
  try {
    const hasilPin = await verifikasiPin(pin);
    console.log(hasilPin);

    const hasilTransfer = await transferDana(tujuan, nominal);
    console.log(hasilTransfer);
  } catch (err) {
    console.log("ERROR:", err);
  } finally {
    console.log("Sesi transaksi ditutup.");
  }
};

const jalankan = async () => {
  await prosesTransfer("1234", "Dina", 50000);
  await prosesTransfer("0000", "Dina", 50000);
};

jalankan();
// Output:
// --- Transfer ke Dina (Rp50000) ---
// PIN benar.
// Berhasil transfer Rp50000 ke Dina.
// Sesi transaksi ditutup.
//
// --- Transfer ke Dina (Rp50000) ---
// ERROR: PIN salah! Transaksi dibatalkan.
// Sesi transaksi ditutup.
```
**Penjelasan:** Saat PIN salah, `verifikasiPin` melakukan `reject`, sehingga `transferDana` tidak pernah dijalankan dan eksekusi langsung masuk ke `catch`, diikuti `finally`.

---

### Kunci Jawaban Cek Pemahaman (Nomor 1–4)
1. **`A` -> `C` -> `B`** — meskipun waktunya `0` ms, `setTimeout` tetap bersifat asinkron sehingga masuk antrean setelah kode sinkron (`A` dan `C`) selesai.
2. **`Promise { 'Halo!' }`** — karena fungsi `async` selalu mengembalikan Promise, dan kita lupa memakai `await` untuk mengambil isinya.
3. **`pending`** (sedang diproses), **`fulfilled` / `resolved`** (berhasil), dan **`rejected`** (gagal).
4. `finally` **selalu dijalankan** di akhir, baik proses di `try` berhasil maupun gagal masuk `catch`. Di React, ini berguna untuk mematikan state `loading` (`setLoading(false)`).
