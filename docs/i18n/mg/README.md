[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Famantaranandro marina

Ny famantaranandro tokana, azo entina, tsy misy fiankinan-doha amin'ny milliseconds ho an'ny Windows. Ny 11 KB exe dia mandeha amin'ny tsindry indroa ary mila ny.NET Framework 4.x napetraka ihany.

## Endri-javatra

- Fampisehoana millisecond (HH: MM: SS.mmm) ampiasain'ny Stopwatch / QueryPerformanceCounter, havaozina isaky ny 8 ms
- Atombohy / atsaharo / avereno tsy misy fatiantoka amin'ny fotoana voangona
- Fandraisana an-tsoratra boribory mampiseho ny fotoana mizara sy ny fotoana manontolo, ny fihodinana farany eo ambony
- Reset raha mbola miato; mandeha ho azy-mamonjy ny timer-data.json amin'ny hetsika sy ny fivoahana

## Manomboka haingana

Ampidino ny `PreciseTimer.exe` ao amin'ny [Releases](https://github.com/ZTOLH/precise-timer/releases) ary tsindrio indroa izany.
Mamorona avy amin'ny loharano mampiasa ny Windows C# compiler (tsy ilaina SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Manaova fanamarinana fitondran-tena: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (manonta ny `ALL_CHECKS_PASSED`).

## Fepetra takiana

Windows 10 / 11 (32/64-bit) miaraka amin'ny.NET Framework 4.x (tafiditra hatramin'ny Windows 10 1803).

## Fanamarihana

- Voatahiry ao amin'ny `timer-data.json` eo akaikin'ny exe ny angon-drakitra momba ny lap; aza atao anaty lahatahiry famakiana fotsiny toy ny `C:\Program Files`.
- Tsy mandeha ny famantaranandro raha mbola mikatona ny varavarankely; ny fanokafana indray dia mamerina ny fotoana farany lany tamin'ny fiatoana.

## Fahazoan-dàlana sy trosa

[MIT](../../../LICENSE) © ZTOLH

---

Raha mila tsipiriany bebe kokoa, sary sy antontan-taratasy feno dia jereo ny [Famakiana feno amin'ny teny sinoa tsotra](../../../README.md)

