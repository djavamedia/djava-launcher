# Djava Launcher

Repo Djava Media untuk Djava Launcher dan tool STB.

## DJAVA DEBLOAT UNIVERSAL STB

Tool debloat satu menu untuk STB **B760H, B860H V1/V2/V5, dan HG680P**, ala Universal Android Debloater, versi menu Windows. Dibuat oleh Djava Media.

## Fitur

- Matikan aplikasi bloat lewat ADB dari laptop Windows, tanpa root.
- **Tidak ada uninstall permanen** — semua pakai `pm disable-user`, bisa dibalikin kapan saja lewat menu **7 UNDO**.
- Aplikasi dibagi 3 kategori:
  - **AMAN** — daftar aman Google, boleh dimatikan.
  - **HATI-HATI** — aplikasi operator (Telkom/IndiHome/UseeTV/Fiberhome/ZTE), ditanya Y/N satu-satu.
  - **JANGAN DISENTUH** — Settings, System UI, Play Store, Play Services, Bluetooth/remote, dll. Tool menolak mematikan kategori ini.
- Tes koneksi + deteksi model/Android STB, backup daftar aplikasi sebelum debloat.
- Menu install tvOS Launcher v2.5.0 (butuh Android 6.0 / API 23 ke atas).
- **Menu 9 ALL IN (v1.1.0)** — debloat AMAN + aplikasi operator sekaligus sekali jalan, tanpa ditanya Y/N satu-satu. Launcher/home operator dilewati otomatis kalau tvOS Launcher belum jadi Home default.

## Cara pakai

1. Download `debloat-universal-stb-allin.zip` dari [Releases](https://github.com/djavamedia/djava-launcher/releases), ekstrak (jangan jalankan dari dalam zip).
2. Laptop Windows dan STB harus satu WiFi. **Debugging USB di STB harus ON.**
3. Klik 2x `DJAVA-DEBLOAT-UNIVERSAL.bat`.
4. Menu 8 ganti IP STB bila perlu, menu 1 tes koneksi (terima popup Allow USB debugging di TV), menu 2 lihat daftar aplikasi, menu 3 debloat AMAN, menu 4 debloat HATI-HATI, **menu 9 ALL IN** (aman + operator sekaligus, ketik `ALLIN`), menu 7 UNDO bila ada masalah.
5. Sesudah debloat: restart STB, tes remote, WiFi, Play Store, YouTube.

Panduan lengkap ada di `BACA-DULU.txt` di dalam zip.

## Batasan

- Belum teruji di STB fisik B760H/B860H/HG680P — tes dulu di satu STB.
- Jangan matikan launcher bawaan sebelum launcher pengganti terinstall dan jadi default.
- UNDO hanya membalikin yang tercatat di `debloat-log.txt` di folder tool.

## Isi paket

- `DJAVA-DEBLOAT-UNIVERSAL.bat` — tool utama
- `daftar-aman.txt`, `daftar-jangan-disentuh.txt` — daftar kategori
- `tvOS-Launcher-v2.5.0.apk` — untuk menu 6
- `BACA-DULU.txt` — panduan Bahasa Indonesia
