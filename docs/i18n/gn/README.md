[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer-pe guarã

Peteî aranduka'i, portátil, milisegundo cronómetro Windows-pe g̃uarã. Exe 11 KB oñemba'apo clic doble rupive ha oikotevẽ.NET Framework 4.x añónte.

## Mba'eporã

- Ojehechauka milisegundo-pe (HH:MM:SS.mmm) omokyre'ÿva Stopwatch / QueryPerformanceCounter, oñembopyahu 8 ms pukukue
- Oñepyrû / Opytu'u / Oñeha'ãjey aravo oñembyaty'ỹre
- Jehaipyre ohechaukáva tiempo dividido ha tiempo total, vuelta ipyahuvéva yvate
- Emoneĩjey oñemoha'ãnga jave; auto-salva a timer-data.json umi acción ha salida-pe

## Oñepyrũ pya'e

Emboguejy `PreciseTimer.exe` [Releases](https://github.com/ZTOLH/precise-timer/releases) guive ha eikutu mokõi jey hese.
Emoheñói ñepyrũgui Windows C# compilator (ndaha'éiva SDK oñeikotevẽva):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Ejapo jehapereka comportamiento rehegua: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (ohai `ALL_CHECKS_PASSED`).

## Requisitos

Windows 10 / 11 (32/64-bit).NET Framework 4.x ndive (oikéva Windows 10 1803 guive).

## Ñemohenda:

- Lap data oñeñongatu `timer-data.json`-pe exe ykére; anítei ojeporu umi carpeta omoñe'ẽva añónte ha'éva `C:\Program Files`.
- Aravo'i ndojapói ovetã oñemboty aja; ojeipe'a jey jave, oñemoĩjey aravo ohasa va'ekue pausa-pe.

## Licencia & Créditos rehegua

[MIT](../../../LICENSE) © ZTOLH

---

Jehechakuaa, jehechauka ha documentación completa rehecha [LEED China Simplified Complete README](../../../README.md)

