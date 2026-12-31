[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Stopwatch millisecond singgah singgle-file, portabel, tanpa ketergantungan, kanggo Windows. Ekseku isi 11 KB bisa dijalakin dening double-click lan cuma butuh.NET Framework 4.x sing ditemukan.

## Fitur

- Tampilan milidetik (HH:MM:SS.mmm) mangan Stopwatch / QueryPerformanceCounter, diperbarui setiap 8 ms
- Ngetik / Paus / Lanjut tanpa kehilangan waktu akumulasi
- Pencatatan lap menunjukkeun waktu split lan waktu total, lap paling baru ana di atasan
- Reset sementara dipaus; otomatis disimpan ing timer-data.json nalika aksi lan keluar

## Wiwit cepet

Unduh `PreciseTimer.exe` dari [Releases](https://github.com/ZTOLH/precise-timer/releases) lan double-click iku.
Bangun dari sumber guna compiler C# sing dibangun ing Windows (tanpa SDK diperlukan):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Jalankan cek perilaku: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (mencetak `ALL_CHECKS_PASSED`).

## Syarat

Windows 10 / 11 (32/64-bit) karo.NET Framework 4.x (dikandung sejak Windows 10 1803).

## Cathetan

- Data lap disimpen ing `timer-data.json` siji dapoer ekseku; hindari folder baca-hanya seperti `C:\Program Files`.
- Jam ora ngajalakeun saka waktu kapan jendela ditutup; mbuka lagi ngekang waktu sing ditemukan dening keadaan dipaus.

## Lisensi & Kredit

[MIT](../../../LICENSE) © ZTOLH

---

Kanggo rincian liyane, gambar layar lan dokumentasi lengkap, deleng [README Cina sing Diprasajahi Lengkap](../../../README.md)

