[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · **Български** · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# PreciseTimer

Еднофайлов преносим милисекунден хронометър без зависимости за Windows. Изпълнимият файл от 11 KB се стартира с двойно щракване и изисква само вградения .NET Framework 4.x.

## Основни функции

- Милисекунден дисплей (HH:MM:SS.mmm) на база Stopwatch / QueryPerformanceCounter, обновяван на всеки 8 ms
- Старт / Пауза / Продължаване без загуба на натрупаното време
- Запис на обиколки с междинно и общо време, най-новата обиколка отгоре
- Нулиране при пауза; автоматично запазване в timer-data.json при действия и затваряне

## Бърз старт

Изтеглете `PreciseTimer.exe` от [Releases](https://github.com/ZTOLH/precise-timer/releases) и щракнете два пъти.
Компилирайте от изходния код с вградения C# компилатор на Windows (не е нужен SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Изпълнете проверките на поведението: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (отпечатва `ALL_CHECKS_PASSED`).

## Системни изисквания

Windows 10 / 11 (32/64-битов) с .NET Framework 4.x (вграден от Windows 10 1803).

## Бележки

- Данните за обиколките се пазят в `timer-data.json` до exe файла; избягвайте папки само за четене като `C:\Program Files`.
- Часовникът не тича, докато прозорецът е затворен; при повторно отваряне се възстановява последното изтекло време в пауза.

## Лиценз и признание

[MIT](LICENSE) © ZTOLH

---

За всички подробности, екранни снимки и технически бележки вижте [Пълна документация на китайски](README.md)

