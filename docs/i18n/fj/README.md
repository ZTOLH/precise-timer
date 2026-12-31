[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# iTuvatuva ni Gauna

E dua na faile, veilakoyaki, sega ni-dependence millisecond stopwatch me baleta na katubaleka. Na 11 KB exe e cici ena ikarua ni kiliki ka gadreva ga na built-in.NET Framework 4.x.

## iTuvatuva

- Na mata ni Millisecond (HH: MM: SS.mmm) ena kaukauwa mai na Stopwatch / QueryPerformanceCounter, vakavoui ena 8 ms
- Tekivu / tu vakadua / tomani tale ena sega ni yali na gauna
- Na katokatoni ni ilakolako e vakaraitaka na gauna e wasei kina kei na gauna taucoko, na ilakolako vou duadua ena dela
- Vakalesui mai ni sa tu vakadua; auto-save ena timer-data.json ena cakacaka kei na curu

## Tekivu totolo

Lavetaka na `PreciseTimer.exe` mai na [Releases] ((https://github.com/ZTOLH/precise-timer/releases) ka tabaka vakarua.
Tara cake mai na ivurevure ni vakayagataki na tara-e-Windows C# compiler (sega ni gadrevi SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Cakava na vakatovotovo ni itovo: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (printing `ALL_CHECKS_PASSED`).

## Na ka e gadrevi

Windows 10 / 11 (32/64-bit) kei na.NET Framework 4.x (sa okati ena gauna ni Windows 10 1803).

## iVakamacala

- Na itukutuku ni lap e maroroi ena `timer-data.json` volekata na exe; levea na wili-vakawalega na folders me vaka na `C:\Program Files`.
- Ena sega ni cakacaka na kaloko ena gauna e sogo kina na katubaleka; na kena dolavi tale ena vakalesuya mai na iotioti ni gauna sa oti ena ituvaki ni tu vakadua.

## Laivani & iTaukei

[MIT]{LICENSE} © ZTOLH

---

Me ikuri ni ivakamacala, iyaloyalo kei na ivolatukutuku taucoko, raica na [WASE VAKARUA NI VOSA VAKAIVOLATABU](../../../README.md)

