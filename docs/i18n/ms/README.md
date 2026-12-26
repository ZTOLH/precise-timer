[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Jam randik milisaat satu fail yang mudah alih dan tanpa kebergantungan untuk Windows. Fail exe 11 KB dibuka dengan klik dua kali dan hanya memerlukan .NET Framework 4.x terbina.

## Ciri Utama

- Paparan milisaat (HH:MM:SS.mmm) menggunakan Stopwatch / QueryPerformanceCounter, dikemas kini setiap 8 ms
- Mula / Jeda / Sambung tanpa kehilangan masa terkumpul
- Rekod pusingan dengan masa pecahan dan masa jumlah, pusingan terbaharu di atas
- Tetap semula semasa jeda; simpans automatik ke timer-data.json pada tindakan dan penutupan

## Mula Pantas

Muat turun `PreciseTimer.exe` daripada [Releases](https://github.com/ZTOLH/precise-timer/releases) dan klik dua kali.
Bina daripada sumber dengan pengkompil C# terbina Windows (tanpa SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Jalankan semakan tingkah laku: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (memaparkan `ALL_CHECKS_PASSED`).

## Keperluan Sistem

Windows 10 / 11 (32/64-bit) dengan .NET Framework 4.x (terbina sejak Windows 10 1803).

## Nota

- Data pusingan disimpan dalam `timer-data.json` bersebelahan dengan exe; elakkan folder baca sahaja seperti `C:\Program Files`.
- Jam tidak berjalan selagi tetingkap ditutup; dibuka semula akan memulihkan masa terakhir dalam keadaan jeda.

## Lesen & Penghargaan

[MIT](../../../LICENSE) © ZTOLH

---

Untuk butiran lengkap, tangkapan skrin dan nota teknikal, lihat [Dokumentasi penuh bahasa Cina](../../../README.md)

