[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Tha aon-faidhle, so-ghiùlain, zero-dependence millisecond stopwatch airson Windows. Tha an 11 KB exe a 'ruith air dùbailte cliog agus chan eil feum ach air a thogail ann.NET Framework 4.x.

## Feartan

- Taisbeanadh millean-diog (HH:MM:SS.mmm) air a stiùireadh le Stopwatch / QueryPerformanceCounter, ath-nuadhachadh gach 8 ms
- Tòisich / Cuir dheth / Ath-thòiseachadh gun chall ùine cruinnichte
- Clàradh cuairt a 'sealltainn an dà chuid ùine sgaradh agus ùine iomlan, an turas as ùire air mullach
- Ath-shuidheachadh fhad 's a tha e air am fàgail; fèin-ghluasadach a' sàbhaladh gu timer-data.json air gnìomhan agus às

## Tòisich luath

Luchdaich sìos `PreciseTimer.exe` bho [Releases] ((https://github.com/ZTOLH/precise-timer/releases) agus cliog dà-bhriog air.
Cruthaich bho stòr a 'cleachdadh an compiler Windows C # a tha air a thogail ann (chan eil SDK riatanach):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Dèan deuchainnean giùlain: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (a' clò-bhualadh `ALL_CHECKS_PASSED`).

## Riatanasan

Windows 10 / 11 (32/64-bit) le.NET Framework 4.x (air a ghabhail a-steach bho Windows 10 1803).

## Notaichean

- Tha dàta lap air a stòradh ann an `timer-data.json` ri taobh na exe; seachain pasganan leughaidh-a-mhàin leithid `C:\Program Files`.
- Chan eil an uaireadair a 'ruith fhad' s a tha an uinneag dùinte; bidh ath-fhosgladh a 'toirt air ais an ùine mu dheireadh a chaidh seachad ann an staid stad.

## Cead & Crìdean

[MIT](../../../LICENSE) © ZTOLH

---

Airson tuilleadh mionaideach, dealbh-sgrìn agus sgrìobhainn iomlan, faic an [Còmhlan le bhith a 'leughadh Sìneach sìmplidh](../../../README.md)

