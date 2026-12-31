[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Ɣeyiɣi Si Wònɔ Ŋgɔ

Windows ƒe aɖakaʋu ɖeka, si ŋu woazãna o, eye eƒe akpaɖekɛwo katã nye milliseconds.

## Nɔnɔmeawo

- Milliseconds ƒe nuɖununya (HH:MM:SS.mmm) si dzi Stopwatch / QueryPerformanceCounter nɔ te ɖo, eye wòna woɖoa nu yeye ɖe edzi le 8 ms ɖesiaɖe me
- Dze egɔme / Ðe asiɖeɖe / Gbugbɔe azɔ
- Taƒoƒo si me woƒo nu le la ƒe akpa aɖe dze le ɣeyiɣi si wotsɔ de eme kple ɣeyiɣi si wotsɔ wɔ dɔe la siaa dzi, eye ta yeyea nye ema
- Ne èɖo nu ɖe megbe la, àte ŋu aɖo eŋu na timer-data.json le nuwɔnawo kple dodokpɔwo dzi

## Dze egɔme kaba

Wɔ `PreciseTimer.exe` ƒe kɔpi tso [Dziɖe](https://github.com/ZTOLH/precise-timer/releases) me eye nàti eŋu zi eve.
Wɔ tso tsidzadza si le Windows C# kɔmpilala si wowɔna me (Mèhiã SDK o) dzi:
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Wɔ nuwɔnawo kpɔdzedze: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (ɖe `ALL_CHECKS_PASSED`).

## Ele be woawɔ nu

Windows 10 / 11 (32/64-bit) kple.NET Framework 4.x (si wotsɔ tso Windows 10 1803 me).

## Ŋɔŋlɔwo

- Wodzra lap data ɖo ɖe `timer-data.json` si le exe ƒe axa dzi; mègaŋlɔ agbalẽ siwo me woxlẽa nu koe, abe `C:\Program Files` ene o.
- Ɣeyiɣia mewɔna ne woʋu fesre la o; ne èʋu enu la, àte ŋu akpɔ ɣeyiɣi si va yi le nɔnɔme si me wòɖe asi le le eŋu tsã la gbɔ.

## Mɔɖeɖe & Gaɖenɔnɔ

[MIT](../../../LICENSE) © ZTOLH

---

Ne èdi numeɖeɖe bubuwo, screenshots kple agbalẽ bliboa la, kpɔ [Kpeɖodzi si me nyawo le bɔbɔe wu](../../../README.md)

