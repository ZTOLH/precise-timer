[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Jëfandikukat PreciseTimer

Jëfandikukat bu am solo, portable, ak miliseconde bu amul ay dependance ci Windows. 11 KB exe bi di dox ci double-click te soxla rekk.NET Framework 4.x bu ñu tabax ci moom.

## Xët yi ci wàll gi

- Wàllug miliseeku (HH:MM:SS.mmm) mu ngi ànd ak Stopwatch / QueryPerformanceCounter, di ko reewi ci 8ms
- Jëfandikukat:
- Jëfandikukat bu njëkk bi dafay wone jamonoy wàll ak jamonoy matukaay, ëllëg ci kaw
- Jëfandikoowaat bu ñu ko tënk; di sàmm ci timer-data.json ci jëf ak génn

## Jëfandikukat bu mucc

Download `PreciseTimer.exe` from [Releases](https://github.com/ZTOLH/precise-timer/releases) te nga boole ko ci ñaari klik.
Jëfandikoo ko ci ndoxe bi, di jëfandikoo bindkat bu Windows C# (buñu soxla benn SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Jëfandikoo ay seetukaay yu jëm ci jëflante: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (jërëjëf `ALL_CHECKS_PASSED`).

## Yëfandikukat yi

Windows 10 / 11 (32/64-bit) ak.NET Framework 4.x (jeem na ci Windows 10 1803).

## Xët yi ci wàll gi

- Jëfandikoo nañu data yi ci `timer-data.json` bi jege exe bi; moytuleen ay folder yu ñu jàng rekk niki `C:\Program Files`.
- Jamono ji du dox bu fenet bi tëj; ubbiwaat dafay delloo jamono ji mujj a wéy.

## Lisans ak cox-cox

[MIT](../../../LICENSE) © ZTOLH

---

Ci yeneen xët, foto yi ak wàll gi, xool [Kàddu ci Chinéen wu bare](../../../README.md)

