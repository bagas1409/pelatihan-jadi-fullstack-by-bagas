# Fase 3 — Materi 1: Client-Server dan Request-Response

> **Studi Kasus Utama:** Memesan makanan lewat aplikasi di restoran (pelanggan, pelayan, dapur) — memahami siapa *client*, siapa *server*, apa itu *request*, *response*, *stateless*, *API*, dan *REST*.

---

## 1. Gambaran Besar

Di Fase 2 kemarin, semua data aplikasi React kita masih ditulis manual di dalam file kode (seperti `const daftarProduk = [...]`) atau disimpan di `localStorage` browser sendiri. Masalahnya, di aplikasi nyata seperti Instagram, Shopee, atau portal kampus, data harus tersimpan di **satu pusat (server)** agar bisa diakses bersamaan oleh ribuan pengguna dari HP maupun laptop, serta selalu *up-to-date* saat admin mengubah harga atau menambah barang.

Untuk bisa "mengobrol" dengan server pusat tersebut, aplikasi React harus memahami model **Client-Server** dan alur **Request-Response** lewat **REST API**. Kalau kamu tidak paham konsep dasarnya dulu sebelum menulis kode `fetch`, kamu akan sering bingung membaca pesan error jaringan, salah menyalahkan kode React padahal server yang bermasalah, atau tidak tahu harus mengecek apa saat data tidak muncul di layar.

---

## 2. Analogi Dunia Nyata

Bayangkan kamu sedang **makan di sebuah restoran**:

Kamu duduk di meja (**Client**). Kamu tidak boleh langsung menerobos masuk ke **dapur (Server)** untuk mengambil bahan makanan di kulkas (**Database**). Kamu membutuhkan **pelayan (API)** yang menerima **kertas pesananmu (Request)**, mengantarnya ke dapur, lalu membawa kembali **piring makanan beserta struknya (Response)** ke mejamu!

| Bagian di Restoran (Analogi) | Istilah Teknis Aslinya | Penjelasan Singkat |
| --- | --- | --- |
| **Pelanggan di meja** | **Client** | Aplikasi yang dipakai pengguna (browser, React, aplikasi HP, atau Postman). |
| **Dapur + Koki** | **Server** | Komputer di internet yang memproses logika dan mengambil data dari database. |
| **Kulkas / Gudang bahan** | **Database** | Tempat penyimpanan data permanen milik server. |
| **Pelayan restoran** | **API** | Perantara resmi yang menerima pesanan dari Client dan mengantar jawaban dari Server. |
| **Buku Menu (aturan pesan)** | **Dokumentasi REST API** | Daftar alamat & aturan resmi apa saja yang boleh dipesan ke server. |
| **Kertas pesanan** | **HTTP Request** | Pesan permintaan yang dikirim Client ke Server. |
| **Piring makanan + Struk** | **HTTP Response** | Balasan dari Server (berisi status berhasil/gagal + data JSON). |
| **Pelayan pelupa (tidak hafal wajah)** | **Stateless** | Server tidak mengingat pesananmu 5 menit lalu; tiap pesanan baru harus bawa info lengkap. |

---

## 3. Konsep Inti, Langkah demi Langkah

### A. Diagram Alur Client-Server

```text
+-----------------------+       1. HTTP Request        +-----------------------+
|        CLIENT         |  ------------------------->  |        SERVER         |
|  (React / Browser /   |      (Minta / Kirim data)    |   (Backend + API)     |
|   Postman / HP)       |                              |          |            |
|                       |  <-------------------------  |          v            |
+-----------------------+       2. HTTP Response       |     [ Database ]      |
                               (Status Code + JSON)    +-----------------------+
```

Kenali 4 istilah penting di atas dengan bahasa awam:
1. **API (*Application Programming Interface*):** "Pelayan" atau jembatan perantara agar dua aplikasi (misalnya React di browser dan backend di server) bisa saling bertukar data dengan aturan yang jelas.
2. **REST (*Representational State Transfer*):** Gaya/kesepakatan standar dalam membangun API di web—menggunakan alamat URL yang rapi, metode HTTP (`GET`, `POST`, dll.), format data **JSON** (ingat Fase 1: format teks standar mirip object JavaScript), dan bersifat **stateless**.
3. **Stateless (Tidak Mengingat):** Setiap *request* diperlakukan oleh server sebagai **pertemuan yang benar-benar baru**. Server tidak menyimpan ingatan di kepalanya bahwa *"Oh, 2 menit lalu Budi baru login"*. Itulah sebabnya di request berikutnya, Client harus selalu menyertakan identitasnya lagi (misalnya token di Header—akan kita bahas di Materi 5 & 8!).
4. **Data Statis di React vs Data dari Server:**
   - **Data statis** (`const menu = [...]` di React): cuma ada di komputer masing-masing, tidak bisa diubah admin tanpa deploy ulang aplikasi.
   - **Data dari server**: disimpan terpusat di database; begitu admin menambah 1 menu di server, semua pengguna langsung melihat menu baru tersebut!

