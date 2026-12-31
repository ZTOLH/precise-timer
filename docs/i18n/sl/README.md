[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Prenosna milisekundna štoparica brez odvisnosti od ene datoteke za Windows. 11 KB exe deluje z dvojnim klikom in potrebuje samo vgrajeno ogrodje.NET Framework 4.x.

## Značilnosti

- Milisekundni prikaz (HH:MM:SS.mmm), ki ga poganja Štoparica/QueryPerformanceCounter, osvežuje se vsakih 8 ms
- Začni/Premor/Nadaljuj brez izgube nabranega časa
- Posnetek kroga, ki prikazuje vmesni in skupni čas, najnovejši krog na vrhu
- Ponastavi med premorom; samodejno shrani v timer-data.json ob dejanjih in izhodu

## Hitro začetek

Prenesite `PreciseTimer.exe` iz [Releases](https://github.com/ZTOLH/precise-timer/releases) in ga dvokliknite.
Zgradite iz vira z vgrajenim prevajalnikom Windows C# (ni potreben SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Zaženite vedenjske preglede: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (natisne `ALL_CHECKS_PASSED`).

## Zahteve

Windows 10/11 (32/64-bitni) z.NET Framework 4.x (vključeno od Windows 10 1803).

## Opombe

- Podatki o krogih so shranjeni v `timer-data.json` poleg exe; izogibajte se mapam samo za branje, kot je `C:\Program Files`.
- Ura ne teče, ko je okno zaprto; ponovno odpiranje obnovi zadnji pretečeni čas v zaustavljenem stanju.

## Licenca in krediti

[MIT](../../../LICENSE) © ZTOLH

---

Za več podrobnosti, zaslone in celotno dokumentacijo glejte [Celotna preprosta kitajska README](../../../README.md)

