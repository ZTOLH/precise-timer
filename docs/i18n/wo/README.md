[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Wàll wu ñu bare ci benn fayl, lu tolluwaay, miligiréew bu mujjal ci Windows. 11 KB exe dafa daw ci ñaari klik ak soxla rekk.NET Framework 4.x bi ñu koy dal.

## Xët yi ci wàll gi

- Xët yi ci millisecond (HH:MM:SS.mmm) ñu koy jëfandikoo ci Stopwatch / QueryPerformanceCounter, di dëj ko 8 ms
- Bind / Pause / Jëfaluwaat bu amul ñàkk jamono
- Jëfandikukat gi ci xët yi nekk di wone jamonoy wàcc ak jamonoy total, jamono bu bees la fa kaw
- Sëriñ bi di ko wàcc; sàmm ci timer-data.json ci jëfandikoo ak génn

## Jëfandikukat bu mucc

Daal `PreciseTimer.exe` ci [Releases](https://github.com/ZTOLH/precise-timer/releases) te dugal ko.
Jëfandikoo ci wàll bi jëfandikoo compiler Windows C# (duñu soxla SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Jëfalu jëfandikoo: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (ñiix `ALL_CHECKS_PASSED`).

## Yëfandikukat yi

Windows 10 / 11 (32/64-bit) ak.NET Framework 4.x (kooy ci Windows 10 1803).

## Xët yi ci wàll gi

- Xët yi ci xët wi ñu sàmm ci `timer-data.json`, ca biti exe; bañ a jàng-lu rekk bu ñuy bind ni `C:\Program Files`.
- Jamono bi dafa koy jëfandikoo bu ñu tëj; su ko ubbi, mooy delloo jamonoy mujj gi mu yàgg.

## Lisans ak cox-cox

[MIT](../../../LICENSE) © ZTOLH

---

Ci yeneen xët, foto yi ak wàll gi, xool [Kàddu ci Chinéen wu bare](../../../README.md)

