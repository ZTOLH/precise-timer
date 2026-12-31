[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Nákvæm tímur

Einfaða, flytjanlegur, núll-afhängig millisekúnds stopurklukkju fyrir Windows. 11 KB exe rekur með tvöföldum smellun og þarf aðeins innbyggð.NET Framework 4.x.

## Líkleikar

- Millisekundarskjöldi (HH:MM:SS.mmm) með stopurklukkju / queryperformance counter, uppfreskaður á hverjum 8 ms
- Byrja / Pausa / Endurskoða án þess að upphaldið sé búið að taka tíma
- Upptök umferðina sem sýna bæði skipt tíma og heildar tíma, nýjasta hring á topp
- Setja aftur meðan stefnt er; sjálfvirkt geymir til timer-data.json á aðgerðum og útkomu

## Hraða byrjun

Sækja `PreciseTimer.exe` frá [Freiðslur](https://github.com/ZTOLH/precise-timer/releases) og tvöfalt smella á það.
Byggðu úr kjarni með innbyggðum Windows C # samdráttarafli (ekki SDK krafist):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Renntu hegðunarkönnun: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (prentað `ALL_CHECKS_PASSED`).

## Þörf

Windows 10 / 11 (32/64-bit) með.NET Framework 4.x (aðtekin síðan Windows 10 1803).

## Viðskiptablaði

- Fjársýni gögn eru geymd í `timer-data.json` við hlið exe; forðast að lesa aðeins möppur eins og `C:\Program Files`.
- Klukkurinn gengur ekki meðan gluggið er lokað; þegar það opnast aftur kemur það til baka að síðasta tíma sem liðið hefur verið í stöðvunni.

## Leyfingar og lán

[MIT](../../../LICENSE) © ZTOLH

---

Til að fá nánari upplýsingar, skjáskot og fullri heimildir sjá [Fullur einfaldur kínverski README](../../../README.md)

