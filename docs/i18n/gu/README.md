[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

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

સંપૂર્ણ વિગતો, સ્ક્રીનશોટ અને તકનીકી ટિપ્પણીઓ માટે જુઓ [સંપૂર્ણ ચીની દસ્તાવેજીકરણ](../../../README.md)

