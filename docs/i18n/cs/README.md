[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Jednosouborové přenosné stopky s milisekundovým rozlišením bez závislostí pro Windows. Spustitelný soubor o velikosti 11 KB se otevře dvojklikem a vyžaduje pouze vestavěný .NET Framework 4.x.

## Hlavní funkce

- Zobrazení milisekund (HH:MM:SS.mmm) pomocí Stopwatch / QueryPerformanceCounter, obnovování každých 8 ms
- Start / Pozastavení / Pokračování bez ztráty nahromaděného času
- Zaznamenávání kol s dílčím i celkovým časem, nejnovější kolo nahoře
- Reset během pozastavení; automatické ukládání do timer-data.json při akcích a ukončení

## Rychlý start

Stáhněte `PreciseTimer.exe` z [Releases](https://github.com/ZTOLH/precise-timer/releases) a dvojklikněte na něj.
Sestavte ze zdrojů pomocí vestavěného C# kompilátoru Windows (SDK není třeba):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Spusťte ověření chování: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (vypíše `ALL_CHECKS_PASSED`).

## Systémové požadavky

Windows 10 / 11 (32/64bit) s .NET Framework 4.x (součástí od Windows 10 1803).

## Poznámky

- Údaje o kolech se ukládají do `timer-data.json` vedle exe; vyhněte se složkám jen pro čtení, např. `C:\Program Files`.
- Hodiny neběží, dokud je okno zavřené; po znovuotevření obnoví poslední uplynulý čas v pozastaveném stavu.

## Licence a poděkování

[MIT](../../../LICENSE) © ZTOLH

---

Podrobnosti, snímky obrazovky a technické poznámky najdete v [Úplná čínská dokumentace](../../../README.md)

