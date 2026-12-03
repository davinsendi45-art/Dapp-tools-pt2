# DAPP MUSIC — Lyric Visualizer

Studio pembuat video lirik (HTML tunggal, tanpa build). Versi: V50 (basis V49 GABUNGAN).

## Deploy

**GitHub Pages**
1. Upload semua isi folder ini ke repo GitHub (branch `main`).
2. Settings → Pages → Source: **GitHub Actions**.
3. Push/Run workflow → situs aktif di `https://USERNAME.github.io/NAMA-REPO/`.

**Netlify / Vercel / Cloudflare Pages**: import repo, tanpa build command, output directory `.` (root).

## Jalankan lokal
Buka `index.html` di browser, atau `python3 -m http.server 8000`.

## Catatan
- Font dimuat dari Google Fonts (butuh internet).
- Login memakai localStorage; isi `MAIL` (EmailJS) dan `TS` (Turnstile) di `index.html` bila ingin kirim email asli. Jangan taruh secret rahasia di file ini — semua kode terlihat publik.
