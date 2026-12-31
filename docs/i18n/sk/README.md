[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Presný čas

Jednotlený súbor, prenosný, nulová závislosť milisekundový stopwatch pre Windows. 11 KB exe beží na dvojitý kliknutie a potrebuje iba vstavaný.NET Framework 4.x.

## Vytváranie

- Millisekundový displej (HH:MM:SS.mmm) pohánený Stopwatch / QueryPerformanceCounter, aktualizovaný každé 8 ms
- Začnite / Zastavte / Preobtarte bez straty času
- Záznam o kruhu, ktorý ukazuje čas rozdeľovania a celkový čas, najnovší kolo na vrchole
- Nastavenie počas pauzy; automatické ukladanie na timer-data.json pri akciách a výstupe

## Rýchly začiatok

Zoberte `PreciseTimer.exe` z [Releases](https://github.com/ZTOLH/precise-timer/releases) a dvakrát kliknite na ňu.
Vytvorte z zdroja pomocou zabudovaného kompilátora Windows C# (bez SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Vykonávajte behaviorálne kontroly: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (tlačba `ALL_CHECKS_PASSED`).

## Požiadavky

Windows 10 / 11 (32/64-bit) s.NET Framework 4.x (vkladaný od Windows 10 1803).

## Poznámky

- Údaje z trasy sú uložené v `timer-data.json` vedľa exe; vyhýbajte sa priečinkovým priečinkám, ako je napríklad `C:\Program Files`.
- Hodinky nefungujú, keď je okno zatvorené; znovuotvorenie obnovuje posledný uplynulý čas v zastavenom stave.

## Licencia a kreditné prostriedky

[MIT](../../../LICENSE) © ZTOLH

---

Ďalšie podrobnosti, screenshoty a úplná dokumentácia nájdete v [Úplné zjednodušené čínske čítačky](../../../README.md)

