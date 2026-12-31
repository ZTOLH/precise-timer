[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Tempus pretzisu

Unu cronometru a millisegundos, portàbile e sena dipendèntzia pro Windows.

## Caraterìsticas

- Mostra de millisegundos (HH:MM:SS.mmm) alimentadu dae Stopwatch / QueryPerformanceCounter, agiornadu ogni 8 ms
- Acomintzare / Mòrtire / Torrare a cumintzare sena pèrdida de tempus acumuladu
- Registratzione de su giru chi mustrat siat su tempus divididu siat su tempus totale, cun s'ùrtimu giru in subra
- Torra a impostare cando est in pausa; sarvat automàticu pro timer-data.json in sas atziones e s'essida

## Comintzu de s'isperimentu

Iscarrigade `PreciseTimer.exe` dae [Releases] ((https://github.com/ZTOLH/precise-timer/releases) e faghide unu doppiu clic subra de issu.
Creare dae su còdighe de orìgine impreende su compiladore integradu in Windows C# (no est netzessàriu SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Esecutade sos controllos de cumportamentu: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (istampat `ALL_CHECKS_PASSED`).

## Requisitos

Windows 10 / 11 (32/64-bit) cun.NET Framework 4.x (includidu dae Windows 10 1803).

## Notas

- Sos datos de su percursu sunt memorizados in `timer-data.json` a curtzu de s'exe; evitade sas carpetas pro sola letura comente `C:\Program Files`.
- Su relogiu no funtzionat cando sa ventana est serrada; abèrrere torrat s'ùrtimu tempus coladu in istadu de pausa.

## Licèntzia e creditos

[MIT](../../../LICENSE) © ZTOLH

---

Pro prus detàllios, iscranes e documentatzione cumpleta, agatare su [Completa Lìtera de su chinesu simplificadu](../../../README.md)

