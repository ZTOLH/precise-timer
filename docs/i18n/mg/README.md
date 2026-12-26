[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Fotoana marina

Ny 11 KB exe dia mihazakazaka amin'ny tsindry roa ary mila ny.NET Framework 4.x ihany no tafiditra.

## Endri-javatra

- Fampisehoana millisecond (HH:MM:SS.mmm) ampiasain'ny Stopwatch / QueryPerformanceCounter, havaozina isaky ny 8 ms
- Manomboha / Miato / Mitohy tsy misy fatiantoka fotoana
- Fandraketana ny fihodinana mampiseho fotoana mizara sy ny fotoana feno, ny fihodinan'ny farany ambony
- Famerenana amin'ny laoniny rehefa miato; famonjena ho an'ny timer-data.json amin'ny hetsika sy ny fivoahana

## Manomboka haingana

Sintomy ny `PreciseTimer.exe` avy amin'ny [Releases](https://github.com/ZTOLH/precise-timer/releases) ary tsindrio indroa.
Manangana avy amin'ny loharano mampiasa ny namboarina Windows C # mpamoaka (tsy mila SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Ataovy ny fanaraha-maso ny fitondran-tena: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (manonta `ALL_CHECKS_PASSED`).

## Fepetra takiana

Windows 10 / 11 (32/64-bit) miaraka amin'ny.NET Framework 4.x (ao anatin'izany hatramin'ny Windows 10 1803).

## Fanamarihana

- Ny angon-drakitra lap dia voatahiry ao amin'ny `timer-data.json` eo akaikin'ny exe; aza avela ho rakitra vakiana fotsiny toy ny `C:\Program Files`.
- Tsy mandeha ny famantaranandro raha mihidy ny varavarankely; mamerina ny fotoana farany nifarana tamin'ny fiatoana ny fisokafana indray.

## Fahazoan-dàlana sy trosa

[MIT](../../../LICENSE) © ZTOLH

---

Raha mila tsipiriany bebe kokoa, sary sy antontan-taratasy feno dia jereo ny [Famakiana feno amin'ny teny sinoa tsotra](../../../README.md)

