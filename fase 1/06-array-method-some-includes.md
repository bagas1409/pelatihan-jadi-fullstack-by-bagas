# Materi 6: Array Method `some` dan `includes`

> **Studi Kasus Utama:** Memeriksa hak akses pengguna pada sebuah aplikasi kantor (admin, editor, tamu).

---

## 1. Gambaran Besar

Di aplikasi web nyata, kita sangat sering perlu menjawab pertanyaan sederhana yang jawabannya cuma **"Ya" (`true`)** atau **"Tidak" (`false`)**—misalnya: *"Apakah pengguna ini boleh mengedit dokumen?"*, *"Apakah barang ini sudah ada di daftar favorit?"*, atau *"Apakah ada minimal satu karyawan yang berstatus admin?"*.

`includes` dan `some` menyelesaikan masalah pengecekan ini dengan sangat ringkas dan cepat. Kalau kamu tidak paham keduanya, kamu akan menulis kode yang bertele-tele saat mengatur tampilan berbasis hak akses di React (seperti menyembunyikan tombol "Hapus" dari tamu atau menampilkan menu "Panel Admin" khusus untuk admin berdasarkan data login dari API).

---

## 2. Analogi Dunia Nyata

Bayangkan seorang **satpam di pintu ruang rapat sebuah kantor** yang bertugas mengecek hak akses karyawan.

- **`includes`** seperti satpam yang memegang **daftar peran yang boleh masuk** di papan klipnya (misalnya `["admin", "editor"]`). Saat ada orang datang dengan kartu bertuliskan `"editor"`, satpam tinggal mengecek: *"Apakah tulisan `"editor"` ada di daftar ini?"* Jawabannya cukup **Ya (`true`)** atau **Tidak (`false`)**.
- **`some`** seperti satpam yang memeriksa **satu rombongan karyawan** (array berisi banyak data orang) sebelum masuk gedung. Satpam bertanya dengan sebuah syarat: *"Apakah di dalam rombongan ini **minimal ada SATU orang** yang jabatannya `admin` dan kartunya masih aktif?"* Begitu ketemu satu orang yang memenuhi syarat, satpam langsung mengangguk **Ya (`true`)** tanpa perlu mengecek orang-orang sisanya!

Kita akan terus memakai analogi satpam ruang rapat kantor ini sepanjang materi.

---

## 3. Konsep Inti, Langkah demi Langkah

Sebelum menulis kode, mari kenali dulu 2 istilah yang sering muncul di aplikasi kantor dan autentikasi:

- **Role (Peran):** Tingkat jabatan pengguna di dalam aplikasi, misalnya `"admin"`, `"editor"`, atau `"tamu"`.
- **Permission (Hak Akses):** Izin untuk melakukan tindakan tertentu, seperti boleh melihat data, mengedit dokumen, atau menghapus pengguna.

Baik `includes` maupun `some` punya satu kesamaan besar: **keduanya SELALU mengembalikan nilai Boolean (`true` atau `false`)** (ingat Materi 1!).

---

### Langkah A: `includes` untuk Array Sederhana (Teks atau Angka)

Gunakan `includes` kalau datamu berupa **array sederhana** (daftar string atau angka) dan kamu ingin mengecek apakah sebuah nilai **persis ada** di dalamnya.

```js
const roleBolehEdit = ["admin", "editor"];

const roleBudi = "editor";
const roleSiti = "tamu";

const budiBolehEdit = roleBolehEdit.includes(roleBudi);
const sitiBolehEdit = roleBolehEdit.includes(roleSiti);

console.log(`Apakah Budi boleh edit? ${budiBolehEdit}`);
console.log(`Apakah Siti boleh edit? ${sitiBolehEdit}`);
```

Penjelasan baris per baris:
- Baris 1: Daftar peran yang diizinkan mengedit dokumen (`"admin"` dan `"editor"`).
- Baris 3–4: Peran milik dua pengguna: Budi (`"editor"`) dan Siti (`"tamu"`).
- Baris 6: `roleBolehEdit.includes("editor")` mengecek apakah `"editor"` ada di dalam array `roleBolehEdit`. Karena ada, hasilnya `true`.
- Baris 7: `roleBolehEdit.includes("tamu")` mengecek apakah `"tamu"` ada di dalam array. Karena tidak ada, hasilnya `false`.
- Baris 9–10: Mencetak kedua hasil dengan template literal (Materi 1).

