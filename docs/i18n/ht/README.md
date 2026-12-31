[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Yon sèl-fichye, pòtab, zewo-depandans milisgond kronomèt pou Windows. 11 KB ègzekutabl la kouri sou doub-klike ak sèlman bezwen bati-an.NET Framework 4.x.

## Karakteristik

- Ekspozisyon milisgond (HH:MM:SS.mmm) ki mache ak Kronomètr / QueryPerformanceCounter, rafrechi chak 8 ms
- Kòmanse / Pòz / Rezime san pèdi tan akimile
- Anrejistreman Lap ki montre tou de tan divize ak tan total, dernye Wi sou tèt
- Reyajiste pandan y ap pran poz; oto-sove nan timer-data.json sou aksyon ak sòti

## Kòmanse rapid

Telechaje `PreciseTimer.exe` soti nan [Releases](https://github.com/ZTOLH/precise-timer/releases) epi double-klike sou li.
Konstwi soti nan sous lè l sèvi avèk bati-an Windows C# du (pa gen okenn SDK obligatwa):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Fè chèk konpòtman: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (enprime `ALL_CHECKS_PASSED`).

## Rechèch

Windows 10 / 11 (32/64-bit) ak.NET Framework 4.x (ki enkli depi Windows 10 1803).

## Nòt

- Done Lap yo estoke nan `timer-data.json` akote ègzekutabl la; evite dosye lekti sèlman tankou `C:\Program Files`.
- Revèy la pa kouri pandan fenèt la fèmen; relouvri retabli dènye tan ki pase a nan eta poz.

## Lisans & Kredi

[MIT](../../../LICENSE) © ZTOLH

---

Pou plis detay, ekran ak dokiman konplè, gade [README Chinwa Senplifye konplè](../../../README.md)

