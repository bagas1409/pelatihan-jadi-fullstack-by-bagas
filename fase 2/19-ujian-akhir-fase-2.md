# Fase 2 — Materi 19: Ujian Akhir Fase 2 (Standar Lulus React Interaktif)

> **Ujian Akhir (Standar Lulus):** 3 tantangan membangun halaman React interaktif **dari nol TANPA kerangka kode** — lengkap dengan daftar kebutuhan, rubrik penilaian 100 poin, dan contoh solusi pembanding terpisah di bagian paling bawah.

---

## 1. Gambaran Besar

Kamu sudah menuntaskan seluruh 15 materi teori dan 3 proyek wajib di Fase 2. Sekarang tiba saatnya pembuktian terakhir: apakah kamu benar-benar bisa **membangun halaman React interaktif dari layar kosong tanpa menyalin kerangka kode**?

Ujian akhir ini memberikan **3 tantangan aplikasi nyata** (*Catatan Keuangan*, *Pemesanan Hotel*, dan *Jadwal Kuliah*) hanya dalam bentuk daftar kebutuhan. Jika kamu mencapai **standar lulus (minimal 80/100 berdasarkan rubrik penilaian)**, artinya kamu sudah 100% siap melangkah ke **Fase 3: Integrasi RESTful API**!

---

## 2. Analogi Dunia Nyata

Bayangkan ujian ini seperti **sidang proyek mandiri sebelum magang di perusahaan teknologi**:

- Tidak ada lagi kerangka `// TODO` dari mentor.
- Kamu hanya menerima **daftar kebutuhan klien (*product requirements*)**—lalu kamu sendiri yang merancang pohon komponen, memilih lokasi state (lokal vs *lifting state up*), menjaga immutability, memasang `key`, dan memastikan validasi berjalan mulus!

---

## 3. Aturan Main & Rubrik Penilaian Resmi

### Aturan Pengerjaan
1. Buat folder atau file baru di proyek Vite + Tailwind-mu untuk masing-masing tantangan.
2. Kerjakan **tanpa melihat Contoh Solusi Pembanding** di bagian bawah terlebih dahulu.
3. Jalankan dan uji sendiri setiap tombol, input, filter, validasi, dan refresh browser (untuk `localStorage`).

### Rubrik Penilaian (Total 100 Poin — Berlaku untuk Gabungan 3 Tantangan)

| Kriteria Penilaian | Bobot | Indikator Nilai Penuh |
| --- | --- | --- |
| **1. Rancangan State & Derived State** | **20 poin** | State disimpan di tempat yang tepat (tidak ada state duplikat untuk total/saldo/sisa yang bisa dihitung langsung). |
| **2. Immutability (Tanpa Mutasi)** | **20 poin** | Semua tambah/hapus/edit/sort memakai spread (`...`), `filter`, `map`, `[...arr].sort()` — nol `.push()`/`.splice()` pada state! |
| **3. `key` Unik & Stabil** | **15 poin** | Semua `.map()` memakai `key={item.id}` yang unik (`crypto.randomUUID()` atau ID data), tidak memakai `index` atau `Math.random()`. |
| **4. Event Handling & `preventDefault`** | **15 poin** | Tidak ada `onClick={fn()}` yang langsung terpanggil saat render; semua form memakai `onSubmit` + `e.preventDefault()` (atau `handleSubmit`). |
| **5. Struktur Komponen Rapi** | **15 poin** | Halaman dipecah menjadi minimal 2–3 komponen kecil yang jelas tugasnya dengan penamaan *PascalCase* dan aliran `props`/callback bersih. |
| **6. Validasi, UX & Persistence** | **15 poin** | Validasi input berjalan (menolak data kosong/salah), empty state tampil saat list kosong, dan `localStorage` memakai *lazy initial state* + `try/catch`. |

**Standar Lulus:**
- **90 – 100:** **Lulus Sangat Baik** — Siap penuh masuk **Fase 3 (RESTful API)**!
- **80 – 89:** **Lulus (Standar Lulus)** — Fondasi React kuat, siap lanjut ke Fase 3!
- **60 – 79:** **Hampir Lulus** — Tinjau ulang kriteria rubrik yang nilainya kurang, perbaiki kodemu, lalu nilai ulang.
- **< 60:** **Perlu Penguatan** — Ulangi Proyek 16–18 dulu sebelum lanjut ke Fase 3.

