[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Un reloxo portátil de un ficheiro, sen dependencias, para medir milisegundos no Windows. O exe de 11 KB execútese cando se dobra e só precisa do Framework.NET 4.x integrado.

## Características

- Mostraxe en milisegundos (HH:MM:SS.mmm) baseado en Stopwatch / QueryPerformanceCounter, actualizado cada 8 ms
- Comezar / pausar / reaniciar sen perda do tempo acumulado
- Registro de lapsos que mostra tanto o tempo de cada intervalo como o tempo total, o último lapo no tope
- Reiniciar mentres está pausado; garda automaticamente nos datos do reloxo (timer-data.json) cando se realizan accións ou se sae

## Comezo rápido

Descarga `PreciseTimer.exe` desde [Releases](https://github.com/ZTOLH/precise-timer/releases) e dobra-o.
Compilar a partir da fonte usando o compilador C# integrado de Windows (non é necesario un SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Executar checos de comportamento: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (imprime `ALL_CHECKS_PASSED`).

## Requisitos

Windows 10 / 11 (32/64 bits) con Framework.NET 4.x (incluído desde Windows 10 1803).

## Notas

- Os datos dos lapsos gardan en `timer-data.json` ao lado do exe; evita carpetas de só leitura como `C:\Program Files`.
- O reloxo non funciona cando a xanela está fechada; ao abrir de novo, restaura o tempo transcurrido na situación pausada.

## Licencias e créditos

[MIT](../../../LICENSE) © ZTOLH

---

Para máis detalles, capturas de pantalla e documentación completa, consulte o [Completo README en chino simplificado](../../../README.md)

