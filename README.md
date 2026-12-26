# NUSANTARA: ZAMAN KERAJAAN

Game RTS bertema kerajaan Nusantara, dibuat dengan Godot 4.4.

## Source project

Arsip lengkap proyek: [Nusantara-Zaman-Kerajaan-source.zip](./Nusantara-Zaman-Kerajaan-source.zip)

Ekstrak arsip ke folder kerja, lalu buka `project.godot` menggunakan Godot 4.4 atau lebih baru.

## Build APK Android

Repository ini menyertakan GitHub Actions. Workflow berjalan saat ada push ke `main` dan dapat dijalankan manual melalui tab **Actions**.

Jika workflow berhasil, unduh artifact **Nusantara-Zaman-Kerajaan-Android-APK** dari halaman run. APK yang dihasilkan merupakan APK debug untuk pengujian.

## Audit

Pemeriksaan statis yang disertakan:
- `python3 tools/check.py`
- `python3 tools/audit.py`

Audit statis tidak menggantikan pengujian runtime di Godot atau pengujian instalasi pada perangkat Android.
