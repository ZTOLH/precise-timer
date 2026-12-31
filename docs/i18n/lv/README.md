[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Vienfaila, pārnēsājams, nulles atkarības milisekundes stopwatch Windows. 11 KB exe darbojas ar divkāršu klikšķu un tikai nepieciešams integrēts.NET Framework 4.x.

## Īpaši

- Milisekundes displejs (HH:MM:SS.mmm) ar stopwatch / QueryPerformanceCounter, atjaunots ik pēc 8 ms
- Sākt / pārtraukt / atsākt bez uzkrāta laika zaudējumiem
- Apgriezienu ieraksts, kurā parādīts gan sadalījums laikā, gan kopējais laiks ar jaunāko apgriezienu
- Atkārtošana pauzē; automātiski saglabā timer-data.json uz darbībām un izejas

## Spiediet ātri

Noslēdziet `PreciseTimer.exe` no [Releases](https://github.com/ZTOLH/precise-timer/releases) un divreiz klikšķiniet uz to.
Izveido no avota, izmantojot Windows C# kompilatoru (nevajadzīga SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Veic uzvedības pārbaudes: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (izdodas `ALL_CHECKS_PASSED`).

## Prasības

Windows 10 / 11 (32/64-bits) ar. NET Framework 4.x (ieskaitot no Windows 10 1803).

## Piezīmes

- Lap dati tiek glabāti `timer-data.json` blakus exe; izvairīties no tikai lasāmāmām mapēm, piemēram, `C:\Program Files`.
- Gaisa pulkstenis netiek ieslēgts, kamēr logu slēdz; atverot to, atjaunots pēdējais pagājis laiks pārtraukuma stāvoklī.

## Licences & Kredīti

[MIT](../../../LICENSE) © ZTOLH

---

Vairāk informācijas, ekrāna attēlus un pilnu dokumentāciju [Vispārējais vienkāršots ķīniešu skaitlis](../../../README.md)

