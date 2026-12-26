[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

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

పూర్తి వివరాలు, స్క్రీన్‌షాట్లు మరియు సాంకేతిక గమనికల కోసం చూడండి [పూర్తి చైనీస్ డాక్యుమెంటేషన్](../../../README.md)

