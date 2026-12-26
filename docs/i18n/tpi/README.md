[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Wanpela wanpela file, portabel, zero-dependency millisecond stopwatch bilong Windows. 11 KB exe i ran long 2-pela klik na em i mas yusim.NET Framework 4.x tasol.

## Ol samting

- Milimsekund displa (HH:MM:SS.mmm) i gat wok bilong stopwatch / query performance counter, em i save redi long olgeta 8 ms
- Start / Pause / Reguim long no gat taim i lus
- Ol i raitim ol rekod bilong raun na soim olsem ol i bin brukim hap taim wantaim olgeta hap taim, na ol i putim nupela lap long namba wan hap
- Restim taim yu pasim tok; save long timer-data.json long ol wok na lusim

## Kisim Wok hariap

Download `PreciseTimer.exe` long [Releases](https://github.com/ZTOLH/precise-timer/releases) na klik tupela taim.
Wokim long as bilong ol samting yu yusim insait long kompilator bilong Windows C# (no gat SDK i mas):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Ritim ol pasin bilong skelim: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (printaim `ALL_CHECKS_PASSED`).

## Ol samting ol i mas mekim

Windows 10 / 11 (32/64-bit) wantaim.NET Framework 4.x (i kam insait long Windows 10 1803).

## Ol not

- Ol lap data i save stap long `timer-data.json` klostu long exe; no ken ritim ol folda olsem `C:\Program Files`.
- Taim windo i pasim, klok i no save ran; taim yu opim gen, dispela inap mekim na ol samting i stap olsem bipo.

## Tok Pisin na Ol Kredit

[MIT](../../../LICENSE) © ZTOLH

---

Bilong kisim sampela save moa, piksa bilong skrin na olgeta toksave, lukim [Finim olgeta tok bilong Tok Saina i Stap Oltaim](../../../README.md)

