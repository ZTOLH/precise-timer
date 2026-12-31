[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Ntango ya sikisiki

Ezali na fichier moko, portable, miliseconde te. Exe ya 11 KB etambolaka na double-click mpe esengi kaka.NET Framework 4.x oyo ezali na kati.

## Bizaleli

- Elembo ya milisegonde (HH:MM:SS.mmm) oyo etambwisami na Stopwatch / QueryPerformanceCounter, ezali kopesama sika mbala 8 ms
- Kobanda/Kotɛlɛmisa/Kozongela kozanga kobungisa ntango
- Ekaniseli ya tour oyo ezali kolakisa ntango nyonso mibale mpe ngonga mobimba, tour ya sika na likoló
- Reset na pause; auto-saves to timer-data.json na misala mpe suka

## Kobanda mbangu

Zwá `PreciseTimer.exe` na [Releases](https://github.com/ZTOLH/precise-timer/releases) mpe finá yango mbala mibale.
Kotonga uta na source na kosalela compiler ya Windows C# (esengi SDK te):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Kosala ba vérifications ya comportement: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (imprimer `ALL_CHECKS_PASSED`).

## Masɛngami

Windows 10 / 11 (32/64-bit) na.NET Framework 4.x (esangisami uta Windows 10 1803).

## Ba notes

- Ba data ya lap ebombami na `timer-data.json` pembeni ya exe; botika ba folder kaka ya kotanga lokola `C:\Program Files`.
- Ngonga ezali kotambola te ntango vitre ekangami; kofungola yango ezongisaka ngonga ya nsuka oyo elekaki.

## Licence & Credits

[MIT](../../../LICENSE) © ZTOLH

---

Mpo na koyeba makambo mosusu, ba screenshots mpe mikanda nyonso, talá [LITEYA ya ordinatɛrɛ mobimba na monɔkɔ ya Chinois](../../../README.md)

