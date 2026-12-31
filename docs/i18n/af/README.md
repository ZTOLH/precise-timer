[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

'n Enkel-lêer, draagbare, nul-afhanklikheid millisekonde stophorlosie vir Windows. Die 11 KB exe werk met dubbelklik en benodig slegs die ingeboude.NET Framework 4.x.

## Kenmerke

- Millisekonde-skerm (UU:MM:SS.mmm) aangedryf deur Stophorlosie / QueryPerformanceCounter, verfris elke 8 ms
- Begin / Pouse / Hervat sonder verlies van opgehoopte tyd
- Rondte-opname wat beide tussentyd en totale tyd toon, nuutste rondte bo-op
- Stel terug terwyl dit onderbreek is; outo-stoor na timer-data.json op aksies en uitgang

## Vinnige begin

Laai `PreciseTimer.exe` af vanaf [Releases](https://github.com/ZTOLH/precise-timer/releases) en dubbelklik daarop.
Bou vanaf bron met behulp van die ingeboude Windows C#-samesteller (geen SDK benodig nie):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Voer gedragskontrole uit: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (druk `ALL_CHECKS_PASSED` af).

## Vereistes

Windows 10/11 (32/64-bis) met.NET Framework 4.x (ingesluit sedert Windows 10 1803).

## Notas

- Rondtedata word in `timer-data.json` langs die exe gestoor; vermy leesalleen-vouers soos `C:\Program Files`.
- Die horlosie loop nie terwyl die venster toe is nie; heropening herstel die laaste verloop van tyd in onderbreekte toestand.

## Lisensie en krediete

[MIT](../../../LICENSE) © ZTOLH

---

Vir meer besonderhede, skermkiekies en volledige dokumentasie, sien die [Volledige vereenvoudigde Chinese LEES](../../../README.md)

