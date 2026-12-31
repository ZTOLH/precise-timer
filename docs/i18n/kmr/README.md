[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

A yek-file, portable, zero-dependence milisecond stopwatch bo Windows. The 11 KB exe bi du caran-click dimeşîne û tenê pêdiviya.NET Framework 4.x ava-in.

## Taybetî

- Millisecond display (HH: MM: SS.mmm) bi hêza Stopwatch / QueryPerformanceCounter, her 8 ms nûjen kirin
- Destpêk / Pause / Resume bi tu windabûna ji dema komkirî
- Tomarkirinê Lap nîşan dide hem demên parvekirî û hemî dem, lap herî nû li jor
- Reset dema ku rawestand; auto-saves to timer-data.json li ser çalakiyên û derketina

## Destpêkirina Zû

`PreciseTimer.exe` ji [Releases] ((https://github.com/ZTOLH/precise-timer/releases) dakêşin û du caran klîk bikin.
Ji çavkaniyê bi bikaranîna Windows C # compilerê ava kirin (tu SDK ne hewce ye):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Kontrolên tevgerê pêk bînin: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (`ALL_CHECKS_PASSED` çap dike).

## Pêdiviyên

Windows 10 / 11 (32/64-bit) bi.NET Framework 4.x (ji Windows 10 1803 ve tê de).

## Notên

- Daneyên Lap li `timer-data.json` li kêleka exe têne veşartin; ji peldankên tenê-xwendinê yên wekî `C:\Program Files` dûr bikevin.
- Dema ku pencere girtî ye, demjimêr naçe; vekirina nû dema dawîn ya derbasbûyî di rewşa rawestandinê de vedigerîne.

## License & Credits

[MIT] ((LICENSE) © ZTOLH

---

Ji bo hûrgilîyên bêhtir, screenshots û belgeyên temam, li ser [README Çînî ya Bi Serûbî](../../../README.md)

