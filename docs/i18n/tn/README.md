[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Nako e e Tlhomameng

E ne e le faele-e le nngwe, e e tsamaisiwang ka seatla, ya miliseconds e e sa ikaegang ka sepe.

## Dikarolo

- Milliseconds e bontsha (HH:MM:SS.mmm) e tsamaisiwa ke Stopwatch / QueryPerformanceCounter, e ntšhwafadiwa ka 8 ms
- Simolola / Emisa / Tswelela pele go sena tshenyegelo ya nako e e kgobokantsweng
- Go rekotiwa ga lekgamu go bontsha nako e e kgaoganeng le ya kakaretso, legato la bofelo kwa godimo
- Go busetsa fa o emisiwa; auto-saves to timer-data.json on actions and exit

## Simolola ka Bonako

Tsenya `PreciseTimer.exe` mo [Releases](https://github.com/ZTOLH/precise-timer/releases) mme o e tobetse gabedi.
Kwala go tswa mo motsweding o dirisa Windows C# compiler e e ageletsweng (ga go tlhokege SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Tsamaisa ditlhatlhobo tsa boitshwaro: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (prints `ALL_CHECKS_PASSED`).

## Ditlhokego

Windows 10 / 11 (32/64-bit) le.NET Framework 4.x (e tsentswe go tloga ka Windows 10 1803).

## Dintlha

- Tshedimosetso ya potologo e bolokilwe mo `timer-data.json` go bapa le exe; tila di-folders tsa go buisa fela jaaka `C:\Program Files`.
- Tshupanako ga e tsamaye fa fensetere e tswetswe; go bula gape go busetsa nako ya bofelo e e fetileng mo boemong jwa go emisa.

## Laesense & Dikadimo

[MIT]{LICENSE} © ZTOLH

---

Go bona dintlha tse di oketsegileng, ditshwantsho tsa sekirini le ditokomane tsotlhe, bona [KGAOLO YA BOITHUTLHOGANYO YA Se-China e e Tletseng](../../../README.md)

