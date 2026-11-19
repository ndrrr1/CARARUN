# README Demo — Challenge Praktikum Modul 5

## 1. Siapkan proyek di Windows

1. Ekstrak `Modul-5-Challenge.zip`. Di VS Code, buka folder `modul-5-challenge` yang berisi `package.json`.
2. Buka **Terminal → New Terminal**. Pakai Node.js 24 dan jalankan perintah ini satu per satu di **Terminal 1**.

   ```powershell
   npm.cmd ci
   npm.cmd run dev
   ```

3. Buka alamat **Local** dari terminal, biasanya `http://localhost:5173`. Biarkan Terminal 1 berjalan. Tampilan awal adalah **Papan Catatan → Catatan Lokal**.
4. Untuk demo standar, langsung gunakan **JSONPlaceholder**. Kalau mau menunjukkan bonus pencarian ke Express, siapkan koneksi di langkah 6 sebelum presentasi.

**Pembuka yang bisa diucapkan**

> Saya akan mendemokan dua tahap Challenge Modul 5. Tahap pertama mengelola catatan di browser. Tahap kedua menampilkan, menambah, dan menghapus post lewat REST API. Proyek dibuat dengan Vite, React, dan TypeScript.

## 2. Tahap 1 — Tambah catatan dan buktikan penyimpanan

**Tunjukkan di VS Code**

| Buka file | Tunjukkan dan jelaskan |
| --- | --- |
| `src/main.tsx` | `createRoot(...).render(...)` memasang komponen React `App` ke elemen `#root`. |
| `src/types/Note.ts` | Interface `Note` menetapkan `id`, `title`, `content`, dan `category`. |
| `src/components/NoteForm.tsx` | `value={title}` dan `onChange` menghubungkan input dengan state. Ini disebut *controlled form*. |
| `src/components/NoteBoard.tsx` | `<NoteCard note={note} onDelete={deleteNote} />` mengirim data dan fungsi hapus melalui props. `.map()` membuat kartu untuk tiap catatan. |
| `src/components/NoteCard.tsx` | Tombol **Hapus** memanggil `onDelete(note.id)` agar parent menghapus catatan yang dipilih. |

**Lakukan di browser**

1. Tambah dua catatan berikut dengan tombol **Simpan catatan**.

   | Judul | Isi catatan | Kategori |
   | --- | --- | --- |
   | Belajar React | Latihan props dan state | Kuliah |
   | Beli Buku Praktikum | Beli sebelum kelas | Pribadi |

2. Refresh halaman dengan **Ctrl + R**. Kedua catatan masih tampil.
3. Buka `NoteBoard.tsx`. Tunjukkan `useState(readNotes)` untuk membaca catatan saat aplikasi dibuka dan `useEffect(..., [notes])` untuk menyimpan saat daftar berubah. Kalau diminta bukti di browser, buka **F12 → Application → Local Storage** dan cari key `modul5-catatan`.

> Daftar catatan ada di state `notes`. Saat catatan berubah, efek menyimpannya ke `localStorage`. Setelah refresh, `readNotes` mengisi kembali state dari penyimpanan browser.

## 3. Live coding — Filter berdasarkan judul

1. Di `src/components/NoteBoard.tsx`, cari `const visibleNotes`. Untuk menyiapkan kondisi awal demo, ganti **baris itu saja** sementara menjadi `const visibleNotes = notes`, lalu simpan.
2. Ketik `react` di **Cari judul catatan**. Dua catatan contoh masih tampil karena daftar belum dipilah.
3. Di VS Code, pilih dua baris mulai `const keyword` sampai `const visibleNotes`. Tempel blok ini dan tekan **Ctrl + S**.

```tsx
const keyword = search.trim().toLowerCase()
const visibleNotes = notes.filter((note) => note.title.toLowerCase().includes(keyword))
```

4. Balik ke browser. Isi `REACT` di kolom pencarian. **Belajar React** tampil dan **Beli Buku Praktikum** tersembunyi.
5. Kosongkan pencarian. Hapus **Beli Buku Praktikum**, lalu refresh. **Belajar React** masih tampil dan catatan yang dihapus tetap hilang.

> `search` menyimpan teks input. `.filter()` mengambil catatan yang judulnya mengandung kata tersebut. `.toLowerCase()` membuat pencarian tetap cocok saat pengguna mengetik huruf besar.

## 4. Tahap 2 — Buktikan GET, POST, dan DELETE

Buka **F12 → Network → Fetch/XHR**, centang **Disable cache** selama demo, lalu klik **Post API**. Kosongkan kolom **Cari judul post** sebelum tes tambah.

