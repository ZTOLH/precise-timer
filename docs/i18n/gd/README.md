[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Tha e na fhaidhle aon-fhil, giùlain, millisecond stopwatch le neo-eisimeileachd airson Windows. Tha an 11 KB exe a 'ruith air dùbailte cliog agus chan fheum e ach an.NET Framework 4.x a tha sa thogail.

## Feartan

- Taisbeanadh millisecond (HH:MM:SS.mmm) air a stiùireadh le Stopwatch / QueryPerformanceCounter, ath-nuadhachadh gach 8 ms
- Tòisich / Beachdachadh / Ath-thòiseachadh gun call ùine air a chruinneachadh
- Clà-sgrìobhadh cuairt a 'sealltainn an dà chuid ùine roinnte agus ùine iomlan, turas as ùire air mullach
- Ath-shuidheachadh fhad 's a tha e air stad; A-tòiseachadh a shàbhaladh gu timer-data.json air gnìomhan agus astar

## Tòisich luath

Luchdaich sìos `PreciseTimer.exe` bho [Lisachaidhean](https://github.com/ZTOLH/precise-timer/releases) agus cliog dùbailte air e.
A 'togail bho stòr a' cleachdadh an clàr-cruthachaidh Windows C # (chan eil SDK riatanach):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Dèan sgrùdadh giùlain: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (prints `ALL_CHECKS_PASSED`).

## Riatanasan

Windows 10 / 11 (32/64-bit) le.NET Framework 4.x (a ' gabhail a-steach bho Windows 10 1803).

## Notaichean

- Tha dàta lap air a stòradh ann an `timer-data.json` ri taobh an exe; seachnadh fònaichean-clàraidh leughaidh-a-mhàin leithid `C:\Program Files`.
- Chan eil an clog a 'ruith fhad' s a tha an uinneag dùinte; bidh ath-fhosgladh a 'toirt air ais an ùine mu dheireadh a chaidh seachad ann an staid stad.

## Cead & Crìdean

[MIT](../../../LICENSE) © ZTOLH

---

Airson tuilleadh mionaideach, dealbh-sgrìn agus sgrìobhainn iomlan, faic an [Còmhlan le bhith a 'leughadh Sìneach sìmplidh](../../../README.md)

