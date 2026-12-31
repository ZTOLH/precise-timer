[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Jednofálový, portatívny, bezzávislý na závislosti milisekundový stopér pre Windows. 11 KB exe sa spustí pri dvojkliku a potrebuje len integrovaný.NET Framework 4.x.

## Vytváranie

- Zobrazenie v milisekundách (HH:MM:SS.mmm) pomocou Stopwatch / QueryPerformanceCounter, aktualizované každých 8 ms
- Spustenie / pauzovanie / pokračovanie bez ztráty zaznamenaného času
- Záznam zápasov s ukázaním aj času rozdielu a celkového času, najnovší zápas na vrchu
- Resetovanie po pauzovaní; automatické ukladanie do súboru timer-data.json pri akciách a výstupu

## Rýchly začiatok

Stačí stiahnuť `PreciseTimer.exe` z [Vydania](https://github.com/ZTOLH/precise-timer/releases) a dvojkliknúť na neho.
Vytváranie z zdrojov pomocou integrovaného C# kompilátoru pre Windows (bez potreby SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Spustenie kontroly správania: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (vypíše `ALL_CHECKS_PASSED`).

## Požiadavky

Windows 10 / 11 (32/64-bit) s.NET Framework 4.x (zahrnutý od Windows 10 1803).

## Poznámky

- Dáta zápasov sú uložené v `timer-data.json` vedľa exe; vyhnutie čitateľných priečinkov ako je `C:\Program Files`.
- Hodinky sa nepokračujú, keď je okno zavrie; znovupokračovanie obnoví minulý uplynutý čas v stave pauzy.

## Licencia a kreditné prostriedky

[MIT](../../../LICENSE) © ZTOLH

---

Ďalšie podrobnosti, screenshoty a úplná dokumentácia nájdete v [Úplné zjednodušené čínske čítačky](../../../README.md)

