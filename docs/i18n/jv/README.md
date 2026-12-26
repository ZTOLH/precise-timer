[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Jam stop siji file, portabel, milidetik nol-pendensi kanggo Windows. 11 KB exe mlaku kanthi klik kaping pindho lan mung mbutuhake.NET Framework 4.x sing dibangun ing.

## Fitur

- Tampilan millisecond (HH:MM:SS.mmm) sing dioperasikake dening Stopwatch / QueryPerformanceCounter, dianyari saben 8 ms
- Miwiti / ngaso / miwiti tanpa kelangan wektu
- Rekaman babak nuduhake loro wektu dibagi lan total wektu, babak paling anyar ing ndhuwur
- Reset nalika dihentikan; otomatis nyimpen kanggo timer-data.json ing tumindak lan metu

## Wiwit cepet

Download `PreciseTimer.exe` saka [Rilis](https://github.com/ZTOLH/precise-timer/releases) lan klik pindho.
Gawe saka sumber nggunakake kompilator C # Windows sing dibangun (ora dibutuhake SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Bukak cek prilaku: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (cetakan `ALL_CHECKS_PASSED`).

## Syarat

Windows 10 / 11 (32/64-bit) kanthi.NET Framework 4.x (kalebu wiwit Windows 10 1803).

## Cathetan

- Data lap disimpen ing `timer-data.json` ing jejere exe; aja folder mung maca kayata `C:\Program Files`.
- Jam ora mlaku nalika jendhela ditutup; mbukak maneh mulihake wektu pungkasan ing negara mandheg.

## Lisensi & Kredit

[MIT](../../../LICENSE) © ZTOLH

---

Kanggo rincian liyane, gambar layar lan dokumentasi lengkap, deleng [README Cina sing Diprasajahi Lengkap](../../../README.md)

