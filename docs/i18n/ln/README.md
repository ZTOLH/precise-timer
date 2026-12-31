[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Temps ya sikisiki

Ekelami na ba fichiers moko, portable, mpe ezali na milisecondes te mpo na Windows.

## Bizaleli

- Elembo ya milisegonde (HH:MM:SS.mmm) oyo etambwisami na Stopwatch / QueryPerformanceCounter, ezali kofandisama mbala 8 ms
- Kobanda / Kotika / Kozongela kozanga kobungisa ntango
- Elembo ya tour oyo ezali kolakisa ntango nyonso mpe ngonga mobimba, tour ya sika na likoló
- Kozongisa na ntango ya kowumela; kobomba na ngonga-data.json na misala mpe kobima

## Kobanda mbangu

Zwá `PreciseTimer.exe` na [Releases] ((https://github.com/ZTOLH/precise-timer/releases) mpe finá yango mbala mibale.
Kotonga na source na kosalela compiler ya Windows C# (esengi SDK te):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Kosala ba contrôle ya bizaleli: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (ekomi `ALL_CHECKS_PASSED`).

## Masɛngami

Windows 10 / 11 (32/64-bit) na.NET Framework 4.x (esangisami uta Windows 10 1803).

## Ba notes

- Ba lap data ebombami na `timer-data.json` pembeni ya exe; botika ba folder oyo batanga kaka lokola `C:\Program Files`.
- Ngonga ezali kotambola te ntango fenetre ekangami; kofungola yango ezongisaka ngonga ya nsuka oyo elekaki na kati ya pause.

## Licence & Credits

[MIT]{LICENSE} © ZTOLH

---

Mpo na koyeba makambo mosusu, ba screenshots mpe mikanda nyonso, talá [LITEYA ya ordinatɛrɛ mobimba na monɔkɔ ya Chinois](../../../README.md)

