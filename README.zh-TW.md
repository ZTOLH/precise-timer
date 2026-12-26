[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · **繁體中文**

# 精確計時器 PreciseTimer

單檔案、免安裝、零依賴的 Windows 毫秒計時器。11 KB 的 exe 雙擊即用，僅需系統自帶的 .NET Framework 4.x。

## 核心功能

- 毫秒級顯示（HH:MM:SS.mmm），基於 Stopwatch 高精度計數器，8 ms 重新整理一次
- 開始 / 暫停 / 繼續，暫停後累計時間不丟失
- 記圈同時顯示分段耗時與累計總時間，最新一圈在最上方
- 暫停時可重置；操作與關閉時自動寫入 timer-data.json，下次開啟恢復為暫停狀態

## 快速開始

從 [Releases](https://github.com/ZTOLH/precise-timer/releases) 下載 `PreciseTimer.exe` 並雙擊執行。
從原始碼構建（Windows 自帶 csc.exe，無需 SDK）：
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
行為驗證：`powershell -ExecutionPolicy Bypass -File .\validate.ps1`（輸出 `ALL_CHECKS_PASSED`）。

## 系統需求

Windows 10 / 11（32/64 位），需 .NET Framework 4.x（Win10 1803 起系統自帶）。

## 注意事項

- 計時記錄儲存在 exe 同目錄的 `timer-data.json`；請勿放在 `C:\Program Files` 等無寫入許可權的位置。
- 介面關閉期間不計時，重新開啟時恢復上次累計時間並處於暫停狀態。

## 授權與致謝

[MIT](LICENSE) © ZTOLH

---

更多細節、螢幕截圖與完整說明請見 [完整簡體中文文件](README.md)

