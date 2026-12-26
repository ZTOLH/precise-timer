[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · **Filipino** · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# PreciseTimer

Isang file, portable na millisecond stopwatch na walang dependencies para sa Windows. Ang 11 KB exe ay bubuksan sa dobleng click at nangangailangan lamang ng built-in na .NET Framework 4.x.

## Mga Pangunahing Tampok

- Millisecond display (HH:MM:SS.mmm) gamit ang Stopwatch / QueryPerformanceCounter, nagre-refresh bawat 8 ms
- Simulan / I-pause / Ipagpatuloy nang hindi nawawala ang naipong oras
- Pag-record ng lap na may split time at total time, pinakabagong lap sa itaas
- I-reset habang naka-pause; awtomatikong nagse-save sa timer-data.json sa mga aksyon at pagsara

## Mabilis na Pagsisimula

I-download ang `PreciseTimer.exe` mula sa [Releases](https://github.com/ZTOLH/precise-timer/releases) at i-double click.
I-build mula sa source gamit ang built-in C# compiler ng Windows (hindi kailangan ang SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Patakbuhin ang behavioral checks: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (nagpi-print ng `ALL_CHECKS_PASSED`).

## Mga Kinakailangan sa System

Windows 10 / 11 (32/64-bit) na may .NET Framework 4.x (kasama simula Windows 10 1803).

## Mga Tala

- Ang data ng lap ay naka-save sa `timer-data.json` katabi ng exe; iwasan ang read-only na folder gaya ng `C:\Program Files`.
- Hindi tumatakbo ang orasan habang sarado ang window; kapag muling binuksan, naibabalik ang huling oras sa paused state.

## Lisensya at Kredito

[MIT](LICENSE) © ZTOLH

---

Para sa buong detalye, screenshot at teknikal na tala, tingnan ang [Buong dokumentasyong Tsino](README.md)

