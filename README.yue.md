[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · **粵語** · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# PreciseTimer — 精確毫秒計時器

畀 Windows 用嘅單檔案、免安裝、零依賴毫秒秒錶。11 KB 嘅 exe 雙擊就開，只需要系統內置嘅 .NET Framework 4.x。

## 主要特色

- 毫秒級顯示（HH:MM:SS.mmm），用 Stopwatch / QueryPerformanceCounter 高精度計數，每 8 ms 更新一次
- 開始 / 暫停 / 繼續，暫停之後累計時間唔會走雞
- 記圈同時顯示分段時間同總時間，最新一圈擺最頂
- 暫停時可以重設；每次操作同關閉都會自動存入 timer-data.json

## 快速開始

去 [Releases](https://github.com/ZTOLH/precise-timer/releases) 下載 `PreciseTimer.exe`，雙擊就跑。
用 Windows 內置 C# 編譯器由原始碼編譯（唔使裝 SDK）：
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
驗證行為：`powershell -ExecutionPolicy Bypass -File .\validate.ps1`（會印出 `ALL_CHECKS_PASSED`）。

## 系統要求

Windows 10 / 11（32/64 位），要 .NET Framework 4.x（Windows 10 1803 起內置）。

## 注意事項

- 記圈資料存在 exe 旁邊嘅 `timer-data.json`；唔好擺喺 `C:\Program Files` 呢類淨係讀得嘅資料夾。
- 視窗關咗就唔計時；重新開會以暫停狀態還原上一次累計時間。

---

更多詳情、截圖同技術說明，請睇 [完整中文文件](README.md)

