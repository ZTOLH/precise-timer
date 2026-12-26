[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Ur restr- hepken, porzhiet, ur c'harger milieizhved hep dalvezoù evit Windows. Ar 11 KB exe a vez sevenet gant an divklik hag ez eo ret ar.NET Framework 4.x enframmet nemetken.

## Perzhioù

- Diskouez milieizhved (OO:MM:SS.mmm) dre ar Stopwatch / QueryPerformanceCounter, adtreset pep 8 ms
- Loc' hañ / Ehanañ / Adkenderc' hel hep kollet an amzer gounezet
- Enrolladur an toullad o diskouez an amzer rannet hag an deiziad hollek, ar toull nevezañ en traoñ
- Adkorañ pa vez ehanet; enrolladur emgefreek war timer-data.json pa vez oberoù ha mont kuit

## Loc' hañ buan

Enkargañ `PreciseTimer.exe` eus [Releases](https://github.com/ZTOLH/precise-timer/releases) ha dazeklickañ warni.
Krouiñ diouzh an tarzh gant ar merdeer C# enframmet Windows (SDK ebet ret) & # 160;:
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Lañsañ ar gwirioù emzalc'h: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (eo moullet `ALL_CHECKS_PASSED`).

## Reoù ret

Windows 10 (32/64 bit) gant ar.NET Framework 4.x (a zo bet lakaet e-barzh abaoe Windows 8).

## Notenn

- Enrollet e vez roadennoù ar lap en `timer-data.json` a-dal d'an exe; diwall ouzh renkelloù lenn hepken evel `C:\Program Files`.
- N'eo ket sevenet an eurier pa vez serret ar prenestr; ma vo addigevret e vo assevel an amzer tremenet diwezhañ en ur stad ehanet.

## Aotre & titouroù

[MIT](../../../LICENSE) © ZTOLH

---

Evit muioc'h a munudoù, skramm-lastez ha teuliadur leun, gwelit ar [README Sinaek eeunaet](../../../README.md)

