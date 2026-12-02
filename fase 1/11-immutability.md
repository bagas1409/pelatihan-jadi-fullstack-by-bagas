# Materi 11: Immutability (Kenapa Membuat Data Baru, Bukan Mengubah yang Lama)

> **Studi Kasus Utama:** Riwayat perubahan (*undo*) pada keranjang belanja, sekaligus melihat jelas kenapa mengubah data langsung membuat tampilan React tidak ter-update.

---

## 1. Gambaran Besar

Di materi-materi sebelumnya, kita berkali-kali diingatkan: *"Jangan ubah array asli, buat salinan baru pakai `[...lama]`!"* Mungkin kamu sempat bertanya dalam hati, *"Ribet amat sih, kenapa nggak langsung diubah saja pakai `.push()` atau `obj.nama = 'Baru'`?"*

**Immutability** (prinsip tidak mengubah data lama secara langsung, melainkan selalu membuat data baru) adalah aturan paling penting saat kamu bekerja dengan **state di React**. Kalau kamu tidak paham konsep ini, kamu akan mengalami bug paling klasik dan bikin frustrasi di React: data di console kelihatannya sudah berubah, tapi **tampilan di layar diam saja dan tidak mau ter-update**, serta fitur seperti *Undo* (kembali ke versi sebelumnya) menjadi mustahil dibuat.

---

## 2. Analogi Dunia Nyata

Bayangkan sebuah **papan pengumuman digital di kasir** yang dijaga oleh seorang **petugas pengecek stiker** (ini adalah **React**), dan daftar belanja dicatat di **kertas berstiker nomor seri**.

- Kamu mulai dengan daftar keranjang belanja di kertas bernomor stiker **`#001`**.
- **Cara Mutasi (Mengubah Langsung):** Saat pelanggan menambah 1 barang, kamu langsung mencoret-coret dan menulis tambahannya di kertas **`#001`** itu juga. Ada dua masalah besar:
  1. Kalau pelanggan bilang *"Eh, batalin yang barusan (Undo)!"*, kamu bingung karena versi sebelumnya sudah hilang tertimpa.
  2. Petugas React itu super sibuk—dia **tidak membaca seluruh isi kertas**; dia hanya mengecek **nomor stikernya**. Karena stikernya masih **`#001`**, React berpikir, *"Oh, masih kertas yang sama, berarti nggak ada perubahan!"* Akhirnya **layar tidak digambar ulang**!
- **Cara Immutable (Membuat Versi Baru):** Saat pelanggan menambah barang, kamu menyalin isinya ke **kertas baru bernomor stiker `#002`** lalu menulis barang tambahan di sana. Hasilnya:
  1. Kertas `#001` masih utuh, jadi fitur **Undo** tinggal mengambil kembali kertas `#001`!
  2. Petugas React melihat stiker berubah dari `#001` menjadi `#002`, sehingga ia langsung tahu ada perubahan dan **segera memperbarui tampilan layar**!

Kita akan terus memakai analogi kertas berstiker nomor seri ini sepanjang materi.

---

## 3. Konsep Inti, Langkah demi Langkah

Sebelum menulis kode, mari kenali 3 istilah teknis penting:

- **Mutasi (*Mutation*):** Mengubah isi array atau object secara langsung di tempat (contoh: `.push()`, `.pop()`, `.splice()`, `.sort()` tanpa salinan, atau `user.nama = "Baru"`).
- **Immutability (*Immutable*):** Prinsip **tidak mengubah data lama**; setiap kali ada perubahan, kita selalu membuat array atau object **baru** menggunakan spread (`...`), `map`, atau `filter`.
- **Referensi (*Reference* / Nomor Stiker Memori):** Di JavaScript, saat kamu membandingkan dua array/object dengan `===`, JavaScript **membandingkan nomor stiker memorinya**, bukan isinya!

---

### Langkah A: Membuktikan Cara JavaScript (dan React) Mengecek Perubahan

