[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Jednosúborové, prenosné, milisekundové stopky s nulovou závislosťou pre Windows. 11 KB exe beží na dvojité kliknutie a potrebuje iba vstavaný.NET Framework 4.x.

## Vytváranie

- Milisekundový displej (HH:MM:SS.mmm) poháňaný stopkami / QueryPerformanceCounter, obnovovaný každých 8 ms
- Spustenie / Pozastavenie / Pokračovanie bez straty nahromadeného času
- Záznam kola zobrazujúci medzičas aj celkový čas, najnovšie kolo navrchu
- Resetovať počas pozastavenia; automatické ukladanie do súboru timer-data.json pri akciách a ukončení

## Rýchly začiatok

Stiahnite si `PreciseTimer.exe` z [Releases] (https://github.com/ZTOLH/precise-timer/releases) a dvakrát naň kliknite.
Zostavte zo zdroja pomocou vstavaného kompilátora Windows C# (nie je potrebná súprava SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Spustiť kontroly správania: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (vytlačí `ALL_CHECKS_PASSED`).

## Požiadavky

Windows 10/11 (32/64-bit) s rozhraním.NET Framework 4.x (zahrnuté od systému Windows 10 1803).

## Poznámky

- Údaje o kole sú uložené v `timer-data.json` vedľa exe; vyhýbajte sa priečinkom iba na čítanie, ako napríklad `C:\Program Files`.
- Keď je okno zatvorené, hodiny nebežia; opätovné otvorenie obnoví posledný uplynutý čas v pozastavenom stave.

## Licencia a kreditné prostriedky

[MIT](../../../LICENSE) © ZTOLH

---

Ďalšie podrobnosti, screenshoty a úplná dokumentácia nájdete v [Úplné zjednodušené čínske čítačky](../../../README.md)

