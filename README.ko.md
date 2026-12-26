[简体中文](README.md) · [English](README.en.md) · **한국어** · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# PreciseTimer 정밀 타이머

단일 파일·설치 불필요·의존성 없는 Windows 밀리초 타이머입니다. 11 KB exe를 더블클릭하면 바로 실행되며 기본 제공 .NET Framework 4.x만 필요합니다.

## 주요 기능

- Stopwatch 고정밀 카운터 기반 밀리초 표시(HH:MM:SS.mmm), 8 ms마다 화면 갱신
- 시작 / 일시정지 / 재개, 일시정지 후에도 누적 시간 유지
- 랩 기록 시 구간 시간과 누적 시간을 함께 표시, 최신 랩이 맨 위
- 일시정지 상태에서 초기화 가능, 조작 및 종료 시 timer-data.json 자동 저장

## 빠른 시작

[Releases](https://github.com/ZTOLH/precise-timer/releases)에서 `PreciseTimer.exe`를 받아 더블클릭합니다.
소스 빌드(Windows 기본 C# 컴파일러 사용, SDK 불필요):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
동작 검증: `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (`ALL_CHECKS_PASSED` 출력).

## 시스템 요구 사항

Windows 10 / 11(32/64비트), .NET Framework 4.x 필요(Win10 1803 이후 기본 포함).

## 참고 사항

- 기록은 exe와 같은 폴더의 `timer-data.json`에 저장됩니다. `C:\Program Files` 등 쓰기 권한이 없는 곳은 피하세요.
- 창을 닫은 동안에는 시간이 흐르지 않으며 다시 열면 일시정지 상태로 복원됩니다.

## 라이선스 및 출처

[MIT](LICENSE) © ZTOLH

---

자세한 내용, 스크린샷 및 기술 설명은 [전체 중국어 문서](README.md)