| Urutan | Aksi di browser | Hasil yang ditunjukkan |
| --- | --- | --- |
| GET | Buka **Post API**. | **Daftar post** tampil. Klik request di Network dan buka **Response** untuk melihat data dari API. |
| POST | Isi judul **Demo React Modul 5**, isi post **Uji tambah post dari React**, lalu klik **Kirim post**. | Kartu baru muncul dan status **Post ditambahkan.** tampil tanpa refresh. Di Network, perlihatkan metode **POST** dan **Payload**. |
| DELETE | Di kartu **Demo React Modul 5**, klik **Hapus**. | Kartu hilang dan status **Post dihapus.** tampil tanpa refresh. Tunjukkan metode **DELETE** beserta ID di URL. |

Buka `src/api/posts.ts` untuk menunjukkan `getPosts`, `createPost`, dan `deletePost`. Lalu buka `src/components/PostBoard.tsx` dan tunjukkan `setPosts` di `addPost` serta `removePost`.

> Setelah respons POST diterima, `setPosts` menambahkan hasilnya ke daftar React. Saat post dihapus, `setPosts` menyaring kartu tersebut dari daftar.

Saat memakai **JSONPlaceholder**, URL-nya `/posts` dan `/posts/:id`. Penulisan data di layanan ini bersifat simulasi. Jika DELETE pada post baru demo menghasilkan 404, frontend tetap menghapus kartunya karena post itu hanya ada di sesi demo. [Panduan JSONPlaceholder](https://jsonplaceholder.typicode.com/guide/)

## 5. Buktikan loading, error, dan Coba lagi

1. Di **Network**, klik kanan request **GET** daftar post, pilih **Throttle request** untuk URL itu, lalu pilih profil lambat di panel **Request conditions**.
2. Refresh halaman, lalu klik **Post API** lagi. Tunjukkan teks **Memuat post…** sampai daftar muncul. Nonaktifkan aturan throttle setelah selesai.
3. Klik kanan request GET tadi, pilih **Block request** untuk URL-nya. Refresh dan klik **Post API** lagi. Tunjukkan **Gagal memuat post** serta request yang diblokir di Network.
4. Di **Request conditions**, nonaktifkan aturan blokir. Klik **Coba lagi** di aplikasi. Daftar post kembali tampil. [Panduan Chrome DevTools](https://developer.chrome.com/docs/devtools/request-conditions)

Tunjukkan `loadState` di `src/components/PostBoard.tsx`. Efek memuat data dan mengubah status menjadi siap saat berhasil atau error saat gagal. Tombol **Coba lagi** mengubah `attempt` supaya efek mengirim GET ulang.

## 6. Opsional — Sambungkan Express + Neon dan tunjukkan bonus

1. Buka **Terminal 2** di folder backend Modul 4 yang sudah terhubung ke Neon. Jika CORS belum dipasang, jalankan `npm.cmd install cors` dan `npm.cmd install -D @types/cors`. Di file Express yang membuat `app`, tambahkan `import cors from 'cors'` dan letakkan middleware ini setelah `app` dibuat, sebelum pemasangan route API.

   ```ts
   app.use(cors({ origin: 'http://localhost:5173' }))
   ```

   Sesuaikan origin dengan alamat **Local** frontend, lalu jalankan `npm.cmd run dev` di Terminal 2.
2. Di folder frontend, buat `.env.local` dari `.env.example`. Contoh ini memakai backend port **3001**.

   ```dotenv
   VITE_POSTS_URL=http://localhost:3001/api/posts
   ```

3. Restart Vite di Terminal 1 dengan **Ctrl + C**, lalu `npm.cmd run dev`. Buka **Post API** dan pastikan sumbernya **API Modul 4**. Saat menguji POST, isi **ID penulis** dengan salah satu ID yang sudah ada. Dengan contoh port 3001, daftar ID bisa dicek di PowerShell baru.

   ```powershell
   (Invoke-RestMethod 'http://localhost:3001/api/users').data | Select-Object id
   ```
4. Di **Cari judul post**, ketik kata dari judul yang tersedia, misalnya `react`. Di **Network**, lihat **GET /api/posts?search=react**. Tunjukkan `serverSearch` di dependensi `useEffect` dan `url.searchParams.set('search', search)` di `src/api/posts.ts`. [Kontrak API Modul 4](https://github.com/lab-kcks/Modul-Pemrograman-Website-2026/blob/main/modul-4/README.md)

## 7. Cek akhir dan penutup

Dari **terminal baru di folder frontend**, jalankan dua perintah ini satu per satu.

```powershell
npm.cmd run typecheck
npm.cmd run build
```

Tunjukkan terminal selesai tanpa pesan error TypeScript dan build menghasilkan folder `dist`.

> Tahap pertama sudah membuktikan controlled form, props, filter judul, dan catatan yang tetap ada setelah refresh. Tahap kedua sudah membuktikan GET, POST, DELETE, loading, dan pemulihan saat request gagal.
