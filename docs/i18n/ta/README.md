[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer — மில்லி விநாடி துல்லிய நேரக்காட்டி

Windows-க்கான ஒற்றைக் கோப்பு, எடுத்துச்செல்லக்கூடிய, சார்பற்ற மில்லி விநாடி நிறுத்துக்காட்டி. 11 KB exe இருமுறை அழுத்தினால் இயங்கும்; கணினியிலுள்ள .NET Framework 4.x மட்டுமே தேவை.

## முக்கிய அம்சங்கள்

- Stopwatch / QueryPerformanceCounter அடிப்படையிலான மில்லி விநாடி காட்சி (HH:MM:SS.mmm), ஒவ்வொரு 8 ms-க்கும் புதுப்பிக்கப்படும்
- தொடங்கு / இடைநிறுத்து / தொடரவும்; இடைநிறுத்திய பின் சேர்ந்த நேரம் இழக்கப்படாது
- சுற்றுப் பதிவு பிரிவு நேரத்தையும் மொத்த நேரத்தையும் ஒன்றாகக் காட்டும், புதிய சுற்று மேலே
- இடைநிறுத்த நிலையில் மீட்டமை; ஒவ்வொரு செயலிலும் மூடும்போதும் timer-data.json-க்கு தானியங்கி சேமிப்பு

## விரைவுத் தொடக்கம்

[Releases](https://github.com/ZTOLH/precise-timer/releases) இலிருந்து `PreciseTimer.exe` பதிவிறக்கி இருமுறை அழுத்தவும்.
Windows-இன் உள்ளமை C# தொகுப்பியைப் பயன்படுத்தி மூலத்திலிருந்து உருவாக்கவும் (SDK தேவையில்லை):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
செயல்முறை சோதனை: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (`ALL_CHECKS_PASSED` அச்சிடும்).

## கணினி தேவைகள்

.NET Framework 4.x உடன் Windows 10 / 11 (32/64-பிட்; Windows 10 1803 முதல் உள்ளமை).

## குறிப்புகள்

- சுற்றுத் தரவு exe அருகே `timer-data.json`-இல் சேமிக்கப்படும்; `C:\Program Files` போன்ற வாசிப்பு-மட்டும் கோப்புறைகளைத் தவிர்க்கவும்.
- சாளரம் மூடியிருக்கும்போது கடிகாரம் இயங்காது; மீண்டும் திறந்தால் கடைசி நேரம் இடைநிறுத்த நிலையில் மீட்கப்படும்.

---

முழு விவரங்கள், திரைச் சித்திரங்கள் மற்றும் தொழில்நுட்ப குறிப்புகளுக்கு பார்க்கவும் [முழு சீன ஆவணம்](../../../README.md)

