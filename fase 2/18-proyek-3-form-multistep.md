# Fase 2 — Materi 18: Proyek 3 — Form Multi-Step dengan Validasi

> **Proyek Wajib 3 (Belum Pakai API):** Membangun formulir 4 langkah (**Data Diri → Alamat → Pembayaran → Ringkasan**) lengkap dengan indikator progres, tombol Kembali/Lanjut, validasi per langkah memakai **React Hook Form + Zod**, data tidak hilang saat pindah langkah, dan layar sukses di akhir.

---

## 1. Gambaran Besar

Formulir yang terlalu panjang (10–15 kolom dalam satu layar) sering membuat pengguna malas mengisinya. Itulah sebabnya aplikasi modern—seperti checkout toko online, pendaftaran beasiswa, atau onboarding akun—memecah formulir menjadi **3–4 langkah pendek (*Multi-Step Form / Wizard*)**.

Tantangan utamanya ada dua: (1) bagaimana memvalidasi **hanya kolom di langkah aktif** sebelum mengizinkan lanjut, dan (2) bagaimana menjaga **data tidak hilang** ketika pengguna menekan tombol **Kembali** ke langkah sebelumnya. Di proyek terakhir sebelum Ujian Akhir ini, kita menyelesaikan keduanya dengan elegan menggunakan `useForm`, `trigger`, `getValues`, dan Zod—siap langsung mengirim 1 payload utuh ke REST API di fase berikutnya!

---

## 2. Analogi Dunia Nyata

Bayangkan kamu mengisi **map pendaftaran 4 lembar di loket pelayanan**:
- **Lembar 1 (Data Diri), Lembar 2 (Alamat), Lembar 3 (Pembayaran), Lembar 4 (Ringkasan).**
- Semua 4 lembar tersimpan di **satu map induk yang sama (`useForm` di komponen induk)**. Jadi kalau kamu sudah di Lembar 3 lalu membalik mundur ke Lembar 1, tulisanmu di Lembar 1 **tetap ada dan tidak hilang**!
- Sebelum boleh membalik ke lembar berikutnya, petugas memeriksa **hanya lembar yang sedang dibuka (`await trigger(fieldLangkahIni)`)**. Jika masih ada yang kosong/salah, kamu belum boleh lanjut.
- Di Lembar 4, petugas menunjukkan seluruh ringkasan (`getValues()`), lalu setelah kamu klik **Kirim**, muncul layar **Sukses**!

---

## 3. Konsep Inti & Perancangan Proyek

Pastikan paket dari Materi 14 sudah terinstal:
```bash
npm install react-hook-form zod @hookform/resolvers
```

### A. Dua Alat Kunci Multi-Step di React Hook Form

> **Bagian ini memang sering bikin bingung.** Bagaimana cara memvalidasi hanya Langkah 1 tanpa memicu error di Langkah 2 dan Langkah 3?
> Jawabannya adalah **`trigger(daftarField)`** dari `useForm()`!
> - `const valid = await trigger(["nama", "email", "noHp"]);`
> - Perhatikan kata **`await`**! `trigger` mengembalikan **Promise** yang bernilai `true` jika semua field tersebut lolos aturan Zod, atau `false` jika ada yang salah (sambil otomatis menampilkan pesan error merahnya!).
> - Lalu di Langkah 4 (Ringkasan), kita memakai **`getValues()`** untuk membaca seluruh isi form dari Langkah 1–3!

---

### B. Daftar Fitur Proyek 3 ("KirimOrder")
1. **4 Langkah Terstruktur:** `1. Data Diri` → `2. Alamat` → `3. Pembayaran` → `4. Ringkasan`.
2. **Indikator Progres** (angka 1–4 + warna aktif/selesai + nama langkah).
3. **Tombol Kembali & Lanjut** di setiap langkah.
4. **Validasi Per Langkah** dengan React Hook Form + Zod (`await trigger(...)`).
5. **Data tidak hilang** saat pindah maju/mundur antar langkah.
6. **Halaman Ringkasan** menampilkan seluruh isian sebelum submit akhir.
7. **Layar Sukses** di akhir + tombol *"Buat Pesanan Baru"*.

