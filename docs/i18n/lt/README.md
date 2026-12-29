[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Vienu faile, pernešamą, be priklausomybės milisekundžių skaičiuojamasis laikas Windows. 11 KB ekseksas veikia per dviejų spustelėjimų ir reikalauja įtraukto.NET Framework 4.x.

## Įvairūs požymiai

- Milisekundžių rodymas (HH:MM:SS.mmm), pagrįstas Stopwatch / QueryPerformanceCounter, atnaujinamas kiekvieną 8 ms
- Pradėti / pašalinti / tęsti be praradimo akumuliavimo laiko
- Lap įrašymas, rodant abu skaidinio ir viso laiko, naujausia lapas viršuje
- Atstatyti, kai pašalintas; automatiškai išsaugojama į timer-data.json veiksmuose ir išeitui

## Greitas pradžia

Atsisiųskite `PreciseTimer.exe` iš [Išleidimai](https://github.com/ZTOLH/precise-timer/releases) ir atspausdinkite jį.
Kūrimas iš šaltinio naudojant įtrauktą Windows C# kūrimo programą (nereikia SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Atliekama veiksmų tikrinimas: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (spausdina `ALL_CHECKS_PASSED`).

## Reikalavimas

Windows 10 / 11 (32/64 bit) su.NET Framework 4.x (įtraukta nuo Windows 10 1803).

## Pastabos

- Lap duomenys saugomi `timer-data.json` ekseko šalia; išvengkite nesaugų katalogų, pvz., `C:\Program Files`.
- Valdymas nepažymi, kai langas yra uždarytas; atidarymas vėl atgauna paskutinį praleistą laiką pašalintame būkle.

## Licencijos ir kreditai

[MIT](../../../LICENSE) © ZTOLH

---

Daugiau informacijos, ekrano nuotraukų ir išsamios dokumentacijos galima rasti [Visas paprastesnis kinų kalbos skaitymas](../../../README.md)

