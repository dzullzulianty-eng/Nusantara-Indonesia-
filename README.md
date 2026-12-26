# NUSANTARA: ZAMAN KERAJAAN

Game strategi real-time (RTS) bertema kerajaan Nusantara, dibuat dengan Godot 4.4.

## Menambahkan source game

Unggah arsip **Nusantara-Zaman-Kerajaan-source.zip** ke direktori utama repository ini. Arsip harus berisi `project.godot` di tingkat teratas saat diekstrak (bukan di dalam folder tambahan).

Setelah ZIP berada di repository, GitHub Actions akan mengekstraknya ke folder kerja `game/`, membuat audio sintetis, menjalankan pemeriksaan statis, lalu mencoba ekspor Android.

## Menjalankan proyek secara lokal

1. Instal Godot 4.4 atau lebih baru.
2. Ekstrak arsip source.
3. Buat audio sintetis: `python3 -m pip install numpy && python3 tools/make_audio.py`.
4. Buka folder proyek melalui Godot Project Manager dan jalankan scene utama dengan F5.

## Build APK Android

Workflow: **Actions → Build Android APK**. Workflow juga berjalan otomatis setelah arsip source ditambahkan atau diperbarui pada branch `main`.

Jika ekspor berhasil, unduh artifact **Nusantara-Zaman-Kerajaan-Android-APK** dari halaman workflow run. APK yang dihasilkan adalah APK debug untuk pengujian.

## Pemeriksaan dan batasan

- Pemeriksaan statis: `python3 tools/check.py`.
- Audit keseimbangan: `python3 tools/audit.py`.
- Audio WAV dibuat oleh `tools/make_audio.py` saat proses build.
- Audit statis bukan pengganti pengujian runtime Godot dan uji instalasi di perangkat Android.
