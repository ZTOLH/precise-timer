[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

11 KB exe җүлннә ик файл, зөөлтә, зүсн-дүңгин миллисекундн цагин тоолвр Windows. 10 KB exa җүлүннә хойр-клик болн чигн эннь.NET Framework 4.x-д ордг.

## Хоhн

- Millisecond display (HH:MM:SS.mmm) powered by Stopwatch / QueryPerformanceCounter, refreshed every 8 ms
- Start / Pause / Resume without loss of accumulated time
- Лап-регистрац, заһсҗ өгдг ик хуван цаг болн тотальн цагта, негдгч лапань нааднд
- җүлн, цагин-дата.json-д автоматическ хадглһ өгнә

## Хоhн-хаҗа

-н дөн `PreciseTimer.exe` дҗллт [Releas https://github.com/ZTOLH/precise-timer/releases es]() болн ик дунь-клик.
Build from source using the built-in Windows C# compiler (no SDK required):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
1980-гч җилин лу сарин 26-д «ЗТП1» (ZTP1) `powershell -ExecutionPolicy Bypass -File.\validate.ps1` гидг энциклопедичн журнал `ALL_CHECKS_PASSED` негдүҗ йовсмн.

## Нууцла

Windows 10 / 11 (32/64-бит) with.NET Framework 4.x (included since Windows 8.1).

## Нууц

- Лап дата хадҗлгддгнь `timer-data.json`-д, exe-н хажууд; хөөв зүлх-харһсн папкмудт, гихлә `C:\Program Files`.
- Калькуляторнь ик үүлн-бүлд зогсҗаһад, хойр удаа ачх цагтан һарсн цагин тоог эргнә.

## Лицензь

[MIT](../../../LICENSE) © ZTOLH

---

Хальмг улсин нерн болҗ, эннь хальмг келн-улсин гермүдин тускар келх. [Бүтэн Хялбаршуулсан Хятад README](../../../README.md)

