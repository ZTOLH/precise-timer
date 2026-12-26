[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# ਸਹੀ ਟਾਈਮਰ

ਵਿੰਡੋਜ਼ ਲਈ ਇੱਕ ਸਿੰਗਲ ਫਾਈਲ, ਪੋਰਟੇਬਲ, ਜ਼ੀਰੋ-ਅਧਾਰਿਤ ਮਿਲੀਸਕਿੰਟ ਸਟਾਪਵਾਚ. 11 ਕੇਬੀ exe ਦੋ ਵਾਰ ਕਲਿੱਕ ਕਰਨ ਤੇ ਚੱਲਦਾ ਹੈ ਅਤੇ ਸਿਰਫ ਬਿਲਟ-ਇਨ.NET Framework 4.x ਦੀ ਜ਼ਰੂਰਤ ਹੁੰਦੀ ਹੈ.

## ਵਿਸ਼ੇਸ਼ਤਾਵਾਂ

- ਮਿਲੀਸਕਿੰਟ ਡਿਸਪਲੇਅ (HH:MM:SS.mmm) ਸਟਾਪਵਾਚ / ਕਵੇਰੀਪਰਫਾਰਮੈਂਸ ਕਾਊਂਟਰ ਦੁਆਰਾ ਸੰਚਾਲਿਤ, ਹਰ 8 ms ਨੂੰ ਤਾਜ਼ਾ ਕੀਤਾ ਜਾਂਦਾ ਹੈ
- ਸ਼ੁਰੂ / ਰੁਕੋ / ਬਿਨਾਂ ਕਿਸੇ ਸਮੇਂ ਦੇ ਨੁਕਸਾਨ ਦੇ ਮੁੜ ਸ਼ੁਰੂ ਕਰੋ
- ਰਿਕਾਰਡਿੰਗ ਲਪਟਣਾ ਦੋਨੋ ਵੰਡਿਆ ਸਮਾਂ ਅਤੇ ਕੁੱਲ ਵਾਰ ਦਿਖਾਉਣ, ਸਿਖਰ 'ਤੇ ਨਵੀਨਤਮ ਦੌੜ
- ਰੁਕਣ ਵੇਲੇ ਰੀਸੈਟ ਕਰੋ; ਕਾਰਵਾਈਆਂ ਅਤੇ ਕਮੀ 'ਤੇ ਟਾਈਮਰ-ਡਾਟਾ. json ਨੂੰ ਆਟੋਮੈਟਿਕ ਸੇਵ ਕਰਦਾ ਹੈ

## ਜਲਦੀ ਸ਼ੁਰੂ ਕਰੋ

[ਰਿਲੀਜ਼](https://github.com/ZTOLH/precise-timer/releases ਤੋਂ `PreciseTimer.exe` ਡਾਊਨਲੋਡ ਕਰੋ ਅਤੇ ਇਸ 'ਤੇ ਡਬਲ-ਕਲਿੱਕ ਕਰੋ।
ਅੰਦਰ-ਅੰਦਰ Windows C# ਕੰਪਾਇਲਰ (ਕੋਈ SDK ਲੋੜੀਂਦਾ ਨਹੀਂ) ਵਰਤ ਕੇ ਸਰੋਤ ਤੋਂ ਬਣਾਓਃ
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
ਵਿਵਹਾਰਕ ਜਾਂਚਾਂ ਚਲਾਓਃ `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (`ALL_CHECKS_PASSED` ਪ੍ਰਿੰਟ ਕਰੋ).

## ਲੋੜਾਂ

.NET Framework 4.x (Windows 10 1803 ਤੋਂ ਸ਼ਾਮਲ) ਦੇ ਨਾਲ Windows 10 / 11 (32/64-bit) ।

## ਨੋਟਸ

- ਲੈਪ ਡਾਟਾ ਐਕਸਈ ਦੇ ਨਾਲ `timer-data.json` ਵਿੱਚ ਸਟੋਰ ਕੀਤਾ ਜਾਂਦਾ ਹੈ; ਸਿਰਫ-ਪੜ੍ਹਨ ਵਾਲੇ ਫੋਲਡਰ ਜਿਵੇਂ ਕਿ `C:\Program Files` ਤੋਂ ਬਚੋ.
- ਜਦੋਂ ਵਿੰਡੋ ਬੰਦ ਹੁੰਦਾ ਹੈ ਤਾਂ ਘੜੀ ਨਹੀਂ ਚੱਲਦੀ; ਦੁਬਾਰਾ ਖੋਲ੍ਹਣਾ ਆਖਰੀ ਵਾਰ ਅਰਾਮ ਦੀ ਸਥਿਤੀ ਵਿੱਚ ਲੰਘਿਆ ਸਮਾਂ ਮੁੜ ਪ੍ਰਾਪਤ ਕਰਦਾ ਹੈ.

## ਲਾਇਸੈਂਸ ਅਤੇ ਕ੍ਰੈਡਿਟ

[ਮਿਟ](../../../LICENSE) © ZTOLH

---

ਵਧੇਰੇ ਜਾਣਕਾਰੀ, ਸਕ੍ਰੀਨਸ਼ਾਟ ਅਤੇ ਪੂਰੀ ਦਸਤਾਵੇਜ਼ ਲਈ, ਦੇਖੋ [ਪੂਰੀ ਸਰਲ ਚੀਨੀ ਰੀਡਮ](../../../README.md)

