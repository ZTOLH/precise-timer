[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Vienkārtas failā, portāls, nolēmuma milisekundas stopwatch Windows. 11 KB exe darbojas ar divreizēju klikšanu un tikai nepieciešams īpatsvars.NET Framework 4.x.

## Īpaši

- Millisekundas ekrāns (HH:MM:SS.mmm) ar Stopwatch / QueryPerformanceCounter palīdzību, atjaunināts katru 8 ms
- Sākums / Pauza / Atkārtošana bez uzkrāto laika zaudējumiem
- Rapa ieraksts, kurā parādīts gan sadalījums un kopējais laiks, jaunākais ropas virsotnē
- Atkārtošana pauzā; automātiski saglabā timer-data.json uz darījumiem un izlidošanas

## Spiediet ātri

Izņem `PreciseTimer.exe` no [Releases](https://github.com/ZTOLH/precise-timer/releases) un dvēseli klikšķiniet.
Izveido no avots ar īstermiņa Windows C# kompileru (neizmantotas SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Izvadīt uzvedību pārbaudes: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (izdrukā `ALL_CHECKS_PASSED`).

## Prasības

Windows 10 / 11 (32/64 bit) ar.NET Framework 4.x (apvienota kopš Windows 10 1803).

## Piezīmes

- Lap datus glabā `timer-data.json` blakus exe; izvairīties no tikai lasāmajiem failām, piemēram, `C:\Program Files`.
- Tas ir, ja jūs esat uzrakstījis šo rakstu.

## Licences & Kredīti

[MIT](../../../LICENSE) © ZTOLH

---

Vairāk informācijas, ekrāna attēlus un pilnu dokumentāciju [Vispārējais vienkāršots ķīniešu skaitlis](../../../README.md)

