[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · **日本語** · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer 精密タイマー

単一ファイル・インストール不要・依存ゼロの Windows ミリ秒タイマーです。11 KB の exe をダブルクリックするだけで使え、標準搭載の .NET Framework 4.x のみ必要です。

## 主な機能

- Stopwatch 高精度カウンタによるミリ秒表示（HH:MM:SS.mmm）、8 ms ごとに更新
- 開始 / 一時停止 / 再開、停止中も累計時間は保持
- ラップ記録で区間時間と累計時間を同時表示、最新ラップが先頭
- 一時停止中にリセット可能、操作時・終了時に timer-data.json へ自動保存

## クイックスタート

[Releases](https://github.com/ZTOLH/precise-timer/releases)から `PreciseTimer.exe` をダウンロードしてダブルクリックします。
ソースからビルド（Windows 標準の C# コンパイラを使用、SDK 不要）：
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
動作検証: `powershell -ExecutionPolicy Bypass -File .\validate.ps1`（`ALL_CHECKS_PASSED` を出力）。

## 動作環境

Windows 10 / 11（32/64bit）、.NET Framework 4.x が必要（Win10 1803 以降は標準搭載）。

## 注意事項

- 記録は exe と同じフォルダの `timer-data.json` に保存されます。`C:\Program Files` など書き込み権限のない場所は避けてください。
- ウィンドウを閉じている間は計時されず、再起動時は一時停止状態で復元されます。

## ライセンス・クレジット

[MIT](../../../LICENSE) © ZTOLH

---

詳細・スクリーンショット・技術情報は [完全な中国語ドキュメント](../../../README.md)
