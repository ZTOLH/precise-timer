[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer — Stopwatch Milidetik Presisi

Stopwatch milidetik satu berkas, portabel, tanpa dependensi untuk Windows. File exe 11 KB langsung jalan dengan klik ganda dan hanya membutuhkan .NET Framework 4.x bawaan sistem.

## Fitur Utama

- Tampilan milidetik (HH:MM:SS.mmm) berbasis Stopwatch / QueryPerformanceCounter, diperbarui tiap 8 ms
- Mulai / Jeda / Lanjutkan tanpa kehilangan akumulasi waktu
- Catatan lap menampilkan waktu split dan total sekaligus, lap terbaru di paling atas
- Atur ulang saat dijeda; otomatis menyimpan ke timer-data.json saat beroperasi dan saat ditutup

## Mulai Cepat

Unduh `PreciseTimer.exe` dari [Releases](https://github.com/ZTOLH/precise-timer/releases) lalu klik ganda.
Bangun dari sumber dengan kompilator C# bawaan Windows (tanpa SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Jalankan uji perilaku: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (mencetak `ALL_CHECKS_PASSED`).

## Persyaratan Sistem

Windows 10 / 11 (32/64-bit) dengan .NET Framework 4.x (bawaan sejak Windows 10 1803).

## Catatan

- Data lap disimpan di `timer-data.json` di sebelah exe; hindari folder hanya-baca seperti `C:\Program Files`.
- Jam tidak berjalan saat jendela ditutup; membuka kembali memulihkan waktu terakhir dalam keadaan dijeda.

---

Untuk detail lengkap, tangkapan layar dan catatan teknis, lihat [Dokumentasi lengkap bahasa Mandarin](../../../README.md)