Output di console:
```text
Apakah Budi boleh edit? true
Apakah Siti boleh edit? false
```

`includes` sangat membantu menghindari penulisan `if` yang panjang. Bandingkan:
- Tanpa `includes`: `if (role === "admin" || role === "editor" || role === "superadmin")`
- Dengan `includes`: `if (["admin", "editor", "superadmin"].includes(role))` -> Jauh lebih bersih!

---

### Langkah B: `some` untuk Mengecek Syarat (Cocok untuk Array Object & Perbandingan)

Bagaimana kalau kita punya **daftar object** (seperti daftar karyawan) atau ingin mengecek **syarat perbandingan** (seperti `umur >= 18`)? Di sinilah `some` dipakai!

Kata *some* artinya **"beberapa / minimal ada satu"**.

```js
const timProyek = [
  { nama: "Budi", role: "editor", aktif: true },
  { nama: "Siti", role: "tamu", aktif: true },
  { nama: "Raka", role: "admin", aktif: true }
];

const adaAdmin = timProyek.some((anggota) => anggota.role === "admin");
const adaYangNonaktif = timProyek.some((anggota) => anggota.aktif === false);

console.log(`Apakah ada admin di tim? ${adaAdmin}`);
console.log(`Apakah ada anggota nonaktif? ${adaYangNonaktif}`);
```

Penjelasan baris per baris:
- Baris 1–5: Array berisi 3 object anggota tim proyek.
- Baris 7: `some` mengecek satu per satu:
  - Budi (`"editor" === "admin"`) -> `false`
  - Siti (`"tamu" === "admin"`) -> `false`
  - Raka (`"admin" === "admin"`) -> `true`! Langsung berhenti dan mengembalikan `true`.
- Baris 8: `some` mengecek apakah ada minimal satu anggota dengan `aktif === false`. Karena semuanya `true`, hasil akhirnya `false`.
- Baris 10–11: Mencetak kedua hasil pengecekan.

Output di console:
```text
Apakah ada admin di tim? true
Apakah ada anggota nonaktif? false
```

---

### Langkah C: Kapan Pakai `includes` vs `some`?

Aturan gampangnya:
- Array berisi **teks/angka sederhana** (contoh: `["admin", "editor"]`, `[101, 102, 103]`) -> pakai **`includes`**.
- Array berisi **object** atau butuh **syarat khusus** (contoh: `item.role === "admin" && item.aktif`) -> pakai **`some`**.

---

## 4. Studi Kasus Utama: Pemeriksaan Hak Akses Aplikasi Kantor

**Situasi:**
Kamu sedang membantu membuat sistem hak akses untuk aplikasi internal kantor bernama **"KerjaBareng"**. Di aplikasi ini ada tiga peran utama: `"admin"`, `"editor"`, dan `"tamu"`. Kamu perlu mengecek apakah pengguna yang sedang login boleh mengakses menu tertentu (mengedit dokumen, menghapus data), sekaligus mengecek apakah sebuah grup proyek sudah memiliki minimal satu penanggung jawab (`admin` yang aktif).

---

### Tahap 1: Versi Paling Dasar

Kita cek dulu hak akses satu pengguna menggunakan `includes`.

```js
const roleBolehEdit = ["admin", "editor"];
const roleBolehHapus = ["admin"];

const roleUserLogin = "editor";

console.log("Boleh edit?", roleBolehEdit.includes(roleUserLogin));
console.log("Boleh hapus?", roleBolehHapus.includes(roleUserLogin));
```

Output di console:
```text
Boleh edit? true
Boleh hapus? false
```

---

### Tahap 2: Versi Lebih Rapi dan Lengkap (Siap Jalan)

Sekarang kita gabungkan `includes` (untuk memeriksa hak akses milik satu pengguna yang sedang login) dan `some` (untuk memeriksa kondisi satu tim di ruang kerja kantor).

Kamu bisa langsung menjalankan kode ini di browser console atau Node.js:

```js
// 1. Aturan hak akses aplikasi kantor
const aksesBaca = ["admin", "editor", "tamu"];
const aksesEdit = ["admin", "editor"];
const aksesHapus = ["admin"];

// 2. Data pengguna yang sedang login (seperti data dari API autentikasi)
const userLogin = {
  nama: "Dina Kartika",
  role: "editor",
  izinKhusus: ["export_pdf", "lihat_laporan"]
};

// 3. Cek hak akses userLogin dengan includes
const bolehBaca = aksesBaca.includes(userLogin.role);
const bolehEdit = aksesEdit.includes(userLogin.role);
const bolehHapus = aksesHapus.includes(userLogin.role);
const bolehExportPdf = userLogin.izinKhusus.includes("export_pdf");

console.log(`=== HAK AKSES: ${userLogin.nama} (${userLogin.role}) ===`);
console.log(`Boleh baca dokumen  : ${bolehBaca}`);
console.log(`Boleh edit dokumen  : ${bolehEdit}`);
console.log(`Boleh hapus dokumen : ${bolehHapus}`);
console.log(`Boleh export PDF    : ${bolehExportPdf}`);

// 4. Data anggota yang tergabung dalam sebuah proyek kantor
const anggotaProyek = [
  { nama: "Dina Kartika", role: "editor", aktif: true },
  { nama: "Andi Saputra", role: "tamu", aktif: true },
  { nama: "Pak Hendra", role: "admin", aktif: false },
  { nama: "Raka Pratama", role: "admin", aktif: true }
];

// 5. Cek kondisi tim proyek dengan some
const adaAdminAktif = anggotaProyek.some((orang) => {
  return orang.role === "admin" && orang.aktif === true;
});

const adaTamuDiProyek = anggotaProyek.some((orang) => orang.role === "tamu");

console.log("\n=== PEMERIKSAAN TIM PROYEK ===");
console.log(`Ada minimal 1 admin aktif? ${adaAdminAktif}`);
console.log(`Ada tamu di proyek ini?    ${adaTamuDiProyek}`);

if (adaAdminAktif) {
  console.log("Status Proyek: Aman, sudah ada admin aktif yang mengawasi.");
} else {
  console.log("Status Proyek: Peringatan! Belum ada admin aktif.");
}
```

Output di console:
```text
=== HAK AKSES: Dina Kartika (editor) ===
Boleh baca dokumen  : true
Boleh edit dokumen  : true
Boleh hapus dokumen : false
Boleh export PDF    : true

=== PEMERIKSAAN TIM PROYEK ===
Ada minimal 1 admin aktif? true
Ada tamu di proyek ini?    true
Status Proyek: Aman, sudah ada admin aktif yang mengawasi.
```

Lihat betapa jelasnya alur di atas:
- `includes` dipakai untuk mengecek peran (`userLogin.role`) dan izin khusus (`userLogin.izinKhusus`) yang berupa daftar string sederhana.
- `some` dipakai untuk mengecek apakah di dalam daftar object `anggotaProyek` ada minimal satu orang yang memenuhi syarat gabungan (`role === "admin" && aktif === true`).

---

## 5. Kesalahan Umum yang Sering Dialami Pemula

### Kesalahan 1: Memakai `includes` untuk Mencari Object di Dalam Array

**Bagian ini memang sering bikin bingung.** Pemula sering mengira `includes` bisa dipakai untuk mengecek apakah sebuah object ada di dalam array.

**Kode yang salah:**
```js
const daftarUser = [
  { nama: "Raka", role: "admin" },
  { nama: "Siti", role: "tamu" }
];

const adaAdmin = daftarUser.includes({ nama: "Raka", role: "admin" });
console.log(adaAdmin);
```

**Hasil yang keliru:**
```text
false
```

**Penyebab:**
Di JavaScript, dua object yang ditulis terpisah dianggap **dua benda berbeda di memori komputer**, meskipun isinya persis sama! Ibarat dua kartu identitas yang isinya sama, tapi dicetak di dua kertas berbeda—`includes` menganggapnya tidak sama.

**Versi yang benar:**
Untuk array of object, selalu gunakan **`some`**!
```js
const daftarUser = [
  { nama: "Raka", role: "admin" },
  { nama: "Siti", role: "tamu" }
];

const adaAdmin = daftarUser.some((u) => u.nama === "Raka" && u.role === "admin");
console.log(adaAdmin); // Output: true
```