---

### B. Membedah Teks Mentah HTTP Request dan Response

Saat Client dan Server "mengobrol" lewat internet, sebenarnya mereka saling mengirim teks terstruktur seperti ini:

**Contoh HTTP Request (Client → Server):**
```http
GET /users/1 HTTP/1.1
Host: jsonplaceholder.typicode.com
Accept: application/json
```
Penjelasan baris per baris:
- Baris 1 (`GET /users/1 HTTP/1.1`): **Request Line** — perintahnya adalah `GET` (ambil data), alamat tujuannya `/users/1` (pengguna nomor 1), memakai protokol `HTTP/1.1`.
- Baris 2 (`Host: ...`): Alamat domain server tujuan.
- Baris 3 (`Accept: application/json`): Header yang memberi tahu server, *"Tolong balas dalam format JSON ya."*

**Contoh HTTP Response (Server → Client):**
```http
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "id": 1,
  "name": "Leanne Graham",
  "username": "Bret",
  "email": "Sincere@april.biz"
}
```
Penjelasan baris per baris:
- Baris 1 (`HTTP/1.1 200 OK`): **Status Line** — `200 OK` artinya permintaan **berhasil**!
- Baris 2 (`Content-Type: ...`): Header balasan yang memberi tahu Client bahwa isi paketnya adalah JSON.
- Baris 4–9: **Body Response** — data JSON asli yang diminta oleh Client!

---

### C. Perjalanan Sebuah Request

1. Pengguna membuka halaman profil di aplikasi React (Client).
2. Aplikasi menyusun **HTTP Request** (`GET` ke alamat `/users/1`).
3. Request dikirim melalui jaringan internet menuju **Server**.
4. Server menerima request, mencari data user `id = 1` di **Database**.
5. Server membungkus data tersebut menjadi teks **JSON**, menempelkan status **`200 OK`**, lalu mengirimkannya kembali sebagai **HTTP Response**.
6. Client (React) menerima response, membongkar JSON menjadi object JavaScript, memperbarui state, dan layar browser menampilkan profil `"Leanne Graham"`!

---

## 4. Praktik Langsung di Postman / Thunder Client

> **Catatan Jujur tentang API Latihan:** Di fase ini kita memakai API publik gratis **JSONPlaceholder** (`https://jsonplaceholder.typicode.com`) dan **DummyJSON** (`https://dummyjson.com`). Keduanya bersifat **simulasi latihan**: request `GET` mengembalikan data nyata, tetapi request ubah data (`POST`/`PUT`/`DELETE`) hanya berpura-pura sukses dan **tidak benar-benar menyimpan perubahan permanen** di server (agar tidak dirusak oleh jutaan pelajar lain di seluruh dunia). Ini 100% normal untuk latihan!

Mari kirim **request pertamamu** menggunakan **Postman** (aplikasi desktop) atau **Thunder Client** (ekstensi gratis di VS Code):

1. Buka Postman atau Thunder Client → klik **New Request**.
2. Pada dropdown metode di kiri atas, pastikan terpilih **`GET`**.
3. Pada kotak URL, ketik persis:
   ```text
   https://jsonplaceholder.typicode.com/users/1
   ```
4. Biarkan tab Params, Headers, dan Body kosong dulu.

**Tebak dulu sebelum klik tombol Send!**
- Menurutmu, **Status Code** apa yang akan muncul?
- Data siapa/apa yang akan muncul di kotak **Response Body**?

5. Sekarang klik tombol **Send**!

**Hasil yang HARUS muncul:**
- **Status:** `200 OK` (warna hijau)
- **Body (JSON):**
  ```json
  {
    "id": 1,
    "name": "Leanne Graham",
    "username": "Bret",
    "email": "Sincere@april.biz",
    "address": {
      "street": "Kulas Light",
      "city": "Gwenborough"
    }
  }
  ```
*(Kalau muncul `200 OK` dan data `Leanne Graham`, selamat—kamu baru saja melakukan komunikasi Client-Server pertamamu!)*

---

## 5. Studi Kasus Utama: Memesan Makanan Lewat Aplikasi Restoran

**Situasi:**
Kamu membuka aplikasi restoran **"PesanResto"** di HP-mu (Client) untuk melihat detail menu *"Nasi Goreng Spesial"* (`id = 1`). Aplikasi mengirimkan request ke server restoran, lalu server mengecek database dapur dan mengirim kembali detail harga serta deskripsi menu tersebut dalam bentuk JSON.

