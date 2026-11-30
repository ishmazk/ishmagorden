# Panduan Pasang Google Search Console (dari HP)

Tujuan: agar Google tahu website Anda dan mulai memunculkannya di pencarian. Gratis.

## Langkah 1 — Daftarkan website
1. Buka https://search.google.com/search-console (login dengan akun Google Anda).
2. Ketuk **Tambahkan properti** (Add property).
3. Pilih **Awalan URL** (URL prefix), BUKAN "Domain". (Pilihan Domain butuh DNS, tidak bisa untuk alamat netlify.app.)
4. Isi persis: `https://gordenbwi.netlify.app/` lalu ketuk **Lanjutkan**.

## Langkah 2 — Ambil kode verifikasi
1. Di layar verifikasi, pilih **Tag HTML**.
2. Akan muncul kode seperti: `<meta name="google-site-verification" content="ABC123xyz..." />`
3. Salin HANYA isi `content`, yaitu tulisan di antara tanda kutip setelah `content=` (contoh: `ABC123xyz...`). Jangan tutup halaman ini.

## Langkah 3 — Tempel kode di GitHub
1. Buka repository GitHub → folder `data` → file `site.json` → ikon pensil (Edit).
2. Cari baris: `"googleVerifikasi": "",`
3. Tempel kode di antara tanda kutip kedua, jadi: `"googleVerifikasi": "ABC123xyz...",`
4. Ketuk **Commit changes**.
5. Tunggu 1–2 menit sampai Netlify selesai deploy (Netlify → Deploys → Published).

## Langkah 4 — Verifikasi
1. Kembali ke halaman Search Console tadi, ketuk **Verifikasi**.
2. Jika muncul "Kepemilikan terverifikasi", berhasil. Jika gagal, tunggu 2 menit lalu coba lagi.
3. Jangan hapus kode itu dari `site.json` setelahnya.

## Langkah 5 — Kirim sitemap
1. Di menu Search Console pilih **Sitemap**.
2. Pada "Tambahkan sitemap baru" isi: `sitemap.xml` lalu ketuk **Kirim**.
3. Status "Berhasil" berarti Google sudah membaca daftar halaman. Halaman muncul di Google bertahap, bisa beberapa hari sampai beberapa minggu.

## Langkah 6 — Minta indeks halaman penting
Di kolom atas **Inspeksi URL**, tempel alamat halaman (beranda, /katalog/, /produk/gorden-custom/, /kontak/), ketuk Enter, lalu **Minta pengindeksan**.

Catatan: Google Search Console tidak menjamin urutan peringkat. Cek tab **Performa** seminggu sekali untuk melihat kata kunci yang dipakai pengunjung.
