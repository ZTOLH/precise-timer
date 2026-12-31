[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

ነጠላ ፋይል ፣ ተንቀሳቃሲ ፣ ዜሮ-መጠን ሚሊሰከንድ ቆጸራ ሰዓት ንዊንዶውስ። 11 ኪባ exe ብ ድርብ-ክሊክ ይሰርሕ ከምኡ'ውን ዝተሃንጸ.NET Framework 4.x ጥራይ እዩ ዘድልዮ።

## ባህርያት

- ሚሊሰከንድ (HH:MM:SS.mmm) ብኮምፕዩተር / QueryPerformanceCounter ዝተሓገዘ፡ ኣብ 8 ሰከንድ ዝሕደስ
- ብዘይ ምጥፍፋእ ናይ ዝተኣከበ ግዜ ጀምር / ኣቋርጽ / ዳግም ተጀምር
- ናይ ዙር ምዝገባ ንክልቲኡ ግዜን ሓፈሻዊ ግዜን ዘርኢ፣ ኣብ ላዕሊ ዘሎ ሓድሽ ዙር
- ኣብ ግዜ ምቁራጽ ዳግመ-ምቑራጽ፤ ኣብ ግዜ ስጉምቲን ምውጻእን ናብ timer-data.json ብኡ ንብኡ ይዕቅብ

## ቀልጢፍካ ምጅማር

`PreciseTimer.exe` ካብ [Releases](https://github.com/ZTOLH/precise-timer/releases) ዳውንሎድ ግበርን ክልተ ግዜ ጠውቕን።
ነቲ ኣብ Windows C# ዝተሃንጸ ኮምፓይለር ብምጥቃም ካብ ምንጪ ምህናጽ (SDK ኣየድልን):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
ናይ ባህሪ መርመራታት ኣካይዱ፡ `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (`ALL_CHECKS_PASSED` ይሓትም።

## ብቕዓታት

ዊንዶውስ 10 / 11 (32/64-ቢት) ምስ.NET Framework 4.x (ካብ Windows 10 1803 ኣትሒዙ ተኻታቲሉ ኣሎ።

## ትሕዝቶ

- ናይ ላፕ ዳታ ኣብ `timer-data.json` ኣብ ጥቓ እቲ exe እዩ ዝዕቀብ፤ ከም `C:\Program Files` ዝኣመሰሉ ንንባብ ጥራይ ዝኾኑ ፎልደራት ኣወግድ።
- እቲ መስኮት ተዓጽዩ እንከሎ ሰዓት ኣይሰርሕን እዩ፤ ዳግማይ ምኽፋት ነቲ ናይ መወዳእታ ዝተሓለፈ ግዜ ኣብ ደው ዝበለ ኩነታት ይመልሶ።

## ፍቃድ & ክሬዲት

[MIT](../../../LICENSE) © ZTOLH

---

ንዝያዳ ዝርዝር ሓበሬታ፡ ስክሪን ምስረታትን ምሉእ ሰነድን፡ ኣብ [ምሉእ ቀሊል ቻይንኛ README](../../../README.md)

