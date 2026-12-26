[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · **Français** · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md)

# PreciseTimer — chronomètre à la milliseconde

Un chronomètre millisecondé pour Windows, mono-fichier, portable et sans dépendance. L'exécutable de 11 Ko se lance par double-clic et ne nécessite que le .NET Framework 4.x intégré au système.

## Fonctionnalités principales

- Affichage à la milliseconde (HH:MM:SS.mmm) basé sur Stopwatch, rafraîchi toutes les 8 ms
- Démarrer / Pause / Reprendre sans perdre le temps accumulé
- Tours affichant à la fois le temps intermédiaire et le total, le plus récent en haut
- Réinitialisation pendant la pause ; sauvegarde automatique dans timer-data.json

## Démarrage rapide

Téléchargez `PreciseTimer.exe` depuis [Releases](https://github.com/ZTOLH/precise-timer/releases) et double-cliquez.
Compiler depuis les sources avec le compilateur C# fourni par Windows (aucun SDK) :
```powershell
git clone https://github.com/ZTOLH/precise-timer.git
cd precise-timer
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
Vérification fonctionnelle : `powershell -ExecutionPolicy Bypass -File .\validate.ps1` (`ALL_CHECKS_PASSED`).

## Prérequis

Windows 10 / 11 (32/64 bits) avec .NET Framework 4.x (inclus depuis Windows 10 1803).

## Notes

- Les données sont enregistrées dans `timer-data.json` à côté de l'exe ; évitez les dossiers non inscriptibles comme `C:\Program Files`.
- Le chronomètre ne tourne pas lorsque la fenêtre est fermée ; à la réouverture, il reprend en pause.

## Licence et crédits

[MIT](LICENSE) © ZTOLH

---

Pour tous les détails, captures et notes techniques, voir [Documentation complète en chinois](README.md)
