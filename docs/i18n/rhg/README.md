[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer — Millisekond Timer

Windows faala ekta sansha, install na korar, dependency na thakba millisekond stopwatch. 11 KB exe file dui bar click korle khulibe,.NET Framework 4.x ba chai.

## Khas-khas

- Millisekond dikha (HH:MM:SS.mmm) high-precision Stopwatch diya, har 8 ms update
- Shuru / Thama / Abar shuru — joma shomoy na hariya
- Lap: bhag shomoy aru mote shomoy, sesh lap uporot
- Thama howar shomoy reset; chalai aru banda howar shomoy timer-data.json save kore

## Honta Shuru

[Releases](https://github.com/ZTOLH/precise-timer/releases) faala `PreciseTimer.exe` download kori dui bar click korun.
Source faala banao (Windows csc.exe, SDK na chai):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Jachai: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (`ALL_CHECKS_PASSED` dikha).

## Chai-ba

Windows 10 / 11 (32/64 bit) aru.NET Framework 4.x.

## Khet-khet

- `timer-data.json` exe pashot save hoy; likhar onumoti na thakle `C:\Program Files` faala rakhun na.
- Window banda thakle shomoy gona hoy na; thama halot khulibe.

## Laisens aru Dhonnobad

[MIT](../../../LICENSE) © ZTOLH

---

Beshi bisari, chobi aru pura likhia faala, dekha: [Pura Sohoj Chinia README](../../../README.md)

