[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Einskrá, færanleg millisekúndna skeiðklukka sem er núllháð fyrir Windows. 11 KB exe keyrir á tvísmelli og þarf aðeins innbyggða.NET Framework 4.x.

## Líkleikar

- Millisúndu skjár (HH:MM:SS.mmm) knúinn af skeiðklukku / QueryPerformanceCounter, endurnýjaður á 8 ms fresti
- Byrja / gera hlé / halda áfram án taps á uppsöfnuðum tíma
- Hringupptaka sem sýnir bæði millitíma og heildartíma, nýjasti hringurinn á toppnum
- Endurstilla í hlé; vistar sjálfkrafa á timer-data.json við aðgerðir og hætta

## Hraða byrjun

Sæktu `PreciseTimer.exe` frá [Releases](https://github.com/ZTOLH/precise-timer/releases) og tvísmelltu á það.
Byggðu frá uppruna með því að nota innbyggða Windows C# þýðanda (engin SDK krafist):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Keyra hegðunarathuganir: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (prentar `ALL_CHECKS_PASSED`).

## Þörf

Windows 10/11 (32/64-bita) með.NET Framework 4.x (innifalið frá Windows 10 1803).

## Viðskiptablaði

- Lap gögn eru geymd í `timer-data.json` við hliðina á exe; forðast skrifvarið möppur eins og `C:\Program Files`.
- Klukkan gengur ekki á meðan glugginn er lokaður; enduropnun endurheimtir síðasta liðinn tíma í biðstöðu.

## Leyfingar og lán

[MIT](../../../LICENSE) © ZTOLH

---

Til að fá nánari upplýsingar, skjáskot og fullri heimildir sjá [Fullur einfaldur kínverski README](../../../README.md)

