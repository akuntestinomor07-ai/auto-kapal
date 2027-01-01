# Regata Auto Pilot — prototype Android

Project Kotlin/Android Studio untuk Android 16. Ini adalah **kerangka awal**, bukan auto-pilot penuh.

## Yang sudah ada
- Konfigurasi project Android.
- Accessibility Service dengan izin `canPerformGestures`.
- Tombol uji untuk mengirim satu swipe vertikal.

## Yang belum ada
- Deteksi kapal dan tiang dari frame game.
- Logika memilih jalur aman.
- Pengulangan swipe adaptif.
- Overlay Start/Stop dan pengaturan kalibrasi.

Fitur deteksi visual memerlukan izin screen capture dari Android (MediaProjection) dan perlu diuji pada tampilan game yang sebenarnya. Android juga dapat membatasi tangkapan layar pada aplikasi tertentu. Jangan mengaktifkan layanan aksesibilitas untuk aplikasi yang tidak dipercaya.

## Build
1. Ekstrak ZIP.
2. Buka folder `RegataAutoPilot_Android16` di Android Studio.
3. Gunakan JDK 17 dan Android Gradle Plugin yang diminta Gradle.
4. Sinkronkan Gradle, lalu Build > Build APK(s).
5. Pasang APK debug di perangkat uji.
6. Buka aplikasi, aktifkan layanan `Regata Auto Pilot` di Accessibility Settings, lalu kembali dan tekan `Uji swipe ke atas`.

Swipe uji memakai titik tengah layar; jangan jalankan saat game sedang dimainkan. Ini hanya untuk memverifikasi bahwa Android menerima gesture.
