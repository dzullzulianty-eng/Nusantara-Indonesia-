# NUSANTARA: ZAMAN KERAJAAN

Game strategi real-time (RTS) bertema kerajaan Nusantara, dibuat dengan Godot 4.4.

## Struktur source di repository

Source game disimpan sebagai enam bagian arsip terkompresi di `.github/source-parts/`. Workflow menyatukan bagian-bagian itu, memverifikasi arsip XZ/TAR, lalu mengekstrak proyek ke folder kerja sebelum build. Ini adalah penyimpanan sumber proyek, bukan APK.

## Build APK Android

1. Buka tab **Actions**.
2. Pilih **Build Android APK**.
3. Jalankan **Run workflow** pada branch `main` bila build tidak mulai otomatis.
4. Buka hasil run yang selesai dengan status hijau.
5. Unduh artifact `Nusantara-Zaman-Kerajaan-Android-APK`.

APK yang dihasilkan adalah APK debug untuk uji instalasi, bukan rilis Play Store.

## Pemeriksaan otomatis

Workflow memakai Godot 4.4.1, Java 17, Android SDK Platform 34, NDK 23.2.8568313, dan CMake 3.10.2.4988404. Sebelum ekspor, workflow membuat audio WAV, menjalankan pemeriksaan statis, dan mengaudit keseimbangan faksi.

Pemeriksaan statis bukan pengganti uji runtime dan uji instalasi pada perangkat Android.
