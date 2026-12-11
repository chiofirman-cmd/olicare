# OilCare Android

Aplikasi pencatatan penggantian oli motor yang sederhana, offline-first, dengan backup/restore JSON dan tema mengikuti sistem Android.

## Build APK
1. Upload seluruh isi ZIP ini ke repository GitHub baru.
2. Buka tab **Actions**.
3. Pilih **Build OilCare APK** lalu **Run workflow**.
4. Setelah selesai, unduh artifact **OilCare-APK**.
5. Ekstrak artifact untuk mendapatkan `app-debug.apk`.

## Catatan
- Build memakai JDK 17 dan Android Gradle Plugin 8.7.3.
- Data lokal disimpan di SharedPreferences.
- Backup dibuat sebagai file JSON melalui pemilih dokumen Android.
- Restore memvalidasi format dan versi sebelum mengganti data.
- Theme default mengikuti tema sistem; tersedia pilihan Terang dan Gelap.
- Untuk pemakaian produksi, tambahkan pengujian perangkat dan signing release sebelum distribusi luas.
