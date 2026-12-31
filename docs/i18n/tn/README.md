[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Nako e e Tlhomameng

Ke faele e le nngwe, e e kgonang go rwalwa, ya milisecond stopwatch ya Windows. 11 KB exe e tsamaya ka double-click mme e tlhoka fela.NET Framework 4.x e e agilweng mo teng.

## Dikarolo

- Millisecond e bontsha (HH:MM:SS.mmm) e tsamaisiwa ke Stopwatch / QueryPerformanceCounter, e ntšhwafadiwa ka 8 ms
- Simolola / Tlogela / Tswelela kwa ntle ga go latlhegelwa ke nako e e kgobokaneng
- Go rekotiwa ga go dikologa go bontsha nako e e kgaogantsweng le ya palogotlhe, go na le go rekotiwa ga lekgamu la bofelo kwa godimo
- Go busetsa fa go emisitswe; auto-saves to timer-data.json on actions and exit

## Simolola ka Bonako

Tsenya `PreciseTimer.exe` mo [Releases](https://github.com/ZTOLH/precise-timer/releases) mme o e tobetse gabedi.
Kwala go tswa mo motsweding o dirisa Windows C# compiler e e ageletsweng (ga go tlhokege SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Tsamaisa ditlhatlhobo tsa maitsholo: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (prints `ALL_CHECKS_PASSED`).

## Ditlhokego

Windows 10 / 11 (32/64-bit) e na le.NET Framework 4.x (e tsentswe go tloga ka Windows 10 1803).

## Dintlha

- Tshedimosetso ya potologo e bolokilwe mo `timer-data.json` go bapa le exe; tila difoldara tse di balwang fela jaaka `C:\Program Files`.
- Tshupanako ga e tsamaye fa fensetere e tswetswe; go bula gape go busetsa nako ya bofelo e e fetileng mo seemong sa go emisa.

## Laesense & Dikadimo

[MIT]{LICENSE} © ZTOLH

---

Go bona dintlha tse di oketsegileng, ditshwantsho tsa sekirini le ditokomane tsotlhe, bona [KGAOLO YA BOITHUTLHOGANYO YA Se-China e e Tletseng](../../../README.md)

