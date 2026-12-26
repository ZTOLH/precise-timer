[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

'n Een-lêer, draagbare, nul afhanklikheid millisekondes stopwatch vir Windows. Die 11 KB exe loop op dubbel klik en benodig net die ingeboude.NET Framework 4.x.

## Kenmerke

- Millisekondes skerm (HH:MM:SS.mmm) aangedryf deur Stopwatch / QueryPerformanceCounter, opgedateer elke 8 ms
- Begin / Pause / Aanvang sonder verlies van tyd
- Ronde opname wat beide gesplete tyd en totale tyd, die nuutste ronde aan die bokant
- Herstel terwyl stilgehou; outomaties stoor om timer-data.json op aksies en uitset

## Vinnige begin

Laai `PreciseTimer.exe` af van [Releases](https://github.com/ZTOLH/precise-timer/releases) en dubbel klik dit.
Bou vanaf die bron met behulp van die ingeboude Windows C # compiler (geen SDK vereis):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Uitvoer gedragskontroles: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (druk `ALL_CHECKS_PASSED`).

## Vereistes

Windows 10 / 11 (32/64-bit) met.NET Framework 4.x (betrek sedert Windows 10 1803).

## Notas

- Lap data word in `timer-data.json` langs die exe gestoor; vermy lees-enkel vouers soos `C:\Program Files`.
- Die klok loop nie terwyl die venster gesluit is nie; wanneer dit weer oopgemaak word, herstel dit die laaste tyd wat in 'n stilstand verbygegaan het.

## Lisensie en krediete

[MIT](../../../LICENSE) © ZTOLH

---

Vir meer besonderhede, skermkiekies en volledige dokumentasie, sien die [Volledige vereenvoudigde Chinese LEES](../../../README.md)

