[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Ekiseera eky'Enjawulo

Ekirungo kya fayiro emu, ekitatambuzibwa, eky'obutalina kyekuusa ku mmisaali ey'omuddiring'anwa mu Windows. Ekiwandiiko kya 11 KB kitambula nga kikwekeddwa emirundi ebiri era kyetaaga.NET Framework 4.x yokka.

## Ebintu

- Ekiragibwa mu mmisaaso (HH:MM:SS.mmm) ekikozesebwa ne Stopwatch / QueryPerformanceCounter, ekijjuddwa buli 8 ms
- Tandika / Sigalawo / Ddamu nga tolina budde bw'ofiiriddwa
- Okuwandiika ekitundu nga kulaga ebbanga ery'enjawulo n'ebiseera byonna, ekitundu ekiweddeyo waggulu
- Okuzzaawo nga wayimiriziddwa; okutaasa butereevu ku timer-data.json ku bikolwa n'okuvaayo

## Okutandika Amangu

Download `PreciseTimer.exe` okuva ku [Releases](https://github.com/ZTOLH/precise-timer/releases) era okikubeko emirundi ebiri.
Okuzimba okuva ku nsibuko ng'okozesa Windows C# compiler eyazimbibwawo (tewetaaga SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Genda mu maaso n'okugezesa empisa: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (kufulumya `ALL_CHECKS_PASSED`).

## Ebisaanyizo

Windows 10 / 11 (32/64-bit) ne.NET Framework 4.x (eyateekebwawo okuva ku Windows 10 1803).

## Ebimu ku byo

- Ebikwata ku nkulungo z'omupiira ziteekebwa mu `timer-data.json` okumpi ne exe; weewale ebifo eby'okusoma byokka nga `C:\Program Files`.
- Essaawa tezitambula ng'oluggya luggalwa; okuggulawo kuzzaawo obudde obwamala mu mbeera ey'okuyimirira.

## License & Credits

[MIT]{LICENSE} © ZTOLH

---

Okumanya ebisingawo, ebifaananyi by'ekizikiza n'ebitabo byonna, laba [ENKULU EY'OBUCHINJA Obwanguyiddwa](../../../README.md)

