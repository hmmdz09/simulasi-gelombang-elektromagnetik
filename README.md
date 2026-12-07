# Laboratorium Virtual Fisika: Simulasi Gelombang Elektromagnetik

Aplikasi web interaktif Single Page Application (SPA) untuk praktikum Fisika SMA pada materi Gelombang Elektromagnetik. Seluruh aplikasi dikemas dalam satu berkas `index.html` mandiri menggunakan HTML5, CSS3 internal, dan Vanilla JavaScript tanpa pustaka eksternal.

## Fitur Utama

1. **Tab Simulasi**:
   - Visualisasi gelombang sinusoidal *real-time* (`requestAnimationFrame`) pada bentang ruang virtual 1,2 meter dengan dukungan layar High-DPI (`devicePixelRatio`).
   - Dua jalur terpisah secara vertikal dalam satu kanvas: Medan Listrik (`E`, merah) dan Medan Magnet (`B`, biru), lengkap dengan grid jarak, sumbu setimbang, legenda warna, serta arah rambat `x`.
   - Kontrol tampilan komponen medan (`E` dan `B`), tombol `Pause`/`Play`, tombol `Reset`, slider Frekuensi (`0,5` sampai `5,0 GHz`), dan slider Amplitudo Visual (`0,2` sampai `1,5`).
   - Enam kartu data gelombang *real-time* berbasis konstanta vakum `c = 299.792.458 m/s` dan panel Dasar Teori `c = f × λ`.
2. **Tab Tabel Praktikum**:
   - Tiga kartu pratinjau nilai aktif dari simulasi.
   - Perekaman data pengamatan ke tabel, penghapusan tabel dengan konfirmasi, serta ekspor berkas `hasil-praktikum-gelombang.csv` (pemisah titik koma `;` dengan UTF-8 BOM agar rapi di Microsoft Excel).
   - Grafik koordinat otomatis Frekuensi (`0` sampai `5 GHz`) terhadap Panjang Gelombang (`0` sampai `60 cm`) beserta 3 pertanyaan analisis.
3. **Tab LKPD (Lembar Kerja Peserta Didik)**:
   - Modul praktikum terstruktur bagian A sampai K, dilengkapi tabel Hasil Pengamatan (bagian H) yang tersinkronisasi otomatis dengan Tab Tabel Praktikum.
   - Fitur cetak dan simpan ke PDF (`@media print` latar putih dan teks hitam) dengan validasi pengisian Nama Lengkap.
4. **Tab Evaluasi**:
   - Sepuluh soal pilihan ganda (`A`, `B`, `C`, `D`) dengan perhitungan skor skala `0` sampai `100`, umpan balik kategori nilai, dan pembahasan tiap nomor soal.

## Cara Menjalankan

- **Secara lokal**: Buka berkas `index.html` langsung di peramban web modern tanpa instalasi tambahan.
- **Deploy statis (Vercel / GitHub Pages / Netlify)**: Arahkan langsung ke repositori ini sebagai situs HTML statis murni.
