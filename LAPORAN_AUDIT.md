# Laporan Audit Tahap 10

## Status build Android: BERHASIL

- GitHub Actions run: #5 — sukses.
- Godot: 4.4.1.
- Java: 17.
- Android SDK: Platform 34, Build Tools 34.0.0, NDK 23.2.8568313.
- Export preset: Android.
- Mode: debug APK, ditandatangani menggunakan debug keystore sementara.
- APK hasil ekspor: `game/build/Android/nusantara.apk`.
- Ukuran APK: 54.832.086 byte (sekitar 52,3 MiB).
- SHA-256: `e1138f7def33865485461ca9cded376022cd23083409ef81ae868f837fc5cf79`.
- Artifact GitHub: `Nusantara-Zaman-Kerajaan-Android-APK`.

Build berstatus sukses dan APK diunduh kembali dari artifact GitHub. Paket dikenali sebagai Android APK dan uji integritas arsip ZIP internal tidak menemukan kerusakan. APK belum dipasang atau diuji langsung pada perangkat Android.

## Pemeriksaan proyek

- Pemeriksaan statis: 38 skrip; 0 temuan dari pemeriksaan path `res://`, keseimbangan tanda kurung, urutan `extends`, dan deklarasi konstanta F/S/G.
- Audit keseimbangan bonus dasar faksi: selisih tertinggi yang dilaporkan 0,34%.
- Generator audio WAV dijalankan sebelum ekspor.

Pemeriksaan statis bukan pengganti pengujian runtime di Godot atau uji bermain di perangkat.

## Perbaikan pipeline build

- Source archive disimpan dalam enam bagian terverifikasi di `.github/source-parts/`, lalu direkonstruksi dan diuji integritas XZ sebelum diekstrak.
- URL unduhan Godot diganti dari tautan TuxFamily yang mengembalikan 404 ke rilis resmi `godotengine/godot-builds`.
- Debug keystore dibuat otomatis di runner.
- Pemeriksaan dan unggah diarahkan ke lokasi ekspor sebenarnya: `game/build/Android/nusantara.apk`.
- Cache unduhan Godot diaktifkan.

## Perbaikan dan catatan proyek

- Panel tujuan tidak lagi bertabrakan dengan tombol pemasangan bangunan.
- Data bangunan hancur dibersihkan dari `eco.nodes`.
- BoxMesh dan material penduduk digunakan ulang; benda kecil tidak membuat bayangan.
- Belum ada simpan/muat pertandingan; yang disimpan hanya pengaturan dan progres kampanye.
- Banyak bangunan masih menggunakan draw call terpisah.
- LOD masih terbatas pada tanaman kecil dan padi.
- Beberapa mode belum mempunyai kondisi kalah.
- AI belum meneliti teknologi baru.
- Gelombang bertahan dapat macet saat musuh gagal menemukan jalur.
- Audio sintetis masih sederhana dan jembatan belum tersedia.
- Perlu pengujian sentuh, performa, penyimpanan, dan instalasi pada perangkat Android.

## Cara ekspor lokal

1. Pasang Godot 4.4.1, export templates, JDK 17, dan Android SDK.
2. Atur lokasi SDK dan debug keystore pada pengaturan editor Godot.
3. Jalankan `GODOT=/path/godot ./build_apk.sh`.
4. APK keluaran lokal: `build/nusantara.apk`.
