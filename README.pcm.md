[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · **Nigerian Pidgin** · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# PreciseTimer — Millisecond Stopwatch Wey Dey Exact

One single-file, portable, zero-dependency millisecond stopwatch for Windows. Di 11 KB exe just dey run when you double-click am, and e only need di .NET Framework 4.x wey Windows already get.

## Di Main Thing Dem

- E dey show millisecond (HH:MM:SS.mmm) with Stopwatch / QueryPerformanceCounter, e dey refresh every 8 ms
- Start / Pause / Resume — when you pause, di time wey don collect no go lost
- Lap record dey show both split time and total time, di newest lap dey top
- You fit reset while e dey paused; e dey auto-save to timer-data.json whenever you do something and when you close am

## How to Start Am Quick

Download `PreciseTimer.exe` from [Releases](https://github.com/ZTOLH/precise-timer/releases) and double-click am.
Build am from source with di C# compiler wey Windows already get (you no need SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Check how e dey behave: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (e go print `ALL_CHECKS_PASSED`).

## Wetin You Need

Windows 10 / 11 (32/64-bit) with .NET Framework 4.x (e dey come inside Windows from 10 1803).

## Take Note

- Lap data dey stay inside `timer-data.json` right beside di exe; no put am for read-only folder like `C:\Program Files`.
- Di clock no dey count when you close di window; when you open am again, e go bring back di last elapsed time paused.

---

For all di details, screenshots and technical notes, check [Full Chinese Doc](README.md)