---

### Kesalahan 2: Salah Huruf Besar/Kecil pada `includes`

**Kode yang salah:**
```js
const roleDiizinkan = ["admin", "editor"];
const roleUser = "Admin";

console.log(roleDiizinkan.includes(roleUser));
```

**Hasil yang keliru:**
```text
false
```

**Penyebab:**
`includes` bersifat **case-sensitive** (membedakan huruf besar dan kecil). `"Admin"` tidak sama dengan `"admin"`.

**Versi yang benar:**
Ubah teks yang dicari ke huruf kecil dulu dengan `.toLowerCase()`.
```js
const roleDiizinkan = ["admin", "editor"];
const roleUser = "Admin";

console.log(roleDiizinkan.includes(roleUser.toLowerCase())); // Output: true
```

---

### Kesalahan 3: Lupa `return` Saat Memakai Kurung Kurawal `{ ... }` di `some`

**Kode yang salah:**
```js
const angka = [3, 8, 12];

const adaYangBesar = angka.some((n) => {
  n > 10;
});

console.log(adaYangBesar);
```

**Hasil yang keliru:**
```text
false
```

**Penyebab:**
Sama seperti di `map` dan `filter`, jika memakai `{ ... }` tanpa `return`, setiap putaran menghasilkan `undefined` (dianggap `false`), sehingga hasil akhirnya selalu `false`.

**Versi yang benar:**
```js
const angka = [3, 8, 12];

const adaYangBesar = angka.some((n) => {
  return n > 10;
});

console.log(adaYangBesar); // Output: true
```

---

### Kesalahan 4: Memakai `filter(...).length > 0` Padahal Cukup `some(...)`

**Kode yang kurang rapi:**
```js
const tim = [
  { nama: "A", role: "admin" },
  { nama: "B", role: "tamu" },
  { nama: "C", role: "tamu" }
];

// Bekerja, tapi kurang efisien karena filter mengecek seluruh array sampai habis
const adaAdmin = tim.filter((t) => t.role === "admin").length > 0;
```

**Versi yang lebih bersih & cepat:**
```js
const adaAdmin = tim.some((t) => t.role === "admin");
```
Dengan `some`, begitu ketemu `"A"` di urutan pertama, JavaScript langsung berhenti tanpa membuang waktu mengecek `"B"` dan `"C"`.

---

## 6. Hubungan dengan React dan API

Di React, `includes` dan `some` sangat sering dipakai untuk **menampilkan atau menyembunyikan tombol/menu** (disebut *conditional rendering*) berdasarkan data user yang datang dari API login:

```jsx
function ToolbarDokumen({ userLogin, daftarKomentar }) {
  // Cek hak akses tombol menggunakan includes
  const bolehEdit = ["admin", "editor"].includes(userLogin.role);
  const bolehHapus = ["admin"].includes(userLogin.role);

  // Cek apakah ada komentar yang belum dibaca menggunakan some
  const adaKomentarBaru = daftarKomentar.some((k) => k.belumDibaca === true);

  return (
    <div className="flex gap-2 p-4 border rounded">
      <button className="px-3 py-1 border">Lihat</button>

      {/* Tombol Edit hanya muncul jika bolehEdit === true */}
      {bolehEdit && (
        <button className="px-3 py-1 bg-blue-500 text-white">Edit</button>
      )}

      {/* Tombol Hapus hanya muncul untuk admin */}
      {bolehHapus && (
        <button className="px-3 py-1 bg-red-500 text-white">Hapus</button>
      )}

      {/* Tanda notifikasi muncul jika ada minimal 1 komentar belum dibaca */}
      {adaKomentarBaru && (
        <span className="text-sm text-orange-600">● Ada komentar baru</span>
      )}
    </div>
  );
}
```

Lihat betapa rapi dan mudah dibacanya kode React di atas berkat `includes` dan `some`!

---

## 7. Latihan Bertingkat

Untuk latihan ini, kita pakai kasus baru: **Dapur Katering Acara Kampus** (mengecek daftar bahan makanan dan alergi peserta).

