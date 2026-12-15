# Algorithm Lab — MCS101 Modul 12

Website pembelajaran interaktif berbahasa Indonesia untuk topik **Decrease and Conquer, Divide and Conquer**. Dibuat sebagai situs statis (HTML, CSS, JavaScript) sehingga dapat dijalankan lokal dan di-deploy ke GitHub Pages tanpa backend.

## Fitur
- Perbandingan konsep Divide and Conquer dan Decrease and Conquer.
- Simulasi Merge Sort: divide, conquer, dan combine dengan kontrol langkah maju/mundur.
- Simulasi Binary Search: area pencarian menyusut setengah pada setiap langkah.
- Simulasi Algoritma Euclid: mencari FPB menggunakan sisa pembagian.
- Simulasi MinMaks: membagi data dan menggabungkan hasil minimum/maksimum.
- Ringkasan Convex Hull, Closest Pair, dan perpangkatan `aⁿ`.
- Kuis singkat dengan umpan balik langsung.
- Responsif untuk desktop dan Android.

## Menjalankan di komputer
1. Download/clone repository.
2. Buka folder proyek.
3. Buka `index.html` di browser. Tidak membutuhkan instalasi package.

Untuk pengalaman lokal melalui server sederhana, jalankan:
```bash
python -m http.server 8000
```
Lalu buka `http://localhost:8000`.

## Deploy ke GitHub Pages dengan GitHub Actions
1. Buka **Settings → Pages**.
2. Pada **Build and deployment → Source**, pilih **GitHub Actions**.
3. Push/commit ke branch `main`. Workflow `Deploy static site to GitHub Pages` akan berjalan otomatis.
4. Buka tab **Actions** untuk memeriksa status workflow. Setelah sukses, URL Pages akan tampil pada job deployment atau **Settings → Pages**.

## Struktur proyek
```text
mcs101-algorithm-lab/
├── .github/
│   └── workflows/
│       └── deploy.yml
├── index.html
├── styles.css
├── app.js
└── README.md
```

## Sumber materi
Disusun berdasarkan **2026 Modul 12 MCS101 — Topics in Programming**, khususnya:
- Halaman 3–5: pengantar, konsep Divide and Conquer, dan Merge Sort.
- Halaman 6–7: Convex Hull, MinMaks, konversi bilangan, dan Closest Pair.
- Halaman 8–9: Decrease and Conquer, tiga variannya, dan Algoritma Euclid.
- Halaman 10–12: studi kasus, ringkasan, dan latihan refleksi.

Penjelasan pada website disederhanakan untuk pembelajar awam. Ringkasan Convex Hull dan Closest Pair bersifat konseptual; simulasi langkah interaktif tersedia untuk Merge Sort, Binary Search, Euclid, dan MinMaks.
