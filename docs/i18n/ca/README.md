[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Un cronòmetre de mil·lisegons d'un sol fitxer, portàtil i de dependència zero per a Windows. L'exe d'11 KB s'executa fent doble clic i només necessita el.NET Framework 4.x integrat.

## Característiques

- Pantalla de mil·lisegons (HH:MM:SS.mmm) alimentada per Stopwatch/QueryPerformanceCounter, actualitzada cada 8 ms
- Inici / Pausa / Reprèn sense pèrdua de temps acumulat
- Enregistrament de volta que mostra tant el temps parcial com el temps total, la volta més recent a la part superior
- Restableix mentre està en pausa; desa automàticament a timer-data.json a les accions i surt

## Un començament ràpid

Baixeu `PreciseTimer.exe` de [Versions](https://github.com/ZTOLH/precise-timer/releases) i feu-hi doble clic.
Creeu des de la font mitjançant el compilador C# de Windows integrat (no cal SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Executeu comprovacions de comportament: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (imprimeix `ALL_CHECKS_PASSED`).

## Requisits

Windows 10/11 (32/64 bits) amb.NET Framework 4.x (inclòs des de Windows 10 1803).

## Notes

- Les dades de la volta s'emmagatzemen a `timer-data.json` al costat de l'exe; eviteu carpetes de només lectura com `C:\Program Files`.
- El rellotge no funciona mentre la finestra està tancada; la reobertura restaura l'últim temps transcorregut en estat de pausa.

## Licència i crèdits

[MIT](../../../LICENSE) © ZTOLH

---

Per més detalls, captures d'escrí i documentació completa, consulteu el [Completa lectura simplificada xinesa](../../../README.md)

