[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# TäzediTimer

Windows üçin bir faýl, portatiwli, nol baglylyk milliseýnd saklaýjy. 11 KB exe ikilik klik bilen işleýär we diňe gurulgy.NET Framework 4.x gerek.

## Öňki aýratynlyklar

- Milliseýond görkezmesi (HH:MM:SS.mmm) 8ms-de täzelenýän Stopwatch / QueryPerformanceCounter bilen işleýär
- Başlamak / Kesmek / Gaýd etmek
- Lap ýazgysynda hem bölünen wagty, hem-de bütin wagty görkezilýär, iň soňky lap ýokarda
- Durdurylan wagty täzeden tut; hereketler we çykyşda timer-data.json da otomatik gaýd et

## Tizden başlamak

`PreciseTimer.exe`-i [Releases](https://github.com/ZTOLH/precise-timer/releases) saýtyndan ýükle we ony iki sapar çakla.
Gurulgysyny Windows C# kompýlyeri ulanyp aç (SDK gerek däl):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Ynalyk barlaglaryny et: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (`ALL_CHECKS_PASSED` çaplanýar).

## Çykgytlar

.NET Framework 4.x bilen Windows 10 / 11 (32/64-bit) (Windows 10 1803 bäri girizilýär).

## Ýapyklamalar

- Lap maglumaty exe-iň ýanynda `timer-data.json`-de saklanýar; `C:\Program Files` ýaly diňe okamak üçin haltadan gaça dur.
- Pencere ýapyk wagty sagat işlemeýär; ony ýene açmak, soňky wagtlaýyn wagty gaýtarýar.

## Lisans we kreditler

[MIT](../../../LICENSE) © ZTOLH

---

Galyberse - de, bu barada köpräk bilmek üçin [Gümraçlanan Çinçe okamak](../../../README.md)

