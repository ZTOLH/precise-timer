[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Ein stöðu, hafa, óháða millisekúndastímafræði fyrir Windows. 11 KB exe er hægt að nota með dvoðaþrýð og aðeins þarf innbúa.NET Framework 4.x.

## Líkleikar

- Millisekúndastíma (HH:MM:SS.mmm) við.Stopwatch / QueryPerformanceCounter, uppfyllt hvert 8 ms
- Bæta við / Hætta / Fara aftur án tapar af samþyngdum tíma
- Síðafræði sem sýnir bæði splít-tíma og helst tímabréf, nýsta síða á toppi
- Hætta við stöðu; sjálfkrafa vista í timer-data.json á verkefni og útskýringu

## Hraða byrjun

Sækja `PreciseTimer.exe` frá [Sjálfvirkar](https://github.com/ZTOLH/precise-timer/releases) og dvoða það.
Búa til frá kóða með innbúaða Windows C# kompilatör (engin SDK er nauðsynlegur):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Fara á viðbótarstyrk: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (skrifa `ALL_CHECKS_PASSED`).

## Þörf

Windows 10 / 11 (32/64-bit) með.NET Framework 4.x (einkunnar frá Windows 10 1803).

## Viðskiptablaði

- Síðafræði er vistað í `timer-data.json` hægt að fylgja exe; undirbúa sérhverja kóða eins og `C:\Program Files`.
- Tímafræðin er ekki ákvarðað þegar vinna er stengt; opningu nýja vinnu gengur til bæði tímabréf í stöðu hættu.

## Leyfingar og lán

[MIT](../../../LICENSE) © ZTOLH

---

Til að fá nánari upplýsingar, skjáskot og fullri heimildir sjá [Fullur einfaldur kínverski README](../../../README.md)

