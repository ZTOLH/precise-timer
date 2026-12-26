[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

A yek file, portable, ziro-dependence millisecond stopwatch ji bo Windows. The 11 KB exe bi double click dimeşe û tenê pêwîstî bi avakirina.NET Framework 4.x e.

## Taybetî

- Dîmenê millisecond (HH:MM:SS.mmm) bi hêza Stopwatch / QueryPerformanceCounter, her 8 ms nûkirin
- Destpêk / Pause / Resume bêyî ku ji dema komkirinê winda
- Di dîmenê de her du demên parvekirin û dema giştî, di top de girav herî nû
- Reset dema rawestandinê; Auto-saves to timer-data.json li ser çalakiyên û derketina

## Destpêkirina Zû

`PreciseTimer.exe` ji [Releases](https://github.com/ZTOLH/precise-timer/releases) download û du qatî li wê.
Ji çavkaniyê bi bikaranîna têkildarî Windows C # compiler ava bike (ne pêwîst SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Çavdêriya tevgerê: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (bi çapkirinê `ALL_CHECKS_PASSED`).

## Pêdiviyên

Windows 10 / 11 (32/64-bit) bi.NET Framework 4.x (ji Windows 10 1803 ve tê de).

## Notên

- Detan lap di `timer-data.json` li nêzîkî exe de têne şandin; ji peldanka tenê-xwendinê yên wek `C:\Program Files` dûr bikevin.
- Saet di dema ku pencereyê girtî ye de neqede; vekirina nû vegerîne demê dawî ya derbasbûyî di rewşa rawestandinê de.

## License & Credits

[MIT](../../../LICENSE) © ZTOLH

---

Ji bo hûrgilîyên bêhtir, screenshots û belgeyên temam, li ser [README Çînî ya Bi Serûbî](../../../README.md)

