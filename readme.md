## MINITASK CSS
1. membuat halaman bebas yang dapat melakukan scrolling
2. gunakan css external
3. berikan badge WhatsApp mengambang di sebelah kanan Bawah
4. Ketika ditekan membuka tab baru ke WhatsApp pribadi
5. inspirasi ke pinterest

## Tag HTML yang Dipakai

- `<!doctype html>` : Menandakan dokumen HTML5.
- `<html>` : Tag utama pembungkus halaman (`lang="en"`).
- `<head>` : Bagian informasi halaman.
- `<meta>` : Pengaturan karakter (`UTF-8`) dan layar responsif (`viewport`).
- `<link>` : Menghubungkan file CSS eksternal (`style/style.css`).
- `<title>` : Judul di tab browser (`Landing Page HTML & CSS`).
- `<body>` : Isi utama halaman yang tampil.
- `<div class="container">` : Pembungkus utama seluruh halaman landing page.
- `<header>` : Bagian kepala/navigasi atas halaman (`.navbar`).
- `<nav>` : Pembungkus daftar tautan navigasi (`.nav`).
- `<a>` : Tautan/link pada menu navigasi, tombol (`Book now`, `See all`), panah kartu, dan badge WhatsApp (`href`, `target`).
- `<section>` : Pembungkus setiap bagian konten (`.img`, `.values`, dan `.tours`).
- `<h1>`, `<h2>`, `<h3>` : Judul utama, judul bagian, dan subjudul pada setiap kartu/item.
- `<p>` : Paragraf deskripsi dan informasi harga.
- `<br>` : Pemisah baris pada judul utama.
- `<button>` : Tombol panah kiri dan kanan pada bagian hero (`.arrow-btn`).
- `<div>` : Pembungkus elemen tata letak seperti logo, ikon menu, daftar kartu, dan informasi tur.
- `<span>` : Pembungkus teks kecil seperti logo, garis ikon menu, dan label rating.
- `<strong>` : Menebalkan teks harga (`$100`, `$200`, `$150`, `$220`).

## Selektor & Properti CSS (`style/style.css`)

- `*` : Mengatur `box-sizing: border-box` serta mereset `margin` dan `padding` agar perhitungan ukuran lebih rapi.
- `body` : Mengatur jenis huruf (`font-family`), latar belakang (`whitesmoke`), warna teks (`black`), dan jarak tepi (`padding: 20px`).
- `.container` : Membuat bingkai utama (`position: relative`, lebar `100%`, tinggi `1300px`, latar `white`, `border-radius: 16px`) dan memposisikannya di tengah (`margin: 0 auto`).
- `.navbar`, `.logo`, `.nav`, `.menu-icon` : Mengatur posisi header dan elemen navigasi dengan `position: relative`/`absolute`, serta garis ikon menu menggunakan `.menu-icon span:nth-child()`.
- `.img`, `.img-content`, `.btn-book`, `.img-arrows`, `.arrow-btn` : Mengatur gambar latar belakang hero (`background-image`, `background-size`, `background-position`), teks, tombol `Book now`, dan tombol panah dengan `position: absolute`.
- `.values`, `.values-box`, `.values-item`, `.v1` – `.v4`, `.icon-circle` : Menata 4 item keunggulan secara sejajar menggunakan `position: absolute` (`top`, `left`), `width: 215px`, dan lingkaran ikon.
- `.tours`, `.tours-list`, `.tour-card`, `.c1` – `.c4` : Menata 4 kartu pilihan tur secara sejajar menggunakan `position: absolute` (`top`, `left`), `border`, `border-radius`, dan `overflow: hidden`.
- `.tour-img`, `.img1` – `.img4`, `.rating` : Menampilkan gambar masing-masing kartu tur dan label rating di pojok kanan atas (`position: absolute`, `top`, `right`).
- `.tour-info`, `.card-arrow`, `.btn-see-all` : Mengatur jarak informasi kartu, tombol panah bulat di sisi kanan, dan tombol `See all` di tengah menggunakan `position: absolute`.
- `.wa-badge` : Memposisikan tombol WhatsApp agar selalu menempel di pojok kanan bawah layar (`position: fixed`, `bottom`, `right`).
- `:hover` : Memberi efek perubahan warna latar/teks saat kursor diarahkan ke link navigasi, tombol, dan badge WhatsApp.

### Contoh Landing Page

<p align="center">
  <img src="./images/landing-page.jpg" alt="Tampilan Landing Page" width="500">
</p>

### Hasil Tampilan Landing Page

<p align="center">
  <img src="./images/result.jpeg" alt="Tampilan Hasil Landing Page" width="500">
</p>
