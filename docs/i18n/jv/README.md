[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

A siji-file, hotspot, nul-ketergantungan millisecond stopwatch kanggo Windows.

## Fitur

- Tampilan millisecond (HH: MM: SS.mmm) didhukung dening Stopwatch / QueryPerformanceCounter, dianyari saben 8 ms
- Miwiti / ngaso / nerusake tanpa mundhut wektu akumulasi
- Rekaman puteran nuduhake wektu pamisah lan total, puteran paling anyar ing ndhuwur
- Reset nalika ngaso; otomatis nyimpen kanggo timer-data.json ing tumindak lan metu

## Wiwit cepet

Download `PreciseTimer.exe` saka [Releases] ((https://github.com/ZTOLH/precise-timer/releases) lan klik kaping pindho.
Mbangun saka sumber nggunakake dibangun ing Windows C # compiler (ora SDK dibutuhake):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Mbukak mriksa prilaku: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (nyithak `ALL_CHECKS_PASSED`).

## Syarat

Windows 10 / 11 (32/64-bit) karo.NET Framework 4.x (kalebu wiwit Windows 10 1803).

## Cathetan

- Data lap disimpen ing `timer-data.json` ing jejere exe; ngindhari folder sing mung diwaca kayata `C:\Program Files`.
- Jam ora mlaku nalika jendhela ditutup; mbukak maneh mulihake wektu pungkasan ing negara sing mandheg.

## Lisensi & Kredit

[MIT](../../../LICENSE) © ZTOLH

---

Kanggo rincian liyane, gambar layar lan dokumentasi lengkap, deleng [README Cina sing Diprasajahi Lengkap](../../../README.md)

