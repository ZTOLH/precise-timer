[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · **Español** · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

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

[MIT](LICENSE) © ZTOLH

---

Para detalles completos, capturas y notas técnicas, consulte [Documentación completa en chino](README.md)
