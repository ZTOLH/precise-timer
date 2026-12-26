[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Nako e e Tshwanetseng

O ka kgona go dirisa o dirisa di-milliconds tse di nang le faele e le nngwe fela, tse di tsamaisiwang ka lobelo lo lo sa lekanyeng sepe mo Windows.

## Dikarolo

- Display ya millisecond (HH:MM:SS.mmm) e e tsamaisiwang ke Stopwatch / QueryPerformanceCounter, e ntšhafadiwa gangwe le gape ka 8 ms
- Simolola / Emisa / Tswelela pele o sa senye nako
- Go rekotiwa ga loeto go bontsha nako e e kgaoganeng le ya kakaretso, loeto lwa bosheng thata kwa godimo
- Go busetsa dilo kwa morago fa di khutlile; e boloka ka boene go ya go timer-data.json mo ditirong le mo go tsweng

## Simolola ka Bonako

Itseele `PreciseTimer.exe` go tswa mo [Releases](https://github.com/ZTOLH/precise-timer/releases) mme o tobetse gabedi.
Dira go tswa mo motsweding o dirisa mokamedi wa Windows C# (ga go tlhokege SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Dirisa ditlhatlhobo tsa boitshwaro: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (prints `ALL_CHECKS_PASSED`).

## Ditlhokego

Windows 10 / 11 (32/64-bit) e na le.NET Framework 4.x (e akareditswe go tloga ka Windows 10 1803).

## Dintlha

- Dintlha tsa lap di bolokwa mo `timer-data.json` gaufi le exe; tila difoldara tse di ka balwang fela jaaka `C:\Program Files`.
- Oache ga e tsamaye fa fensetere e tswetswe; go bula gape go dira gore nako ya bofelo e khutle.

## Laesense & Dikadimo

[MIT](../../../LICENSE) © ZTOLH

---

Go bona dintlha tse di oketsegileng, ditshwantsho tsa sekirini le ditokomane tsotlhe, bona [KGAOLO YA BOITHUTLHOGANYO YA Se-China e e Tletseng](../../../README.md)

