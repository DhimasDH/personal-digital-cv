# Personal Digital CV — Dhimas Dwi Hartanto

Website CV statis berbasis HTML5, CSS3, dan JavaScript vanilla. Tidak membutuhkan backend, database, framework, atau API berbayar.

## Struktur
- `index.html` — konten dan struktur halaman.
- `style.css` — tema visual, layout responsif, dan animasi.
- `script.js` — navigasi mobile, tombol kembali ke atas, dan reveal on scroll.
- `aboutme.webp`, `ION.webp`, `HMEC.webp` — aset gambar.

## Menjalankan secara lokal
Buka `index.html` di browser. Untuk pengalaman pengembangan yang lebih baik, gunakan ekstensi Live Server di VS Code.

## Bagian yang perlu diperbarui
Cari teks di dalam tanda kurung siku `[ ... ]`, terutama:
- Nama sekolah, tahun masuk/kelulusan, dan status pendidikan.
- Detail proyek dan tautan repository/demo.
- Sertifikat, penyelenggara, tahun, dan tautan verifikasi.
- Periksa kembali email, WhatsApp, LinkedIn, dan Instagram.
- Perbarui daftar skill sesuai tingkat penguasaan terbaru.

## Deploy ke GitHub Pages
1. Buat repository GitHub baru.
2. Upload seluruh isi folder ini ke root repository.
3. Buka **Settings → Pages**.
4. Pilih **Deploy from a branch**, branch `main`, folder `/root`, lalu Save.

## Deploy ke Vercel
1. Push folder ini ke repository GitHub.
2. Login ke Vercel dan pilih **Add New → Project**.
3. Import repository tersebut.
4. Framework Preset: **Other**; Build Command dan Output Directory dapat dikosongkan/default.
5. Klik **Deploy**.

Semua aset menggunakan path relatif sehingga dapat berjalan di GitHub Pages maupun Vercel.
