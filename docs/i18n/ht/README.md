[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Yon sèl-dosye, pòtab, zewo-depandans milisgond stopwatch pou Windows. 11 KB exe a kouri sou doub klike sou epi sèlman bezwen bati-an.NET Framework 4.x.

## Karakteristik

- Ekran milisegond (HH: MM: SS.mmm) Powered by Stopwatch / QueryPerformanceCounter, rafrechi chak 8 ms
- Kòmanse / Pause / Reprann san pèdi tan akimile
- Anrejistreman lap ki montre tou de tan fann ak total tan, dènye lap sou tèt
- Reyajiste pandan y ap sispann; otomatikman sove nan timer-data.json sou aksyon ak sòti

## Kòmanse rapid

Téléchargez `PreciseTimer.exe` de [Releases] ((https://github.com/ZTOLH/precise-timer/releases) ak double-klike sou li.
Bati soti nan sous lè l sèvi avèk bati-an Windows C # konpilatè (pa gen okenn SDK obligatwa):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Kouri konpòtman chèk: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (prints `ALL_CHECKS_PASSED`).

## Rechèch

Windows 10 / 11 (32/64-bit) ak.NET Framework 4.x (enkli depi Windows 10 1803).

## Nòt

- Lap done yo estoke nan `timer-data.json` akote exe a; evite li-sèlman katab tankou `C:\Program Files`.
- revèy la pa kouri pandan ke fenèt la fèmen; reouvèti retabli dènye tan ki te pase nan eta poz.

## Lisans & Kredi

[MIT](../../../LICENSE) © ZTOLH

---

Pou plis detay, ekran ak dokiman konplè, gade [README Chinwa Senplifye konplè](../../../README.md)

