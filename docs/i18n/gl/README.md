[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Un cronómetro de milisegundos, portátil e sen dependencia para Windows.

## Características

- Emisor de milisegundos (HH:MM:SS.mmm) con Stopwatch / QueryPerformanceCounter, actualizado cada 8 ms
- Inicio / Pausa / Reanudación sen perda de tempo acumulado
- Gravación da volta mostrando tanto o tempo dividido como o tempo total, a volta máis recente na parte superior
- Reiniciar mentres está en pausa; salva automaticamente a timer-data.json nas accións e saída

## Comezo rápido

Descarga `PreciseTimer.exe` de [Releases](https://github.com/ZTOLH/precise-timer/releases) e fai doble clic nel.
Construír a partir do código fonte usando o compilador Windows C# incorporado (sen necesidade de SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Executar comprobacións de comportamento: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (imprime `ALL_CHECKS_PASSED`).

## Requisitos

Windows 10 / 11 (32/64 bits) con.NET Framework 4.x (incluído desde Windows 10 1803).

## Notas

- Os datos de lap son almacenados en `timer-data.json` ao lado do exe; evite carpetas de só lectura como `C:\Program Files`.
- O reloxo non funciona mentres a fiestra está pechada; reabrir restablece o último tempo transcurrido en estado de pausa.

## Licencias e créditos

[MIT](../../../LICENSE) © ZTOLH

---

Para máis detalles, capturas de pantalla e documentación completa, consulte o [Completo README en chino simplificado](../../../README.md)

