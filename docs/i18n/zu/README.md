[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Isikhathi Esinembile

I-multi-click ye-11 KB exe isebenza ngokuchofoza kabili futhi idinga kuphela i-.NET Framework 4.x eyakhelwe ngaphakathi.

## Izici

- Isikrini semizuzwana eminingana (HH:MM:SS.mmm) esisebenza nge-Stopwatch / QueryPerformanceCounter, esivuselelwa njalo ngama-8 ms
- Qala / Misa / Qalisa ngaphandle kokulahlekelwa isikhathi esiqongelelwe
- Ukuqoshwa komjikelezo okubonisa isikhathi esihlukanisiwe nesikhathi esiphelele, umjikelezo omusha kakhulu phezulu
- Setha kabusha ngenkathi imisiwe; ugcine ngokuzenzakalela ku-timer-data.json ezenzweni nasekuphume

## Qala Ngokushesha

Landa i-`PreciseTimer.exe` ku- [Releases](https://github.com/ZTOLH/precise-timer/releases) bese uchofoza kabili.
Yakha kusuka emthonjeni usebenzisa i-Windows C # compiler eyakhelwe ngaphakathi (akukho SDK edingekayo):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Qalisa ukuhlolwa kokuziphatha: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (phrinta i-`ALL_CHECKS_PASSED`).

## Izidingo

I-Windows 10 / 11 (32/64-bit) ene-.NET Framework 4.x (ehlanganisiwe kusukela ku-Windows 10 1803).

## Amanothi

- Idatha ye-lap igcinwa ku-`timer-data.json` eduze kwe-exe; gwema amafolda afundwa kuphela njenge-`C:\Program Files`.
- Iwashi aliqhubeki uma iwindi livaliwe; ukuvula kabusha kubuyisela isikhathi esedlule esimweni sokuphumula.

## Amalayisense Nezikweletu

[MIT](../../../LICENSE) © ZTOLH

---

Ukuze uthole imininingwane eyengeziwe, izithombe zesikrini kanye nedokhumenti ephelele, bheka [INDLELA EYENZEKAYO Yokufunda IsiShayina Esenziwe Lula](../../../README.md)

