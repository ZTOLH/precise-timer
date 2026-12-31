[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Ur c'hronometr unvan, hezoug, hep milieilennoù dizalc'h evit Windows. An exe 11 KB a ya en-dro gant ur c'hlik div wech ha n'en deus ezhomm nemet eus ar.NET Framework 4.x enkorfet.

## Perzhioù

- Diskouezadeg milisekondennoù (HH:MM:SS.mmm) pourvezet gant ar c'hronometr / QueryPerformanceCounter, nevesaet bep 8 ms
- Kregiñ / Paouez / Adkregiñ hep koll amzer dastumet
- Enrolladenn an dro o tiskouez an amzer rannet hag an amzer hollek, an dro nevezañ war-zu an nec'h
- Adloc'hañ e-pad ma vez paouezet; enrollañ ent emgefre e timer-data.json war an oberoù ha mont kuit

## Loc' hañ buan

Pellgargit `PreciseTimer.exe` eus [Releases](https://github.com/ZTOLH/precise-timer/releases) ha klikit div wech warnañ.
Sevel diwar ar vammenn en ur implijout ar c'hempuner Windows C# enkorfet (SDK ebet ezhomm):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Lakaat gwirioù emzalc'h da vont en-dro: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (moullañ a ra `ALL_CHECKS_PASSED`).

## Reoù ret

Windows 10 / 11 (32/64-bit) gant.NET Framework 4.x (enlakaet abaoe Windows 10 1803).

## Notenn

- Enrollet e vez roadennoù an dro e `timer-data.json` e-kichen an exe; evitañ an teuliadoù lenn hepken evel `C:\Program Files`.
- Ne ya ket an horolaj e-pad ma vez serret ar prenestr; digeriñ en-dro a adtapout an amzer tremenet diwezhañ e stad paouezet.

## Aotre & titouroù

[MIT](../../../LICENSE) © ZTOLH

---

Evit muioc'h a munudoù, skramm-lastez ha teuliadur leun, gwelit ar [README Sinaek eeunaet](../../../README.md)

