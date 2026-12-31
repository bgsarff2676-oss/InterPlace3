# InterPlace – Praktikum Ionic Vue + Capacitor + GitHub Actions

## Kebutuhan
Node.js 22, Git, akun GitHub. Android Studio hanya jika ingin build lokal.

## Menjalankan web
npm install
npm run dev
Buka http://localhost:5173 (atau alamat Vite yang muncul).

## Build web
npm run build
Folder dist berisi index.html dan assets.

## Build APK dengan GitHub
1. Buat repository InterPlace di GitHub.
2. Di folder proyek jalankan:
   git init
   git add .
   git commit -m "Praktikum InterPlace"
   git branch -M main
   git remote add origin https://github.com/USERNAME/InterPlace.git
   git push -u origin main
3. Buka Actions > Build InterPlace Android APK.
4. Jika sudah hijau, buka Artifacts > InterPlace-debug-apk.
5. Ekstrak ZIP artifact dan instal app-debug.apk di Android.

Workflow membuat proyek Android dari konfigurasi Capacitor setiap build. Jangan menjalankan cap add android dua kali secara lokal tanpa menghapus folder android. Jika ingin mengubah AndroidManifest secara permanen, simpan proyek Android di Git dan ubah workflow agar tidak menjalankan cap add ulang.

## Pengujian
Login bebas (demo). Ambil foto dan GPS dengan izin perangkat. Isi catatan lalu simpan. Android menggunakan SQLite, browser menggunakan localStorage untuk data. Foto disimpan sebagai Data URL; hanya cocok untuk praktikum dan sejumlah kecil data. Login tidak aman untuk produksi. Browser GPS/kamera memerlukan dukungan browser dan konteks aman; localhost PC adalah konteks tepercaya, HTTP alamat LAN biasa mungkin tidak bisa. Jika pengujian browser bermasalah, gunakan APK.

## Status
Contoh source disiapkan tanpa lockfile dan belum diuji build online. Jika versi dependensi berubah, sesuaikan versi yang kompatibel. Workflow menggunakan npm install agar tidak mensyaratkan package-lock.json.
