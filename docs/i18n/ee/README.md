[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

A single-file, portable, zero-dependence millisecond stopwatch for Windows. 11 KB exe la le zɔzɔm to double-click dzi eye.NET Framework 4.x koe hiãe.

## Nɔnɔmeawo

- Millisecond display (HH:MM:SS.mmm) si dzi Stopwatch / QueryPerformanceCounter le, eye woɖoa eŋu ɖe sia ɖe 8 ms
- Dze egɔme / tɔ vie / gbugbɔ yi edzi le ɣeyiɣi si woƒo ƒu la me
- Lap ƒe nuŋlɔɖi si fiaa ɣeyiɣi kple ɣeyiɣi bliboa siaa, eye lap yeyea le etame
- Gadzraɖo le ɣeyiɣi si me wotsi tre; ɖena ɖe timer-data.json dzi ne wowɔ nane eye wodo go

## Dze egɔme kaba

Download `PreciseTimer.exe` from [Releases](https://github.com/ZTOLH/precise-timer/releases) eye nàzi edzi zi eve.
Dzra tso dzɔtsoƒe to Windows C# gɔmeɖola si le eme zazã me (mehiã SDK o):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Zɔ ɖe nuwɔnawo dzi kpɔ: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (aŋlɔ `ALL_CHECKS_PASSED`).

## Ele be woawɔ nu

Windows 10 / 11 (32/64-bit) kple.NET Framework 4.x (wole eme tso Windows 10 1803 dzi).

## Ŋɔŋlɔwo

- Lap datawo nɔa `timer-data.json` le exe la xa; tsri read-only folders abe `C:\Program Files` ene.
- Gaƒoɖokui la mewɔa dɔ ne woxe fesrea o; ne wogbugbɔe ʋu la, ɣeyiɣi si va yi hafi wòtɔna la gaɖoa eteƒe.

## Mɔɖeɖe & Gaɖenɔnɔ

[MIT](../../../LICENSE) © ZTOLH

---

Ne èdi numeɖeɖe bubuwo, screenshots kple agbalẽ bliboa la, kpɔ [Kpeɖodzi si me nyawo le bɔbɔe wu](../../../README.md)

