[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Un cronometro di millisecondi di dipendenza zero, portatile, unicu file per Windows. L'exe 11 KB corre nantu à doppiu clic è solu bisognu di u.NET Framework integratu 4.x.

## Carattiristichi

- Display in millisecondi (HH:MM:SS.mmm) alimentatu da Stopwatch / QueryPerformanceCounter, rinfrescatu ogni 8 ms
- Start / Pause / Riprende senza perdita di tempu accumulatu
- Registrazione di volta chì mostra u tempu split è u tempu tutale, a volta più recente in cima
- Resettate in pausa; salva automaticamente in timer-data.json nantu à l'azzioni è esce

## Avviu rapidu

Scaricate `PreciseTimer.exe` da [Releases](https://github.com/ZTOLH/precise-timer/releases) è fate un doppiu clic.
Custruite da a fonte utilizendu u compilatore C# integratu di Windows (senza SDK necessariu):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Eseguite cuntrolli di cumportamentu: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (stampa `ALL_CHECKS_PASSED`).

## Riquisiti

Windows 10 / 11 (32/64-bit) cù.NET Framework 4.x (cumpresu da Windows 10 1803).

## Note

- I dati Lap sò guardati in `timer-data.json` accantu à l'exe; evitari cartulare di sola lettura cum'è `C:\Program Files`.
- U clock ùn corre mentre a finestra hè chjusa; a riapertura restaurà l'ultimu tempu trascorsu in u statu di pausa.

## Licenza e crediti

[MIT](../../../LICENSE) © ZTOLH

---

Pi cchiù dettagghi, screenshots e documentazzioni cumpleta, vidi u situ web di [README Cinisi Simplificatu Completu](../../../README.md)

