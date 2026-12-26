[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Dogry wagt

Bir faýl, göterilýän, sıfır baglylyk millisekundaly durgyş saati Windows. 11 KB exe iki gezek basyp işleýär we diňe ileşdirilen.NET Framework 4.x gerek.

## Öňki aýratynlyklar

- Milisekundly ekran (HH:MM:SS.mmm) Stopwatch / QueryPerformanceCounter bilen işletilýär, her 8 ms-da täzelenýär
- Başlap / Pauza / Öňürti ýygnanan wagtyny ýitirip başla
- Ýaryşda bölünişik we jem wagt görkezilýän ýaryşdan görnüşi
- Pauzda goýlan wagtynda gaýd et; hereketler we çykyşlar barada timer-data.json-a avtomatik salýar

## Tizden başlamak

`PreciseTimer.exe` [Releases](https://github.com/ZTOLH/precise-timer/releases) -dan ztp1z indirip, ony iki gezek bas.
Çykgydan gurluşykly Windows C# kompilýerini ulan (SDK gerek däl):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Ädli-hüdräniň barlaglaryny geçir: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (`ALL_CHECKS_PASSED` çaplar).

## Çykgytlar

Windows 10 / 11 (32/64-bit).NET Framework 4.x bilen (Windows 10 1803-den bäri ulanylýar).

## Ýapyklamalar

- Lap maglumatlary exe-iň ýanynda `timer-data.json`-de saklanýar; `C:\Program Files` ýaly diňe okalýan galplardan gaça duruň.
- Saatsyz penjirä açylsa, sagat işläp durmaýar; ony ýene-de açmak üçin soňky wagtly wagt tapylýar.

## Lisans we kreditler

[MIT](../../../LICENSE) © ZTOLH

---

Galyberse - de, bu barada köpräk bilmek üçin [Gümraçlanan Çinçe okamak](../../../README.md)

