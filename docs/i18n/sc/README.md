[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Unu cronometru de unu file, portàbile e de dipendèntzia zero pro Windows. Su 11 KB exe currat cun clicare duos e bisòngiat solu su.NET Framework 4.x integradu.

## Caraterìsticas

- Display de milisegundos (HH:MM:SS.mmm) alimentadu dae Stopwatch / QueryPerformanceCounter, aggiornadu a cada 8 ms
- Comintzare / Pausa / Rise cun sena pèrdida de tempus acumuladu
- Is registratziones de su giru chi mostrant siat su tempus divididu siat su tempus totale, su prus nou giru in cima
- Reset cando est in pausa; automaticamente salvat a timer-data.json subra sas atziones e sa sortida

## Comintzu de s'isperimentu

Tzigaiat `PreciseTimer.exe` dae [Rilassiones](https://github.com/ZTOLH/precise-timer/releases) e cliccat a duos.
Custruire dae sa fonte impreende su compilatore integradu de Windows C# (non est netzessàriu SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Implementare controlos de cumportamentu: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (imprentat `ALL_CHECKS_PASSED`).

## Requisitos

Windows 10 / 11 (32/64-bit) cun.NET Framework 4.x (incùdidu dae su Windows 10 1803).

## Notas

- Sos datos de lap sunt isturados in `timer-data.json` a curtzu a s'exe; evitare carpetas pro lèghere solu comente a `C:\Program Files`.
- S'oràriu non currat mentras sa finestra est serrada; s'abertura torrat a torrare a fàghere su tempus passadu in istadu de pausa.

## Licèntzia e creditos

[MIT](../../../LICENSE) © ZTOLH

---

Pro prus detàllios, iscranes e documentatzione cumpleta, agatare su [Completa Lìtera de su chinesu simplificadu](../../../README.md)

