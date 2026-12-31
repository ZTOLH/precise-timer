[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ਪ੍ਰੇਸ਼ੀ ਟਾਈਮਰ

ਵਿੰਡੋਜ ਲਈ ਇਕ ਫਾਇਲ, ਪੋਰਟੇਬਲ, ਜੀਰੋ-ਡੈਪੈਂਡੈਂਸੀ ਮਿਲੀਸੈਕੰਡ ਸਟੋਪਵੇਟ। 11 KB ਏਕਸੀ ਦੀ ਸਥਾਪਨਾ ਦੌਰਾਨ ਦੁਬਾਰਾ ਕਲਿੱਕ ਕਰੋ ਅਤੇ ਸਿਰਫ ਬਾਹਰੀ.NET Framework 4.x ਲਈ ਚਾਹੀਦਾ ਹੈ।

## ਵਿਸ਼ੇਸ਼ਤਾਵਾਂ

- ਮਿਲੀਸੈਕੰਡ ਦਿਸ਼ਾ (HH:MM:SS.mmm) ਨੂੰ Stopwatch / QueryPerformanceCounter ਦੁਆਰਾ ਪ੍ਰਦਾਨ ਕੀਤਾ ਜਾਂਦਾ ਹੈ, 8 ms ਵਿੱਚ ਨਵਾਂ ਕਰਨ ਲਈ ਨਵੇਂ ਕੀਤਾ ਜਾਂਦਾ ਹੈ
- ਸ਼ੁਰੂ ਕਰੋ / ਰੱਦ ਕਰੋ / ਫਿਰ ਸ਼ੁਰੂ ਕਰੋ, ਕੁੱਲ ਸਮੇਂ ਵਿੱਚ ਕੋਈ ਹਾਰ ਨਹੀਂ
- ਲੇਪ ਰੱਦ ਕਰਨ ਦੇ ਰਖਿਆਂ ਨਾਲ, ਸ਼ੁਰੂ ਕਰਨ ਵਾਲੇ ਸਮੇਂ ਅਤੇ ਕੁੱਲ ਸਮੇਂ, ਨਵੇਂ ਲੇਪ ਉੱਤੇ
- ਰੱਦ ਕਰਨ ਦੌਰਾਨ ਰੀਸੈਟ; ਕਿਰਾਏ ਕਰਨ ਅਤੇ ਬਾਹਰ ਨਿਕਲਣ 'ਤੇ ਸਾਥੀਆਂ ਨੂੰ ਸੈਵ ਕੀਤਾ ਜਾਂਦਾ ਹੈ

## ਜਲਦੀ ਸ਼ੁਰੂ ਕਰੋ

[Release](https://github.com/ZTOLH/precise-timer/releases) ਤੋਂ `PreciseTimer.exe` ਡਾਊਨਲੋਡ ਕਰੋ ਅਤੇ ਇਸ ਨੂੰ ਦੁਬਾਰਾ ਕਲਿੱਕ ਕਰੋ।
ਬਾਹਰੀ Windows C# ਕੋਮਪਾਈਲਰ ਦੀ ਮਦਦ ਨਾਲ ਸੋਰਸ ਤੋਂ ਬਣਾਓ (SDK ਲਈ ਮਾਂਗ ਨਹੀਂ ਕੀਤਾ ਜਾਂਦਾ):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
ਵਰਚੁਅਲ ਚੈਕ ਕਰੋ: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (`ALL_CHECKS_PASSED` ਪ੍ਰਿੰਟ ਕਰਦਾ ਹੈ)।

## ਲੋੜਾਂ

ਵਿੰਡੋਜ 10 / 11 (32/64-ਬਿਟ) ਨਾਲ.NET Framework 4.x (ਵਿੰਡੋਜ 10 1803 ਤੋਂ ਸ਼ਾਮਿਲ ਕੀਤਾ ਗਿਆ ਹੈ)।

## ਨੋਟਸ

- ਲੇਪ ਡੇਟਾ `timer-data.json` ਵਿੱਚ ਸਟੋਰ ਕੀਤਾ ਜਾਂਦਾ ਹੈ, `C:\Program Files` ਜਿਨ੍ਹਾਂ ਵਿੱਚ ਅਨੁਮਾਨਿਤ ਫੋਲਡਰ ਹੋਵੇਗੀ।
- ਜੇ ਵਿੰਡੋ ਬੰਦ ਹੋ

## ਲਾਇਸੈਂਸ ਅਤੇ ਕ੍ਰੈਡਿਟ

[MIT](../../../LICENSE) © ZTOLH

---

ਵਧੇਰੇ ਜਾਣਕਾਰੀ, ਸਕ੍ਰੀਨਸ਼ਾਟ ਅਤੇ ਪੂਰੀ ਦਸਤਾਵੇਜ਼ ਲਈ, ਦੇਖੋ [ਪੂਰੀ ਸਰਲ ਚੀਨੀ ਰੀਡਮ](../../../README.md)

