[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer — Kipima Muda cha Milisekunde Sahihi

Kipima muda cha milisekunde cha faili moja, kinachobebeka, bila utegemezi kwa Windows. Faili ya exe ya KB 11 hufanya kazi kwa kubofya mara mbili na inahitaji tu .NET Framework 4.x iliyojengwa kwenye mfumo.

## Vipengele Vikuu

- Onyesho la milisekunde (HH:MM:SS.mmm) linalotumia Stopwatch / QueryPerformanceCounter, husasishwa kila 8 ms
- Anza / Sitisha / Endelea bila kupoteza muda uliokusanywa
- Kurekodi mizunguku huonyesha muda wa sehemu na jumla kwa wakati mmoja, mzunguko mpya zaidi juu
- Weka upya ukiwa umesimamishwa; huhifadhi kiotomatiki kwenye timer-data.json wakati wa vitendo na kufunga

## Kuanza Haraka

Pakua `PreciseTimer.exe` kutoka [Releases](https://github.com/ZTOLH/precise-timer/releases) na ubofye mara mbili.
Jenga kutoka chanzo kwa kikusanya C# kilichojengwa kwenye Windows (hakuna SDK inahitajika):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Jaribu tabia: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (huchapisha `ALL_CHECKS_PASSED`).

## Mahitaji ya Mfumo

Windows 10 / 11 (biti 32/64) yenye .NET Framework 4.x (imejumuishwa toka Windows 10 1803).

## Maelezo

- Data ya mizunguku huhifadhiwa kwenye `timer-data.json` karibu na exe; epuka folda za kusoma tu kama `C:\Program Files`.
- Saa haizimi wakati dirisha limefungwa; ukifungua tena hurudisha muda wa mwisho katika hali ya kusimamishwa.

---

Kwa maelezo yote, picha za skrini na maelezo ya kiufundi, angalia [Nyaraka kamili kwa Kichina](../../../README.md)

