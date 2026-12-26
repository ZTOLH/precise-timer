[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ልክዕ ግዜ

ንዊንዶውስ ዝምልከት ናይ ሓደ ፋይል፡ ተንቀሳቓሲ፡ ዜሮ-ተወሳሲ ሚሊሰኮንድ ስቶፕ ሰዓት። 11 KB exe ብኽልተ ጠውቑ ይሰርሕ፡ ኣብ ውሽጢ.NET Framework 4.x ጥራይ እዩ ዘድልዮ።

## ባህርያት

- ብ Stopwatch / QueryPerformanceCounter ዝተጎናጸፈ ሚሊሰኮንደዊ መመልከቲ (HH:MM:SS.mmm) ኣብ ነፍሲ ወከፍ 8 ms ዝሕደስ
- ምጅማር / ዕረፍቲ / ብዘይ ውሕስነት ግዜ ዳግም ምጅማር
- ኣብ ናይ ዙር መዝገብ፡ ዝተኸፈለ ግዜን ሓፈሻዊ ግዜን ዝርኢ፡ ኣብ ላዕሊ ዘሎ ሓድሽ ዙር
- ኣብ ዕረፍቲ ከለኻ ዳግም ምቁራጽ; ብገዛእ ርእሱ ናብ timer-data.json ኣብ ተግባራትን ምውጻእ

## ቀልጢፍካ ምጅማር

`PreciseTimer.exe` ካብ [Releases](https://github.com/ZTOLH/precise-timer/releases) ኣውጽእ እሞ ክልተ ግዜ ጠውቕ።
ካብ ምንጪ ብኢንተርነት ዘሎ ኮምፓይለር Windows C# ብምጥቃም ህንጸት (SDK ኣየድልዮምን):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
ኣካይዳዊ መርመራታት ክትገብር፡ `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (`ALL_CHECKS_PASSED`)

## ብቕዓታት

Windows 10 / 11 (32/64-bit) ምስ.NET Framework 4.x (ካብ Windows 10 1803 ኣትሒዙ ተኻይዱ) ።

## ትሕዝቶ

- ዳታታት ላፕ ኣብ `timer-data.json` ኣብ ጥቓ exe ይሓልዩ፣ ከም `C:\Program Files` ዝኣመሰሉ ንንባብ ጥራይ ዝኾኑ ኣቃውማታት ኣይትግበሩ።
- እቲ ሰዓት ነቲ መስኮት ተዓጽዩ ኸሎ ኣይሰርሕን እዩ፣ ዳግማይ ምኽፋቱ ነቲ ኣብ ዕረፍቲ ዝነበረ ናይ መወዳእታ ግዜ ይመልሶ።

## ፍቃድ & ክሬዲት

[MIT](../../../LICENSE) © ZTOLH

---

ንዝያዳ ዝርዝር ሓበሬታ፡ ስክሪን ምስረታትን ምሉእ ሰነድን፡ ኣብ [ምሉእ ቀሊል ቻይንኛ README](../../../README.md)

