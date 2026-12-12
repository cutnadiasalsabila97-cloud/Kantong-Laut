# Kantong Laut

Aplikasi pencatat keuangan pribadi bertema laut. Data tersimpan di HP.

## Cara mendapat APK

1. Setiap kali ada perubahan di branch `main`, GitHub otomatis membangun APK.
2. Buka tab **Actions** untuk melihat prosesnya (sekitar 5 sampai 8 menit).
3. Setelah hijau, buka tab **Releases** dan unduh `KantongLaut.apk`.
4. Di HP Android, buka file itu dan izinkan "pasang dari sumber ini" bila diminta.

Build ulang manual: Actions, pilih **Build APK**, lalu **Run workflow**.

## Isi proyek

- `www/index.html` : seluruh aplikasi
- `assets/icon.png` : ikon aplikasi
- `capacitor.config.json` : pengaturan pembungkus Android
- `.github/workflows/build-apk.yml` : skrip pembangun APK