---

### C. Rancangan Komponen (Pohon Komponen)

```text
src/App.jsx
└── src/components/FormMultiStep.jsx       <-- Pemegang state 'langkah', 'selesai', & useForm()
    ├── src/components/IndikatorProgres.jsx <-- Bar progres 4 langkah (1 -> 2 -> 3 -> 4)
    ├── Langkah 1: Data Diri (nama, email, noHp)
    ├── Langkah 2: Alamat (alamat, kota, kodePos)
    ├── Langkah 3: Pembayaran (metodeBayar, catatan)
    ├── Langkah 4: Ringkasan (getValues() + tombol Submit Akhir)
    └── Layar Sukses (tampil jika selesai === true)
```

---

### D. Rancangan State

| Nama State | Lokasi | Alasan Penempatan |
| --- | --- | --- |
| `langkah` (`1`, `2`, `3`, atau `4`) | `FormMultiStep.jsx` | Menentukan bagian langkah mana yang sedang tampil |
| `selesai` (`boolean`) | `FormMultiStep.jsx` | Menentukan kapan menampilkan Layar Sukses (*early return*) |
| Seluruh data 8 kolom form | `useForm()` di `FormMultiStep.jsx` | Hidup di induk sehingga **tidak hilang** saat langkah berganti! |

> **Apa yang terjadi di balik layar?**
> Pengguna di Langkah 1 klik tombol **Lanjut** (`type="button"`) -> `handleLanjut` menjalankan `const lolos = await trigger(["nama", "email", "noHp"])` -> Zod memvalidasi **hanya 3 field itu** -> jika `lolos === true`, `setLangkah(2)` dijalankan -> Langkah 2 muncul, sementara nilai Langkah 1 tetap aman tersimpan di `useForm`!

---

## 4. Studi Kasus Utama: Kerangka Kode Bertahap (`// TODO`)

Kerjakan lewat **4 Milestone**:
- **Milestone 1:** Lengkapi `skemaLengkap` (Zod) dan `IndikatorProgres.jsx`.
- **Milestone 2:** Lengkapi `handleLanjut` menggunakan `await trigger(fieldPerLangkah[langkah])` dan `handleKembali`.
- **Milestone 3:** Lengkapi tampilan input untuk Langkah 1, 2, dan 3 memakai `{...register(...)}` dan `errors`.
- **Milestone 4:** Lengkapi Langkah 4 (Ringkasan memakai `getValues()`) dan Layar Sukses!

**1. File: `src/components/IndikatorProgres.jsx`**
```jsx
const daftarLangkah = [
  { nomor: 1, label: "Data Diri" },
  { nomor: 2, label: "Alamat" },
  { nomor: 3, label: "Pembayaran" },
  { nomor: 4, label: "Ringkasan" }
];

function IndikatorProgres({ langkahAktif }) {
  return (
    <div className="flex items-center justify-between mb-6">
      {daftarLangkah.map((item) => {
        const sudahLewat = langkahAktif > item.nomor;
        const sedangAktif = langkahAktif === item.nomor;

        return (
          <div key={item.nomor} className="flex-1 flex flex-col items-center">
            <div
              className={`w-8 h-8 rounded-full flex items-center justify-center text-xs font-bold border-2 ${
                sudahLewat
                  ? "bg-green-600 border-green-600 text-white"
                  : sedangAktif
                  ? "bg-blue-600 border-blue-600 text-white"
                  : "bg-white border-gray-300 text-gray-400"
              }`}
            >
              {sudahLewat ? "✓" : item.nomor}
            </div>
            <span
              className={`text-xs mt-1 font-medium ${
                sedangAktif ? "text-blue-700" : "text-gray-400"
              }`}
            >
              {item.label}
            </span>
          </div>
        );
      })}
    </div>
  );
}

export default IndikatorProgres;
```

