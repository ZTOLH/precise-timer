[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Nákvæm tímasetning

Einn skrá, flytjanlegur, millisekúndur-núll-háðstæða stöðuhraði fyrir Windows. 11 KB exe keyrir á tvöfalt smelli og þarf aðeins innbyggðan.NET Framework 4.x.

## Líkleikar

- Millisekúndutölva (HH:MM:SS.mmm) með stöðuhraða / QueryPerformanceCounter, uppfrestuð á 8 ms fresti
- Byrja / stöðva / endurtaka án tap á uppsafnað tíma
- Skráning á hring sýnir bæði skiptan tíma og heildartíma, nýjasta hringinn efst
- Endurstilla á meðan kyrrt; sjálfvirkt sparar til timer-data.json á aðgerðir og út

## Hraða byrjun

Sækja `PreciseTimer.exe` frá [Releases] ((https://github.com/ZTOLH/precise-timer/releases) og tvöfaldur smella á það.
Byggðu frá uppruna með innbyggðum Windows C # safnara (enginn SDK þarf):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Gera hegðunarprófanir: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (prentar `ALL_CHECKS_PASSED`).

## Þörf

Windows 10 / 11 (32/64-bit) með.NET Framework 4.x (aðgengilegt síðan Windows 10 1803).

## Viðskiptablaði

- Gögn um hlaup eru geymd í `timer-data.json` við hliðina á exe; forðast lestrarskrár eins og `C:\Program Files`.
- Klukkan fer ekki af stað þegar glugginn er lokaður; enduropnun endurstilar síðasta tíma í stöðvunarstöðu.

## Leyfingar og lán

[MIT](../../../LICENSE) © ZTOLH

---

Til að fá nánari upplýsingar, skjáskot og fullri heimildir sjá [Fullur einfaldur kínverski README](../../../README.md)

