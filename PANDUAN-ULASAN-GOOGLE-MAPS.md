# Panduan Rating dan Ulasan Google Maps di Website

Website menampilkan bintang dan ulasan Google Maps di Beranda, Kontak, dan halaman tiap kecamatan. Tidak ada data yang dikarang: bagian ini hanya tampil bila ada data asli.

Sekarang website memakai data manual di `data/ulasan.json` (5,0 bintang, 63 ulasan per 3 Desember 2026, dari layar profil Maps Anda). Agar berubah otomatis tanpa Anda mengetik lagi, ikuti Bagian A.

## Bagian A — Sinkron otomatis (belum diuji di akun Anda)

Cara kerja: tiap malam GitHub memberi tahu Netlify untuk membangun ulang website. Saat membangun, website bertanya ke Google (Places API) berapa bintang dan ulasan terbaru, lalu menampilkannya. Jika Google tidak menjawab, website memakai `data/ulasan.json`.

### A1. Cari Place ID
1. Buka https://developers.google.com/maps/documentation/places/web-service/place-id di browser HP (mode desktop bila perlu).
2. Di kotak pencarian peta ketik "ISHMA Gorden Genteng", lalu pilih bisnis Anda.
3. Salin tulisan Place ID yang muncul (diawali `ChIJ`).
4. Di GitHub buka `data/site.json` → ikon pensil → isi `"gmapsPlaceId": "ChIJ..."` → **Commit changes**.

### A2. Buat API key Google
1. Buka https://console.cloud.google.com dengan akun Google Anda. Buat project baru (nama bebas, misalnya "ishma-website").
2. Aktifkan penagihan (Billing) untuk project itu. Google meminta kartu pembayaran. Periksa halaman harga Google Maps Platform untuk batas gratis bulanan dan tarif terbaru sebelum melanjutkan. Untuk satu pembaruan per hari, jumlah permintaan sangat kecil; atur peringatan anggaran (Budget alert) agar aman.
3. Buka **APIs & Services → Library**, cari **Places API (New)**, ketuk **Enable**.
4. Buka **APIs & Services → Credentials → Create credentials → API key**. Salin key-nya.
5. Ketuk key itu → **API restrictions → Restrict key → Places API (New)** → simpan. (Jangan membagikan key ke siapa pun.)

### A3. Pasang key di Netlify
1. Netlify → project Anda → **Site configuration → Environment variables → Add a variable**.
2. Key: `GOOGLE_PLACES_API_KEY`, Value: API key Anda → simpan.
3. Netlify → **Deploys → Trigger deploy → Deploy site**. Setelah selesai, lihat Beranda: ulasan kini diambil dari Google.

### A4. Pembaruan otomatis tiap malam
1. Netlify → **Site configuration → Build & deploy → Build hooks → Add build hook**. Beri nama "harian", pilih branch `main`, simpan. Salin alamat hook.
2. GitHub → repository → **Settings → Secrets and variables → Actions → New repository secret**. Name: `NETLIFY_BUILD_HOOK`, Secret: alamat hook tadi.
3. GitHub → **Add file → Create new file**. Nama file: `.github/workflows/rebuild-harian.yml`. Isi dengan seluruh isi file `ALAT/rebuild-harian.yml`. Ketuk **Commit changes**.
4. Buka tab **Actions → Perbarui website tiap hari → Run workflow** untuk mencoba sekali. Harus hijau.

Catatan: Google Places hanya memberi sampai 5 ulasan (urutan dipilih Google) dan rating terbaru. Tombol "Tulis ulasan": isi `"gmapsUlasanUrl"` di `data/site.json` dengan tautan ulasan dari Google Business Profile.

## Bagian B — Isi manual (cadangan)
1. Buka profil Maps, catat bintang dan jumlah ulasan, salin 3–5 ulasan apa adanya.
2. GitHub → `data/ulasan.json` → ikon pensil → isi `rating`, `jumlah`, `diperbarui`, `ulasan` → **Commit changes**.

Aturan: hanya tampilkan ulasan yang benar-benar ada di Google Maps. Jangan membeli, mengarang, atau mengubah ulasan.

Schema rating (bintang di hasil Google) sengaja tidak dipasang: Google tidak menampilkannya untuk ulasan bisnis sendiri dan pemasangan yang salah berisiko.
