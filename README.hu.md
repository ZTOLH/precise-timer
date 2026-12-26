[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · **Magyar** · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# PreciseTimer

Egyetlen fájlból álló, hordozható, függőségmentes ezredmásodperc-stopper Windowsra. A 11 KB-os exe dupla kattintással indul, és csak a beépített .NET Framework 4.x-re van szüksége.

## Fő funkciók

- Ezredmásodperces kijelzés (HH:MM:SS.mmm) Stopwatch / QueryPerformanceCounter alapokon, 8 ms-onként frissítve
- Indítás / Szüneteltetés / Folytatás a felhalmozott idő elvesztése nélkül
- Körök rögzítése részidővel és összidővel, a legújabb kör felül
- Visszaállítás szünetben; automatikus mentés a timer-data.json fájlba műveletekkor és bezáráskor

## Gyors indítás

Töltse le a `PreciseTimer.exe` fájlt a [Releases](https://github.com/ZTOLH/precise-timer/releases) oldalról, és kattintson rá duplán.
Fordítsa forráskódból a Windows beépített C# fordítójával (SDK nem szükséges):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Futtassa a viselkedés-ellenőrzéseket: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (kiírja: `ALL_CHECKS_PASSED`).

## Rendszerkövetelmények

Windows 10 / 11 (32/64 bit) .NET Framework 4.x-szel (a Windows 10 1803 óta beépített).

## Megjegyzések

- A köradatok az exe melletti `timer-data.json` fájlban tárolódnak; kerülje az írásvédett mappákat, például a `C:\Program Files`-t.
- Az óra nem fut, amíg az ablak be van zárva; újranyitáskor a legutóbbi eltelt idő szüneteltetett állapotban áll vissza.

## Licenc és köszönetnyilvánítás

[MIT](LICENSE) © ZTOLH

---

A részletekért, képernyőképekért és műszaki megjegyzésekért lásd [Teljes kínai dokumentáció](README.md)

