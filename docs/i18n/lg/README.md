[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Ekiseera Ekituufu

Ekirungo kya fayiro emu, ekitatambuzibwa, eky'obutasalawo ku miliseconds mu Windows. 11 KB exe ekola ku double-click era yeetaaga.NET Framework 4.x yokka.

## Ebintu

- Okwolesebwa mu mmisaaso (HH:MM:SS.mmm) nga kukozesebwa ne Stopwatch / QueryPerformanceCounter, okuzzibwamu buli 8 ms
- Okutandika / Okuyimiriza / Okweyongerayo awatali kufiirwa biseera
- Okuwandiisa ekitundu nga kulaga ebbanga ly'ekitundu n'ebiseera byonna, ekitundu ekiweddeyo waggulu
- Okuzzaawo ng'oli mu pause; automatic-saves to timer-data.json on actions and exit

## Okutandika Amangu

Download `PreciseTimer.exe` okuva ku [Releases](https://github.com/ZTOLH/precise-timer/releases) era okikubeko emirundi ebiri.
Zimba okuva ku nsibuko ng'okozesa Windows C# compiler eyazimbibwawo (tewetaaga SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Genda mu maaso n'okugezesa empisa: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (kufulumya `ALL_CHECKS_PASSED`).

## Ebisaanyizo

Windows 10 / 11 (32/64-bit) ne.NET Framework 4.x (eyateekebwawo okuva ku Windows 10 1803).

## Ebimu ku byo

- Ebyapa by'omutendera biterekebwa mu `timer-data.json` okumpi ne exe; weewale fayiro ezisoma zokka nga `C:\Program Files`.
- Ekiseera tekigenda mu maaso ng'oluggya luggaddwa; okuggulawo kuzzaawo obudde obusembayo obuyiseewo mu mbeera ey'okuyimirira.

## License & Credits

[MIT] ((LICENSE) © ZTOLH

---

Okumanya ebisingawo, ebifaananyi by'ekizikiza n'ebitabo byonna, laba [ENKULU EY'OBUCHINJA Obwanguyiddwa](../../../README.md)

