[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · **Українська** · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# PreciseTimer

Одnofайловий портативний мілісекундний секундомір без залежностей для Windows. Виконуваний файл розміром 11 KB запускається подвійним кліком і потребує лише вбудованого .NET Framework 4.x.

## Ключові можливості

- Відображення мілісекунд (HH:MM:SS.mmm) на основі Stopwatch / QueryPerformanceCounter, оновлення кожні 8 мс
- Старт / Пауза / Продовження без втрати накопиченого часу
- Запис кіл із часом кола та загальним часом, найновіше коло зверху
- Скидання під час паузи; автоматичне збереження до timer-data.json при діях і закритті

## Швидкий старт

Завантажте `PreciseTimer.exe` із [Releases](https://github.com/ZTOLH/precise-timer/releases) і двічі клацніть його.
Зберіть із джерел за допомогою вбудованого C#-компілятора Windows (SDK не потрібен):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Запустіть перевірку поведінки: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (виводить `ALL_CHECKS_PASSED`).

## Системні вимоги

Windows 10 / 11 (32/64-bit) із .NET Framework 4.x (вбудовано починаючи з Windows 10 1803).

## Примітки

- Дані кіл зберігаються у `timer-data.json` поруч із exe; уникайте каталогів лише для читання, напр. `C:\Program Files`.
- Годинник не йде, поки вікно закрито; при повторному відкритті відновлюється останній минулий час у стані паузи.

## Ліцензія та авторство

[MIT](LICENSE) © ZTOLH

---

Усі деталі, скріншоти та технічні примітки див. у [Повна документація китайською](README.md)

