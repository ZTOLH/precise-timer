[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · **Tiếng Việt** · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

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

Để xem chi tiết, ảnh chụp màn hình và ghi chú kỹ thuật, hãy xem [Tài liệu đầy đủ bằng tiếng Trung](README.md)

