[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Un cronòmetre de millisegondas de dependéncia zèro, portable, d'un sol fichièr per Windows. L'exe de 11 KB fonciona amb un doble clic e a pas besonh que del.NET Framework 4.x incorporat.

## Caracteristicas

- Afichatge de millisegondas (HH:MM:SS.mmm) alimentat per un cronòmetre / Comptador de performància de requèsta, actualizat cada 8 ms
- Començar / Pausar / Reprene sens pèrda de temps acumulat
- Enregistrament de torn mostrant a l'encòp lo temps partejat e lo temps total, lo torn mai recent en naut
- Reïnicializar en pausa; auto-enregistra sus timer-data.json sus las accions e sortir

## Començament rapid

Telecargatz `PreciseTimer.exe` dempuèi [Releases](https://github.com/ZTOLH/precise-timer/releases) e fasètz un doble clic sus el.
Bastir dempuèi la font en utilizant lo compilator Windows C# incorporat (pas de SDK requerit):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Executar de contraròtles de comportament: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (imprimís `ALL_CHECKS_PASSED`).

## Requèstas

Windows 10 / 11 (32/64-bit) amb.NET Framework 4.x (inclús dempuèi Windows 10 1803).

## Notas

- Las donadas de torn son emmagazinadas dins `timer-data.json` a costat de l'exe; evitatz los dorsièrs en lectura sola coma `C:\Program Files`.
- Lo relòtge fonciona pas del temps que la fenèstra es barrada; la redobertura restablís lo darrièr temps passat en estat de pausa.

## Licéncia e credits

[MIT](../../../LICENSE) © ZTOLH

---

Per mai de detalhs, caps d'escrans e documentacion complèta, véder lo [Completa README chinesa simplificada](../../../README.md)

