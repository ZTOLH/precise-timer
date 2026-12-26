[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · **Norsk bokmål** · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# PreciseTimer

En enkeltfil, portabel millisekundstoppklokke uten avhengigheter for Windows. Den 11 KB store exe-filen startes med dobbeltklikk og krever bare den innebygde .NET Framework 4.x.

## Hovedfunksjoner

- Millisekundvisning (HH:MM:SS.mmm) drevet av Stopwatch / QueryPerformanceCounter, oppdateres hvert 8. ms
- Start / Pause / Fortsett uten tap av akkumulert tid
- Runderegistrering med både deltid og totaltid, nyeste runde øverst
- Nullstill under pause; automatisk lagring til timer-data.json ved handlinger og avslutning

## Hurtigstart

Last ned `PreciseTimer.exe` fra [Releases](https://github.com/ZTOLH/precise-timer/releases) og dobbeltklikk.
Bygg fra kildekoden med Windows' innebygde C#-kompilator (ingen SDK nødvendig):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Kjør atferdskontroller: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (skriver ut `ALL_CHECKS_PASSED`).

## Systemkrav

Windows 10 / 11 (32/64-bit) med .NET Framework 4.x (innebygd siden Windows 10 1803).

## Merknader

- Rundedata lagres i `timer-data.json` ved siden av exe-filen; unngå skrivebeskyttede mapper som `C:\Program Files`.
- Klokken går ikke mens vinduet er lukket; ved gjenåpning gjenopprettes siste forløpne tid i pauset tilstand.

## Lisens og kredittering

[MIT](LICENSE) © ZTOLH

---

Alle detaljer, skjermbilder og tekniske notater finner du i [Fullstendig kinesisk dokumentasjon](README.md)

