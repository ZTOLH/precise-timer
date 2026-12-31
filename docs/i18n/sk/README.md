[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Presný časovač

Jednotný súbor, prenosné, nulová závislosť milisekundový stopovka pre Windows. 11 KB exe beží na dvojitý kliknutie a potrebuje iba vstavaný.NET Framework 4.x.

## Vytváranie

- Milisekundový displej (HH:MM:SS.mmm) s funkciou Stopwatch / QueryPerformanceCounter, aktualizovaný každých 8 ms
- Začiatok / Pauza / Pokračovanie bez straty nahromadeného času
- Záznam okruhu, ktorý zobrazuje čas rozdelenia a celkový čas, najnovší okruh na vrchu
- Reset počas pauzy; automaticky ukladá na timer-data.json pri akciách a ukončení

## Rýchly začiatok

Stiahnite `PreciseTimer.exe` z [Releases] ((https://github.com/ZTOLH/precise-timer/releases) a dvakrát ho kliknite.
Vytvorenie zo zdroja pomocou zabudovaného Windows C # kompilátora (nie je potrebný SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Vykonajte správanie kontroly: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (tlačí `ALL_CHECKS_PASSED`).

## Požiadavky

Windows 10 / 11 (32/64-bitový) s.NET Framework 4.x (obsahuje od Windows 10 1803).

## Poznámky

- Údaje o prechádzke sú uložené v `timer-data.json` vedľa exe; vyhýbajte sa priečinkom len na čítanie, ako je napríklad `C:\Program Files`.
- Hodinky sa nezaoberajú, keď je okno zatvorené; opätovné otvorenie obnoví posledný uplynutý čas v zastavenom stave.

## Licencia a kreditné prostriedky

[MIT](../../../LICENSE) © ZTOLH

---

Ďalšie podrobnosti, screenshoty a úplná dokumentácia nájdete v [Úplné zjednodušené čínske čítačky](../../../README.md)

