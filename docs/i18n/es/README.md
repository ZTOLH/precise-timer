[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · **Español** · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer — cronómetro de milisegundos

Un cronómetro de milisegundos para Windows de un solo archivo, portable y sin dependencias. El exe de 11 KB se abre con doble clic y solo requiere .NET Framework 4.x incluido en el sistema.

## Funciones principales

- Visualización de milisegundos (HH:MM:SS.mmm) con Stopwatch de alta precisión, actualizada cada 8 ms
- Iniciar / Pausar / Reanudar sin perder el tiempo acumulado
- Vueltas que muestran el tiempo parcial y el total, con la más reciente arriba
- Reinicio en pausa; guardado automático en timer-data.json al interactuar y al cerrar

## Inicio rápido

Descarga `PreciseTimer.exe` desde [Releases](https://github.com/ZTOLH/precise-timer/releases) y haz doble clic.
Compilar desde el código con el compilador C# integrado de Windows (sin SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Verificación de comportamiento: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (imprime `ALL_CHECKS_PASSED`).

## Requisitos

Windows 10 / 11 (32/64 bits) con .NET Framework 4.x (incluido desde Windows 10 1803).

## Notas

- Los registros se guardan en `timer-data.json` junto al exe; evita carpetas sin permisos de escritura como `C:\Program Files`.
- El tiempo no avanza mientras la ventana está cerrada; al reabrir se restaura en estado de pausa.

## Licencia y créditos

[MIT](../../../LICENSE) © ZTOLH

---

Para detalles completos, capturas y notas técnicas, consulte [Documentación completa en chino](../../../README.md)
