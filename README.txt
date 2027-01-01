B-CASH — Paket Progressive Web App (PWA)
========================================

Isi Paket:
- index.html               : Aplikasi B-CASH lengkap dengan dukungan PWA & tombol Install
- manifest.json            : Metadata aplikasi (nama, ikon, mode standalone)
- sw.js                    : Service Worker untuk cache offline & pemuatan cepat
- icons/icon-192.png       : Ikon aplikasi 192x192
- icons/icon-512.png       : Ikon aplikasi 512x512
- icons/icon-maskable-512.png : Ikon adaptif Android (maskable)
- icons/apple-touch-icon.png  : Ikon Home Screen iOS/iPadOS

PENTING:
PWA dan tombol Install hanya aktif jika dibuka lewat HTTPS (seperti Netlify atau GitHub Pages)
atau http://localhost, BUKAN dengan klik ganda file:// langsung di komputer.

Cara Hosting Gratis #1 — Netlify Drop (Paling Cepat):
1. Ekstrak file b-cash-pwa.zip menjadi satu folder (misalnya folder "b-cash-pwa").
2. Buka https://app.netlify.com/drop di browser (login gratis dengan akun Google/GitHub/email).
3. Tarik (drag & drop) folder hasil ekstrak ke area upload.
4. Setelah selesai, Anda langsung mendapat link HTTPS siap pakai.

Cara Hosting Gratis #2 — GitHub Pages:
1. Buat repository baru (Public) di https://github.com.
2. Upload seluruh isi folder (index.html, manifest.json, sw.js, dan folder icons).
3. Buka Settings -> Pages -> pilih Branch "main" dan folder "/ (root)" -> Save.
4. Tunggu 1-2 menit hingga alamat https://<username>.github.io/<nama-repo>/ aktif.

Cara Install di HP & PC:
- Android (Chrome/Edge): Buka link HTTPS -> ketuk tombol "Install" di kanan bawah atau menu titik tiga -> "Tambahkan ke layar utama / Install app".
- iPhone/iPad (Safari): Buka link HTTPS -> ketuk tombol Share (kotak panah atas) -> "Add to Home Screen".
- Windows/Mac (Chrome/Edge): Buka link HTTPS -> klik tombol "Install" di kanan bawah atau ikon install di sisi kanan address bar.

Catatan Data:
Seluruh data anggaran & realisasi tersimpan lokal di browser masing-masing perangkat (localStorage).
Gunakan fitur Backup/Export JSON di dalam aplikasi secara berkala agar data aman jika browser dibersihkan atau pindah perangkat.