---

## 4. Studi Kasus Utama: 3 Tantangan Membangun dari Nol (TANPA Kerangka Kode!)

---

### Tantangan 1 (Bobot 35 poin): Aplikasi Catatan Keuangan Pribadi ("KasHarian")

**Daftar Kebutuhan:**
1. Pengguna dapat menambah transaksi baru berisi: **keterangan** (teks, wajib diisi), **nominal** (angka > 0), dan **jenis** (`"pemasukan"` atau `"pengeluaran"`).
2. Di bagian atas, tampilkan 3 kartu ringkasan otomatis (*derived state*): **Saldo Akhir**, **Total Pemasukan**, dan **Total Pengeluaran** (format Rupiah).
3. Sediakan tombol filter daftar transaksi: **Semua**, **Pemasukan**, dan **Pengeluaran**.
4. Setiap baris transaksi menampilkan keterangan, nominal (hijau dengan `+` untuk pemasukan, merah dengan `-` untuk pengeluaran), dan tombol **Hapus**.
5. Tampilkan pesan kosong yang ramah jika belum ada transaksi di filter aktif.
6. Seluruh daftar transaksi **tersimpan otomatis di `localStorage`** (tahan refresh browser, memakai *lazy initial state* + `try/catch`).
7. Pecah minimal menjadi 2–3 komponen rapi (misalnya `RingkasanSaldo`, `FormTransaksi`, `DaftarTransaksi`).

---

### Tantangan 2 (Bobot 35 poin): Halaman Pemesanan Kamar Hotel ("StayYuk")

**Daftar Kebutuhan:**
1. Sediakan minimal 5 data dummy kamar hotel (`id`, `nama`, `tipe`: `"Standard"`/`"Deluxe"`/`"Suite"`, `hargaPerMalam`, `tersedia`).
2. Sediakan **kotak pencarian dengan `useDebounce` (400 ms)**, **filter tipe kamar**, dan **sort harga** (`Termurah` / `Termahal`) tanpa merusak array asli.
3. Pengguna dapat mengklik tombol **"Pilih Kamar"** pada kamar yang tersedia (kamar yang `tersedia: false` tombolnya `disabled`).
4. Buat komponen terpisah **`PanelBooking`** (terhubung lewat *Lifting State Up*!) yang menampilkan:
   - Kamar yang sedang dipilih,
   - Tombol `+` / `-` untuk mengatur **jumlah malam** (minimal `1` malam),
   - Perhitungan otomatis **Total Biaya (`hargaPerMalam * jumlahMalam`)**,
   - Tombol **"Konfirmasi Pesanan"** yang menampilkan layar sukses beserta ringkasan pesanan dan tombol **"Pesan Lagi"**.

---

### Tantangan 3 (Bobot 30 poin): Pengatur Jadwal Kuliah Mingguan ("JadwalKu")

**Daftar Kebutuhan:**
1. Buat formulir tambah jadwal kuliah menggunakan **React Hook Form + Zod** dengan 4 kolom:
   - `matkul` (minimal 3 karakter),
   - `hari` (dropdown: `"Senin"`, `"Selasa"`, `"Rabu"`, `"Kamis"`, `"Jumat"`),
   - `jam` (teks wajib diisi, misal `"08:00 - 10:00"`),
   - `sks` (angka antara `1` sampai `6`, pakai `z.coerce.number()`!).
2. Tampilkan pesan error merah tepat di bawah kolom yang tidak valid, dan kosongkan form (`reset()`) setelah berhasil ditambahkan.
3. Sediakan tab filter hari (`Semua`, `Senin`, `Selasa`, `Rabu`, `Kamis`, `Jumat`).
4. Tampilkan daftar jadwal yang sesuai filter hari, tombol **Hapus** di setiap jadwal, serta total **SKS** yang sedang tampil (*derived state*).

---

### Cek Mandiri Sebelum Membuka Solusi Pembanding!
Sebelum mengintip bagian bawah, periksa kodemu terhadap 2 pertanyaan ini:
1. Di Tantangan 1 (*KasHarian*), apakah kamu menyimpan `saldo`, `totalMasuk`, dan `totalKeluar` di `useState`, atau menghitungnya langsung dari `transaksi`?
2. Di Tantangan 2 (*StayYuk*), apakah kamu memanggil `.sort()` langsung pada data kamar asli atau menyalinnya dulu dengan `[...]`?