> **Bagian ini memang sering bikin bingung.** Coba perhatikan hasil `===` di bawah ini baik-baik—inilah rahasia di balik cara kerja React!

```js
// 1. Cara MUTASI (mengubah langsung dengan .push)
const keranjangMutasi = ["Kopi"];
const referensiLama = keranjangMutasi;

keranjangMutasi.push("Roti"); // Mencoret kertas #001 langsung!

console.log("Isi keranjangMutasi :", keranjangMutasi);
console.log("Nomor stikernya sama?", referensiLama === keranjangMutasi); // TRUE!

// 2. Cara IMMUTABLE (membuat array baru dengan spread)
const keranjangLama = ["Kopi"];
const keranjangBaru = [...keranjangLama, "Roti"]; // Kertas baru #002!

console.log("Isi keranjangLama   :", keranjangLama);
console.log("Isi keranjangBaru   :", keranjangBaru);
console.log("Nomor stikernya sama?", keranjangLama === keranjangBaru); // FALSE!
```

Penjelasan baris per baris:
- Baris 2–5: `keranjangMutasi.push("Roti")` memang menambahkan `"Roti"`, tapi tetap di kertas/loker memori yang sama.
- Baris 8: `referensiLama === keranjangMutasi` bernilai **`true`**! Inilah sebabnya React mengira *"Tidak ada perubahan"* dan **tidak meng-update layar**!
- Baris 11–12: `[...keranjangLama, "Roti"]` membuat array baru di loker memori yang baru.
- Baris 16: `keranjangLama === keranjangBaru` bernilai **`false`**! React langsung melihat nomor stikernya berbeda dan **langsung menggambar ulang layar**!

Output di console:
```text
Isi keranjangMutasi : [ 'Kopi', 'Roti' ]
Nomor stikernya sama? true
Isi keranjangLama   : [ 'Kopi' ]
Isi keranjangBaru   : [ 'Kopi', 'Roti' ]
Nomor stikernya sama? false
```

---

### Langkah B: 4 Jurus Wajib Immutable (Pengganti Mutasi)

Simpan baik-baik 4 pola ini, karena kamu akan memakainya terus-menerus di React:

```js
const keranjang = [
  { id: 1, nama: "Kopi", qty: 1 },
  { id: 2, nama: "Roti", qty: 2 }
];

// JURUS 1: TAMBAH item (pakai spread, BUKAN .push())
const setelahTambah = [...keranjang, { id: 3, nama: "Susu", qty: 1 }];

// JURUS 2: HAPUS item (pakai filter, BUKAN .splice())
const setelahHapus = keranjang.filter((item) => item.id !== 1);

// JURUS 3: UPDATE 1 item di dalam array (pakai map + spread)
const setelahUpdate = keranjang.map((item) => {
  if (item.id === 2) {
    return { ...item, qty: item.qty + 1 }; // Buat object baru untuk Roti
  }
  return item; // Item lain biarkan tetap sama
});

// JURUS 4: UPDATE object biasa (pakai spread)
const user = { nama: "Dina", tema: "terang" };
const userBaru = { ...user, tema: "gelap" };

console.log("1. Tambah :", setelahTambah);
console.log("2. Hapus  :", setelahHapus);
console.log("3. Update :", setelahUpdate);
console.log("4. Object :", userBaru);
console.log("Cek keranjang asli tetap utuh:", keranjang);
```

Penjelasan baris per baris:
- Baris 7: Menambah `"Susu"` dengan `[...keranjang, itemBaru]` -> menghasilkan array baru.
- Baris 10: Menghapus item dengan `id === 1` memakai `filter` (`item.id !== 1`, ambil semua *kecuali* yang id-nya 1) -> menghasilkan array baru.
- Baris 13–18: Mengubah `qty` milik `Roti` (`id === 2`) memakai `map` + `{ ...item, qty: item.qty + 1 }` -> menghasilkan array baru dan object Roti baru!
- Baris 21–22: Mengubah `tema` di object `user` dengan `{ ...user, tema: "gelap" }`.
- Baris 28: Membuktikan `keranjang` asli sama sekali tidak tercoret!

