[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · **ગુજરાતી** · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# PreciseTimer — ચોક્કસ મિલિસેકન્ડ ટાઈમર

Windows માટે એક જ ફાઈલ, પોર્ટેબલ, કોઈપણ નિર્ભરતા વગરનું મિલિસેકન્ડ સ્ટોપવોચ. 11 KB નો exe ડબલ-ક્લિકથી ચાલે છે અને ફક્ત સિસ્ટમમાં રહેલા .NET Framework 4.x ની જરૂર પડે છે.

## મુખ્ય સુવિધાઓ

- Stopwatch / QueryPerformanceCounter આધારિત મિલિસેકન્ડ ડિસ્પ્લે (HH:MM:SS.mmm), દર 8 ms એ અપડેટ
- શરૂ / થોભો / ફરી શરૂ; થોભ્યા પછી એકઠો થયેલો સમય ખોવાતો નથી
- લેપ નોંધમાં સ્પ્લિટ સમય અને કુલ સમય બંને દેખાય, નવીનતમ લેપ ટોચ પર
- થોભેલી સ્થિતિમાં રીસેટ; દરેક ક્રિયા અને બંધ કરતી વખતે timer-data.json માં આપમેળે સાચવે

## ઝડપી શરૂઆત

[Releases](https://github.com/ZTOLH/precise-timer/releases) પરથી `PreciseTimer.exe` ડાઉનલોડ કરો અને ડબલ-ક્લિક કરો.
Windows ના અંતernals C# કમ્પાઈલરથી સ્ત્રોતમાંથી બનાવો (SDK ની જરૂર નથી):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
વર્તન તપાસો: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (`ALL_CHECKS_PASSED` છાપે છે).

## સિસ્ટમ આવશ્યકતાઓ

.NET Framework 4.x સાથે Windows 10 / 11 (32/64-બિટ; Windows 10 1803 થી અંતર્નિર્મિત).

## નોંધો

- લેપ ડેટા exe ની બાજુમાં `timer-data.json` માં રહે છે; `C:\Program Files` જેવા ફક્ત-વાંચનીય ફોલ્ડર ટાળો.
- વિન્ડો બંધ હોય ત્યારે ઘડિયાળ ચાલતી નથી; ફરી ખોલવાથી છેલ્લો એકઠો સમય થોભેલી સ્થિતિમાં પાછો આવે છે.

---

સંપૂર્ણ વિગતો, સ્ક્રીનશોટ અને તકનીકી ટિપ્પણીઓ માટે જુઓ [સંપૂર્ણ ચીની દસ્તાવેજીકરણ](README.md)