*(Jawaban ideal: (1) Hitung langsung sebagai **derived state**, BUKAN `useState`; (2) Wajib salin dulu dengan `[...]` agar data asli tidak bermutasi!)*

---

## 5. Kesalahan Umum yang Paling Sering Mengurangi Nilai Ujian

1. **Menggunakan `.push()` atau `.sort()` langsung pada state/data asli** (mengurangi poin Immutability).
2. **Menggunakan `key={index}` pada daftar transaksi atau jadwal yang bisa dihapus** (mengurangi poin `key`).
3. **Lupa *lazy initial state* di `localStorage`** sehingga saat halaman di-refresh, data lama malah tertimpa `[]`.
4. **Lupa `z.coerce.number()` untuk input SKS di Tantangan 3**, menyebabkan validasi Zod selalu menolak angka dari `<input type="number" />`.

---

## 6. Hubungan dengan API (Jembatan ke Fase 3)

Kalau kamu berhasil menyelesaikan 3 tantangan di atas dengan skor **≥ 80/100**, lihat apa yang sudah kamu kuasai:
- Kamu sudah bisa merancang arsitektur komponen dan state dari nol.
- Kamu sudah terbiasa dengan immutability, list/key, conditional rendering, form validasi, routing, custom hook, dan state global.

Di **Fase 3 (Integrasi RESTful API)** nanti, kamu **tidak lagi pusing soal dasar React**—kamu bisa fokus 100% pada `fetch` / Axios, autentikasi JWT, `TanStack Query`, pagination, upload file, dan optimasi komunikasi dengan backend!

---

## 7. Latihan Bertingkat (Tantangan Ekstra — Aplikasi Polling Kelas "VoteKelas")

Jika masih ingin tantangan bonus setelah ujian:
- **Level 1 (Mudah):** Buat 3 kandidat ketua kelas dengan tombol `"Vote"` yang menaikkan jumlah suara kandidat tersebut secara immutable.
- **Level 2 (Sedang):** Hitung total suara dan tampilkan **persentase + progress bar** untuk tiap kandidat (*derived state*).
- **Level 3 (Menantang):** Simpan status `sudahVote` di `localStorage` agar pengguna hanya bisa memilih 1 kali (nonaktifkan semua tombol vote setelah memilih), plus tombol `"Reset Polling"` untuk panitia.

---

## 8. Cek Pemahaman (Refleksi Akhir Fase 2)

1. **Apa 3 aturan utama saat mengelola state array di React?**
2. **Kapan kamu memilih `useState`, kapan `useRef`, dan kapan `useEffect`?**
3. **Kapan kamu cukup memakai *Lifting State Up*, dan kapan sebaiknya beralih ke Context API atau Zustand?**
4. **Mengapa pasangan React Hook Form + Zod jauh lebih nyaman daripada validasi manual untuk form panjang?**
5. **Jelaskan dengan kata-katamu sendiri:**
   Bayangkan kamu sedang menjelaskan kepada teman semester 5 yang baru mau belajar React: *"Bagaimana sebenarnya cara kerja React mengubah tampilan layar saat tombol diklik?"* Jelaskan dalam 3–4 kalimat sederhana!

---

## 9. Ringkasan Cepat (Peta Besar React Interaktif — Fase 2)

1. **Struktur UI:** Pecah halaman menjadi komponen *PascalCase*, alirkan data lewat `props` (*read-only*), dan buat pembungkus fleksibel dengan `children`.
2. **Interaktivitas:** Tangkap aksi lewat `onClick`/`onChange`/`onSubmit` (`e.preventDefault()`), ubah data lewat `useState` agar React melakukan **re-render**.
3. **Tampilan Dinamis:** Gunakan ternary (`? :`), `&&` (hati-hati jebakan angka `0`!), *early return*, dan `.map()` dengan `key={item.id}` unik & stabil.
4. **Data Bersih:** Selalu update array/object secara **immutable** (`spread`, `filter`, `map`) dan hitung nilai turunan sebagai **derived state**.
5. **Hooks Inti:** `useEffect` untuk *side effect* + cleanup, `useRef` untuk DOM & data tanpa re-render, `useMemo`/`useCallback` hanya bila perlu (*ukur dulu!*), dan **Custom Hook** (`use...`) untuk logika berulang.
6. **Skala Aplikasi:** Gunakan **React Router** untuk multi-halaman, **React Hook Form + Zod** untuk validasi form, dan **Context API / Zustand** untuk state global.
7. **Kesiapan API:** Seluruh pola di Fase 2 ini sudah dirancang agar langsung nyambung mulus ke **Fase 3 (RESTful API)**!

