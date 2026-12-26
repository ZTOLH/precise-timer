[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Vienkartinis failus, nešiojamas ir nulinės priklausomybės milisekundų laikrodis Windows. 11 KB exe veikia dvigubo spustelėjimo būdu ir tik reikia įdarytos.NET Framework 4.x.

## Įvairūs požymiai

- Millisekundinis ekranas (HH:MM:SS.mmm) su "Stopwatch/QueryPerformanceCounter" įranga, atnaujinamas kas 8 ms
- Pradėti / Pauzauti / Atkūrti be laiko pralaidų
- Aprašymas apie apkrovą, kuriame matyti tiek laiko dalis, tiek bendras laikas.
- Pasitelkime, kai pauzė; automatiškai išsaugojame timer-data.json veiksmus ir išvykimą

## Greitas pradžia

Atsisiųskite `PreciseTimer.exe` iš [Releases](https://github.com/ZTOLH/precise-timer/releases) ir dviem klauksite.
Sukurti iš šaltinio naudojant įmontuotą "Windows C#" kompilatorį (neprivaloma SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Vykdykite elgesio patikrinimus: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (išskyrus `ALL_CHECKS_PASSED`).

## Reikalavimas

Windows 10 / 11 (32/64 bitų) su.NET Framework 4.x (įskaitant nuo "Windows 10 1803" versijos).

## Pastabos

- Lap duomenys yra saugomi `timer-data.json` šalia exe; vengite tik skaitymo failų, tokių kaip `C:\Program Files`.
- Laikrodis neveikia, kai langas yra uždarytas; atsidūręs vėl atgaivina paskutinį praėjusį laiką.

## Licencijos ir kreditai

[MIT](../../../LICENSE) © ZTOLH

---

Daugiau informacijos, ekrano nuotraukų ir išsamios dokumentacijos galima rasti [Visas paprastesnis kinų kalbos skaitymas](../../../README.md)