### Skenario 1: Berhasil (Normal)
- **Request:** `GET https://api.pesanresto.com/menu/1`
- **Response:** Status **`200 OK`** + Body JSON:
  ```json
  { "id": 1, "nama": "Nasi Goreng Spesial", "harga": 28000, "tersedia": true }
  ```
- **Kenapa berhasil?** Alamat URL tepat, server aktif, dan menu nomor `1` ada di database.

### Skenario 2: Gagal — Salah URL / Data Tidak Ada
- **Request:** `GET https://jsonplaceholder.typicode.com/users/9999` *(coba langsung di Postman/Thunder Client!)*
- **Response:** Status **`404 Not Found`** (warna merah/oranye) + Body `{}` (object kosong).
- **Kenapa gagal?** Servernya sehat dan menjawab dengan sopan, tetapi data nomor `9999` memang tidak ada di database!

### Skenario 3: Gagal — Tidak Ada Koneksi / Domain Salah Ketik
- **Request:** `GET https://server-ngawur-tidak-ada.xyz/menu/1`
- **Response:** **Tidak ada Status Code sama sekali**—Postman/Thunder Client langsung menampilkan error jaringan (`ENOTFOUND` / `Could not get response`). Artinya pesan bahkan belum sampai ke server!

---

## 6. Kesalahan Umum yang Sering Dialami Pemula

### Kesalahan 1: Salah Ketik URL (*Typo* Tunggal vs Jamak)
- **Gejala:** Status **`404 Not Found`**.
- **Penyebab:** Menulis `/user/1` padahal alamat resmi server adalah `/users/1` (pakai huruf `s`).
- **Perbaikan:** Selalu cek dokumentasi resmi API dan periksa setiap huruf pada URL.

### Kesalahan 2: Mengira Server "Mengingat" Request Sebelumnya
- **Gejala:** Request kedua ditolak (`401 Unauthorized`) padahal baru saja login di request pertama.
- **Penyebab:** Lupa sifat **stateless** REST API—server tidak menyimpan ingatan request sebelumnya!
- **Perbaikan:** Setiap request yang butuh identitas harus kembali melampirkan token di Header (akan kita pelajari di Materi 5 & 8).

### Kesalahan 3: Menyalahkan Kode Frontend Padahal Server Belum Dihubungi / Offline
- **Gejala:** Error `Failed to fetch` atau `ENOTFOUND` tanpa status code.
- **Penyebab:** Salah ketik domain, internet putus, atau server lokal belum dinyalakan.
- **Perbaikan:** Uji dulu URL-nya di Postman/Thunder Client untuk memastikan server benar-benar merespons!

### Kesalahan 4: Lupa Protokol `https://` atau Ada Spasi Nyasar di URL
- **Gejala:** Request gagal dikirim atau hasil `404`.
- **Perbaikan:** Pastikan URL diawali `https://` (atau `http://` untuk `localhost`) dan bersih dari spasi di depan/belakang.

---

## 7. Hubungan dengan React

Ini pratinjau singkat bagaimana konsep Request-Response hari ini akan muncul di kode React nanti *(pembahasan mendalamnya ada di fase berikutnya—ingat `async/await` dari Fase 1!)*:

```jsx
const ambilProfil = async () => {
  // 1. Client (React) mengirim HTTP Request GET ke Server
  const response = await fetch("https://jsonplaceholder.typicode.com/users/1");

  // 2. Cek apakah status response sukses (200-299)
  if (!response.ok) {
    throw new Error(`Gagal! Status: ${response.status}`);
  }

  // 3. Bongkar Body JSON dari HTTP Response menjadi object JavaScript
  const dataUser = await response.json();
  console.log(dataUser.name); // "Leanne Graham"
};
```

---

## 8. Latihan Bertingkat (Di Postman / Thunder Client)

Untuk latihan ini, kita pakai kasus baru: **Mengambil Data Daftar Tugas & Artikel dari JSONPlaceholder**.

### Level 1 (Mudah — Meniru Contoh)
Kirim request **`GET`** ke `https://jsonplaceholder.typicode.com/todos/1`. Catat:
1. Berapa Status Code-nya?
2. Apa isi field `title` dan `completed`?

<details>
<summary>Klik untuk melihat petunjuk Level 1</summary>

Pilih method `GET`, tempel URL `https://jsonplaceholder.typicode.com/todos/1`, lalu klik **Send**.

</details>

---

### Level 2 (Sedang — Mengamati Error)
Coba 2 request ini di Postman/Thunder Client:
1. `GET https://jsonplaceholder.typicode.com/todos/99999`
2. `GET https://jsonplaceholder.typicode.com/todo/1` (sengaja tanpa huruf `s`)
Catat Status Code keduanya dan jelaskan kenapa keduanya gagal!

<details>
<summary>Klik untuk melihat petunjuk Level 2</summary>

