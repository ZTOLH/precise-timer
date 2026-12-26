[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

Унсолаб файл, чIезабизе квал-квал гьечIеб миллисекундияб хронометр Windowsалъе. 11 KB exe тIаде жубана цо-цо щуго нухалъ ва гьеб гьабизе ккола гIуцIараб.NET Framework 4.x

## ФункцIиял

- миллисекундаялъул кIвар бугеб (HH:MM:SS.mmm) хIалтIизабулеб буго Stopwatch / QueryPerformanceCounter, 8 мс-алъ жаниб цо нухалъ гьабизе ккола
- Палу / Пауза / Ялъуни тIобитIараб заманалдасан гIарац щун гьечIого тIаде босизе
- КIваралъул хIалтIи ва умумузул заманалдасан бичун, кIудияб кIвар бугеб тIадеги
- АчIвал-хIал гьабизе анкьго минуталъ; автоматияб хIалтIизариялъул ва къватIибе бахъинабиялъул авариял

## ЦIикIкIун байбихьи

Жибизе `PreciseTimer.exe` [Releases](https://github.com/ZTOLH/precise-timer/releases) ва яги кIанцIун цIикIкIине.
Компиляция из источника с помощью встроенного Windows C# компилятора (не требуется SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
ХIалтIи-хIалалъул хIасилазул проверка: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (ажуризе `ALL_CHECKS_PASSED`).

## Требования

Windows 10/11 (32/64-бит).NET Framework 4.xгун (Windows 1803 гIадин).

## Нужные заметки

- Лап-даниял чIезарулел руго `timer-data.json`-да exe-ялъул цойгидал; яги цо-цо хъвазе бокьарал папкаби, мисалалъе `C:\Program Files`.
- ГIатIилъи тIобитIула щайгурелъул терминал рагьун буго. Мах1мудги цIалун хадуб ахираб заманалдасан гIадин, кIвар буссинабуна.

## Лицензиял ва сертификациял

[MIT](../../../LICENSE) © ZTOLH

---

ГIемераб баянал, скриншоталги ва цоцалъ документацияги цIехезе кколев [Содробненное китайское README](../../../README.md)

