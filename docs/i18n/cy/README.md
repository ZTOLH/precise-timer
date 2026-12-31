[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Gwirio o ddwy fflam, gweithredu, a chyfrif ar gyfer ymddangos millisecond i Windows. Mae'r exe 11 KB yn gweithredu ar gyfer ddechrau a dyma'n cynnig y.NET Framework 4.x.

## Mae'r nodweddion

- Ymddangos millisecond (HH:MM:SS.mmm) gan ymddangos / QueryPerformanceCounter, a gweithredu ar gyfer 8 ms
- Ddechrau / Ddod ymddangos / Ddod ymddangos yn ddiweddar o ddynngadwyr
- Gwirio ymddangos sydd wedi bod yn ymddangos a'r cyfrif, gyda'r ymddangos newydd ar y ddechrau
- Ddod ymddangos yn ymddangos; gweithredu i ddod ymddangos i timer-data.json ar gyfer ymddangos a ddechrau

## Dechreuad cyflym

Gwnewch `PreciseTimer.exe` o [Releases](https://github.com/ZTOLH/precise-timer/releases) ac ddechrau i'w gweithredu.
Gweithredu o'r ffordd gyda'r gweithredu C# ar gyfer Windows (nac yn cynnig SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Gweithredu ymddangos: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (gweithredu `ALL_CHECKS_PASSED`).

## Gofynion

Windows 10 / 11 (32/64-bit) gyda.NET Framework 4.x (cynnig ar gyfer Windows 10 1803).

## Nodynnau

- Mae'r data ymddangos yn gweithredu i `timer-data.json` yn y ddechrau i'r exe; dyma'n gweithredu i gynnig ymddangos ar gyfer ymddangos.
- Mae'r gweithredu yn gweithredu yn y ddechrau; ymddangos y gweithredu yn y ddechrau yn cynnig y gweithredu.

## Cyfarwydded & Credyd

[MIT](../../../LICENSE) © ZTOLH

---

Am fwy o fanylion, lluniau sgrin a chyfrifydrwydd llawn, gweler y [Ystyr geiriau:](../../../README.md)

