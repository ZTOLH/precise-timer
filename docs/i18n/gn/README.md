[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer-pe g̃uarã

Peteĩ aranduka'i, peteĩ cronómetro de milisegundo Windows-pe g̃uarã.

## Mba'eporã

- Millisegundo-pe ohechauka (HH:MM:SS.mmm) omokyre'ÿva Stopwatch / QueryPerformanceCounter, ombopyahu 8 ms-pe
- Oñepyrũ / Ojejoko / Oñepyrû jey aravo'ỹre
- Jehaipyre ohechauka aravo ha aravo pukukue, ipyahuvéva yvate gotyo
- Emohendajey oñemoĩ aja pausa-pe; auto-salva a timer-data.json umi acción ha salida jave

## Oñepyrũ pya'e

Emboguejy `PreciseTimer.exe` [Releases](https://github.com/ZTOLH/precise-timer/releases) ha eikutu mokõi jey hese.
Ejapo ñepyrũgui Windows C# compilador omopyendava'ekue (ndaha'éi SDK oñeikotevẽva):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Ejapo jehecha comportamiento rehegua: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (oimehína `ALL_CHECKS_PASSED`).

## Requisitos

Windows 10 / 11 (32/64-bit).NET Framework 4.x ndive (oĩva Windows 10 1803 guive).

## Ñemohenda:

- Umi dato lapoguigua oñeñongatu `timer-data.json`-pe exe ykére; ani ojeporu umi carpeta omoñe'ẽ añónteva, ha'eháicha `C:\Program Files`.
- Aravo'i ndojapói ovetã oñemboty aja; ojeipe'a jey jave, oñemoĩjey aravo ohasa va'ekue pausa-pe.

## Licencia & Créditos rehegua

[MIT](../../../LICENSE) © ZTOLH

---

Jehechakuaa, jehechauka ha documentación completa rehecha [LEED China Simplified Complete README](../../../README.md)

