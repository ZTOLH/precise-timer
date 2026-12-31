[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Nguva Yakarurama

A-faira rimwe, inotakurika, zero-kuvimba millisecond stopwatch nokuda Windows. The 11 KB exe anomhanya pamusoro kaviri-tinya uye chete inoda pakuvara.NET Framework 4.x.

## Zvinhu

- Millisecond kuratidza (HH: MM: SS.mmm) powered by Stopwatch / QueryPerformanceCounter, refreshed ose 8 ms
- Kutanga / Kumisa / Kuenderera pasina kurasikirwa nenguva yakaunganidzwa
- Kurekodha kweraundi kunoratidza nguva yakakamurwa uye nguva yakazara, raundi richangobva kuitwa riri pamusoro
- Reset apo paused; auto-anoponesa kuti timer-data.json pamusoro zviito uye mugumo

## Kutanga Nokukurumidza

Dhawunirodha `PreciseTimer.exe` kubva [Releases](https://github.com/ZTOLH/precise-timer/releases) uye tinya kaviri.
Gadzira kubva kunobva uchishandisa yakavakirwa-muWindows C # compiler (hapana SDK inodiwa):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Mhanya maitiro ekuongorora: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (inodhinda `ALL_CHECKS_PASSED`).

## Zvinodikanwa

Windows 10 / 11 (32/64-bit) ine.NET Framework 4.x (inosanganisirwa kubva paWindows 10 1803).

## Mashoko

- Lap data inochengetwa mu`timer-data.json` pedyo ne exe; dzivisa ma read-only folders akadai se `C:\Program Files`.
- Nguva haimire kana hwindo rakavharwa; kuvhurazve kunodzorera nguva yapfuura yakamiswa.

## Zviremera & Credits

[MIT]{LICENSE} © ZTOLH

---

Kuti uwane mamwe mashoko, screenshots uye zvinyorwa zvizere, ona [Full Simplified Chinese README](../../../README.md)

