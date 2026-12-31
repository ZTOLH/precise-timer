[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Stopwatch millisecond aon-fhaidhle, so-ghiùlain, le eisimeileachd neoni airson Windows. Bidh an exe 11 KB a’ ruith le briogadh dùbailte agus chan fheum e ach am faidhle.NET Framework 4.x a chaidh a thogail a-steach.

## Feartan

- Taisbeanadh millisecond (HH: MM: SS.mmm) le cumhachd Stopwatch / QueryPerformanceCounter, air ùrachadh gach 8 ms
- Tòisich / stad / ath-thòiseachadh gun a bhith a’ call ùine cruinnichte
- Clàradh uchd a’ sealltainn an dà chuid ùine roinnte agus ùine iomlan, an uchd as ùire air a’ mhullach
- Ath-shuidheachadh fhad 'sa tha e air a stad; fèin-shàbhaladh gu timer-data.json air gnìomhan agus fàgail

## Tòisich luath

Luchdaich sìos `PreciseTimer.exe` bho [Releases] (https://github.com/ZTOLH/precise-timer/releases) agus cliog dùbailte air.
Tog bhon stòr a’ cleachdadh an inneal-tionndaidh Windows C # a chaidh a thogail a-steach (chan eil feum air SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Ruith sgrùdaidhean giùlain: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (clò-bhualaidhean `ALL_CHECKS_PASSED`).

## Riatanasan

Windows 10 / 11 (32 / 64-bit) le.NET Framework 4.x (air a ghabhail a-steach bho Windows 10 1803).

## Notaichean

- Tha dàta lap air a stòradh ann an `timer-data.json` ri taobh an exe; seachain pasganan leughaidh a-mhàin leithid `C:\Program Files`.
- Cha ruith an uaireadair fhad 's a tha an uinneag dùinte; bidh ath-fhosgladh ag ath-nuadhachadh na h-ùine mu dheireadh a chaidh seachad ann an staid stad.

## Cead & Crìdean

[MIT](../../../LICENSE) © ZTOLH

---

Airson tuilleadh mionaideach, dealbh-sgrìn agus sgrìobhainn iomlan, faic an [Còmhlan le bhith a 'leughadh Sìneach sìmplidh](../../../README.md)

