[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Peteĩ kuatiarogue, ipyahúva, milisegundos mbykymi'i rehegua Windows-pe guarã. 11 KB exe omba'apo apopyre ha oikotevẽva.NET Framework 4.x añónte.

## Mba'eporã

- Ta'anga milisegundo (HH:MM:SS.mmm) ipokatuva'ekue Stopwatch / QueryPerformanceCounter, oñemoambue cada 8 ms
- Oñepyrũ / Pausa / Ñembyatypyre ndorekóiva tiempo oñembyaty
- Ta'angambyry mbohasáva ohechaukáva tiempo división ha total, ta'angambyrýpe ipyahúva
- Oñemoĩ jey aja opyta; auto-salva tiempo-data.json rehe umi acción ha salida

## Oñepyrũ pya'e

Emoherakuã `PreciseTimer.exe` [Reliases](https://github.com/ZTOLH/precise-timer/releases) ha ehaijey.
Ejapo fuente-gui oiporúva Windows C# ñemohendaha (ndaipóri SDK oikotevẽva):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Ejapo jehaipyre: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (oñemohendáva `ALL_CHECKS_PASSED`).

## Requisitos

Windows 10 / 11 (32/64-bit).NET Framework 4.x ndive (oĩva'ekue Windows 10 1803-gui).

## Ñemohenda:

- Lap-pegua dato oñeñongatu `timer-data.json`-pe exe ykére; ani remoñe'ẽ añónte umi carpeta, taha'e `C:\Program Files`.
- Aravo ndojapói okẽ oñemboty aja; ojepe'a jey rupi oñemoĩ jey pe aravo ohasa va'ekue.

## Licencia & Créditos rehegua

[MIT](../../../LICENSE) © ZTOLH

---

Jehechakuaa, jehechauka ha documentación completa rehecha [LEED China Simplified Complete README](../../../README.md)