Output di console:
```text
1. Tambah : [
  { id: 1, nama: 'Kopi', qty: 1 },
  { id: 2, nama: 'Roti', qty: 2 },
  { id: 3, nama: 'Susu', qty: 1 }
]
2. Hapus  : [ { id: 2, nama: 'Roti', qty: 2 } ]
3. Update : [
  { id: 1, nama: 'Kopi', qty: 1 },
  { id: 2, nama: 'Roti', qty: 3 }
]
4. Object : { nama: 'Dina', tema: 'gelap' }
Cek keranjang asli tetap utuh: [
  { id: 1, nama: 'Kopi', qty: 1 },
  { id: 2, nama: 'Roti', qty: 2 }
]
```

---

## 4. Studi Kasus Utama: Riwayat Perubahan (*Undo*) pada Keranjang Belanja

**Situasi:**
Kamu sedang membuat fitur **Keranjang Belanja dengan tombol Undo** untuk sebuah toko buku online. Pelanggan bisa menambah buku, mengubah jumlah (`qty`), dan menghapus buku. Jika pelanggan salah pencet, ia bisa menekan **Undo** untuk mundur ke kondisi keranjang sebelumnya—yang hanya bisa bekerja jika setiap langkah disimpan secara **immutable** (tidak merusak versi lama).

---

### Tahap 1: Kenapa Cara Mutasi Merusak Fitur Undo?

Lihat apa yang terjadi kalau kamu memakai `.push()` lalu menyimpannya ke daftar `riwayat`:

```js
// CONTOH GAGAL (MUTASI)
const riwayatGagal = [];
const keranjang = ["Buku JS"];
riwayatGagal.push(keranjang); // Simpan versi 1

keranjang.push("Buku React"); // Mengubah array yang sama langsung!
riwayatGagal.push(keranjang); // Simpan versi 2

console.log("Versi 1 seharusnya cuma ['Buku JS'], tapi malah jadi:", riwayatGagal[0]);
console.log("Versi 2:", riwayatGagal[1]);
```

Output di console:
```text
Versi 1 seharusnya cuma ['Buku JS'], tapi malah jadi: [ 'Buku JS', 'Buku React' ]
Versi 2: [ 'Buku JS', 'Buku React' ]
```
Versi 1 ikut rusak karena `riwayatGagal[0]` dan `riwayatGagal[1]` menunjuk ke **kertas bernomor stiker yang sama**!

---

### Tahap 2: Versi Immutable Lengkap dengan Fitur Undo (Siap Jalan)

Sekarang kita bangun ulang secara **immutable**. Setiap perubahan membuat array baru, lalu kita simpan jejaknya di array `riwayat`.

Kamu bisa langsung menjalankan kode ini di browser console atau Node.js:

