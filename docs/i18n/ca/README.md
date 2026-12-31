[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Un rellotge de milisegons en un fitxer, portàtil i sense dependències per a Windows. L'executable de 11 KB es pot executar amb un doble clic i només necessita el Framework.NET 4.x integrat.

## Característiques

- Mostrat en milisegons (HH:MM:SS.mmm) basat en Stopwatch / QueryPerformanceCounter, actualitzat cada 8 ms
- Iniciar / pausar / continuar sense pèrdua de temps acumulat
- Registre de laps que mostra tant el temps de cada segment com el total, amb el laps més recent al davant
- Resetear mentre està pausat; es desa automàticament a timer-data.json en accions i sortida

## Un començament ràpid

Baixa `PreciseTimer.exe` des de [Releases](https://github.com/ZTOLH/precise-timer/releases) i fes un doble clic sobre ell.
Compila de font utilitzant el compilador C# integrat de Windows (sense necessitat d'SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Executa comprovacions de comportament: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (imprimeix `ALL_CHECKS_PASSED`).

## Requisits

Windows 10 / 11 (32/64 bits) amb Framework.NET 4.x (inclòs des de Windows 10 1803).

## Notes

- Los dades del laps es guarden a `timer-data.json` al costat de l'executable; evita carpetes de lectura solament com `C:\Program Files`.
- El rellotge no funciona quan la finestra està tancada; obrir-la de nou restaura el temps acumulat en estat pausat.

## Licència i crèdits

[MIT](../../../LICENSE) © ZTOLH

---

Per més detalls, captures d'escrí i documentació completa, consulteu el [Completa lectura simplificada xinesa](../../../README.md)

