[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Ntango ya sikisiki

Ekateli ya kokata makambo ya biteni ebele mpo na Windows ezali na fichier moko, oyo ekoki komema yango mpe ezali na boyokani te na milisekondi mingi.

## Bizaleli

- Komonisa ya millisecondes (HH:MM:SS.mmm) oyo ezali na Stopwatch / QueryPerformanceCounter, esembolami mbala 8 ms
- Kobanda / Kotika / Kotánga lisusu kozanga kobungisa ntango
- Bokomi ya mbangu oyo ezali komonisa ntango nyonso mpe ntango mobimba, mbangu koleka na likoló
- Kozongisa lisusu ntango etɛlɛmi; kobomba yango na automate na timer-data.json mpo na misala mpe kobima

## Kobanda mbangu

`PreciseTimer.exe` na [Releases](https://github.com/ZTOLH/precise-timer/releases) mpe tyá yango mbala mibale.
Kotonga na source na kosalela compiléire ya Windows C# (soki SDK ezali te):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Kobanda na ba contrôles ya comportement: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (ekomi `ALL_CHECKS_PASSED`).

## Masɛngami

Windows 10 / 11 (32/64-bit) na.NET Framework 4.x (ekɔtaki banda na Windows 10 1803).

## Ba notes

- Ba données ya lap ebombami na `timer-data.json` pembeni ya exe; botika ba dossier oyo ezali kotanga kaka lokola `C:\Program Files`.
- Ntango efelo ezali kokanga, ngonga ekotambola te; soki efungoli yango lisusu, ekozongisa ntango oyo elekaki na ndenge ya kotɛlɛma.

## Licence & Credits

[MIT](../../../LICENSE) © ZTOLH

---

Mpo na koyeba makambo mosusu, ba screenshots mpe mikanda nyonso, talá [LITEYA ya ordinatɛrɛ mobimba na monɔkɔ ya Chinois](../../../README.md)