```js
// 1. State awal keranjang & daftar riwayat versi
let keranjangSaatIni = [
  { id: 1, judul: "Dasar JavaScript", qty: 1 }
];
let riwayat = [keranjangSaatIni]; // Riwayat menyimpan setiap "kertas versi"

// 2. Fungsi pembantu untuk mencatat setiap versi baru secara immutable
const simpanPerubahan = (keranjangBaru) => {
  // Buktikan bahwa ini benar-benar kertas baru (false = aman untuk React!)
  console.log("Apakah referensi sama dengan sebelumnya?", keranjangSaatIni === keranjangBaru);

  keranjangSaatIni = keranjangBaru;
  riwayat = [...riwayat, keranjangBaru];
};

// 3. Fungsi Undo: mundur 1 versi ke belakang
const undo = () => {
  if (riwayat.length <= 1) {
    console.log("Tidak bisa Undo lagi, sudah di versi paling awal.");
    return;
  }
  // Hapus versi terakhir secara immutable menggunakan .slice(0, -1)
  riwayat = riwayat.slice(0, -1);
  keranjangSaatIni = riwayat[riwayat.length - 1];
};

// === SIMULASI AKSI PENGGUNA ===
console.log("Versi 1 (Awal):", keranjangSaatIni);

// Aksi 1: Tambah buku baru (pakai spread)
const versi2 = [...keranjangSaatIni, { id: 2, judul: "React Modern", qty: 1 }];
simpanPerubahan(versi2);
console.log("Versi 2 (Tambah React):", keranjangSaatIni);

// Aksi 2: Tambah qty "Dasar JavaScript" jadi 2 (pakai map + spread)
const versi3 = keranjangSaatIni.map((item) =>
  item.id === 1 ? { ...item, qty: item.qty + 1 } : item
);
simpanPerubahan(versi3);
console.log("Versi 3 (Update qty JS):", keranjangSaatIni);

// Aksi 3: Hapus "React Modern" (pakai filter)
const versi4 = keranjangSaatIni.filter((item) => item.id !== 2);
simpanPerubahan(versi4);
console.log("Versi 4 (Hapus React):", keranjangSaatIni);

// Aksi 4: Pelanggan salah pencet hapus! Tekan UNDO!
console.log("\n--- PELANGGAN MENEKAN UNDO ---");
undo();
console.log("Setelah Undo 1x (kembali ke Versi 3):", keranjangSaatIni);

undo();
console.log("Setelah Undo 2x (kembali ke Versi 2):", keranjangSaatIni);
```

Output di console:
```text
Versi 1 (Awal): [ { id: 1, judul: 'Dasar JavaScript', qty: 1 } ]
Apakah referensi sama dengan sebelumnya? false
Versi 2 (Tambah React): [
  { id: 1, judul: 'Dasar JavaScript', qty: 1 },
  { id: 2, judul: 'React Modern', qty: 1 }
]
Apakah referensi sama dengan sebelumnya? false
Versi 3 (Update qty JS): [
  { id: 1, judul: 'Dasar JavaScript', qty: 2 },
  { id: 2, judul: 'React Modern', qty: 1 }
]
Apakah referensi sama dengan sebelumnya? false
Versi 4 (Hapus React): [ { id: 1, judul: 'Dasar JavaScript', qty: 2 } ]

--- PELANGGAN MENEKAN UNDO ---
Setelah Undo 1x (kembali ke Versi 3): [
  { id: 1, judul: 'Dasar JavaScript', qty: 2 },
  { id: 2, judul: 'React Modern', qty: 1 }
]
Setelah Undo 2x (kembali ke Versi 2): [
  { id: 1, judul: 'Dasar JavaScript', qty: 1 },
  { id: 2, judul: 'React Modern', qty: 1 }
]
```

*(Catatan: `riwayat.slice(0, -1)` adalah method array yang menyalin semua item dari awal sampai sebelum item terakhir—bersifat immutable, berbeda dengan `.pop()` yang mengubah array asli!)*

Lihat hasilnya: semua versi tersimpan utuh tanpa saling merusak, dan setiap perubahan menghasilkan `false` saat dibandingkan referensinya!

---

## 5. Kesalahan Umum yang Sering Dialami Pemula

### Kesalahan 1: Menggunakan `.push()` atau `.splice()` pada State Array

**Kode yang salah (mutasi):**
```js
const tugas = ["Belajar JS", "Belajar React"];
tugas.push("Buat Proyek"); // Mengubah array lama langsung!
```

**Versi yang benar (immutable):**
```js
const tugas = ["Belajar JS", "Belajar React"];
const tugasBaru = [...tugas, "Buat Proyek"];
```

---

### Kesalahan 2: Mengubah Properti Object di Dalam Array Saat Memakai `map`

**Bagian ini memang sering bikin bingung.** Pemula sudah pakai `map` (bagus!), tapi di dalamnya malah menulis `item.qty = 2` langsung!

**Kode yang salah:**
```js
const keranjang = [{ id: 1, nama: "Kopi", qty: 1 }];

const baru = keranjang.map((item) => {
  if (item.id === 1) {
    item.qty = 2; // SALAH: tetap memutasi object aslinya!
  }
  return item;
});

console.log("Asli ikut berubah jadi 2:", keranjang[0].qty);
```

