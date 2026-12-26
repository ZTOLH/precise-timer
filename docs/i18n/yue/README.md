[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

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

更多詳情、截圖同技術說明，請睇 [完整中文文件](../../../README.md)

