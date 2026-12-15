# MCS101 Interactive Algorithm Lab

Web app pembelajaran interaktif berbahasa Indonesia untuk topik **Divide and Conquer** dan **Decrease and Conquer** pada MCS101. Dibangun sebagai static site menggunakan HTML, CSS, dan JavaScript dalam satu file, tanpa backend atau database.

## Fitur V2
- Penjelasan konsep **Divide and Conquer** (divide, conquer, combine) dan **Decrease and Conquer** (decrease, conquer).
- Simulasi langkah demi langkah **Merge Sort**, **MinMax**, **Convex Hull**, dan **Closest Pair**.
- Simulasi **Binary Search** (decrease by a constant factor).
- Simulasi **Algoritma Euclid / FPB** (decrease by a variable size).
- Simulasi **Perpangkatan aⁿ** (decrease by a constant).
- Simulasi optimasi konversi **desimal → oktal → biner** melalui pembagian berulang dengan 8.
- Tabel perbandingan strategi, pola rekursi, dan kompleksitas waktu umum.
- Studi kasus pengurutan nilai mahasiswa dan penyederhanaan pecahan.
- Kuis pilihan ganda 12 soal dengan umpan balik dan skor.
- Layout responsif untuk desktop dan perangkat mobile.

### Catatan akurasi simulasi
- Convex Hull menggunakan pembagian rekursif titik dan penghitungan hull gabungan untuk memperlihatkan ide divide-and-conquer. Modul menjelaskan proses merge melalui upper dan lower tangents; pencarian tangent eksplisit belum divisualisasikan.
- Closest Pair memperlihatkan pembagian kiri/kanan, solusi lokal, dan pemeriksaan strip lintas batas. Implementasi ini ditujukan untuk pembelajaran, bukan benchmark performa.
- Kompleksitas pada tabel adalah gambaran umum untuk varian algoritma yang dibahas; detail implementasi dapat memengaruhi kompleksitas aktual.
### Campus Scenario Studio
- **Sistem akademik:** urutkan nilai mahasiswa menggunakan Merge Sort.
- **Perpustakaan:** cari kode buku pada katalog terurut menggunakan Binary Search.
- **Dashboard akademik:** temukan nilai minimum dan maksimum menggunakan MinMax.
- **Pemetaan fasilitas:** cari dua lokasi terdekat menggunakan konsep Closest Pair.
- **Cakupan fasilitas:** ilustrasi batas area menggunakan Convex Hull.
- **Administrasi:** sederhanakan rasio/pecahan menggunakan Algoritma Euclid.
- Semua skenario menyediakan kontrol langkah sebelumnya/berikutnya, penjelasan proses, dan data contoh sintetis. Koordinat fasilitas bukan data survei kampus nyata.

## Menjalankan secara lokal
Tidak perlu instalasi dependency. Clone atau download repository, lalu buka `index.html` di browser.

Alternatif menggunakan server lokal:
```bash
python -m http.server 8000
```
Buka `http://localhost:8000`.

## Deploy ke GitHub Pages
Workflow GitHub Actions tersedia di `.github/workflows/deploy.yml` dan berjalan saat ada push ke branch `main`, atau dapat dijalankan manual.

1. Buka **Settings → Pages**.
2. Atur **Build and deployment → Source** menjadi **GitHub Actions**.
3. Buka tab **Actions** dan tunggu workflow **Deploy static site to GitHub Pages** selesai.
4. URL website akan ditampilkan pada deployment environment atau Settings → Pages.

## Struktur repository
```text
mcs101-algorithm-lab/
├── .github/
│   └── workflows/
│       └── deploy.yml
├── index.html
└── README.md
```

## Sumber materi
Konten disusun berdasarkan **2026 Modul 12 MCS101 — Topics in Programming**, meliputi:
- Halaman 3–5: pengantar, konsep Divide and Conquer, dan Merge Sort.
- Halaman 6–7: Convex Hull, MinMaks, konversi bilangan, dan Closest Pair.
- Halaman 8–9: Decrease and Conquer, variasi pendekatannya, dan Algoritma Euclid.
- Halaman 10–12: studi kasus, ringkasan, dan latihan refleksi.

Convex Hull dan Closest Pair disajikan sebagai ringkasan konseptual; simulasi interaktif tersedia untuk Merge Sort, Binary Search, Euclid, dan MinMax.