---

### Langkah Berikutnya
Selamat atas kelulusanmu menyelesaikan seluruh **19 Materi Fase 2 (React Interaktif)**! Kamu kini siap melangkah ke **Fase 3: Integrasi RESTful API** (menghubungkan aplikasi React-mu ke backend sungguhan dengan `fetch`/Axios, TanStack Query, autentikasi, dan CRUD penuh).

---

## Contoh Solusi Pembanding (Terpisah)

> Gunakan solusi di bawah ini sebagai pembanding setelah kamu selesai mengerjakan 3 tantangan di atas sendiri!

### Contoh Solusi Tantangan 1: KasHarian (`src/App.jsx`)
```jsx
import { useState, useEffect } from "react";

const KUNCI_KAS = "kasharian_transaksi";

function RingkasanSaldo({ transaksi }) {
  const masuk = transaksi
    .filter((t) => t.jenis === "pemasukan")
    .reduce((acc, t) => acc + t.nominal, 0);
  const keluar = transaksi
    .filter((t) => t.jenis === "pengeluaran")
    .reduce((acc, t) => acc + t.nominal, 0);
  const saldo = masuk - keluar;

  return (
    <div className="grid grid-cols-3 gap-2 text-center">
      <div className="p-3 bg-blue-50 border border-blue-200 rounded-xl">
        <p className="text-xs text-blue-600">Saldo</p>
        <p className="font-bold text-sm text-blue-900">Rp{saldo.toLocaleString("id-ID")}</p>
      </div>
      <div className="p-3 bg-green-50 border border-green-200 rounded-xl">
        <p className="text-xs text-green-600">Masuk</p>
        <p className="font-bold text-sm text-green-800">Rp{masuk.toLocaleString("id-ID")}</p>
      </div>
      <div className="p-3 bg-red-50 border border-red-200 rounded-xl">
        <p className="text-xs text-red-600">Keluar</p>
        <p className="font-bold text-sm text-red-800">Rp{keluar.toLocaleString("id-ID")}</p>
      </div>
    </div>
  );
}

function FormTransaksi({ onTambah }) {
  const [keterangan, setKeterangan] = useState("");
  const [nominal, setNominal] = useState("");
  const [jenis, setJenis] = useState("pengeluaran");
  const [error, setError] = useState("");

  const handleSubmit = (e) => {
    e.preventDefault();
    const angka = Number(nominal);
    if (!keterangan.trim() || angka <= 0) {
      setError("Keterangan wajib diisi dan nominal harus lebih dari 0.");
      return;
    }
    onTambah({ id: crypto.randomUUID(), keterangan: keterangan.trim(), nominal: angka, jenis });
    setKeterangan("");
    setNominal("");
    setError("");
  };

  return (
    <form onSubmit={handleSubmit} className="space-y-2.5">
      <div className="flex gap-2">
        <input
          value={keterangan}
          onChange={(e) => setKeterangan(e.target.value)}
          placeholder="Keterangan (misal: Makan Siang)"
          className="flex-1 border rounded-lg px-3 py-2 text-sm"
        />
        <select
          value={jenis}
          onChange={(e) => setJenis(e.target.value)}
          className="border rounded-lg px-2 py-2 text-sm bg-white"
        >
          <option value="pengeluaran">Keluar</option>
          <option value="pemasukan">Masuk</option>
        </select>
      </div>
      <div className="flex gap-2">
        <input
          type="number"
          value={nominal}
          onChange={(e) => setNominal(e.target.value)}
          placeholder="Nominal (Rp)"
          className="flex-1 border rounded-lg px-3 py-2 text-sm"
        />
        <button type="submit" className="px-4 py-2 bg-blue-600 text-white text-sm font-semibold rounded-lg">
          Tambah
        </button>
      </div>
      {error && <p className="text-xs text-red-600">{error}</p>}
    </form>
  );
}

export default function KasHarian() {
  const [transaksi, setTransaksi] = useState(() => {
    try {
      const data = localStorage.getItem(KUNCI_KAS);
      return data ? JSON.parse(data) : [];
    } catch {
      return [];
    }
  });
  const [filter, setFilter] = useState("semua");

  useEffect(() => {
    localStorage.setItem(KUNCI_KAS, JSON.stringify(transaksi));
  }, [transaksi]);

  const tampil = transaksi.filter((t) => filter === "semua" || t.jenis === filter);

  return (
    <div className="min-h-screen bg-gray-100 p-6">
      <div className="max-w-md mx-auto bg-white p-6 rounded-2xl border space-y-5">
        <h1 className="text-xl font-bold">💰 KasHarian</h1>
        <RingkasanSaldo transaksi={transaksi} />
        <FormTransaksi onTambah={(baru) => setTransaksi((p) => [baru, ...p])} />

        <div className="flex gap-2 text-xs">
          {["semua", "pemasukan", "pengeluaran"].map((f) => (
            <button
              key={f}
              onClick={() => setFilter(f)}
              className={`px-3 py-1 rounded-lg capitalize border ${
                filter === f ? "bg-blue-600 text-white" : "bg-gray-50"
              }`}
            >
              {f}
            </button>
          ))}
        </div>

        {tampil.length === 0 ? (
          <p className="text-center text-xs text-gray-400 py-6">Belum ada transaksi.</p>
        ) : (
          <ul className="space-y-2">
            {tampil.map((t) => (
              <li key={t.id} className="p-3 border rounded-xl flex justify-between items-center text-sm">
                <span>{t.keterangan}</span>
                <div className="flex items-center gap-3">
                  <span className={`font-bold ${t.jenis === "pemasukan" ? "text-green-600" : "text-red-600"}`}>
                    {t.jenis === "pemasukan" ? "+" : "-"}Rp{t.nominal.toLocaleString("id-ID")}
                  </span>
                  <button
                    onClick={() => setTransaksi((p) => p.filter((x) => x.id !== t.id))}
                    className="text-xs text-gray-400 hover:text-red-600"
                  >
                    Hapus
                  </button>
                </div>
              </li>
            ))}
          </ul>
        )}
      </div>
    </div>
  );
}
```

