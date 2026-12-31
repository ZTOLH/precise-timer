[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Windowspaq huklla-ch'aqwa, portable, zero-dependencia millisegundo stopwatch. 11 KB exeqa iskay kutita k'itiykuspa ruwakun,.NET Framework 4.x nisqawantaq llamk'achin.

## Imaynatan

- Millisegundos (HH:MM:SS.mmm) qhaway, Stopwatch / QueryPerformanceCounter nisqawan atipachikun, sapa 8 ms kutipi musuqyachisqa
- Qallarin / P'akirin / Rikuchin mana tiempota chinkachispa
- Qhaway p'anqata, tukuy p'anqatapas, qhipa p'anqapis
- Ruraqpa llamk'apusqanpi churay; timer-data.json nisqaman qelqay ruwaykunamanta, lluqsimuymanta

## Imaynatataq qallariy

[Reliases] (https://github.com/ZTOLH/precise-timer/releases) nisqamanta `PreciseTimer.exe` sutiyuq katiguriyapi urayk'apuy, iskay kutimakuy.
Kaymanta ruwana Windows C# qillqaqpa llamk'achinamanta (mana SDK necesitakunchu):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Rurayta qhaway: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (prints `ALL_CHECKS_PASSED`).

## Imaynanchus

Windows 10 / 11 (32/64-bit).NET Framework 4.x (Windows 10 1803 qhipaqmanta).

## Qelqasqa

- Lap dataqa `timer-data.json` nisqapi exe nisqawan kuska waqaychasqa; ama ñawinchayllapaq folderkunawan puririychu, kay `C:\Program Files`.
- Chay horariokunaqa mana punkuykumanchu, ventana wisq'asqa kashaspa; chaymanta kicharispaqa, qhipaq kutitaña puchukay horata kutichin.

## Licenciakuna & Creditos

[MIT]{LICENSE} © ZTOLH

---

Juk kutipi willakuyta, ekranokunata hinaspa tukuy documentakunataqa [Qhichwa simita qhelqaspa ñawiriy](../../../README.md)

