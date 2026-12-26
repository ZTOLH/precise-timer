[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer — Kronometro Presiso

Kronometro de milisegundos para Windows, de un solo archivo, sin instalasion i sin dependensias. El exe de 11 KB se abre kon doble klik i solo nesesita.NET Framework 4.x.

## Karakteristikas

- Vista en milisegundos (HH:MM:SS.mmm) kon Stopwatch de alta presision, aktualisada kada 8 ms
- Empiesar / Pausar / Kontinuar sin perder el tyempo akumulado
- Vueltas kon tyempo parcial i total, la ultima vuelta arriba
- Reinicio durante pausa; guarda timer-data.json al operar i al serrar

## Empieso Rapido

Descargar `PreciseTimer.exe` de [Releases](https://github.com/ZTOLH/precise-timer/releases) i açer doble klik.
Konstruir desde el kodigo fuente (kon csc.exe de Windows, sin SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Verifikasion: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (muestra `ALL_CHECKS_PASSED`).

## Rekizitos

Windows 10 / 11 (32/64 bit) kon.NET Framework 4.x.

## Notas

- `timer-data.json` se guarda al lado del exe; no lo pongas en `C:\Program Files` sin permiso de eskritura.
- Mientras la ventana esta serrada no konta el tyempo; alabra en estado de pausa.

## Lisensia i Rekonosimiento

[MIT](../../../LICENSE) © ZTOLH

---

Para mas detalyos, imajes i dokumentasion kompleta, mirar el [README Kompleto en Chino Simplifikado](../../../README.md)

