[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Viena faila, pārnēsājams, nulles atkarības milisekundes hronometrs operētājsistēmai Windows. 11 KB exe darbojas, veicot dubultklikšķi, un tai ir nepieciešams tikai iebūvētais.NET Framework 4.x.

## Īpaši

- Milisekundes displejs (HH:MM:SS.mmm), ko darbina hronometrs/QueryPerformanceCounter, tiek atsvaidzināts ik pēc 8 ms
- Sākt / Pauze / Atsākt, nezaudējot uzkrāto laiku
- Apļa ieraksts, kurā redzams gan sadalītais laiks, gan kopējais laiks, jaunākais aplis augšpusē
- Atiestatīt, kamēr apturēta; automātiski saglabājas failā timer-data.json, veicot darbības un izejot

## Spiediet ātri

Lejupielādējiet `PreciseTimer.exe` no [Releases] (https://github.com/ZTOLH/precise-timer/releases) un veiciet dubultklikšķi uz tā.
Veidojiet no avota, izmantojot iebūvēto Windows C# kompilatoru (nav nepieciešams SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Palaidiet uzvedības pārbaudes: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (drukā `ALL_CHECKS_PASSED`).

## Prasības

Windows 10/11 (32/64 bitu) ar.NET Framework 4.x (iekļauts kopš Windows 10 1803).

## Piezīmes

- Apļa dati tiek saglabāti `timer-data.json` blakus exe; izvairieties no tikai lasāmām mapēm, piemēram, `C:\Program Files`.
- Pulkstenis nedarbojas, kamēr logs ir aizvērts; atkārtoti atverot, tiek atjaunots pēdējais pagājušais laiks apturētā stāvoklī.

## Licences & Kredīti

[MIT](../../../LICENSE) © ZTOLH

---

Vairāk informācijas, ekrāna attēlus un pilnu dokumentāciju [Vispārējais vienkāršots ķīniešu skaitlis](../../../README.md)

