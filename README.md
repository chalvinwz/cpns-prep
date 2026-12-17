# Simulasi SKD CPNS 2026

Tryout SKD CPNS (TWK, TIU, TKP) dengan waktu, skor per subtes, dan pembahasan setiap soal. Situsnya di GitHub Pages:
**https://chalvinwz.github.io/cpns-prep/**

Format mengikuti SKD 2026 (KepmenPANRB 674/2026): 110 soal dalam 100 menit, yaitu TWK 30, TIU 35, dan TKP 45 soal. Nilai ambang batas TWK 65, TIU 80, dan TKP 166, dan ketiganya harus terpenuhi. TWK dan TIU bernilai 5 untuk jawaban benar dan 0 untuk salah atau kosong. Setiap opsi TKP bernilai 1 sampai 5, dan soal yang tidak dijawab bernilai 0.

| Pilihan | Isi | Waktu |
| --- | --- | --- |
| Simulasi SKD · Paket 1 | 110 soal tetap, urutan TWK → TIU → TKP | 100 menit |
| Simulasi SKD · Paket 2 | 110 soal tetap, urutan TWK → TIU → TKP | 100 menit |
| Simulasi SKD · Paket 3 | 110 soal tetap, urutan TWK → TIU → TKP | 100 menit |
| Simulasi SKD · Acak | 110 soal dari semua paket, mencakup semua sub-materi kisi-kisi | 100 menit |
| Latihan TWK / TIU / TKP | 30 / 35 / 45 soal per subtes, atau satu sub-materi (maks. 20 soal) | 27 / 32 / 41 menit, atau 0,9 menit per soal |
| Ulangi soal salah | Soal yang pernah salah di semua percobaan (maks. 20 soal per latihan) | Tanpa batas waktu |

Isi bank soal:

| Paket | TWK | TIU | TKP | Jumlah |
|---|---|---|---|---|
| Paket 1 | 30 | 35 | 45 | 110 |
| Paket 2 | 30 | 35 | 45 | 110 |
| Paket 3 | 30 | 35 | 45 | 110 |
| **Total** | 90 | 105 | 135 | **330** |

Setiap pilihan punya mode ujian (dengan hitung mundur, nilai keluar setelah dikumpulkan) dan mode latihan (tanpa waktu, jawaban diperiksa per soal). Hasilnya menampilkan skor tiap subtes terhadap ambang batas, skor per sub-materi, dan tinjauan jawaban dengan pembahasan.

Percobaan lama bisa dibuka lagi dari **Riwayat percobaan** (30 terakhir per pilihan). Pembahasannya disembunyikan sampai diminta, supaya soal bisa dicoba dulu. Soal yang salah masuk ke **Ulangi soal salah** dan keluar setelah dijawab benar di 2 hari berbeda. Untuk TKP, pilihan bernilai 3 poin atau kurang dihitung salah.

Semua soal ditulis orisinal mengikuti sub-materi kisi-kisi SKD 2026 (KepmenPANRB 674/2026, bagian F): TWK 5 sub-materi, TIU 10 sub-materi (verbal: silogisme, penalaran induktif, analitis; numerik: berhitung, deret angka, perbandingan kuantitatif, soal cerita; figural: serial, analogi, penalaran matriks), dan TKP 6 aspek. Jumlah soal per sub-materi ditentukan sendiri karena tidak diatur dalam kisi-kisi. Soal-soal ini bukan soal asli BKN.

## Pakai di perangkat apa saja

- Buka URL di peramban mana pun. Setelah kunjungan pertama, aplikasi juga bisa dipakai offline.
- Pasang seperti aplikasi: di iPhone, Safari → Bagikan → **Tambahkan ke Layar Utama**. Di Android atau Chrome/Edge desktop, pilih **Instal aplikasi** di menu peramban.
- Riwayat skor (termasuk soal dan jawabannya), daftar soal salah, percobaan yang belum selesai, dan soal yang sudah muncul hanya tersimpan di peramban itu. Ponsel dan laptop menyimpan riwayat masing-masing, dan di iPhone aplikasi di layar utama punya riwayat sendiri yang terpisah dari Safari.

## Berkas

| Berkas | Fungsi |
| --- | --- |
| `index.html` | Seluruh aplikasi: tampilan, logika, dan bank soal (inline) |
| `sw.js` | Service worker untuk penggunaan offline |
| `manifest.webmanifest` | Nama, warna, dan ikon aplikasi untuk dipasang |
| `icons/` | Favicon dan ikon aplikasi (sumber SVG dan PNG hasil render) |
| `.nojekyll` | Membuat GitHub Pages menyajikan berkas apa adanya, tanpa build Jekyll |

## Memperbarui soal atau aplikasi

Ganti `index.html` dengan versi baru, lalu commit dan push. GitHub Pages akan memperbarui situs dalam sekitar satu menit. Service worker mengambil halaman dari jaringan lebih dulu, jadi kunjungan saat online langsung memakai versi baru. Naikkan `VERSION` di `sw.js` hanya jika Anda menambah atau mengganti nama berkas dalam daftar `PRECACHE`.

Saat mengganti `index.html`, pertahankan tag di `<head>` (manifest, ikon, deskripsi) dan `<script>` service worker di akhir `<body>`.

Bank soal disisipkan di baris `<script>window.__BANKS = {...};</script>` dalam bentuk `{"items": [...]}`. Setiap soal punya `id`, `s` (subtes: `twk`, `tiu`, `tkp`), `d` (sub-materi), `p` (paket 1–3), `q`, `o` (lima opsi), `e` (pembahasan), serta `a` (indeks jawaban benar, untuk TWK/TIU) atau `w` (nilai 1–5 tiap opsi, untuk TKP). Soal figural boleh memuat `img` (SVG pada soal) dan `oimg` (lima SVG untuk opsi).

## Menjalankan secara lokal

```bash
python3 -m http.server 8000
```

Lalu buka http://localhost:8000. Service worker hanya berjalan di `http://localhost` atau HTTPS, jadi membuka berkas langsung (`file://`) tetap bisa, tetapi tanpa dukungan offline.
