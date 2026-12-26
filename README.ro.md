[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · **Română** · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# PreciseTimer

Un cronometru portabil cu rezoluție la milisecunde, într-un singur fișier și fără dependențe pentru Windows. Executabilul de 11 KB se deschide cu dublu clic și necesită doar .NET Framework 4.x inclus în sistem.

## Funcții principale

- Afișare la milisecunde (HH:MM:SS.mmm) bazată pe Stopwatch / QueryPerformanceCounter, actualizată la fiecare 8 ms
- Pornire / Pauză / Reluare fără pierderea timpului acumulat
- Înregistrare de tururi cu timp parțial și timp total, cel mai recent tur sus
- Resetare în pauză; salvare automată în timer-data.json la acțiuni și la închidere

## Pornire rapidă

Descarcă `PreciseTimer.exe` de la [Releases](https://github.com/ZTOLH/precise-timer/releases) și dă dublu clic.
Construiește din surse cu compilatorul C# încorporat în Windows (nu este nevoie de SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Rulează verificările de comportament: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (afișează `ALL_CHECKS_PASSED`).

## Cerințe de sistem

Windows 10 / 11 (32/64-bit) cu .NET Framework 4.x (inclus începând cu Windows 10 1803).

## Note

- Datele tururilor se salvează în `timer-data.json` lângă exe; evită folderele numai pentru citire precum `C:\Program Files`.
- Ceasul nu rulează cât timp fereastra este închisă; la redeschidere se restaurează ultimul timp scurs în stare de pauză.

## Licență și credite

[MIT](LICENSE) © ZTOLH

---

Pentru detalii complete, capturi de ecran și note tehnice, consultați [Documentație completă în chineză](README.md)

