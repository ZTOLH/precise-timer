[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Un cronómetro de milisegundos dun só ficheiro, portátil e de dependencia cero para Windows. O exe de 11 KB execútase con dobre clic e só necesita o.NET Framework 4.x integrado.

## Características

- Pantalla de milisegundos (HH:MM:SS.mmm) impulsada por Stopwatch/QueryPerformanceCounter, actualizada cada 8 ms
- Inicio / Pausa / Retomar sen perda de tempo acumulado
- Gravación da volta que mostra o tempo parcial e o tempo total, a volta máis recente na parte superior
- Restablecer mentres está en pausa; garda automaticamente en timer-data.json nas accións e sae

## Comezo rápido

Descarga `PreciseTimer.exe` desde [Versións](https://github.com/ZTOLH/precise-timer/releases) e fai dobre clic nel.
Construír desde o código fonte usando o compilador C# de Windows integrado (non se precisa SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Executa comprobacións de comportamento: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (imprime `ALL_CHECKS_PASSED`).

## Requisitos

Windows 10/11 (32/64 bits) con.NET Framework 4.x (incluído desde Windows 10 1803).

## Notas

- Os datos da volta gárdanse en `timer-data.json` xunto ao exe; evite cartafoles de só lectura como `C:\Program Files`.
- O reloxo non funciona mentres a fiestra está pechada; a reapertura restablece o último tempo transcorrido no estado de pausa.

## Licencias e créditos

[MIT](../../../LICENSE) © ZTOLH

---

Para máis detalles, capturas de pantalla e documentación completa, consulte o [Completo README en chino simplificado](../../../README.md)

