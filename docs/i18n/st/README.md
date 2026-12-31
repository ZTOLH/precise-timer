[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Nako e nepahetseng

E le 'ngoe-faele, nkehang habobebe, zero-ho itšetleha milliseconds stopwatch bakeng sa Windows. The 11 KB exe matha ka habeli tobetsa' me feela hloka a haha-ka.NET Framework 4.x.

## Likarolo

- Millisecond bontshiweng (HH: MM: SS.mmm) tsamaisoa ke Stopwatch / QueryPerformanceCounter, khatholloa mong le e mong 8 ms
- Qala / Ema hanyane / Tsoela pele ntle le ho lahleheloa ke nako e bokelletsoeng
- Ho rekota ha potoloho ho bonts'a nako ea karohano le nako eohle, potoloho e ncha ka holimo
- Reset ha e ntse e emisitswe; auto-saves to timer-data.json ka liketso le ho tsoa

## Qala ka Potlako

Kopitsa `PreciseTimer.exe` ho [Releases] ((https://github.com/ZTOLH/precise-timer/releases) ebe u e penya habeli.
Haha ho tloha mohloling sebelisa a haha-ka Windows C # mokelli (ha ho SDK hlokahala):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Etsa liteko tsa boitšoaro: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (prints `ALL_CHECKS_PASSED`).

## Litlhoko

Windows 10 / 11 (32/64-bit) e nang le.NET Framework 4.x (e kenyelelitsoe ho tloha Windows 10 1803).

## Litokomane

- Lintlha tsa potoloho li bolokiloe ho `timer-data.json` haufi le exe; qoba lifoldara tse baloang feela joalo ka `C:\Program Files`.
- Oache ha e sebetse ha fensetere e koetsoe; ho bula hape ho khutlisetsa nako ea ho qetela e fetile boemong ba ho emisa.

## Laesense & Likoloto

[MIT]{LICENSE} © ZTOLH

---

Bakeng sa lintlha tse eketsehileng, litšoantšo tsa skrini le litokomane tse feletseng, sheba [README e Feletseng ea Sechaena se Bonolo](../../../README.md)