**Versi yang benar:**
Kembalikan **object baru** memakai spread `{ ...item, qty: 2 }`:
```js
const keranjang = [{ id: 1, nama: "Kopi", qty: 1 }];

const baru = keranjang.map((item) => {
  if (item.id === 1) {
    return { ...item, qty: 2 };
  }
  return item;
});

console.log("Asli tetap aman:", keranjang[0].qty); // 1
console.log("Baru           :", baru[0].qty);      // 2
```

---

### Kesalahan 3: Lupa Menyalin Sebelum `.sort()` atau `.reverse()`

Sama seperti di Materi 7: `.sort()` dan `.reverse()` **mengubah array asli**.

**Kode yang salah:**
```js
const angka = [3, 1, 2];
const urut = angka.sort((a, b) => a - b); // Merusak 'angka'!
```

**Versi yang benar:**
```js
const angka = [3, 1, 2];
const urut = [...angka].sort((a, b) => a - b); // 'angka' tetap [3, 1, 2]
```

---

### Kesalahan 4: Mengira `const` Membuat Isi Array/Object Tidak Bisa Dimutasi

**Bagian ini memang sering bikin bingung.** Ingat Materi 1: `const` memang melarang kamu menulis `keranjang = [...]` ulang, tapi `const` **tidak melarang** `keranjang.push(...)`! Jadi walaupun sudah pakai `const`, kamu tetap harus disiplin memakai jurus immutable (`...`, `map`, `filter`).

---

## 6. Hubungan dengan React dan API

Inilah bukti nyata **kenapa mutasi langsung membuat tampilan React tidak ter-update**:

```jsx
import { useState } from "react";

function KeranjangBelanja() {
  const [keranjang, setKeranjang] = useState(["Kopi", "Roti"]);

  // ❌ CARA SALAH (MUTASI): Layar React TIDAK AKAN TER-UPDATE!
  const tambahSalah = () => {
    keranjang.push("Susu");    // Nomor stiker array 'keranjang' masih SAMA!
    setKeranjang(keranjang);   // React cek: keranjang === keranjang (true) -> DIABAIKAN!
  };

  // ✅ CARA BENAR (IMMUTABLE): Layar React LANGSUNG TER-UPDATE!
  const tambahBenar = () => {
    const keranjangBaru = [...keranjang, "Susu"]; // Nomor stiker BARU!
    setKeranjang(keranjangBaru); // React cek: lama === baru (false) -> RE-RENDER!
  };

  return (
    <div className="p-4 border rounded space-y-2">
      <ul>
        {keranjang.map((item, i) => (
          <li key={i}>{item}</li>
        ))}
      </ul>
      <button onClick={tambahBenar} className="px-3 py-1 bg-blue-600 text-white rounded">
        + Tambah Susu
      </button>
    </div>
  );
}
```

Kalau suatu hari nanti di proyek React-mu tombol sudah diklik, `console.log` sudah berubah, tapi **layar tidak ikut berubah**, cek 1 hal dulu: *"Apakah aku barusan memutasi state langsung tanpa membuat array/object baru?"*

---

## 7. Latihan Bertingkat

Untuk latihan ini, kita pakai kasus baru: **Aplikasi Playlist Musik ("DengarYuk")**.

Coba kerjakan sendiri dulu di console browser atau Node.js sebelum membuka petunjuk dan kunci jawaban di bawah!

### Level 1 (Mudah — Meniru Contoh)
Diberikan daftar judul lagu di playlist:
```js
const playlistAwal = ["Lagu A", "Lagu B", "Lagu C"];
```
Buat array baru bernama `playlistBaru` yang menambahkan `"Lagu D"` di akhir secara **immutable** (tanpa `.push()`). Buktikan dengan `console.log` bahwa `playlistAwal` tetap berisi 3 lagu dan `playlistAwal === playlistBaru` bernilai `false`.

