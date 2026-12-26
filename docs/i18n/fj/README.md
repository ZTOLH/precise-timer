[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Gauna Dina

E dua na file, portable, zero-dependence millisecond stopwatch me baleta na Windows. Na 11 KB exe e cicivaki ena double-click ka gadreva ga na tudei ni.NET Framework 4.x.

## iTuvatuva

- Na iyaloyalo ni millisecond (HH:MM:SS.mmm) e vakayagataki ena Stopwatch / QueryPerformanceCounter, e vakavoui tiko ga ena 8 ms
- Tekivu / Vakadua / Tekivu ena sega ni yali na gauna
- Na i volatukutuku ni veimacawa e vakaraitaka na gauna era wasea kina kei na gauna taucoko, na veimacawa vou duadua ena ulu
- Vakalesui ni sa tu vakadua; maroroi vakaveitalia ena timer-data.json ena cakacaka kei na biubiu

## Tekivu totolo

Me download na `PreciseTimer.exe` mai [Releases](https://github.com/ZTOLH/precise-timer/releases) qai kiliki e rua.
Tara mai na ivurevure ena kena vakayagataki na kompilai ni C# ni Windows (sega ni gadrevi e dua na SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Vakaraitaka na ivakarau ni bula: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (Tikina e tabaki kina na `ALL_CHECKS_PASSED`).

## Na ka e gadrevi

Windows 10 / 11 (32/64-bit) kei na.NET Framework 4.x (ka okati mai na Windows 10 1803).

## iVakamacala

- Na itukutuku ni lap e maroroi ena `timer-data.json` ena yasa ni exe; kua ni wilika ga na folders me vaka na `C:\Program Files`.
- E sega ni cici na wati ena gauna e sogo kina na katubaleka; ni dolava tale, sa vakalesui mai na kena gauna e dau tu vakadua.

## Laivani & iTaukei

[MIT](../../../LICENSE) © ZTOLH

---

Me ikuri ni ivakamacala, iyaloyalo kei na ivolatukutuku taucoko, raica na [WASE VAKARUA NI VOSA VAKAIVOLATABU](../../../README.md)