---

### Contoh Solusi Tantangan 2: StayYuk (`src/App.jsx`)
```jsx
import { useState, useEffect } from "react";

const daftarKamar = [
  { id: 1, nama: "Standard Garden", tipe: "Standard", hargaPerMalam: 350000, tersedia: true },
  { id: 2, nama: "Deluxe City View", tipe: "Deluxe", hargaPerMalam: 550000, tersedia: true },
  { id: 3, nama: "Deluxe Poolside", tipe: "Deluxe", hargaPerMalam: 600000, tersedia: false },
  { id: 4, nama: "Executive Suite", tipe: "Suite", hargaPerMalam: 1100000, tersedia: true },
  { id: 5, nama: "Standard Cozy", tipe: "Standard", hargaPerMalam: 320000, tersedia: true }
];

function useDebounce(val, ms = 400) {
  const [debounced, setDebounced] = useState(val);
  useEffect(() => {
    const t = setTimeout(() => setDebounced(val), ms);
    return () => clearTimeout(t);
  }, [val, ms]);
  return debounced;
}

function PanelBooking({ kamar, malam, onUbahMalam, onKonfirmasi }) {
  if (!kamar) {
    return (
      <div className="p-5 bg-white border rounded-2xl text-sm text-gray-400 text-center">
        Pilih salah satu kamar untuk melihat rincian booking.
      </div>
    );
  }
  const total = kamar.hargaPerMalam * malam;

  return (
    <div className="p-5 bg-white border border-blue-200 rounded-2xl space-y-3">
      <h2 className="font-bold text-gray-900">Ringkasan Booking</h2>
      <p className="text-sm">{kamar.nama} ({kamar.tipe})</p>
      <div className="flex items-center justify-between text-sm">
        <span>Lama Menginap</span>
        <div className="flex items-center gap-2">
          <button onClick={() => onUbahMalam(-1)} className="w-7 h-7 bg-gray-100 rounded font-bold">-</button>
          <span className="font-semibold">{malam} malam</span>
          <button onClick={() => onUbahMalam(1)} className="w-7 h-7 bg-gray-100 rounded font-bold">+</button>
        </div>
      </div>
      <div className="pt-2 border-t flex justify-between font-bold text-blue-700">
        <span>Total</span>
        <span>Rp{total.toLocaleString("id-ID")}</span>
      </div>
      <button onClick={onKonfirmasi} className="w-full py-2.5 bg-blue-600 text-white rounded-xl text-sm font-semibold">
        Konfirmasi Pesanan
      </button>
    </div>
  );
}

export default function StayYuk() {
  const [cari, setCari] = useState("");
  const [tipe, setTipe] = useState("Semua");
  const [urut, setUrut] = useState("termurah");
  const [kamarDipilih, setKamarDipilih] = useState(null);
  const [malam, setMalam] = useState(1);
  const [sukses, setSukses] = useState(false);

  const cariDebounced = useDebounce(cari, 400);

  const kamarTampil = [...daftarKamar]
    .filter((k) => tipe === "Semua" || k.tipe === tipe)
    .filter((k) => k.nama.toLowerCase().includes(cariDebounced.trim().toLowerCase()))
    .sort((a, b) => (urut === "termahal" ? b.hargaPerMalam - a.hargaPerMalam : a.hargaPerMalam - b.hargaPerMalam));

  if (sukses) {
    return (
      <div className="min-h-screen bg-gray-100 flex items-center justify-center p-6">
        <div className="bg-white p-8 rounded-2xl border border-green-200 text-center space-y-3 max-w-sm">
          <h2 className="text-xl font-bold text-green-700">🏨 Booking Berhasil!</h2>
          <p className="text-sm text-gray-600">
            {kamarDipilih.nama} untuk {malam} malam (Rp{(kamarDipilih.hargaPerMalam * malam).toLocaleString("id-ID")}).
          </p>
          <button
            onClick={() => { setSukses(false); setKamarDipilih(null); setMalam(1); }}
            className="px-4 py-2 bg-green-600 text-white rounded-lg text-sm font-semibold"
          >
            Pesan Lagi
          </button>
        </div>
      </div>
    );
  }

  return (
    <div className="min-h-screen bg-gray-100 p-6">
      <div className="max-w-3xl mx-auto space-y-5">
        <h1 className="text-2xl font-bold">🏨 StayYuk</h1>
        <div className="flex flex-wrap gap-2">
          <input
            value={cari}
            onChange={(e) => setCari(e.target.value)}
            placeholder="Cari kamar..."
            className="flex-1 border rounded-xl px-3 py-2 text-sm bg-white"
          />
          <select value={tipe} onChange={(e) => setTipe(e.target.value)} className="border rounded-xl px-3 py-2 text-sm bg-white">
            {["Semua", "Standard", "Deluxe", "Suite"].map((t) => <option key={t}>{t}</option>)}
          </select>
          <select value={urut} onChange={(e) => setUrut(e.target.value)} className="border rounded-xl px-3 py-2 text-sm bg-white">
            <option value="termurah">Termurah</option>
            <option value="termahal">Termahal</option>
          </select>
        </div>

        <div className="grid grid-cols-1 md:grid-cols-3 gap-4 items-start">
          <div className="md:col-span-2 space-y-3">
            {kamarTampil.map((k) => (
              <div key={k.id} className="p-4 bg-white border rounded-xl flex justify-between items-center">
                <div>
                  <span className="text-xs px-2 py-0.5 bg-gray-100 rounded-full">{k.tipe}</span>
                  <h3 className="font-bold text-sm mt-1">{k.nama}</h3>
                  <p className="text-blue-600 font-semibold text-xs">Rp{k.hargaPerMalam.toLocaleString("id-ID")}/malam</p>
                </div>
                <button
                  disabled={!k.tersedia}
                  onClick={() => { setKamarDipilih(k); setMalam(1); }}
                  className="px-3 py-2 bg-blue-600 text-white text-xs font-semibold rounded-lg disabled:bg-gray-300"
                >
                  {k.tersedia ? "Pilih Kamar" : "Penuh"}
                </button>
              </div>
            ))}
          </div>

          <PanelBooking
            kamar={kamarDipilih}
            malam={malam}
            onUbahMalam={(d) => setMalam((p) => (p + d < 1 ? 1 : p + d))}
            onKonfirmasi={() => setSukses(true)}
          />
        </div>
      </div>
    </div>
  );
}
```

