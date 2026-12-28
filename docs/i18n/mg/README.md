[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Fihenjanana ny fahatongavana, fahalalam-baovana, ary mampiditra ny vondrona maha-ny maha-malalaka amin’ny Windows. Nampiditra ny exe 11 KB amin’ny fahalalam-baovana ary mampiditra ny.NET Framework 4.x amin’ny fahalalam-baovana.

## Endri-javatra

- Fihenjanana ny maha-malalaka (HH:MM:SS.mmm) izay nandritra ny Stopwatch / QueryPerformanceCounter, nampiditra ny 8 ms
- Famaranana / Famaranana / Famaranana amin’ny vondrona maha-ny fahatongavana
- Famaranana ny fahatongavana izay nandritra ny vondrona maha-ny fahatongavana ary ny fahatongavana mampiditra, ny fahatongavana mampiditra amin’ny hafa.
- Famaranana amin’ny vondrona; nampiditra ny fahatongavana amin’ny timer-data.json amin’ny fahalalam-baovana ary ny fahalalam-baovana.

## Manomboka haingana

Tsy mampiditra `PreciseTimer.exe` mba hanambara [Releases](https://github.com/ZTOLH/precise-timer/releases) ary nampiditra ny fahalalam-baovana.
Famaranana ny vondrona amin’ny fahalalam-baovana C# amin’ny Windows (tsy mampiditra ny SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Nampiditra ny fahalalam-baovana: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (nampiditra `ALL_CHECKS_PASSED`).

## Fepetra takiana

Windows 10 / 11 (32/64-bit) ary.NET Framework 4.x (mampiditra amin’ny Windows 10 1803).

## Fanamarihana

- Ny fahatongavana mampiditra amin’ny `timer-data.json` amin’ny fahalalam-baovana; nandritra ny fahalalam-baovana mampiditra, ny `C:\Program Files`.
- Ny fahatongavana dia tsy mampiditra amin’ny fahalalam-baovana; ny fahalalam-baovana mampiditra nandritra ny fahatongavana maha-ny vondrona amin’ny vondrona.

## Fahazoan-dàlana sy trosa

[MIT](../../../LICENSE) © ZTOLH

---

Raha mila tsipiriany bebe kokoa, sary sy antontan-taratasy feno dia jereo ny [Famakiana feno amin'ny teny sinoa tsotra](../../../README.md)