Coba kerjakan sendiri dulu di console browser atau Node.js sebelum membuka petunjuk dan kunci jawaban di bawah!

### Level 1 (Mudah — Meniru Contoh)
Diberikan daftar bahan yang dipakai pada menu nasi kotak:
```js
const bahanMenu = ["nasi", "ayam", "kacang", "kecap", "timun"];
```
Gunakan `includes` untuk mengecek:
1. Apakah menu mengandung `"kacang"`? Simpan di variabel `adaKacang`.
2. Apakah menu mengandung `"udang"`? Simpan di variabel `adaUdang`.
Cetak keduanya ke console.

Output yang diharapkan:
```text
Ada kacang: true
Ada udang: false
```

<details>
<summary>Klik untuk melihat petunjuk Level 1</summary>

Gunakan `bahanMenu.includes("kacang")` dan `bahanMenu.includes("udang")`.

</details>

---

### Level 2 (Sedang — Mengubah dan Menggabungkan)
Diberikan daftar peserta seminar beserta catatan alerginya:
```js
const pesertaSeminar = [
  { nama: "Andi", alergi: "tidak ada", vegetarian: false },
  { nama: "Bella", alergi: "kacang", vegetarian: false },
  { nama: "Candra", alergi: "tidak ada", vegetarian: true }
];
```
Gunakan `some` untuk mengecek:
1. Apakah ada minimal satu peserta yang alergi `"kacang"`? Simpan di `adaAlergiKacang`.
2. Apakah ada minimal satu peserta yang `vegetarian === true`? Simpan di `adaVegetarian`.
Cetak kedua hasilnya menggunakan template literal.

<details>
<summary>Klik untuk melihat petunjuk Level 2</summary>

Gunakan `pesertaSeminar.some((p) => p.alergi === "kacang")` dan `pesertaSeminar.some((p) => p.vegetarian === true)`.

</details>

---

### Level 3 (Menantang — Memecahkan Masalah Sendiri)
Panitia katering punya daftar bahan pemicu alergi berbahaya:
```js
const bahanAlergen = ["kacang", "udang", "susu", "telur"];

const daftarMenu = [
  { nama: "Soto Ayam", bahanUtama: "ayam" },
  { nama: "Gado-Gado", bahanUtama: "kacang" },
  { nama: "Sayur Asem", bahanUtama: "sayuran" }
];
```
Gabungkan **`some`** dan **`includes`** untuk mengecek:
Apakah di dalam `daftarMenu` ada minimal satu menu yang `bahanUtama`-nya termasuk di dalam `bahanAlergen`?
Simpan hasilnya di variabel `perluPeringatanAlergi`, lalu cetak pesan:
- Jika `true`: `"Peringatan: Ada menu yang mengandung bahan alergen!"`
- Jika `false`: `"Semua menu aman dari bahan alergen."`

<details>
<summary>Klik untuk melihat petunjuk Level 3</summary>

Di dalam `daftarMenu.some((menu) => ...)`, gunakan `bahanAlergen.includes(menu.bahanUtama)`.

</details>

---

## 8. Cek Pemahaman

Jawablah 5 pertanyaan berikut tanpa menjalankan kodenya terlebih dahulu:

1. **Apa yang akan tercetak? Kenapa?**
   ```js
   const warna = ["merah", "biru", "hijau"];
   console.log(warna.includes("Biru"));
   ```

2. **Apa yang akan tercetak? Kenapa?**
   ```js
   const nilai = [60, 65, 75, 50];
   const adaYangLulus = nilai.some((n) => n >= 70);
   console.log(adaYangLulus);
   ```

3. **Mengapa kode di bawah ini mencetak `false`, padahal `{ id: 1 }` jelas ada di dalam array?**
   ```js
   const data = [{ id: 1 }, { id: 2 }];
   console.log(data.includes({ id: 1 }));
   ```

4. **Apa tipe data yang SELALU dikembalikan oleh `includes` dan `some`?**

5. **Jelaskan dengan kata-katamu sendiri:**
   Kapan kamu memilih `includes`, kapan kamu memilih `some`, dan apa bedanya `some` dengan `find` (Materi 4)?

---

## 9. Ringkasan Cepat (Cheat Sheet)

