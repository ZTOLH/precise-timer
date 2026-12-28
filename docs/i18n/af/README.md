[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

'n Eénbestandige, draagbare, nul-afhanklike miliseconde-stopwatch vir Windows. Die 11 KB exe word uitgevoer deur dubbelklik en vereis slegs die ingeboude.NET Framework 4.x.

## Kenmerke

- Milisekonde weergawe (HH:MM:SS.mmm) met Stopwatch / QueryPerformanceCounter, hernewe elke 8 ms
- Begin / Paas / Herstel sonder verlies van geaccumuleerde tyd
- Lap-opslag wat beide deeltyd en totale tyd toon, met die nuutste lap op bovenkant
- Herstel terwyl gepaas; self-saaf aan timer-data.json op handeling en verlaat

## Vinnige begin

Laai `PreciseTimer.exe` van [Releases](https://github.com/ZTOLH/precise-timer/releases) en dubbelklik daarop.
Bou uit bronbestande met die ingeboude Windows C# kompilator (geen SDK vereist):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Voer gedragingskontrole uit: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (print `ALL_CHECKS_PASSED`).

## Vereistes

Windows 10 / 11 (32/64-bit) met.NET Framework 4.x (ingesluit sinds Windows 10 1803).

## Notas

- Lap-gegevens is opgeslag in `timer-data.json` die exe; verminder lees-alleen mappes soos `C:\Program Files`.
- Die klok loop nie wanneer die venster gesluit is nie; heropstarte herstel die vorige verloop tyd in paas posisie.

## Lisensie en krediete

[MIT](../../../LICENSE) © ZTOLH

---

Vir meer besonderhede, skermkiekies en volledige dokumentasie, sien die [Volledige vereenvoudigde Chinese LEES](../../../README.md)