---

### Contoh Solusi Tantangan 3: JadwalKu (`src/App.jsx`)
```jsx
import { useState } from "react";
import { useForm } from "react-hook-form";
import { z } from "zod";
import { zodResolver } from "@hookform/resolvers/zod";

const daftarHari = ["Senin", "Selasa", "Rabu", "Kamis", "Jumat"];

const skemaJadwal = z.object({
  matkul: z.string().trim().min(3, "Nama mata kuliah minimal 3 karakter"),
  hari: z.enum(["Senin", "Selasa", "Rabu", "Kamis", "Jumat"]),
  jam: z.string().trim().min(3, "Jam kuliah wajib diisi"),
  sks: z.coerce.number().min(1, "Minimal 1 SKS").max(6, "Maksimal 6 SKS")
});

export default function JadwalKu() {
  const [jadwal, setJadwal] = useState([]);
  const [hariAktif, setHariAktif] = useState("Semua");

  const { register, handleSubmit, reset, formState: { errors } } = useForm({
    resolver: zodResolver(skemaJadwal),
    defaultValues: { hari: "Senin", sks: 3 }
  });

  const onSubmit = (data) => {
    setJadwal((prev) => [...prev, { id: crypto.randomUUID(), ...data }]);
    reset({ matkul: "", hari: data.hari, jam: "", sks: 3 });
  };

  const tampil = jadwal.filter((j) => hariAktif === "Semua" || j.hari === hariAktif);
  const totalSks = tampil.reduce((acc, j) => acc + j.sks, 0);

  return (
    <div className="min-h-screen bg-gray-100 p-6">
      <div className="max-w-lg mx-auto bg-white p-6 rounded-2xl border space-y-5">
        <div className="flex justify-between items-center">
          <h1 className="text-xl font-bold">📅 JadwalKu</h1>
          <span className="text-xs px-2.5 py-1 bg-blue-50 text-blue-700 font-semibold rounded-full">
            Total: {totalSks} SKS
          </span>
        </div>

        <form onSubmit={handleSubmit(onSubmit)} className="grid grid-cols-2 gap-2.5">
          <div className="col-span-2">
            <input {...register("matkul")} placeholder="Nama Mata Kuliah" className="w-full border rounded-lg px-3 py-2 text-sm" />
            {errors.matkul && <p className="text-xs text-red-600 mt-1">{errors.matkul.message}</p>}
          </div>
          <div>
            <select {...register("hari")} className="w-full border rounded-lg px-3 py-2 text-sm bg-white">
              {daftarHari.map((h) => <option key={h} value={h}>{h}</option>)}
            </select>
          </div>
          <div>
            <input type="number" {...register("sks")} placeholder="SKS (1-6)" className="w-full border rounded-lg px-3 py-2 text-sm" />
            {errors.sks && <p className="text-xs text-red-600 mt-1">{errors.sks.message}</p>}
          </div>
          <div className="col-span-2 flex gap-2">
            <div className="flex-1">
              <input {...register("jam")} placeholder="Jam (misal: 08:00 - 10:00)" className="w-full border rounded-lg px-3 py-2 text-sm" />
              {errors.jam && <p className="text-xs text-red-600 mt-1">{errors.jam.message}</p>}
            </div>
            <button type="submit" className="px-4 py-2 bg-blue-600 text-white text-sm font-semibold rounded-lg self-start">
              Tambah
            </button>
          </div>
        </form>

        <div className="flex flex-wrap gap-1.5 text-xs">
          {["Semua", ...daftarHari].map((h) => (
            <button
              key={h}
              onClick={() => setHariAktif(h)}
              className={`px-2.5 py-1 rounded-lg border ${hariAktif === h ? "bg-blue-600 text-white" : "bg-gray-50"}`}
            >
              {h}
            </button>
          ))}
        </div>

        {tampil.length === 0 ? (
          <p className="text-center text-xs text-gray-400 py-6">Belum ada jadwal untuk hari ini.</p>
        ) : (
          <ul className="space-y-2">
            {tampil.map((j) => (
              <li key={j.id} className="p-3 border rounded-xl flex justify-between items-center text-sm">
                <div>
                  <p className="font-semibold">{j.matkul} ({j.sks} SKS)</p>
                  <p className="text-xs text-gray-500">{j.hari} • {j.jam}</p>
                </div>
                <button onClick={() => setJadwal((p) => p.filter((x) => x.id !== j.id))} className="text-xs text-red-500">
                  Hapus
                </button>
              </li>
            ))}
          </ul>
        )}
      </div>
    </div>
  );
}
```
