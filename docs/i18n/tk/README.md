[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Windows üçin bir faýlly, göçme, nola bagly millisekunt sekundomer. 11 KB exe iki gezek basmak bilen işleýär we diňe gurlan.NET Framework 4.x.

## Öňki aýratynlyklar

- Stopwatch / QueryPerformanceCounter bilen işleýän millisekunt displeýi (HH: MM: SS.mmm) her 8 ms-de täzelenýär.
- Toplanan wagtyňyzy ýitirmän başlaň / duruzyň / dowam etdiriň
- Bölünen wagty we jemi wagty görkezýän aýlaw ýazgysy, ýokarsynda iň täze aýlaw
- Arakesmede täzeden düzmek; hereketler we çykyşlar boýunça timer-data.json-a awtomatiki tygşytlaýar

## Tizden başlamak

`PreciseTimer.exe`-i [Releases] -den (https://github.com/ZTOLH/precise-timer/releases) göçürip alyň we iki gezek basyň.
Gurlan Windows C # düzüjisini ulanyp çeşmeden guruň (SDK talap edilmeýär):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Özüňi alyp barşyňy barla: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (`ALL_CHECKS_PASSED` çap edýär).

## Çykgytlar

Windows 10/11 (32/64-bit).NET Framework 4.x bilen (Windows 10 1803-den bäri).

## Ýapyklamalar

- Aýlaw maglumatlary `timer-data.json`-de exe-iň gapdalynda saklanýar; diňe `C:\Program Files` ýaly okalýan bukjalardan gaça duruň.
- Penjire ýapylanda sagat işlemeýär; gaýtadan açylmak, duruzylan iň soňky wagty dikeldýär.

## Lisans we kreditler

[MIT] (LICENSE) © ZTOLH

---

Galyberse - de, bu barada köpräk bilmek üçin [Gümraçlanan Çinçe okamak](../../../README.md)

