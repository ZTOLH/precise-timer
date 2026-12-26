[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Un reloxo de parada de milisegundos de dependencia cero para Windows.

## Características

- Display de milisegundos (HH:MM:SS.mmm) con controlador de performance / stopwatch, actualizado cada 8 ms
- Inicio / Pausa / Reinicio sen perda de tempo acumulado
- Gravación da volta mostrando tanto tempo dividido como tempo total, última volta no topo
- Reset durante a pausa; salva automáticamente para timer-data.json sobre as accións e saída

## Comezo rápido

Descargue `PreciseTimer.exe` desde [Releases](https://github.com/ZTOLH/precise-timer/releases) e fai un dobre clic.
Construír a partir da fonte usando o compilador C# de Windows incorporado (non se require SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Realizar control de comportamento: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (imprimir `ALL_CHECKS_PASSED`).

## Requisitos

Windows 10 / 11 (32/64-bit) con.NET Framework 4.x (incluído desde Windows 10 1803).

## Notas

- Os datos de lap son almacenados en `timer-data.json` ao lado do exe; evite pastas só para lectura como `C:\Program Files`.
- O reloxo non funciona mentres a ventá está pechada; reabrir restaurar o último tempo transcurrido en estado de pausa.

## Licencias e créditos

[MIT](../../../LICENSE) © ZTOLH

---

Para máis detalles, capturas de pantalla e documentación completa, consulte o [Completo README en chino simplificado](../../../README.md)

