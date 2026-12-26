[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · **Dansk** · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# PreciseTimer

En enkeltfil, bærbar millisekund-stopur uden afhængigheder til Windows. Den 11 KB store exe startes med dobbeltklik og kræver kun den indbyggede .NET Framework 4.x.

## Hovedfunktioner

- Millisekundvisning (HH:MM:SS.mmm) drevet af Stopwatch / QueryPerformanceCounter, opdateres hvert 8. ms
- Start / Pause / Fortsæt uden tab af akkumuleret tid
- Omgangsregistrering med både deltid og totaltid, nyeste omgang øverst
- Nulstil under pause; automatisk gem til timer-data.json ved handlinger og lukning

## Hurtig start

Download `PreciseTimer.exe` fra [Releases](https://github.com/ZTOLH/precise-timer/releases) og dobbeltklik.
Byg fra kildekoden med Windows' indbyggede C#-compiler (ingen SDK nødvendig):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Kør adfærdskontroller: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (udskriver `ALL_CHECKS_PASSED`).

## Systemkrav

Windows 10 / 11 (32/64-bit) med .NET Framework 4.x (indbygget siden Windows 10 1803).

## Noter

- Omgangsdata gemmes i `timer-data.json` ved siden af exe; undgå skrivebeskyttede mapper som `C:\Program Files`.
- Uret kører ikke, mens vinduet er lukket; ved genåbning gendannes seneste forløbne tid i pauset tilstand.

## Licens og kreditering

[MIT](LICENSE) © ZTOLH

---

Alle detaljer, skærmbilleder og tekniske noter finder du i [Fuld kinesisk dokumentation](README.md)

