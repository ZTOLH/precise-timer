[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Nguva Yakanyatsojeka

A-faira, inotakurika, zero-kuvimbika millisecond stopwatch yeWindows. The 11 KB exe inomhanya nekudzvanya kaviri uye inongoda yakavakirwa mu.NET Framework 4.x.

## Zvinhu

- Millisecond kuratidza (HH:MM:SS.mmm) simba Stopwatch / QueryPerformanceCounter, kufutsidzirwa ose 8 ms
- Tanga / Mira / Ramba uchidzokorora pasina kurasikirwa nenguva yakaunganidzwa
- Rwendo rwekufungidzira runoratidza nguva yakakamurwa uye nguva yakazara, rwendo rutsva pamusoro
- Reset paakasiya; auto-saves to timer-data.json on actions and exit

## Kutanga Nokukurumidza

Dhawunirodha `PreciseTimer.exe` kubva [Releases](https://github.com/ZTOLH/precise-timer/releases) uye tinya kaviri pairi.
Vaka kubva kunobva uchishandisa yakavakirwa-mukati Windows C # compiler (hapana SDK inodiwa):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Ita kuti maitiro ekuita zvinhu ave akajeka: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (prints `ALL_CHECKS_PASSED`).

## Zvinodikanwa

Windows 10 / 11 (32/64-bit) ine.NET Framework 4.x (yakabatanidzwa kubva kuWindows 10 1803).

## Mashoko

- Lap data inochengetwa mu`timer-data.json` pedyo exe; dzivisa maforodha ekuverenga chete akadai se`C:\Program Files`.
- Awa haimhanye apo hwindo rakavharwa; kuvhurazve kunodzorera nguva yakapfuura yapera iri mumamiriro ezvinhu akamiswa.

## Zviremera & Credits

[MIT](../../../LICENSE) © ZTOLH

---

Kuti uwane mamwe mashoko, screenshots uye zvinyorwa zvizere, ona [Full Simplified Chinese README](../../../README.md)

