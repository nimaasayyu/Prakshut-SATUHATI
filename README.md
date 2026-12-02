# Plotting Koordinat ke Grid

Aplikasi web untuk memplot koordinat ke grid, lengkap dengan kontur dari kolom Z. Satu file HTML, tanpa dependensi, jalan offline, dan bisa di-install di HP (PWA).

**Demo:** `https://USERNAME.github.io/NAMA-REPO/`

## Fitur
- Plot titik koordinat ke grid
- Kontur otomatis dari kolom Z (interval bebas, tanpa batas jumlah level)
- Tutorial kontur langkah demi langkah
- Ekspor dan buka kembali proyek
- Data tersimpan di perangkat, tanpa server
- Mode terang/gelap otomatis

## Struktur
| File | Fungsi |
|---|---|
| `index.html` | Aplikasi |
| `manifest.json`, `sw.js` | Install ke HP dan offline |
| `icons/` | Favicon dan ikon app |
| `404.html` | Halaman galat, kembali ke app |
| `.github/workflows/pages.yml` | Deploy otomatis ke GitHub Pages |
| `.nojekyll` | Mematikan pemrosesan Jekyll |

## Deploy ke GitHub Pages
1. Buat repository baru, upload semua isi paket ini (termasuk folder `.github`).
2. Settings → Pages → **Source: GitHub Actions**.
3. Setiap push ke `main` akan men-deploy otomatis. Cek di tab *Actions*.
4. Buka `https://USERNAME.github.io/NAMA-REPO/`.

Tanpa Actions: Settings → Pages → *Deploy from a branch* → `main` / root.

## Install di HP
- Android (Chrome): menu ⋮ → *Install app*.
- iPhone (Safari): Share → *Add to Home Screen*.

## Ganti logo
Timpa file di `icons/` dengan nama yang sama: `favicon-32.png` (32px), `apple-touch-icon.png` (180px), `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` (logo di area tengah ~80%). Lalu naikkan `CACHE` di `sw.js` (mis. `plot-grid-v3`) agar ikon ter-refresh.

## Lisensi
MIT, lihat `LICENSE`.
