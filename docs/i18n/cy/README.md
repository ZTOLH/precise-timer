[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PresiwnTimer

Mae'r 11 KB exe yn rhedeg ar cliciadau dau ac yn unig angen y.NET Framework 4.x a adeiladwyd ynddo.

## Mae'r nodweddion

- Disgrifiad millisecond (HH:MM:SS.mmm) yn cael ei hogi gan Stopwatch / QueryPerformanceCounter, a'i adnewyddu bob 8 ms
- Dechreuwch / Arhoswch / Cynnal ymlaen heb golli amser wedi' i gyd-fynd
- Cofnodi'r ymyl sy'n dangos amser cyfansoddi a'r amser cyffredinol, y ymyl diweddaraf ar ben
- Adfywio pan fydd yn atal; arbed awtomatig i timer-data.json ar weithredoedd a gadael

## Dechreuad cyflym

Darlwytho `PreciseTimer.exe` o [Rhif](https://github.com/ZTOLH/precise-timer/releases) a cliciwch ddwywaith arno.
Adeiladu o ffynhonnell gan ddefnyddio'r compilaiwr C # Windows wedi'i adeiladu (dim angen SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Gweithredu gwiriadau ymddygiad: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (printio `ALL_CHECKS_PASSED`).

## Gofynion

Windows 10 / 11 (32/64-bit) gyda.NET Framework 4.x (a gyflwynwyd ers Windows 10 1803).

## Nodynnau

- Mae data lap yn cael ei storio yn `timer-data.json` ochr yn ochr â'r exe; osgoi ffoliau darllen-d unig fel `C:\Program Files`.
- Nid yw'r awr yn rhedeg tra bod y ffenestr wedi ei gau; mae agor eto yn adfer amser olaf wedi mynd o'i le mewn cyflwr.

## Cyfarwydded & Credyd

[MIT](../../../LICENSE) © ZTOLH

---

Am fwy o fanylion, lluniau sgrin a chyfrifydrwydd llawn, gweler y [Ystyr geiriau:](../../../README.md)