**2. Kerangka Utama: `src/components/FormMultiStep.jsx`**
```jsx
import { useState } from "react";
import { useForm } from "react-hook-form";
import { z } from "zod";
import { zodResolver } from "@hookform/resolvers/zod";
import IndikatorProgres from "./IndikatorProgres";

// TODO (Milestone 1): Lengkapi aturan validasi Zod untuk semua kolom!
const skemaCheckout = z.object({
  nama: z.string().trim().min(3, "Nama minimal 3 karakter"),
  email: z.string().email("Format email tidak valid"),
  noHp: z.string().regex(/^[0-9]{10,13}$/, "Nomor HP harus 10–13 digit angka"),
  alamat: z.string().trim().min(10, "Alamat lengkap minimal 10 karakter"),
  kota: z.string().trim().min(2, "Nama kota wajib diisi"),
  kodePos: z.string().regex(/^[0-9]{5}$/, "Kode pos harus 5 digit angka"),
  metodeBayar: z.enum(["QRIS", "Transfer Bank", "COD"], {
    errorMap: () => ({ message: "Pilih metode pembayaran" })
  }),
  catatan: z.string().optional()
});

// Peta kolom yang wajib divalidasi di tiap langkah
const fieldPerLangkah = {
  1: ["nama", "email", "noHp"],
  2: ["alamat", "kota", "kodePos"],
  3: ["metodeBayar"]
};

function FormMultiStep() {
  const [langkah, setLangkah] = useState(1);
  const [selesai, setSelesai] = useState(false);

  const {
    register,
    handleSubmit,
    trigger,
    getValues,
    reset,
    formState: { errors }
  } = useForm({
    resolver: zodResolver(skemaCheckout),
    shouldUnregister: false, // PENTING: jaga data tetap tersimpan saat langkah disembunyikan!
    defaultValues: {
      nama: "",
      email: "",
      noHp: "",
      alamat: "",
      kota: "",
      kodePos: "",
      metodeBayar: "QRIS",
      catatan: ""
    }
  });

  const handleLanjut = async () => {
    // TODO (Milestone 2):
    // 1. Panggil const valid = await trigger(fieldPerLangkah[langkah]);
    // 2. Jika valid === true, naikkan langkah: setLangkah((prev) => prev + 1);
  };

  const handleKembali = () => {
    // TODO (Milestone 2): Turunkan langkah: setLangkah((prev) => prev - 1);
  };

  const onSubmit = (data) => {
    // TODO (Milestone 4): Cetak data ke console & ubah setSelesai(true)
  };

  const handleUlangi = () => {
    reset();
    setLangkah(1);
    setSelesai(false);
  };

  if (selesai) {
    const dataAkhir = getValues();
    return (
      <div className="bg-white p-8 rounded-2xl border border-green-200 text-center space-y-3">
        <p className="text-4xl">🎉</p>
        <h2 className="text-xl font-bold text-green-700">Pesanan Berhasil Dikirim!</h2>
        <p className="text-sm text-gray-600">
          Terima kasih <strong>{dataAkhir.nama}</strong>, pesanan ke{" "}
          <strong>{dataAkhir.kota}</strong> via <strong>{dataAkhir.metodeBayar}</strong> sedang diproses.
        </p>
        <button
          onClick={handleUlangi}
          className="px-5 py-2.5 bg-green-600 text-white text-sm font-semibold rounded-xl"
        >
          Buat Pesanan Baru
        </button>
      </div>
    );
  }

  const dataRingkasan = getValues();

  return (
    <form
      onSubmit={handleSubmit(onSubmit)}
      className="bg-white p-6 rounded-2xl border border-gray-200 shadow-sm space-y-5"
    >
      <h1 className="text-xl font-bold text-gray-900 text-center">KirimOrder Checkout</h1>
      <IndikatorProgres langkahAktif={langkah} />

      {/* LANGKAH 1: Data Diri */}
      {langkah === 1 && (
        <div className="space-y-3">
          <div>
            <label className="block text-sm font-medium mb-1">Nama Lengkap</label>
            <input {...register("nama")} className="w-full border rounded-lg px-3 py-2 text-sm" />
            {errors.nama && <p className="text-xs text-red-600 mt-1">{errors.nama.message}</p>}
          </div>
          <div>
            <label className="block text-sm font-medium mb-1">Email</label>
            <input type="email" {...register("email")} className="w-full border rounded-lg px-3 py-2 text-sm" />
            {errors.email && <p className="text-xs text-red-600 mt-1">{errors.email.message}</p>}
          </div>
          <div>
            <label className="block text-sm font-medium mb-1">Nomor HP</label>
            <input {...register("noHp")} className="w-full border rounded-lg px-3 py-2 text-sm" />
            {errors.noHp && <p className="text-xs text-red-600 mt-1">{errors.noHp.message}</p>}
          </div>
        </div>
      )}

      {/* TODO (Milestone 3): Lengkapi tampilan LANGKAH 2 (alamat, kota, kodePos) */}
      {/* TODO (Milestone 3): Lengkapi tampilan LANGKAH 3 (metodeBayar, catatan) */}
      {/* TODO (Milestone 4): Lengkapi tampilan LANGKAH 4 (Ringkasan dari dataRingkasan) */}

      {/* Navigasi Tombol Kembali & Lanjut / Kirim */}
      <div className="flex justify-between pt-4 border-t">
        {langkah > 1 ? (
          <button
            type="button"
            onClick={handleKembali}
            className="px-4 py-2 bg-gray-100 text-gray-700 text-sm font-semibold rounded-xl"
          >
            ← Kembali
          </button>
        ) : (
          <div />
        )}

        {langkah < 4 ? (
          <button
            type="button"
            onClick={handleLanjut}
            className="px-5 py-2 bg-blue-600 text-white text-sm font-semibold rounded-xl hover:bg-blue-700"
          >
            Lanjut →
          </button>
        ) : (
          <button
            type="submit"
            className="px-5 py-2 bg-green-600 text-white text-sm font-semibold rounded-xl hover:bg-green-700"
          >
            Kirim Pesanan ✓
          </button>
        )}
      </div>
    </form>
  );
}

export default FormMultiStep;
```

