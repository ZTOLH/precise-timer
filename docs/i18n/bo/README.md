[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Windows གི་ཆེད་དུ་ཡིག་སྣོད་གཅིག་པུ་དང་། ཕོར་ཊ་བཱེལ་དང་འབྲེལ་བ་མེད་ཀྱི་ས་མ་ལིའི་སྐར་ཁུང་ཞིག་ཡིན། 11 KB exe སྒྲིག་འཇུག་བྱས་ཚད། ཐེངས་གཉིས་པ་འབེབ་ཐོག་ལས་ལག་ལེན་བྱེད།

## ཁྱད་ཆོས་

- Mollisecond display (HH:MM:SS.mmm) འདི་ Stopwatch / QueryPerformanceCounter ཀྱིས་ཤུགས་བཅོལ་བའི་དོན་ལས་ 8 ms ནང་རེ་གསར་བཅོས་བྱེད།
- དུས་ཡུན་རླག་མི་ཆད་པར་འགོ་འཛུགས་/མཚམས་འཇོག་/བསྐྱར་དུ་བསྐྱར་དུ་འཇུག་
- དུས་ཡུན་ཆ་ཤས་དང་དུས་ཡུན་ཡོངས་བསྡོམས་གཉིས་ཀ་སྟོན་པའི་འཁོར་ལོའི་ཐོ་འགོད་།
- སླར་བཙུགས་པ། ཐམས་འཇོག་བྱེད་སྐབས་རང་གྲོལ་དུ་བསྐྱུར་བ། Time-data.json ལུ་བྱ་སྤྱོད་དང་ཐོན་ཐབས།

## མྱུར་དུ་འགོ་འཛུགས་

[Releases] (https://github.com/ZTOLH/precise-timer/releases) ལས་ `PreciseTimer.exe` དཔར་བསྐྲུན་བྱས་རྗེས་དེའི་སྟེང་གཉིས་ལྡབ་འབད།
ནང་འཁོད་ Windows C# སྒྲིག་འཇུག་བྱས་ཚད། ལས་ཁུངས་ནས་བཟོ་བཅོས། (SDK དགོས་མཁོ་མེད་):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
སྤྱོད་འཇུག་གི་བརྟག་དཔྱད་: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (print `ALL_CHECKS_PASSED`)

## དགོས་མཁོ་

Windows 10 / 11 (32/64-bit) ནང་དུ་.NET Framework 4.x (Windows 10 1803 ནས་རྩིས་ཡོད།)

## གྲོས་ཆོད།

- Lap data འདི་ exe གྱི་ཉེ་འགྲམ་དུ་ `timer-data.json` ནང་བཞག་ཡོད། ཁྱོད་ཀྱིས་ `C:\Program Files` མཁོ་ཆས་ལྟ་བུ་ཀློག་རྒྱན་གྱི་དོན་རྐྱང་གི་དོན་རྐྱང་ཕབ་ལེན།
- སྒོ་སྒྲིག་དེ་རྒྱབ་པའི་རིང་ཆུ་ཚོད་དེ་རྒྱུག་མི་ཐུབ། སླར་སྒོ་ཕྱེ་སྐབས་དུས་ཡུན་འགོར་བའི་གནས་སྟངས་ལ་བསྐྱར་དུ་འཇུག་པ་ཡོད།

## ལག་ཁྱེར་དང་ཁེ་དོན།

[MIT](../../../LICENSE) © ZTOLH

---

རྒྱས་བཤད་དང་བརྙན་འཕྲིན། ཡིག་ཆ་ཆ་ཚང་། [རྒྱ་ཡིག་གི་ལྷག་འཕྲོས་ཆ་ཚང་](../../../README.md)

