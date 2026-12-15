# MCS101 Interactive Algorithm Lab

Web app pembelajaran interaktif berbahasa Indonesia untuk topik **Divide and Conquer** dan **Decrease and Conquer** pada MCS101. Dibangun sebagai static site menggunakan HTML, CSS, dan JavaScript dalam satu file, tanpa backend atau database.

## Fitur
- Penjelasan ringkas konsep Divide and Conquer dan Decrease and Conquer.
- Simulasi langkah demi langkah **Merge Sort** dengan kontrol maju/mundur.
- Simulasi **Binary Search** pada daftar angka terurut.
- Simulasi **Algoritma Euclid** untuk mencari FPB.
- Simulasi **MinMax** untuk mencari nilai minimum dan maksimum.
- Ringkasan konsep **Convex Hull**, **Closest Pair**, dan perpangkatan.
- Kuis pilihan ganda dengan umpan balik langsung dan skor.
- Layout responsif untuk desktop dan perangkat mobile.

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
