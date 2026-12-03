# The Lost Compass — Petualangan Navigator Sudut

Game pembelajaran Matematika kelas X/Fase E tentang perbandingan trigonometri. Dibuat dengan HTML, CSS, dan JavaScript murni dalam satu file sehingga dapat di-host gratis melalui GitHub Pages.

## Isi repository

- `index.html` — game yang siap dimainkan.
- `README.md` — petunjuk penggunaan dan deployment.

## Menjalankan secara lokal

1. Unduh atau clone repository ini.
2. Buka `index.html` menggunakan browser modern (Chrome, Edge, Firefox, atau Safari).
3. Isi nama kelompok, lalu pilih **Mulai Petualangan**.

Tidak memerlukan instalasi, server, database, atau koneksi internet setelah file tersedia.

## Deploy ke GitHub Pages

1. Login ke [GitHub](https://github.com/) dan buat repository baru, misalnya `the-lost-compass`.
2. Pilih **Public** (atau sesuaikan dengan kebutuhan akun/sekolah).
3. Upload `index.html` dan `README.md` ke direktori utama repository. Pastikan nama file game tepat `index.html`.
4. Buka **Settings → Pages**.
5. Pada bagian **Build and deployment**, pilih:
   - Source: **Deploy from a branch**
   - Branch: **main**
   - Folder: **/(root)**
6. Klik **Save**.
7. Tunggu proses deployment selesai. GitHub akan menampilkan alamat situs, biasanya:
   `https://USERNAME.github.io/the-lost-compass/`

Jika repository menggunakan nama `USERNAME.github.io`, alamat situsnya biasanya:
`https://USERNAME.github.io/`

## Cara bermain di kelas

- Bentuk kelompok berisi 4 siswa.
- Peran yang disarankan: navigator/pengamat, pengukur, penghitung, dan pemeriksa jawaban.
- Mainkan tiga pulau secara berurutan: Dermaga Segitiga, Kuil Matahari, dan Tebing Mercusuar.
- Gunakan tombol **Buku Rumus** untuk membuka DeMi, SaMi, DeSa, tabel sudut istimewa, dan rumus sudut berelasi.
- Jawaban salah mengurangi satu nyawa. Tiga nyawa tersedia untuk satu sesi permainan.
- Setelah berhasil, hasil dapat dicetak melalui tombol **Cetak Hasil**.

## Materi yang tercakup

1. Perbandingan sinus, cosinus, dan tangen pada segitiga siku-siku.
2. Sudut istimewa 0°, 30°, 45°, 60°, dan 90°.
3. Sudut berelasi di kuadran II.
4. Penerapan tangen untuk menentukan tinggi objek menggunakan sudut elevasi.

## Catatan

- Game ini berjalan di sisi browser (client-side), tanpa backend.
- Skor terbaik disimpan di `localStorage` browser pada perangkat yang digunakan.
- Fitur cetak menggunakan dialog cetak browser; pilih **Save as PDF** jika ingin menyimpan hasil sebagai PDF.
- Untuk mengubah teks, soal, warna, atau mekanisme permainan, edit `index.html`.
- Uji kembali game di browser dan perangkat sekolah sebelum digunakan bersama siswa.
