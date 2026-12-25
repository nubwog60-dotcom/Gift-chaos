# GIFT CHAOS – MVP Android/PWA

Ini adalah prototipe web game yang bisa dibuka di Android dan dipasang ke layar utama melalui browser (PWA).

## Fitur yang sudah berjalan
- Arena game kartun 2D dengan tampilan pseudo-isometrik.
- Karakter pemain dan nama di atas karakter.
- Gabung pemain secara manual.
- Ronde 3 menit, progres, finish, skor, leaderboard.
- Gift simulasi: Rose, Turbo, Shield, Meteor.
- Feed aktivitas.

## Menjalankan di Android
1. Ekstrak ZIP.
2. Upload isi folder ini ke GitHub repository baru.
3. Hubungkan repository ke Cloudflare Pages, pilih framework `None`, build command kosong, output directory `/`.
4. Buka alamat `*.pages.dev` dari Chrome Android.
5. Pilih menu browser > `Tambahkan ke layar utama` atau `Install app`.

Untuk tes lokal, buka `index.html` di browser. PWA/service worker memerlukan HTTPS atau localhost.

## Status penting
Versi ini adalah MVP demo lokal. Tombol gift masih simulasi dan memilih karakter secara acak. Belum ada:
- koneksi TikTok LIVE sungguhan,
- multiplayer online lintas perangkat,
- akun streamer,
- sinkronisasi server,
- verifikasi event gift.

## Langkah integrasi berikutnya
1. Buat backend WebSocket/Cloudflare Worker atau server realtime.
2. Buat identitas sesi live dan endpoint join.
3. Gunakan Firebase Realtime Database/Firestore untuk state sederhana, atau backend WebSocket untuk posisi real-time.
4. Hubungkan event TikTok LIVE hanya melalui metode/API yang akses dan ketentuannya sudah diverifikasi.
5. Validasi event di server, deduplikasi event ID, rate-limit, dan batasi kapasitas pemain.

Jangan masukkan secret/API key ke file frontend atau repository publik.
