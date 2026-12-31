[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Tikslus laikmatis

Vieno failo, nešiojamas, nulinės priklausomybės milisekundės laikrodis Windows. 11 KB exe veikia dvigubu paspaudimu ir tik reikia įdiegtos.NET Framework 4.x.

## Įvairūs požymiai

- Milisekundės rodyklė (HH:MM:SS.mmm) su stabdžių laikrodžiu / QueryPerformanceCounter, atnaujinama kas 8 ms
- Pradžia / Pauzė / atnaujinimas be sukaupto laiko praradimo
- Apskrities įrašas, rodantis tiek skirtingą laiką, tiek bendrą laiką, naujausias apkrovas viršuje
- Iš naujo nustatyti, kai pauzė; automatiškai saugo į timer-data.json veiksmų ir išėjimo

## Greitas pradžia

Atsisiųskite `PreciseTimer.exe` iš [Releases](https://github.com/ZTOLH/precise-timer/releases) ir dukart spustelėkite jį.
Sukurti iš šaltinio naudojant įmontuotą "Windows C#" kompiliatorių (nereikia SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Atlikti elgesio patikrinimus: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (išrašomas `ALL_CHECKS_PASSED`).

## Reikalavimas

Windows 10 / 11 (32/64-bitų) su.NET Framework 4.x (įtraukiamas nuo Windows 10 1803).

## Pastabos

- Lap duomenys yra saugomi `timer-data.json` šalia exe; vengti tik skaitymo aplankus, pvz., `C:\Program Files`.
- Laikrodis neužsidaro, kai langas yra uždarytas; vėl jį atidarant atkurtas paskutinis pertraukos laikas.

## Licencijos ir kreditai

[MIT] (LICENSE) © ZTOLH

---

Daugiau informacijos, ekrano nuotraukų ir išsamios dokumentacijos galima rasti [Visas paprastesnis kinų kalbos skaitymas](../../../README.md)

