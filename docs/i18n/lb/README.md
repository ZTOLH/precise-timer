[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PräzisTimer

Eng eenzeg-Datei, portabel, null-ofhängeg Millisekonnen Stopwatch fir Windows. D'11 KB exe leeft op zweemol Klick a brauch nëmmen de gebaute.NET Framework 4.x.

## Features

- Millisekunden-Display (HH:MM:SS.mmm) mat Stopwatch / QueryPerformanceCounter, erneiert all 8 ms
- Start / Pause / Resume ouni Verloscht vun der accumuléierter Zäit
- Ëmlafopname weist souwuel d'Split-Zäit wéi och d'Gesamtzäit, déi lescht Ronn uewen
- Reset während Pauséiert; automatesch op timer-data.json op Aktiounen an Ausgang

## Schnell Start

Download `PreciseTimer.exe` vun [Releases](https://github.com/ZTOLH/precise-timer/releases) an duebel klickt et.
Bauen aus der Quell mat dem agebaute Windows C # Compiler (keen SDK erfuerderlech):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Lafen Verhalenskontrollen: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (d'Dréckt `ALL_CHECKS_PASSED`).

## D'Erfuerderunge

Windows 10 / 11 (32/64-Bit) mat.NET Framework 4.x (inkludéiert zënter Windows 10 1803).

## Notzen

- Lap Daten ginn an `timer-data.json` nieft dem exe gespäichert; vermeide just-liesen-Ordner wéi `C:\Program Files`.
- D'Auer leeft net wann d'Fënster zou ass; nei opmaachen restauréiert déi lescht vergaang Zäit am Paus Zoustand.

## Lizenz & Kreditt

[MIT] ((LICENSE) © ZTOLH

---

Fir méi Detailer, Screenshots an komplett Dokumentatioun kuckt [FULL Vereinfacht chinesesch README](../../../README.md)

