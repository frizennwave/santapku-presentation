# 🎞️ SantapKu – Presentation

Slide presentasi berbasis web untuk proyek **SantapKu – FoodOrder**, aplikasi pemesanan makanan dan minuman kantin kampus berbasis Flutter. Dibuat dengan HTML, CSS, dan JavaScript murni tanpa framework, jadi cukup dibuka di browser.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

> Proyek kelompok mata kuliah **Mobile Programming**, Program Studi S1 Teknik Informatika, Fakultas Teknologi Informasi, Universitas Hasyim Asy’ari (2026/2027).

---

## ✨ Fitur

- Setiap slide memenuhi layar penuh
- Navigasi dengan tombol keyboard, tombol di layar, atau geser (swipe) di perangkat sentuh
- Animasi bertahap: poin dan kartu muncul satu per satu pada setiap tekanan tombol
- Transisi antarslide, progress bar, dan penomoran slide
- Dekorasi latar, logo Universitas Hasyim Asy’ari dan mockup ponsel melayang pada slide pembuka, serta ikon emoji
- Responsif dan hanya satu berkas HTML (CSS dan JS sudah tertanam)

## ⌨️ Kontrol

| Tombol | Fungsi |
|---|---|
| `→` `↓` `Spasi` `PageDown` | Tampilkan poin berikutnya, atau pindah ke slide berikutnya |
| `←` `↑` `PageUp` | Sembunyikan poin terakhir, atau kembali ke slide sebelumnya |
| `Home` / `End` | Ke slide pertama / terakhir |
| `F` | Mode layar penuh |
| Tombol ‹ › | Navigasi lewat layar |
| Geser kiri/kanan | Navigasi di perangkat sentuh |

## 📑 Isi Slide

1. **Pembuka** – judul proyek, anggota, dan dosen pengampu
2. **Latar belakang** – masalah antrean kantin dan solusi SantapKu
3. **Tujuan dan manfaat** – untuk pembeli dan pengelola kantin
4. **Teknologi dan arsitektur** – Flutter, Laravel 12 REST API, MySQL 8.4, dan Firebase Cloud Messaging
5. **Kendala dan solusi** – bug yang ditemukan selama pengembangan beserta perbaikannya
6. **Pengujian (QA)** – 19 skenario pada emulator Android: 19 Pass, 0 Fail
7. **Kesimpulan** – ringkasan hasil dan penutup

## 🚀 Menjalankan

Tidak perlu instalasi atau proses build.

```bash
git clone https://github.com/frizennwave/santapku-presentation.git
cd santapku-presentation
```

Lalu buka `index.html` di browser (klik dua kali, atau jalankan server lokal):

```bash
python -m http.server 8000
# buka http://localhost:8000
```

> Font **Inter** dan **Poppins** dimuat dari Google Fonts. Tanpa internet, tampilan memakai font bawaan sistem sebagai cadangan.

### Deploy ke GitHub Pages

1. Pastikan berkas utama bernama `index.html`
2. Buka **Settings → Pages**
3. Pilih sumber **Deploy from a branch**, branch `main`, folder `/ (root)`
4. Presentasi akan tersedia di `https://frizennwave.github.io/santapku-presentation/`

## 🛠️ Kustomisasi

- **Menambah slide:** salin satu blok `<section class="slide">…</section>` di dalam `index.html`
- **Animasi bertahap:** beri class `a` pada elemen yang ingin muncul satu per satu, urutannya mengikuti urutan penulisan di HTML
- **Warna dan font:** ubah variabel CSS pada `:root` di bagian atas berkas (`--p`, `--p2`, `--bg`, dan lainnya)
- Nomor besar di latar slide dibuat otomatis oleh JavaScript

## 📁 Struktur

```
santapku-presentation/
├── index.html   # seluruh slide (HTML + CSS + JS)
└── README.md
```

## 🔗 Repositori Terkait

- Aplikasi mobile (Flutter): <https://github.com/frizennwave/santapku_mobile>
- Backend (Laravel REST API): <https://github.com/frizennwave/SantapKu>

## 👥 Tim – Kelompok 5

| Nama | NIM |
|---|---|
| Mohamad Rifki Hanifudin | 2495114008 |
| Muhammad Tanzil Zakaria | 2495114037 |

Dosen pengampu: Edwin Hari Agus Prastyo, S.Kom., M.Kom.

---

<sub>#FTIUNHASY2026 #UNHASY #SantapKu #Flutter #MobileDevelopment</sub>
