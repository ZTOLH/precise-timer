[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · **తెలుగు** · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# PreciseTimer — మిల్లీసెకన్ల ఖచ్చితమైన టైమర్

Windows కోసం ఒకే ఫైల్, పోర్టబుల్, ఎటువంటి డిపెండెన్సీ లేని మిల్లీసెకన్ల స్టాప్‌వాచ్. 11 KB exe డబుల్-క్లిక్‌కే నడుస్తుంది మరియు సిస్టమ్‌లోని .NET Framework 4.x మాత్రమే అవసరం.

## ముఖ్య లక్షణాలు

- Stopwatch / QueryPerformanceCounter ఆధారిత మిల్లీసెకన్ల ప్రదర్శన (HH:MM:SS.mmm), ప్రతి 8 ms కి refreshes
- స్టార్ట్ / పాజ్ / రెజ్యూమ్; పాజ్ తర్వాత చేరిన సమయం పోదు
- ల్యాప్ రికార్డ్‌లో స్ప్లిట్ సమయం, మొత్తం సమయం రెండూ కనిపిస్తాయి, కొత్త ల్యాప్ పైన
- పాజ్ స్థితిలో రీసెట్; ప్రతి చర్యకు మరియు మూసివేతకు timer-data.json లోకి ఆటోమేటిక్‌గా భద్రపరుస్తుంది

## త్వరిత ప్రారంభం

[Releases](https://github.com/ZTOLH/precise-timer/releases) నుండి `PreciseTimer.exe` డౌన్‌లోడ్ చేసి డబుల్-క్లిక్ చేయండి.
Windows లోని C# కంపైలర్‌తో సోర్స్ నుండి బిల్డ్ చేయండి (SDK అవసరం లేదు):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
ప్రవర్తన తనిఖీ: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (`ALL_CHECKS_PASSED` ప్రింట్ అవుతుంది).

## సిస్టమ్ అవసరాలు

.NET Framework 4.x తో Windows 10 / 11 (32/64-బిట్; Windows 10 1803 నుండి అంతర్నిర్మిత).

## గమనికలు

- ల్యాప్ డేటా exe పక్కన `timer-data.json` లో ఉంటుంది; `C:\Program Files` వంటి కేవలం-చదవడానికి మాత్రమే ఫోల్డర్లను నివారించండి.
- విండో మూసివేసి ఉంటే గడియారం నడవదు; తిరిగి తెరిచినప్పుడు చివరి చేరిన సమయం పాజ్ స్థితిలో తిరిగి వస్తుంది.

---

పూర్తి వివరాలు, స్క్రీన్‌షాట్లు మరియు సాంకేతిక గమనికల కోసం చూడండి [పూర్తి చైనీస్ డాక్యుమెంటేషన్](README.md)

