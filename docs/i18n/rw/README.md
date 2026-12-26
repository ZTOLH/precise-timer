[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Igihe gihoraho

Ni isaha y'ikirenga ya milisegonda imwe, igendanwa, itagira aho ihuriye na Windows. 11 KB exe ikora kuri konti ebyiri kandi ikeneye gusa.NET Framework 4.x yubatswe muri yo.

## Imirimo

- Ibirango bya millisecond (HH:MM:SS.mmm) bikoreshwa na Stopwatch / QueryPerformanceCounter, bivugururwa buri 8 ms
- Tangira / Uhagarike / Komeza nta gihe cyabuze
- Urukurikirane rw'umukino ugaragaza igihe cyo gusarura n'igihe rusange, umukino wa nyuma uri hejuru
- Gusubizaho igihe uhagaze; gukiza mu buryo bwikora ku gihe-data.json ku bikorwa no kuva

## Gutangira vuba

Vanaho `PreciseTimer.exe` kuri [Releases](https://github.com/ZTOLH/precise-timer/releases) maze ukore ako karubanda.
Kora ku isoko ukoresheje icyibo cy'ibikoresho bya Windows C # (nta SDK ikenewe):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Genzura imyitwarire: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (izandika `ALL_CHECKS_PASSED`).

## Ibyo usabwa

Windows 10 / 11 (32/64-bit) ifite.NET Framework 4.x (yashyizwe muri Windows 10 1803).

## Ibimenyetso

- Amakuru y'igihe cy'iminota ya mbere abikwa muri `timer-data.json` iruhande rwa exe; wirinde amabanki asomwa gusa nka `C:\Program Files`.
- Iyo isaha ifunze, ntiyigera ikora; iyo yongeye gufungura, iba isubitse igihe cya nyuma kimaze kumara.

## Imirimo y'ubucuruzi

[MIT](../../../LICENSE) © ZTOLH

---

Niba ushaka ibindi bisobanuro, amashusho ya screenshot n'inyandiko yuzuye, reba [Gusoma mu rurimi rw'igishinwa cyoroheje](../../../README.md)

