# Tabungan

Aplikasi Android pencatat tabungan dan target menabung. Tampilan putih-biru, animasi halus, ikon Font Awesome 6, offline, dan ringan (satu Activity berisi WebView, tanpa library tambahan).

## Fitur
- Splash screen animasi
- Dashboard: total tabungan (count-up), setoran dan penarikan bulan ini, streak harian
- Banyak target dengan ikon, warna, nominal, tenggat, dan progress ring animasi
- Saran menabung otomatis per hari atau per minggu
- Setor dan tarik lewat bottom sheet dengan keypad, format Rupiah otomatis, dan catatan
- Riwayat dengan filter dan pencarian, hapus transaksi
- Statistik: grafik batang 6 bulan dan donat per target (SVG buatan sendiri)
- Pencapaian dan confetti saat target tercapai
- Kunci PIN 4 digit, backup dan restore (salin/tempel JSON), reset data
- Efek suara WebAudio (tanpa file audio) dan getar, bisa dimatikan

## Build lewat GitHub Actions
1. Upload isi project (atau file zip-nya) ke root repo.
2. Jalankan workflow **Donz APK Builder** di tab Actions.
3. Unduh APK dari artifact `Donz-APK`.

Workflow mengunduh Font Awesome 6.5.2 dan Poppins (SemiBold, Bold) ke `app/src/main/assets`, jadi folder `fa/` dan `fonts/` tidak perlu ada di repo.

## Struktur
```
settings.gradle · build.gradle · gradle.properties
app/build.gradle
app/src/main/AndroidManifest.xml
app/src/main/java/com/donz/tabungan/MainActivity.java
app/src/main/res/ (tema, ikon launcher)
app/src/main/assets/index.html (seluruh UI dan logika)
```
