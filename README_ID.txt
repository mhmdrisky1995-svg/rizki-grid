RIZKI GRID — Proyek Android awal (WebView)

Isi:
- Aplikasi Android bernama RIZKI GRID.
- Editor kolase diagonal dimuat dari app/src/main/assets/index.html.
- Pilih foto dari galeri, atur kemiringan dan garis, lalu simpan PNG.

Membangun APK lewat HP Android:
1. Pasang AndroidIDE dari sumber resminya (cari "AndroidIDE official").
2. Ekstrak ZIP proyek ini ke folder yang mudah ditemukan, misalnya Download/RIZKI_GRID_Android.
3. Buka AndroidIDE, pilih Open Project, lalu pilih folder RIZKI_GRID_Android (folder yang berisi settings.gradle).
4. Tunggu sinkronisasi Gradle selesai. Jika diminta, gunakan JDK 17 dan SDK Android 35.
5. Pilih tugas Gradle :app:assembleDebug atau tekan tombol Build.
6. Jika build berhasil, APK debug ada di app/build/outputs/apk/debug/app-debug.apk.
7. Buka APK tersebut dari pengelola file dan izinkan pemasangan aplikasi dari sumber itu jika Android memintanya.

Catatan:
- Ini adalah source project Android, bukan APK yang sudah dikompilasi.
- Build pertama membutuhkan internet untuk mengunduh komponen Gradle/Android.
- Jika AndroidIDE menampilkan error, kirim screenshot error-nya agar bisa dibantu.
- Jangan mengunduh AndroidIDE dari situs tidak resmi.
