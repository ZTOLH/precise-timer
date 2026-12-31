[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Presiese Timer

'n Enkel-lêer, draagbare, nul-afhanklikheid millisekonde stophorlosie vir Windows. Die 11 KB exe loop op dubbelkliek en benodig net die ingeboude.NET Framework 4.x.

## Kenmerke

- Millisekonde vertoning (HH:MM:SS.mmm) aangedryf deur Stopwatch / QueryPerformanceCounter, elke 8 ms opgedateer
- Begin / Pause / hervat sonder verlies van opgehoopte tyd
- Ronde-opname wat beide splitsingstyd en totale tyd toon, nuutste ronde boaan
- Herstel terwyl gepauseer; outomaties stoor om timer-data.json op aksies en afrit

## Vinnige begin

Laai `PreciseTimer.exe` af van [Releases](https://github.com/ZTOLH/precise-timer/releases) en dubbelkliek daarop.
Bou van bron met behulp van die ingeboude Windows C # samesteller (geen SDK vereis):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Begin gedragskontroles: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (druk `ALL_CHECKS_PASSED` uit).

## Vereistes

Windows 10 / 11 (32/64-bit) met.NET Framework 4.x (ingesluit sedert Windows 10 1803).

## Notas

- Lap data is gestoor in `timer-data.json` langs die exe; vermy lees-alleen dopgehou soos `C:\Program Files`.
- Die klok loop nie terwyl die venster gesluit is nie; heropening herstel die laaste verloopte tyd in stilstand.

## Lisensie en krediete

[MIT](../../../LICENSE) © ZTOLH

---

Vir meer besonderhede, skermkiekies en volledige dokumentasie, sien die [Volledige vereenvoudigde Chinese LEES](../../../README.md)

