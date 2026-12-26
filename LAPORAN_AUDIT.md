# Laporan Audit Tahap 10

## Status APK: belum dibuat
Audit lokal dilakukan tanpa Godot Engine dan Android export templates. Karena itu APK belum diekspor atau diuji pada perangkat.

## Pemeriksaan yang dijalankan
- Pemeriksaan statis: 38 skrip; 0 temuan dari pemeriksaan path `res://`, keseimbangan tanda kurung, urutan `extends`, dan deklarasi konstanta F/S/G.
- Audit keseimbangan bonus dasar faksi: selisih tertinggi yang dilaporkan 0,34%.

Pemeriksaan statis bukan kompilasi atau pengujian runtime.

## Perbaikan yang tercatat pada proyek
- Panel tujuan tidak lagi bertabrakan dengan tombol pemasangan bangunan.
- Data bangunan hancur dibersihkan dari `eco.nodes`.
- BoxMesh dan material penduduk digunakan ulang; benda kecil tidak membuat bayangan.
- Konfigurasi ekspor Android, ikon, versi, dan skrip build disiapkan.

## Catatan yang masih perlu dikembangkan atau diuji
- Belum ada simpan/muat pertandingan; yang disimpan hanya pengaturan dan progres kampanye.
- Banyak bangunan masih menggunakan draw call terpisah.
- LOD masih terbatas pada tanaman kecil dan padi.
- Beberapa mode belum mempunyai kondisi kalah.
- AI belum meneliti teknologi baru.
- Gelombang bertahan dapat macet saat musuh gagal menemukan jalur.
- Audio sintetis masih sederhana dan jembatan belum tersedia.
- Perlu pengujian sentuh, performa, penyimpanan, dan instalasi pada perangkat Android.

## Cara ekspor lokal
1. Pasang Godot 4.4, export templates, JDK 17, dan Android SDK.
2. Atur lokasi SDK dan debug keystore pada pengaturan editor Godot.
3. Jalankan `GODOT=/path/godot ./build_apk.sh`.
4. APK keluaran: `build/nusantara.apk`.
