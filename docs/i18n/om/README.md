[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Tarree

Fayilii tokkoo, kan hin-qabne, millisekondii 100'n akka duraa ta'e fakkii tokko. Exe 11 KB kun erga klikii lamaan booda gaggeeffamu fi.NET Framework 4.x qofa barbaachisa.

## Fakkii

- Haalli milisekondii (HH:MM:SS.mmm) kan itti fayyadamu Stopwatch / QueryPerformanceCounter, yeroo 8 mstti deebi'ee
- Fuula / Daawwachiisa / Jajjabeessuu yeroon hin bu'u
- Rekordii daandiin yeroo wal-ga'ii fi yeroo guutuu agarsiisa, daandii haaraan kan gadi fageenyaa
- Fudhachiisuu yeroo daawwatamu; auto-gargaarsa timer-data.json irratti hojjechuu fi ba'uu

## Bituu Fuulaa

Fuula `PreciseTimer.exe` irraa [Releases](https://github.com/ZTOLH/precise-timer/releases) fi cuqaasi.
Build from source using the built-in Windows C # compiler (no SDK required):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Fuulaa'ina ittisa haalata: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (gaaffilee `ALL_CHECKS_PASSED`)

## Filannoo

Windows 10 / 11 (32/64-bit) waliin.NET Framework 4.x (jiru kan ta'u yoo Windows 98).

## Xiqqaa

- Daataan lap `timer-data.json` keessatti exe cinatti kuufamee jira; galmeewwan dubbisa qofaaf ta’an kan akka `C:\Program Files` irraa fagaadhaa.
- Ajaja hin hojjenne yoo teekniirii daangeeffame; akka itti furatu gochuun yeroo boodaa kan ga'ee bakkatti deebisuuf gargaara.

## Liiziinii fi Bu'aawwan

[MIT](../../../LICENSE) © ZTOLH

---

Akkasumas, akka fuula duraatti, [README dhaan](../../../README.md)

