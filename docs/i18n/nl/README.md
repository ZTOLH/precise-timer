[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Een bestandloze, draagbare milliseconden-stopwatch zonder afhankelijkheden voor Windows. De 11 KB exe start met een dubbele klik en vereist alleen de ingebouwde .NET Framework 4.x.

## Belangrijkste functies

- Millisecondenweergave (HH:MM:SS.mmm) aangedreven door Stopwatch / QueryPerformanceCounter, elke 8 ms ververst
- Start / Pauze / Hervatten zonder verlies van de opgebouwde tijd
- Rondregistratie met zowel splitsingstijd als totale tijd, nieuwste ronde bovenaan
- Resetten terwijl gepauzeerd; automatisch opslaan naar timer-data.json bij acties en afsluiten

## Snel aan de slag

Download `PreciseTimer.exe` via [Releases](https://github.com/ZTOLH/precise-timer/releases) en dubbelklik erop.
Bouw vanuit de broncode met de ingebouwde C#-compiler van Windows (geen SDK nodig):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Voer gedragscontroles uit: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (toont `ALL_CHECKS_PASSED`).

## Systeemvereisten

Windows 10 / 11 (32/64-bit) met .NET Framework 4.x (standaard aanwezig sinds Windows 10 1803).

## Opmerkingen

- Rondegegevens worden opgeslagen in `timer-data.json` naast de exe; vermijd alleen-lezen mappen zoals `C:\Program Files`.
- De klok loopt niet zolang het venster gesloten is; bij heropenen wordt de laatste verstreken tijd in gepauzeerde toestand hersteld.

## Licentie & bronvermelding

[MIT](../../../LICENSE) © ZTOLH

---

Alle details, schermafbeeldingen en technische notities vindt u in [Volledige Chinese documentatie](../../../README.md)

