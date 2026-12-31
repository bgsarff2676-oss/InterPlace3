# InterPlace - Perbaikan izin kamera dan GPS

## Jika menggunakan proyek lama
Salin src/permissions.js, src/App.vue, android-patch/CameraPermissionPlugin.java, scripts/prepare_android.py, .github/workflows/build-apk.yml dan perubahan package.json ke proyek Anda. Jangan hapus fitur lain. Backup package.json terlebih dahulu jika sudah dimodifikasi.

## Build lokal
1. npm install
2. npm run build
3. Jika folder android belum ada: npx cap add android
4. python scripts/prepare_android.py (atau py -3 scripts/prepare_android.py)
5. npx cap sync android
6. npx cap open android, lalu build di Android Studio, atau gunakan GitHub Actions.

Jika sudah punya android folder, jalankan langkah 4 setelah cap add (jangan cap add lagi).

## Build GitHub
Commit dan push perubahan. Workflow akan membuat proyek Android baru, memasang izin native, sync, dan build debug APK. Unduh artifact dan ekstrak APK. Instal APK terbaru di smartphone.

## Pengujian
Login, tekan Ambil Foto, izinkan kamera, ambil foto. Tekan Lokasi GPS, izinkan lokasi (pilih lokasi presisi bila tersedia), tunggu koordinat. Aktifkan GPS di pengaturan cepat. Jika izin ditolak permanen, buka Pengaturan > Aplikasi > InterPlace > Izin. Browser hanya untuk pengujian terbatas. Android asli diperlukan untuk menguji dialog izin native. Belum diuji pada perangkat nyata.
