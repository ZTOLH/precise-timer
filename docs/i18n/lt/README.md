[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Vieno failo, nešiojamas, nulinės priklausomybės milisekundžių chronometras, skirtas „Windows“. 11 KB exe veikia dukart spustelėjus ir jai reikia tik integruoto.NET Framework 4.x.

## Įvairūs požymiai

- Milisekundžių ekranas (HH:MM:SS.mmm), maitinamas chronometro / QueryPerformanceCounter, atnaujinamas kas 8 ms
- Pradėti / Pristabdyti / Tęsti neprarandant sukaupto laiko
- Rato įrašas, rodantis dalinį ir bendrą laiką, naujausias ratas viršuje
- Atstatyti, kai pristabdyta; automatiškai išsaugoma timer-data.json, kai atliekami veiksmai ir išeina

## Greitas pradžia

Atsisiųskite `PreciseTimer.exe` iš [Releases] (https://github.com/ZTOLH/precise-timer/releases) ir dukart spustelėkite jį.
Sukurkite iš šaltinio, naudodami integruotą Windows C# kompiliatorių (nereikia SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Vykdykite elgsenos patikras: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (spausdina `ALL_CHECKS_PASSED`).

## Reikalavimas

Windows 10 / 11 (32/64 bitų) su.NET Framework 4.x (įtraukta nuo Windows 10 1803).

## Pastabos

- Rato duomenys saugomi `timer-data.json` šalia exe; venkite tik skaitomų aplankų, tokių kaip `C:\Program Files`.
- Laikrodis neveikia, kai langas uždarytas; pakartotinis atidarymas atkuria paskutinį laiką pristabdytoje būsenoje.

## Licencijos ir kreditai

[MIT](../../../LICENSE) © ZTOLH

---

Daugiau informacijos, ekrano nuotraukų ir išsamios dokumentacijos galima rasti [Visas paprastesnis kinų kalbos skaitymas](../../../README.md)

