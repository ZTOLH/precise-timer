[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Tok Pisin

Wanpela fail, poretabel, nil-dependensi milisekon stopwatch bilong Windows. 11 KB exe i save ron long double-klik na em i nidim tasol bin wokim insait long.NET Framework 4.x.

## Ol samting

- Milisekond dispel (HH:MM:SS.mmm) i gat stopwatch / QueryPerformanceCounter, na em i save refresh olgeta 8 ms
- Start / Pause / Resume no gat taim i lus
- Ritim lap i soim taim bilong tupela hap na olgeta hap, nupela lap antap
- Reset taim paused; save aut long timer-data.json long actions na exit

## Kisim Wok hariap

Daunlodim `PreciseTimer.exe` long [Releases] (((https://github.com/ZTOLH/precise-timer/releases)) na klikim tupela taim.
Build from source using the built-in Windows C# compiler (no gat SDK i mas stap):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Mekim ol pasin bilong skelim: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (printai `ALL_CHECKS_PASSED`).

## Ol samting ol i mas mekim

Windows 10 / 11 (32/64-bit) wantaim.NET Framework 4.x (i stap insait long Windows 10 1803).

## Ol not

- Ol lap data i stap long `timer-data.json` klostu long exe; abrusim ol read-only folda olsem `C:\Program Files`.
- Taim windo i pas, klok i no save wok; taim windo i op gen, laspela taim i pinis long en bai kamap gen.

## Tok Pisin na Ol Kredit

[MIT]{LICENSE} © ZTOLH

---

Bilong kisim sampela save moa, piksa bilong skrin na olgeta toksave, lukim [Finim olgeta tok bilong Tok Saina i Stap Oltaim](../../../README.md)