---

### Tebak Dulu!
1. Mengapa di `useForm(...)` kita memasang opsi **`shouldUnregister: false`**?
2. Apa yang akan terjadi jika tombol **Lanjut →** lupa diberi `type="button"`?

**Jawaban:**
1. Karena saat pindah dari Langkah 1 ke Langkah 2, elemen `<input>` Langkah 1 hilang dari layar (*unmount*). Dengan `shouldUnregister: false` (default modern RHF, tapi sangat bagus ditulis eksplisit!), React Hook Form **tetap menyimpan nilai Langkah 1 di memori** sehingga tidak hilang saat kamu klik Kembali atau di Langkah Ringkasan!
2. Tombol di dalam `<form>` tanpa `type="button"` otomatis dianggap `type="submit"`, sehingga mengklik **Lanjut →** di Langkah 1 malah memicu `handleSubmit(onSubmit)` seluruh form!

---

## 5. Kesalahan Umum pada Multi-Step Form

1. **Lupa `await` di depan `trigger(...)`:** `trigger()` mengembalikan **Promise**! Tanpa `await`, `if (trigger(...))` selalu bernilai `true` (karena Promise adalah object) sehingga pengguna bisa loncat ke Langkah 2 meski semua kolom kosong!
2. **Membuat `useForm()` terpisah di tiap komponen langkah:** Begitu pindah langkah, seluruh data langkah sebelumnya langsung hilang!
3. **Lupa `type="button"` pada tombol Kembali dan Lanjut.**
4. **Mengisi nilai `defaultValues` dengan `undefined`:** Selalu definisikan `defaultValues` di `useForm` agar semua field terinisialisasi rapi.

---

## 6. Hubungan dengan API

