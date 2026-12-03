# Panduan Halaman Per Kecamatan

Website punya 25 halaman kecamatan, misalnya `/wilayah/gorden-genteng/`, plus halaman daftar `/wilayah/`. Semua teksnya ada di satu file: `data/wilayah.json`.

## Mengubah teks satu kecamatan
1. Di GitHub buka `data/wilayah.json` → ikon pensil.
2. Cari nama kecamatan (misalnya "Muncar").
3. Ubah teks di `ciri`, `kebutuhan` (tiga poin), atau `faq`. Jangan menghapus tanda kutip atau koma.
4. Ketuk **Commit changes**. Website diperbarui dalam 1–2 menit.

## Aturan isi
- Tulis hanya fakta yang benar-benar Anda terapkan (misalnya pengiriman, pemasangan, atau "gratis ukur").
- Harga gorden custom otomatis diambil dari `data/tipe-gorden.json`. Jangan menulis harga di sini.
- Jangan menyalin teks yang sama ke banyak kecamatan, karena Google menganggapnya duplikat.

## Setelah dipasang
Di Search Console, kirim ulang `sitemap.xml` dan minta pengindeksan untuk `/wilayah/`, `/wilayah/gorden-genteng/`, dan beberapa kecamatan utama.
