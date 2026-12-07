# DESIGN.md: Laboratorium Virtual Fisika (Simulasi Gelombang Elektromagnetik)

## Identitas & Arah Produk
- **Nama Produk**: LABORATORIUM VIRTUAL FISIKA: SIMULASI GELOMBANG ELEKTROMAGNETIK (tipografi murni sesuai instruksi pengguna, tanpa logo ikon fabrikasi, sesuai R-23).
- **Format**: Single Page Application (SPA) dalam satu berkas `index.html` mandiri (HTML5, CSS3 internal, Vanilla JavaScript murni tanpa pustaka eksternal).
- **Audiens**: Siswa dan guru Fisika SMA pada praktikum Gelombang Elektromagnetik.
- **Dial**: `ENERGY 2 / RHYTHM 2 / MOTION 2`

## Palet Warna (Sesuai Spesifikasi Eksplisit Pengguna & Terverifikasi WCAG AA R-25, R-29)
- **Netral & Permukaan**:
  - Latar utama: `#0b1220`
  - Panel utama: `#151f32`
  - Panel sekunder / kartu: `#202e45`
  - Teks utama: `#eaf0ff` (rasio >= 11.9:1 di atas `#202e45`, >= 14.5:1 di atas `#151f32`)
  - Teks sekunder: `#b5c6e6` (rasio >= 7.7:1 di atas `#202e45`)
  - Tepi kontrol interaktif: `#7b93ba` (rasio >= 3.2:1 di atas `#202e45`, memenuhi batas non-teks 3:1)
- **Warna Inti & Aksen (2 Warna Inti + 1 Aksen, ditambah status kuis semantik)**:
  - Warna Inti 1 (Medan Magnet B & navigasi/garis grafik utama): Biru `#42baff` (>= 6.5:1 di atas `#202e45`, teks gelap `#07111f` di atas tombol `#42baff` >= 9.0:1)
  - Warna Inti 2 (Medan Listrik E, titik data grafik, & indikator salah): Merah `#ff626f` (>= 4.7:1 di atas `#202e45`, teks gelap `#07111f` di atas `#ff626f` >= 6.4:1)
  - 1 Aksen Terarah (Aksi praktikum utama & indikator benar): Hijau `#36d399` (>= 7.4:1 di atas `#202e45`, teks gelap `#07111f` di atas `#36d399` >= 10.2:1)
  - Status Semantik Evaluasi (Belum dijawab): Oranye `#ffb84d` (>= 7.5:1 di atas `#202e45`, selalu didampingi teks status agar tidak bergantung warna semata)
- **Mode Cetak (`@media print`)**: Latar putih `#ffffff`, teks hitam `#000000`, menyembunyikan header, navigasi, dan seluruh elemen `.no-print`, menampilkan seluruh bagian laporan dengan `page-break-before: always`.

## Motif Identitas (Part 3 Lever)
- **Garis Skala Osiloskop & Penanda Sumbu Fisika**: Sumbu setimbang horizontal dan pembagian skala ruang 1,2 meter pada kanvas gelombang serta skala frekuensi-panjang gelombang pada grafik memberi karakter alat ukur laboratorium fisika yang konsisten.

## Alasan Satu Baris untuk Keputusan Visual Utama (R-31)
- **Mengapa Dark Mode `#0b1220` / `#151f32` / `#202e45` dengan `@media print` putih**: Mengikuti spesifikasi eksplisit pengguna agar kurva osiloskop Medan Listrik merah `#ff626f` dan Medan Magnet biru `#42baff` terbaca tajam di layar sekaligus hemat tinta saat dicetak ke PDF putih-hitam.
- **Mengapa tata letak 4 tab SPA berirama (RHYTHM 2)**: Setiap tab menyusun komposisi berbeda sesuai tugasnya (kanvas osiloskop + kontrol + 6 kartu telemetri + teori di Tab 1; 3 kartu pratinjau + tabel + grafik X-Y + analisis di Tab 2; lembar kerja terstruktur A-K di Tab 3; lembar kuis 10 soal + panel skor di Tab 4).
- **Mengapa variasi hierarki pada 6 kartu data gelombang (R-14)**: Tiga besaran dinamis utama (Frekuensi, Panjang Gelombang, Periode) diberi ukuran nilai ukur primer, sedangkan tiga besaran karakteristik/referensi (Cepat Rambat, Jumlah Gelombang Visual, Karakteristik `E ⟂ B`) diberi tampilan kartu referensi kompak agar mata siswa langsung menangkap variabel yang berubah.
- **Mengapa tipografi Sans sistem + angka `tabular-nums`**: Font sans-serif menjaga keterbacaan materi LKPD Bahasa Indonesia, sedangkan `tabular-nums` dan font monospace teknis menjaga angka desimal tetap stabil tanpa goyangan horizontal saat slider digeser.
- **Mengapa garis grid hanya digunakan di dalam kanvas gelombang dan grafik X-Y (R-07)**: Garis grid vertikal dan horizontal berfungsi sebagai skala pembacaan koordinat fisika (bentang 1,2 m dan sumbu 0-5 GHz terhadap 0-60 cm), bukan hiasan latar halaman.
- **Mengapa radius terstruktur 12px / 8px / 6px (R-11)**: Radius 12px membingkai panel laboratorium utama, 8px untuk kartu data dan kotak soal, serta 6px untuk tombol dan kolom input agar fungsi tiap komponen langsung dikenali tanpa serba kapsul.
- **Mengapa animasi `requestAnimationFrame` dilengkapi tombol Pause/Play dan dukungan `prefers-reduced-motion` (R-19, R-39)**: Gerak gelombang sinusoidal memvisualisasikan perubahan panjang gelombang dan cepat fase terhadap frekuensi, sementara tombol Pause/Play mengizinkan siswa membekukan gelombang untuk pengamatan teliti.
