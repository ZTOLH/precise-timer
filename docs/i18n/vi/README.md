[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer — Đồng hồ bấm giờ chính xác đến mili giây

Đồng hồ bấm giờ mili giây một tệp, di động, không phụ thuộc cho Windows. Tệp exe 11 KB chạy ngay khi nhấp đúp và chỉ cần .NET Framework 4.x có sẵn của hệ thống.

## Tính năng chính

- Hiển thị mili giây (HH:MM:SS.mmm) dựa trên Stopwatch / QueryPerformanceCounter, làm mới mỗi 8 ms
- Bắt đầu / Tạm dừng / Tiếp tục không làm mất thời gian đã tích lũy
- Ghi vòng lap hiển thị cả thời gian phụ và tổng thời gian, vòng mới nhất ở trên cùng
- Đặt lại khi đang tạm dừng; tự lưu vào timer-data.json khi thao tác và khi đóng

## Bắt đầu nhanh

Tải `PreciseTimer.exe` từ [Releases](https://github.com/ZTOLH/precise-timer/releases) và nhấp đúp để chạy.
Biên dịch từ mã nguồn bằng trình biên dịch C# có sẵn của Windows (không cần SDK):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Kiểm tra hành vi: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (in `ALL_CHECKS_PASSED`).

## Yêu cầu hệ thống

Windows 10 / 11 (32/64-bit) với .NET Framework 4.x (có sẵn từ Windows 10 1803).

## Lưu ý

- Dữ liệu lap lưu trong `timer-data.json` cạnh tệp exe; tránh thư mục chỉ đọc như `C:\Program Files`.
- Đồng hồ không chạy khi đóng cửa sổ; mở lại sẽ khôi phục thời gian đã tích lũy ở trạng thái tạm dừng.

---

Để xem chi tiết, ảnh chụp màn hình và ghi chú kỹ thuật, hãy xem [Tài liệu đầy đủ bằng tiếng Trung](../../../README.md)

