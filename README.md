# apk-swing

Repo ini berisi cara membuat ulang APK aplikasi sinyal trading dengan indikator **Swing TSL** dan tombol on/off untuk setiap indikator.

## Isi repo

- `app-debug.apk`: APK asli aplikasi.
- `index.swing.html`: halaman baru yang menggantikan `assets/index.orig.html` di dalam APK.
- `.github/workflows/rebuild.yml`: workflow GitHub Actions yang membuat APK baru dan menandatanganinya.

## Cara membuat APK baru

1. Buka tab **Actions** di repo ini.
2. Pilih workflow **Rebuild APK dengan indikator baru**, lalu tekan **Run workflow**.
3. Setelah selesai, buka hasil run dan unduh artifact **app-swing-signed**.
4. Install `app-swing-signed.apk` di HP.

Kalau install gagal karena signature berbeda, uninstall aplikasi lama dulu. Pengaturan API key yang tersimpan di HP ikut hilang, jadi isi ulang setelah install.

## Mengganti HTML

Untuk mengganti halaman, upload ulang `index.swing.html` ke repo, lalu jalankan workflow lagi. Nama file di dalam APK tetap `assets/index.orig.html`.

## Catatan

Aplikasi ini adalah alat bantu membaca chart, bukan saran finansial. Selalu pakai stop loss.