Saat tombol **Kirim Pesanan ✓** di Langkah 4 diklik, seluruh data gabungan dari Langkah 1, 2, dan 3 sudah terkumpul menjadi **satu object `data` yang 100% valid**—tinggal dikirim dalam satu kali `POST /api/orders` dengan `JSON.stringify(data)`!

---

## 7. Latihan Bertingkat (Pengembangan Mandiri)

### Level 1 (Mudah)
Di Langkah 4 (Ringkasan), tambahkan tombol kecil **"Ubah"** di sebelah bagian Data Diri (`onClick={() => setLangkah(1)}`) dan di sebelah Alamat (`onClick={() => setLangkah(2)}`) agar pengguna bisa langsung melompat mengedit bagian tertentu!

### Level 2 (Sedang)
Tambahkan **bar progres persentase** di bawah `IndikatorProgres` (`style={{ width: `${(langkah / 4) * 100}%` }}`) sehingga di Langkah 1 lebarnya 25%, Langkah 2 -> 50%, Langkah 3 -> 75%, dan Langkah 4 -> 100%.

### Level 3 (Menantang — Tanpa Kerangka Kode)
Tambahkan kolom `namaBank` di Langkah 3 yang **hanya muncul dan hanya wajib diisi** jika `metodeBayar === "Transfer Bank"` (gunakan `watch("metodeBayar")` dari `useForm()` dan `.refine()` di Zod!).

---

## 8. Cek Pemahaman

1. **Apa fungsi `await trigger(["nama", "email"])` di dalam Multi-Step Form?**
2. **Kenapa `useForm()` harus diletakkan di komponen induk (`FormMultiStep`), bukan di masing-masing komponen langkah?**
3. **Apa fungsi `getValues()` di Langkah 4 (Ringkasan)?**
4. **Kenapa tombol `Lanjut →` dan `← Kembali` wajib memiliki `type="button"`?**
5. **Jelaskan dengan kata-katamu sendiri:**
   Apa yang terjadi jika kamu lupa menulis kata `await` di baris `const valid = await trigger(fieldPerLangkah[langkah]);`?

---

## 9. Ringkasan Cepat (Cheat Sheet)

1. Simpan 1 `useForm()` di **komponen induk** agar data seluruh langkah tidak hilang saat pindah maju/mundur.
2. Gunakan state `langkah` (`1..4`) untuk mengatur langkah mana yang sedang dirender.
3. Validasi **per langkah** menggunakan **`const valid = await trigger(fieldPerLangkah[langkah])`**.
4. Selalu beri **`type="button"`** pada tombol **Kembali** dan **Lanjut**, dan **`type="submit"`** hanya pada tombol akhir.
5. Gunakan **`getValues()`** untuk menampilkan pratinjau data di Langkah Ringkasan.
6. Pasang **`shouldUnregister: false`** dan **`defaultValues`** di `useForm()` agar data aman saat input *unmount*.
7. Tampilkan **Layar Sukses** memakai *early return* (`if (selesai) return ...`) plus tombol `reset()`.

---

### Materi Berikutnya
Tinggal 1 materi terakhir di Fase 2: **Materi 19 — Ujian Akhir Fase 2 (Standar Lulus)**! Di sana kamu akan mendapatkan **3 tantangan membangun halaman React interaktif dari nol TANPA kerangka kode**, lengkap dengan rubrik penilaian dan solusi pembanding untuk memastikan kamu benar-benar siap masuk ke Fase 3 (Integrasi RESTful API)!

---

## Jawaban Lengkap Proyek 3 (Terpisah)

### Bagian yang Dilengkapi di `src/components/FormMultiStep.jsx`

```jsx
const handleLanjut = async () => {
  const valid = await trigger(fieldPerLangkah[langkah]);
  if (valid) {
    setLangkah((prev) => prev + 1);
  }
};

const handleKembali = () => {
  setLangkah((prev) => prev - 1);
};

const onSubmit = (data) => {
  console.log("Data pesanan final:", data);
  setSelesai(true);
};
```

