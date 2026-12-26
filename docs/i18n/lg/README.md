[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Ekiseera eky'Okutegeera

Ekiseera eky'okumalira ekikonde kya Windows ekya fayiro emu, ekirimu ebintu ebituuka ku ssanyu lya milliseconds. 11 KB exe etambulira ku kkaanso ka bbiri era yeetaaga.NET Framework 4.x yokka.

## Ebintu

- Mulisaani wa millisecond (HH:MM:SS.mmm) oguyitibwa Stopwatch / QueryPerformanceCounter, ogusuulibwa buli 8 ms
- Tandika / Pause / Ssaawo nga tewali biseera bimala
- Enkola ey'okuwandiika ekiraga ekiseera ekigabanyizibwamu n'ekiseera kyonna, empola empya ku ntikko
- Okuddaabiriza nga wayimiridde; automatically saves to timer-data.json on actions and exit

## Okutandika Amangu

Download `PreciseTimer.exe` okuva [Releases](https://github.com/ZTOLH/precise-timer/releases) era kkiriza emirundi ebiri.
Okuzimba okuva ku nsibuko ng'okozesa omuteeka w'okuwandiika ogwa Windows C# (tewali SDK eyetaagisa):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Yanguza okukebera empisa: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (ebigiriziganya `ALL_CHECKS_PASSED`).

## Ebisaanyizo

Windows 10 / 11 (32/64-bit) ne.NET Framework 4.x (eyingiddwa okuva ku Windows 10 1803).

## Ebimu ku byo

- Lap data etegekebwa mu `timer-data.json` okumpi n'e-exe; weewale folda ezisoma byokka nga `C:\Program Files`.
- Essaawa teyeebaka ng'akatundu kali kumpi; okuggulawo kuddamu okukakasa nti ekiseera kye yamala nga yeeyimirizza.

## License & Credits

[MIT](../../../LICENSE) © ZTOLH

---

Okumanya ebisingawo, ebifaananyi by'ekizikiza n'ebitabo byonna, laba [ENKULU EY'OBUCHINJA Obwanguyiddwa](../../../README.md)