<details>
<summary>Klik untuk melihat petunjuk Level 1</summary>

Gunakan spread array: `const playlistBaru = [...playlistAwal, "Lagu D"];`.

</details>

---

### Level 2 (Sedang — Mengubah dan Menggabungkan)
Diberikan playlist berisi object lagu:
```js
const playlist = [
  { id: 1, judul: "Senja di Kota", favorit: false },
  { id: 2, judul: "Malam Tenang", favorit: true },
  { id: 3, judul: "Pagi Cerah", favorit: false }
];
```
1. **Hapus** lagu dengan `id === 2` secara immutable menggunakan `filter`. Simpan di `tanpaLagu2`.
2. **Ubah** lagu dengan `id === 3` menjadi `favorit: true` secara immutable menggunakan `map` + spread (dari `playlist` asli). Simpan di `setelahFavorit`.
3. Buktikan `playlist` asli masih berisi 3 lagu dan `playlist[2].favorit` tetap `false`.

<details>
<summary>Klik untuk melihat petunjuk Level 2</summary>

- Hapus: `playlist.filter((lagu) => lagu.id !== 2)`
- Update: `playlist.map((lagu) => lagu.id === 3 ? { ...lagu, favorit: true } : lagu)`

</details>

---

### Level 3 (Menantang — Memecahkan Masalah Sendiri)
Diberikan object pemutar musik berikut:
```js
const pemutarMusik = {
  sedangDiputar: "Senja di Kota",
  volume: 50,
  pengaturan: {
    ulang: false,
    acak: false
  }
};
```
Buat object baru bernama `pemutarBaru` secara **immutable** yang:
- Mengubah `volume` menjadi `80`.
- Mengubah `pengaturan.acak` menjadi `true` (ingat Materi 9: *shallow copy*, jadi `pengaturan` juga harus di-spread!).
- Buktikan dengan `console.log` bahwa `pemutarMusik.volume` tetap `50` dan `pemutarMusik.pengaturan.acak` tetap `false`.

<details>
<summary>Klik untuk melihat petunjuk Level 3</summary>

Spread lapisan luar dan lapisan `pengaturan`:
```js
const pemutarBaru = {
  ...pemutarMusik,
  volume: 80,
  pengaturan: {
    ...pemutarMusik.pengaturan,
    acak: true
  }
};
```

</details>

---

## 8. Cek Pemahaman

Jawablah 5 pertanyaan berikut tanpa menjalankan kodenya terlebih dahulu:

1. **Apa hasil `console.log` di baris terakhir? (`true` atau `false`)? Kenapa?**
   ```js
   const a = [1, 2];
   const b = a;
   b.push(3);
   console.log(a === b);
   ```

2. **Di kode nomor 1 di atas, apa isi array `a` sekarang?**

3. **Method mana saja di bawah ini yang AMAN (immutable) dan mana yang BERBAHAYA (mutasi)?**
   - `map`
   - `push`
   - `filter`
   - `sort`
   - `splice`

4. **Perbaiki kode update array di bawah ini agar menjadi immutable (tidak merusak `produk` asli):**
   ```js
   const produk = [{ id: 1, harga: 10000 }];
   const baru = produk.map((p) => {
     if (p.id === 1) p.harga = 15000;
     return p;
   });
   ```

5. **Jelaskan dengan kata-katamu sendiri:**
   Kenapa kalau kita memakai `keranjang.push("Susu")` lalu memanggil `setKeranjang(keranjang)` di React, tampilan layar tidak mau ter-update?

---

## 9. Ringkasan Cepat (Cheat Sheet)

1. **Immutability** berarti **tidak mengubah data lama**; selalu buat array atau object baru saat ada perubahan.
2. React mendeteksi perubahan dengan membandingkan **referensi memori (`lama === baru`)**, bukan membaca isi satu per satu.
3. Mutasi (`.push()`, `.pop()`, `.splice()`, `.sort()` langsung, `obj.x = ...`) mempertahankan referensi yang sama -> **React tidak re-render!**
4. **Tambah item array:** `[...lama, baru]`.
5. **Hapus item array:** `lama.filter((x) => x.id !== idHapus)`.
6. **Update 1 item di array:** `lama.map((x) => x.id === id ? { ...x, field: baru } : x)`.
7. **Update object:** `{ ...objLama, field: baru }` (spread juga nested object jika mengubah bagian dalamnya).

