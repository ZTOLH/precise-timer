[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# PreciseTimer

א איין-טעקע, פּאָרטאַטיוו, נול-אָפענגיקייַט מיליסעקאַנד סטאַפּוואַטש פֿאַר Windows. די 11 קב עקסע לויפט מיט טאָפּל-גיט און נאָר דאַרף די געבויט-אין. נעץ פראַמעוואָרק 4.קס.

## פֿעיִקייטן

- מיליסעקאַנד אַרויסווייַזן (HH:MM:SS.mmm) פּאַוערד דורך סטאַפּוואַטש / קוועריפּערפאָרמאַנסעקאָונטער, דערקוויקט יעדער 8 מיז
- אָנהייב / פּויזע / נעמענ זיכ ווידער אָן אַקיומיאַלייטיד צייט אָנווער
- שויס רעקאָרדינג וואָס ווייַזן ביידע שפּאַלטן צייט און גאַנץ צייט, די לעצטע שויס אויף שפּיץ
- באַשטעטיק בשעת פּאָוזד; אַוטאָ סאַוועס צו timer-data.json אויף אַקשאַנז און אַרויסגאַנג

## שנעל אָנהייב

אראפקאפיע `PreciseTimer.exe` פֿון [Releases] (https://github.com/ZTOLH/precise-timer/releases) און טאָפּל-גיט עס.
בויען פֿון מקור ניצן די געבויט-אין Windows C # קאַמפּיילער (קיין SDK פארלאנגט):
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
לויפן ביכייוויעראַל טשעקס: `powershell -ExecutionPolicy Bypass -File.\validate.ps1` (פּרינץ `ALL_CHECKS_PASSED`).

## רעקווירעמענץ

Windows 10 / 11 (32/64-ביסל) מיט.NET Framework 4.x (אַרייַנגערעכנט זינט Windows 10 1803).

## באַמערקונגען

- שויס דאַטן איז סטאָרד אין `timer-data.json` ווייַטער צו די עקסע; ויסמיידן לייענען-בלויז פאָלדערס אַזאַ ווי `C:\Program Files`.
- דער זייגער לויפט נישט בשעת די פענצטער איז פארמאכט; ריאָופּאַנינג ריסטאָרז די לעצטע ילאַפּסט צייט אין פּאָזד שטאַט.

## דערלויבעניש & קרעדיטעס

[MIT](../../../LICENSE) © ZTOLH

---

פֿאַר מער דעטאַילס, סקרינשאָטעס און גאַנץ דאָקומענטאַציע, זען די [גאַנץ סימפּליצירטע כינעזיש README](../../../README.md)