1. **`includes`** dan **`some`** sama-sama **selalu mengembalikan Boolean** (`true` atau `false`).
2. Gunakan **`includes`** untuk mengecek apakah suatu nilai persis ada di dalam **array sederhana** (teks/angka).
3. Gunakan **`some`** untuk mengecek apakah **minimal ada SATU** item yang memenuhi syarat (cocok untuk **array of object** atau syarat perbandingan).
4. `includes` membedakan huruf besar dan kecil (*case-sensitive*), jadi gunakan `.toLowerCase()` bila perlu.
5. **Jangan pakai `includes`** untuk mencari object di dalam array—hasilnya akan selalu `false`. Pakailah `some`.
6. `some` langsung berhenti begitu menemukan 1 item yang cocok, sehingga lebih efisien daripada `filter(...).length > 0`.
7. Di React, keduanya adalah pasangan andalan untuk menampilkan/menyembunyikan tombol berdasarkan hak akses pengguna.

---

## Kunci Jawaban & Penjelasan Latihan

> Pastikan kamu sudah mencoba mengerjakan sendiri sebelum melihat bagian ini ya!

### Kunci Jawaban Level 1
```js
const bahanMenu = ["nasi", "ayam", "kacang", "kecap", "timun"];

const adaKacang = bahanMenu.includes("kacang");
const adaUdang = bahanMenu.includes("udang");

console.log(`Ada kacang: ${adaKacang}`);
console.log(`Ada udang: ${adaUdang}`);
// Output:
// Ada kacang: true
// Ada udang: false
```
**Penjelasan:** Karena `bahanMenu` adalah array berisi string sederhana, `includes` langsung mengecek apakah kata tersebut ada di dalam daftar.

---

### Kunci Jawaban Level 2
```js
const pesertaSeminar = [
  { nama: "Andi", alergi: "tidak ada", vegetarian: false },
  { nama: "Bella", alergi: "kacang", vegetarian: false },
  { nama: "Candra", alergi: "tidak ada", vegetarian: true }
];

const adaAlergiKacang = pesertaSeminar.some((p) => p.alergi === "kacang");
const adaVegetarian = pesertaSeminar.some((p) => p.vegetarian === true);

console.log(`Ada peserta alergi kacang? ${adaAlergiKacang}`);
console.log(`Ada peserta vegetarian? ${adaVegetarian}`);
// Output:
// Ada peserta alergi kacang? true
// Ada peserta vegetarian? true
```
**Penjelasan:** Karena datanya berupa array of object, kita pakai `some`. Bella memenuhi syarat pertama dan Candra memenuhi syarat kedua, jadi keduanya menghasilkan `true`.

---

### Kunci Jawaban Level 3
```js
const bahanAlergen = ["kacang", "udang", "susu", "telur"];

const daftarMenu = [
  { nama: "Soto Ayam", bahanUtama: "ayam" },
  { nama: "Gado-Gado", bahanUtama: "kacang" },
  { nama: "Sayur Asem", bahanUtama: "sayuran" }
];

const perluPeringatanAlergi = daftarMenu.some((menu) => {
  return bahanAlergen.includes(menu.bahanUtama);
});

if (perluPeringatanAlergi) {
  console.log("Peringatan: Ada menu yang mengandung bahan alergen!");
} else {
  console.log("Semua menu aman dari bahan alergen.");
}
// Output: Peringatan: Ada menu yang mengandung bahan alergen!
```
**Penjelasan:** `some` memeriksa setiap menu di `daftarMenu`. Saat sampai di `"Gado-Gado"`, `bahanAlergen.includes("kacang")` menghasilkan `true`, sehingga `some` langsung berhenti dan `perluPeringatanAlergi` bernilai `true`.

---

### Kunci Jawaban Cek Pemahaman (Nomor 1–4)
1. **`false`** — karena `includes` sensitif terhadap huruf besar/kecil (`"Biru"` berbeda dengan `"biru"`).
2. **`true`** — karena ada minimal satu angka (`75`) yang memenuhi syarat `>= 70`.
3. Karena dua object yang ditulis terpisah dianggap dua benda berbeda di memori komputer oleh JavaScript. Untuk array of object, harus memakai `some`: `data.some((d) => d.id === 1)`.
4. **Boolean** (`true` atau `false`).