---

## Kunci Jawaban & Penjelasan Latihan

> Pastikan kamu sudah mencoba mengerjakan sendiri sebelum melihat bagian ini ya!

### Kunci Jawaban Level 1
```js
const playlistAwal = ["Lagu A", "Lagu B", "Lagu C"];
const playlistBaru = [...playlistAwal, "Lagu D"];

console.log("Playlist awal:", playlistAwal);
console.log("Playlist baru:", playlistBaru);
console.log("Referensi sama?", playlistAwal === playlistBaru);
// Output:
// Playlist awal: [ 'Lagu A', 'Lagu B', 'Lagu C' ]
// Playlist baru: [ 'Lagu A', 'Lagu B', 'Lagu C', 'Lagu D' ]
// Referensi sama? false
```
**Penjelasan:** `[...playlistAwal, "Lagu D"]` membuat array baru dengan referensi berbeda (`false`), dan `playlistAwal` tetap berisi 3 lagu.

---

### Kunci Jawaban Level 2
```js
const playlist = [
  { id: 1, judul: "Senja di Kota", favorit: false },
  { id: 2, judul: "Malam Tenang", favorit: true },
  { id: 3, judul: "Pagi Cerah", favorit: false }
];

const tanpaLagu2 = playlist.filter((lagu) => lagu.id !== 2);

const setelahFavorit = playlist.map((lagu) =>
  lagu.id === 3 ? { ...lagu, favorit: true } : lagu
);

console.log("Tanpa lagu 2   :", tanpaLagu2);
console.log("Setelah favorit:", setelahFavorit);
console.log("Asli tetap 3 lagu & favorit[2] false:", playlist.length, playlist[2].favorit);
```
**Penjelasan:** `filter` menghasilkan array baru tanpa item `id: 2`, dan `map` + spread `{ ...lagu, favorit: true }` menghasilkan array baru dengan object baru untuk item `id: 3`, tanpa menyentuh `playlist` asli.

---

### Kunci Jawaban Level 3
```js
const pemutarMusik = {
  sedangDiputar: "Senja di Kota",
  volume: 50,
  pengaturan: {
    ulang: false,
    acak: false
  }
};

const pemutarBaru = {
  ...pemutarMusik,
  volume: 80,
  pengaturan: {
    ...pemutarMusik.pengaturan,
    acak: true
  }
};

console.log("Asli (volume, acak):", pemutarMusik.volume, pemutarMusik.pengaturan.acak);
console.log("Baru (volume, acak):", pemutarBaru.volume, pemutarBaru.pengaturan.acak);
// Output:
// Asli (volume, acak): 50 false
// Baru (volume, acak): 80 true
```
**Penjelasan:** Karena `pengaturan` adalah nested object, kita men-spread lapisan luar (`...pemutarMusik`) sekaligus lapisan dalamnya (`...pemutarMusik.pengaturan`) agar `pemutarMusik.pengaturan.acak` tidak ikut berubah.

---

### Kunci Jawaban Cek Pemahaman (Nomor 1–4)
1. **`true`** — karena `b = a` hanya menyalin nomor referensi yang sama, dan `.push(3)` memutasi array tersebut di tempat.
2. **`[ 1, 2, 3 ]`** — ikut berubah karena `a` dan `b` menunjuk ke array yang sama.
3. **Aman (immutable):** `map`, `filter`. **Berbahaya (mutasi):** `push`, `sort` (jika tanpa `[...]`), `splice`.
4. Gunakan spread object saat mengembalikan item yang diubah:
   ```js
   const baru = produk.map((p) => (p.id === 1 ? { ...p, harga: 15000 } : p));
   ```
