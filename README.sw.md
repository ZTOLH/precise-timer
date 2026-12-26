[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · **Kiswahili** · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# PreciseTimer — Kipima Muda cha Milisekunde Sahihi

Kipima muda cha milisekunde cha faili moja, kinachobebeka, bila utegemezi kwa Windows. Faili ya exe ya KB 11 hufanya kazi kwa kubofya mara mbili na inahitaji tu .NET Framework 4.x iliyojengwa kwenye mfumo.

## Vipengele Vikuu

- Onyesho la milisekunde (HH:MM:SS.mmm) linalotumia Stopwatch / QueryPerformanceCounter, husasishwa kila 8 ms
- Anza / Sitisha / Endelea bila kupoteza muda uliokusanywa
- Kurekodi mizunguku huonyesha muda wa sehemu na jumla kwa wakati mmoja, mzunguko mpya zaidi juu
- Weka upya ukiwa umesimamishwa; huhifadhi kiotomatiki kwenye timer-data.json wakati wa vitendo na kufunga

## Kuanza Haraka

Pakua `PreciseTimer.exe` kutoka [Releases](https://github.com/ZTOLH/precise-timer/releases) na ubofye mara mbili.
Jenga kutoka chanzo kwa kikusanya C# kilichojengwa kwenye Windows (hakuna SDK inahitajika):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Jaribu tabia: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (huchapisha `ALL_CHECKS_PASSED`).

## Mahitaji ya Mfumo

Windows 10 / 11 (biti 32/64) yenye .NET Framework 4.x (imejumuishwa toka Windows 10 1803).

## Maelezo

- Data ya mizunguku huhifadhiwa kwenye `timer-data.json` karibu na exe; epuka folda za kusoma tu kama `C:\Program Files`.
- Saa haizimi wakati dirisha limefungwa; ukifungua tena hurudisha muda wa mwisho katika hali ya kusimamishwa.

---

Kwa maelezo yote, picha za skrini na maelezo ya kiufundi, angalia [Nyaraka kamili kwa Kichina](README.md)

