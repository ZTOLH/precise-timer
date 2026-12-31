[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

ཝིན་ཌོ་ཡི་ཆེད་དུ་གློག་རྡུལ་གཅིག་དང་འབྲེལ་བའི་སྐར་མ་ཞིག་ཡིན། གློག་རྡུལ་ ༡༡ ཀི་བི་ (KB) ཡོད་པའི་གློག་རྡོལ་དེ་ལྡེབ་གཉིས་བཀོལ་ནས་རྒྱང་ཐག་ནང་བཙུགས་པའི་.NET Framework 4.x ཙམ་དགོས་ཀྱི་འདུག

## ཁྱད་ཆོས་

- འབུམ་ཆ་འཕྲིན (HH:MM:SS.mmm) འདི་ Stopwatch / QueryPerformanceCounter གྱིས་ཤུགས་སྣོན་བྱེད་པ་དང་ 8 ms རེ་རེར་གསར་དུ་འདོན་
- འགོ་བཙུགས་/མཚམས་འཇོག་/བསྐྱར་དུ་འཇུག་པ།
- དུས་ཡུན་ཆ་ཤས་དང་དུས་ཡུན་ཚང་བ་གཉིས་ཀ་སྟོན་པའི་འཁོར་ལོའི་གློག་བརྙན།
- ཞབས་ཏོག་དེ་མཚམས་འཇོག་བྱེད་སྐབས་སླར་གསོ། ལས་དོན་དང་ཕྱིར་ཐོན་སྐབས་ timer-data.json ནང་རང་འགུལ་གྱིས་བསྐྱར་གསོ་བྱེད།

## མྱུར་དུ་འགོ་འཛུགས་

`PreciseTimer.exe` ཕབ་ལེན་བྱེད་ནས་ [Releases](https://github.com/ZTOLH/precise-timer/releases) སྟེང་ནས་ཕབ་ལེན་བྱས་རྗེས་དེར་ལྡེ་མིག་གཉིས་བཀོལ་དགོས།
Windows C# compiler ནང་བཙུགས་ཏེ་གཞི་ནས་བཟོ། (SDK དགོས་མཁོ་མེད།)
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
`powershell -ExecutionPolicy Bypass -File.\validate.ps1` (print `ALL_CHECKS_PASSED`) གྱི་སྤྱོད་ཚུལ་བརྟག་དཔྱད་བྱེད་པ།

## དགོས་མཁོ་

Windows 10 / 11 (32/64-bit) དང་།.NET Framework 4.x (Windows 10 1803 ལས་འགོ་བཟུང་རྩིས་སྤྲོད་བྱས་ཡོད།)

## གྲོས་ཆོད།

- Lap data is stored in `timer-data.json` next to the exe; ཀློག་ཆོག་པའི་ཡིག་སྣོད་ (read-only folders) འདྲ་བའི་ `C:\Program Files` ནང་བཞག་དགོས།
- སྒེའུ་ཁུང་རྒྱབ་སྐབས་ཆུ་ཚོད་མི་འགོར་ཞིང་། སླར་ཡང་ཁ་ཕྱེས་ན་དུས་ཡུན་དེ་མཚམས་འཇོག་བྱས་པ་ལྟར་བསྐྱར་དུ་འགོར་བར་བྱེད།

## ལག་ཁྱེར་དང་ཁེ་དོན།

[MIT](../../../LICENSE) © ZTOLH

---

རྒྱས་བཤད་དང་བརྙན་འཕྲིན། ཡིག་ཆ་ཆ་ཚང་། [རྒྱ་ཡིག་གི་ལྷག་འཕྲོས་ཆ་ཚང་](../../../README.md)

