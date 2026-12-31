[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Windows nisqapaq huklla qillqa, portable, zero-dependencia millisegundo cronómetro. 11 KB exe ruwakun iskay kutita klikachispa,.NET Framework 4.x nisqawan llamk'anapaq.

## Imaynatan

- Millisegundos (HH:MM:SS.mmm) qhaway, Stopwatch / QueryPerformanceCounter nisqawan llamk'achisqa, 8 ms sapa kuti musuqyachisqa
- Qallariy / Pausa / Rikuchiy mana tiempota chinkachispa
- P'anqap qillqasqan, iskaynin tiempota, tukuy tiempota ima rikuchin.
- P'akisqa kachkaptin kutichiy; timer-data.json nisqaman qelqachin

## Imaynatataq qallariy

`PreciseTimer.exe` sutiyuq p'anqaman t'inkimuqkuna
Ruraqmanta wakichiy Windows C# qillqachaqwan (mana SDK necesitakunchu):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Chaypaqqa `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (prints `ALL_CHECKS_PASSED`).

## Imaynanchus

Windows 10 / 11 (32/64-bit).NET Framework 4.xwan (Windows 10 1803 qhipaqpi).

## Qelqasqa

- Lap dataqa, `timer-data.json` nisqapi, exe nisqawan kuska waqaychasqa; ama ñawinchayllapaq folderkunawan puririychu, `C:\Program Files` hina.
- Chay ventanataqa manaña kicharinchu, chaymanta kicharispaqa qhipa tiempota kutichin.

## Licenciakuna & Creditos

[MIT]{LICENSE} © ZTOLH

---

Juk kutipi willakuyta, ekranokunata hinaspa tukuy documentakunataqa [Qhichwa simita qhelqaspa ñawiriy](../../../README.md)