Keduanya akan mengembalikan status `404 Not Found`—tetapi penyebabnya sedikit berbeda (satu karena ID tidak ada, satu karena salah nama path!).

</details>

---

### Level 3 (Menantang — Tanpa Panduan Langkah)
Kirim request `GET` ke `https://dummyjson.com/products/1`. Amati response-nya, lalu jawab:
1. Siapa *Client* dan siapa *Server* pada percobaan ini?
2. Apa `title` dan `price` produk nomor 1 tersebut?
3. Apa isi Header `Content-Type` pada bagian Response Headers?

<details>
<summary>Klik untuk melihat petunjuk Level 3</summary>

Di Postman/Thunder Client, setelah klik Send, klik tab **Headers** di panel Response (bawah/kanan) untuk melihat `content-type`.

</details>

---

## 9. Cek Pemahaman

1. **Dalam aplikasi React yang mengambil daftar produk dari `dummyjson.com`, siapa yang berperan sebagai Client dan siapa yang berperan sebagai Server?**
2. **Kenapa data produk di toko online sungguhan harus disimpan di Server/Database, bukan ditulis sebagai `const produk = [...]` di kode React?**
3. **Apa arti sifat *stateless* pada REST API?**
4. **Apa bedanya error `404 Not Found` dengan error `ENOTFOUND` (tidak ada status code)?**
5. **Jelaskan dengan kata-katamu sendiri:**
   Jika temanmu bertanya, *"API itu sebenarnya barang apa sih? Kok semua programmer ngomongin REST API?"*, bagaimana kamu menjelaskannya dalam 2–3 kalimat memakai analogi restoran?

---

## 10. Ringkasan Cepat (Cheat Sheet)

1. **Client** = pengirim permintaan (Browser/React/HP/Postman); **Server** = penerima permintaan yang memproses & mengambil data dari Database.
2. **Request** = pesan dari Client ke Server; **Response** = balasan dari Server ke Client (Status Code + Header + Body JSON).
3. **API** adalah perantara resmi ("pelayan") antara Client dan Server.
4. **REST** adalah gaya arsitektur API berbasis HTTP yang rapi, memakai URL jelas, format JSON, dan bersifat **stateless**.
5. **Stateless** artinya server tidak mengingat request sebelumnya—setiap request harus berdiri sendiri membawa info lengkap.
6. JSONPlaceholder dan DummyJSON adalah API simulasi untuk latihan (perubahan `POST`/`PUT`/`DELETE` tidak disimpan permanen).
7. Selalu uji endpoint di Postman/Thunder Client dulu agar tahu apakah masalah ada di server/URL atau di kode frontend.

---

### Materi Berikutnya
Di **Materi 2**, kita akan belajar **HTTP Method (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`)**. Kenapa urutannya begini? Sekarang kamu sudah paham cara Client dan Server saling berkirim pesan (Request–Response); langkah berikutnya adalah memahami **5 jenis perintah (method)** yang berbeda agar server tahu apakah kamu ingin *membaca*, *menambah*, *mengganti penuh*, *mengubah sebagian*, atau *menghapus* data!

---

## Kunci Jawaban & Penjelasan Latihan

### Kunci Jawaban Level 1
- **Status Code:** `200 OK`
- **`title`:** `"delectus aut autem"`, **`completed`:** `false`

### Kunci Jawaban Level 2
- Keduanya mengembalikan **`404 Not Found`** dengan body `{}`.
- Request 1 gagal karena ID `99999` tidak ada di database; Request 2 gagal karena typo path (`/todo` seharusnya `/todos`).

### Kunci Jawaban Level 3
1. **Client:** Postman / Thunder Client di komputermu; **Server:** server milik `dummyjson.com`.
2. Produk nomor 1 di DummyJSON mengembalikan object JSON produk (misalnya `"Essence Mascara Lash Princess"`, harga `9.99` — *catatan: jika DummyJSON memperbarui data sampelnya, cocokkan dengan response langsung di alatmu*).
3. Response Header `content-type` berisi **`application/json; charset=utf-8`**.

### Kunci Jawaban Cek Pemahaman (Nomor 1–4)
1. **Client:** aplikasi React di browser pengguna; **Server:** server milik `dummyjson.com`.
2. Agar data terpusat, bisa diakses banyak pengguna sekaligus dari berbagai perangkat, dan bisa diperbarui kapan saja oleh admin tanpa mengubah/deploy ulang kode React.
3. Server tidak mengingat request sebelumnya; setiap request baru diperlakukan sebagai permintaan mandiri yang harus membawa seluruh informasi yang dibutuhkan.
4. `404 Not Found` berarti request **berhasil sampai ke server**, tetapi data/alamatnya tidak ditemukan; sedangkan `ENOTFOUND` berarti request **gagal mencapai server** (salah domain atau tidak ada internet).
