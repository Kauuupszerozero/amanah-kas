# PONDOK ADMIN PRO — Paket GitHub Pages, PWABuilder & Google Drive Backup

Paket ini siap langsung diunggah ke repository GitHub Pages milik Anda untuk dipublikasikan secara online, dibungkus menjadi APK Android via **PWABuilder**, serta dihubungkan ke **Google Drive Backup otomatis** per akun pengguna.

## Isi Paket
- `index.html` — Aplikasi lengkap 14 modul + PWA + modul Google Drive Auto-Backup
- `manifest.json` — Web App Manifest standar PWABuilder
- `sw.js` — Service Worker (cache app shell aman offline)
- `icons/` — Ikon PNG 192x192, 512x512, dan 512x512 maskable
- `.nojekyll` — Mencegah GitHub Pages mengabaikan folder `.well-known/`
- `.well-known/assetlinks.json.example` — Template verifikasi domain untuk APK Android TWA

## 1. Upload ke GitHub Pages
1. Buat repository publik baru di GitHub (misalnya `pondok-admin-pro`).
2. Upload seluruh isi folder paket ini ke branch `main`.
3. Buka **Settings → Pages** → Source: **Deploy from a branch** → pilih `main` dan folder `/ (root)` → klik **Save**.
4. Tunggu 1–2 menit. URL aplikasi Anda akan aktif di:
   `https://<username>.github.io/pondok-admin-pro/`

## 2. Buat APK Android di PWABuilder
1. Buka `https://www.pwabuilder.com`.
2. Tempel URL GitHub Pages Anda → klik **Start**.
3. Pastikan Manifest, Service Worker, dan Icons berstatus hijau.
4. Klik **Package for Stores → Android → Generate Package** (pilih `Trusted Web Activity / APK`).
5. Unduh paket APK/AAB dan salin nilai `sha256_cert_fingerprints` dari file yang diunduh ke `.well-known/assetlinks.json` (rename dari `.example`) agar bilah alamat Chrome hilang saat APK dibuka.

## 3. Aktifkan Backup Otomatis Google Drive
1. Buka **Google Cloud Console** (`https://console.cloud.google.com`) → buat Project baru.
2. Buka **APIs & Services → Library** → aktifkan **Google Drive API**.
3. Buka **OAuth consent screen** → pilih **External** → isi nama aplikasi → tambahkan scope `https://www.googleapis.com/auth/drive.file` → pada status *Testing*, masukkan email Gmail pengguna ke **Test users**.
4. Buka **Credentials → Create Credentials → OAuth client ID** → tipe **Web application**.
5. Pada **Authorized JavaScript origins**, masukkan origin GitHub Pages Anda (TANPA path/garis miring di akhir), contoh:
   `https://<username>.github.io`
6. Salin **Client ID** yang muncul.
7. Buka aplikasi **PONDOK ADMIN PRO** → menu **Pengaturan → Backup Otomatis Google Drive** → tempel **Client ID** → klik **Hubungkan Google Drive**.
