[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Jëfandikukat PreciseTimer

Ab benn-fayil, bu ñu mën a yóbbu, ak milisecënd bu amul ay dependans ci Windows. 11 KB exe bi di dox ci ñaari klik te soxla rekk.NET Framework 4.x bu ñu tabax ci biir.

## Xët yi ci wàll gi

- Wàllug miliseeku (HH:MM:SS.mmm) mu ngi ànd ak Stopwatch / QueryPerformanceCounter, di ko reewi ci 8ms
- Tànn / tënk / tàmbli ak amul ñàkk ci jamono ji ñu denc
- Jëfandikukat bu njëkk bi wone na jamonoy wàll ak jamonoy tukki, lëgg-lëgg bi ci kaw
- Jëfandikoowaat bu ñu ko tënk; di sàmm ci timer-data.json bi jëf yi di génn

## Jëfandikukat bu mucc

Download `PreciseTimer.exe` ci [Releases] ((https://github.com/ZTOLH/precise-timer/releases) te nga dawal ko ñaari yoon.
Jëfandikoo ci ndoxe bi jëfandikoo na Windows C# (du soxlaatu SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Jëfandikoo ay seetukaay ci jëfu: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (di bind `ALL_CHECKS_PASSED`).

## Yëfandikukat yi

Windows 10 / 11 (32/64-bit) ak.NET Framework 4.x (mooy bokk ci Windows 10 1803).

## Xët yi ci wàll gi

- Xët yi ci wàll wi ñu ngi denc ci `timer-data.json`, ci wetu exe bi; moytuleen ay xët yu ñuy jàng rekk, niki `C:\Program Files`.
- Jamono ji du dox bi nga tëj fenn bi; bu ñu ko ubbeewaat dina delloo jamono ju mujj a wéy ci wàllug paasa.

## Lisans ak cox-cox

[MIT]{\ LICENSE} © ZTOLH

---

Ci yeneen xët, foto yi ak wàll gi, xool [Kàddu ci Chinéen wu bare](../../../README.md)

