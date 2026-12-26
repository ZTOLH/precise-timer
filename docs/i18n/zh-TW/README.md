[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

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

[MIT](../../../LICENSE) © ZTOLH

---

更多細節、螢幕截圖與完整說明請見 [完整簡體中文文件](../../../README.md)