**JSX Langkah 2, Langkah 3, dan Langkah 4:**
```jsx
{/* LANGKAH 2: Alamat */}
{langkah === 2 && (
  <div className="space-y-3">
    <div>
      <label className="block text-sm font-medium mb-1">Alamat Lengkap</label>
      <textarea {...register("alamat")} rows={3} className="w-full border rounded-lg p-3 text-sm" />
      {errors.alamat && <p className="text-xs text-red-600 mt-1">{errors.alamat.message}</p>}
    </div>
    <div className="grid grid-cols-2 gap-3">
      <div>
        <label className="block text-sm font-medium mb-1">Kota</label>
        <input {...register("kota")} className="w-full border rounded-lg px-3 py-2 text-sm" />
        {errors.kota && <p className="text-xs text-red-600 mt-1">{errors.kota.message}</p>}
      </div>
      <div>
        <label className="block text-sm font-medium mb-1">Kode Pos</label>
        <input {...register("kodePos")} className="w-full border rounded-lg px-3 py-2 text-sm" />
        {errors.kodePos && <p className="text-xs text-red-600 mt-1">{errors.kodePos.message}</p>}
      </div>
    </div>
  </div>
)}

{/* LANGKAH 3: Pembayaran */}
{langkah === 3 && (
  <div className="space-y-3">
    <div>
      <label className="block text-sm font-medium mb-1">Metode Pembayaran</label>
      <select {...register("metodeBayar")} className="w-full border rounded-lg px-3 py-2 text-sm bg-white">
        <option value="QRIS">QRIS (Otomatis)</option>
        <option value="Transfer Bank">Transfer Bank</option>
        <option value="COD">Bayar di Tempat (COD)</option>
      </select>
      {errors.metodeBayar && <p className="text-xs text-red-600 mt-1">{errors.metodeBayar.message}</p>}
    </div>
    <div>
      <label className="block text-sm font-medium mb-1">Catatan untuk Kurir (Opsional)</label>
      <input {...register("catatan")} placeholder="Misal: Titip di pos satpam" className="w-full border rounded-lg px-3 py-2 text-sm" />
    </div>
  </div>
)}

{/* LANGKAH 4: Ringkasan */}
{langkah === 4 && (
  <div className="p-4 bg-gray-50 rounded-xl border space-y-2 text-sm">
    <h2 className="font-bold text-gray-800 mb-2">Periksa Kembali Data Pesananmu:</h2>
    <p><strong>Nama:</strong> {dataRingkasan.nama}</p>
    <p><strong>Email / HP:</strong> {dataRingkasan.email} / {dataRingkasan.noHp}</p>
    <p><strong>Alamat:</strong> {dataRingkasan.alamat}, {dataRingkasan.kota} ({dataRingkasan.kodePos})</p>
    <p><strong>Pembayaran:</strong> {dataRingkasan.metodeBayar}</p>
    {dataRingkasan.catatan && <p><strong>Catatan:</strong> {dataRingkasan.catatan}</p>}
  </div>
)}
```

### `src/App.jsx`
```jsx
import FormMultiStep from "./components/FormMultiStep";

function App() {
  return (
    <div className="min-h-screen bg-gray-100 p-6 flex items-center justify-center">
      <div className="w-full max-w-lg">
        <FormMultiStep />
      </div>
    </div>
  );
}

export default App;
```

### Kunci Jawaban Cek Pemahaman (Nomor 1–4)
1. Memicu validasi Zod **hanya pada field-field tertentu** di langkah aktif dan mengembalikan Promise (`true` jika lolos, `false` jika ada error).
2. Agar seluruh data tetap hidup di satu tempat saat komponen langkah berganti (*mount/unmount*), sehingga data tidak hilang ketika pengguna menekan tombol Kembali.
3. Mengambil seluruh nilai terbaru dari semua kolom form untuk ditampilkan di halaman Ringkasan.
4. Agar mengklik tombol tersebut di dalam `<form>` tidak dianggap sebagai `type="submit"` yang langsung mengirim seluruh formulir.
