[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer — 精确毫秒计时器

拨 Windows 用个单文件、勿需要装、呒依赖个毫秒秒表。11 KB 个 exe 双击就开，只要系统里向自带个 .NET Framework 4.x。

## 主要特點

- 毫秒显示（HH:MM:SS.mmm），用 Stopwatch / QueryPerformanceCounter 高精度计数，每 8 ms 刷新一记
- 开始 / 暂停 / 继续，暂停以后累计个辰光勿会得掳脱
- 记圈同时显示分段辰光搭总辰光，最新一圈摆勒最上头
- 暂停辰光可以重置；每记操作搭关脱辰光会自动存到 timer-data.json

## 快點開始

到 [Releases](https://github.com/ZTOLH/precise-timer/releases) 下 `PreciseTimer.exe`，双击就跑。
用 Windows 自带个 C# 编译器从源程序编出来（勿需要 SDK）：
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
验一验运行：`powershell -ExecutionPolicy Bypass -File .\validate.ps1`（会印 `ALL_CHECKS_PASSED`）。

## 系統要求

Windows 10 / 11（32/64 位），要 .NET Framework 4.x（Windows 10 1803 起自带）。

## 當心點

- 记圈数据勒 exe 旁边个 `timer-data.json` 里向；勿要摆勒 `C:\Program Files` 这种只读个目录。
- 窗口关脱就勿计时；再开起来会暂停状态恢复上一记累计辰光。

---

再詳細點、截圖搭技術說明，請看 [完整個中文文檔](../../../README.md)

