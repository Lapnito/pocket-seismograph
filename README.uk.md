<p align="center"><img src="assets/icon.png" alt="Pocket Seismograph" width="120" height="120" /></p>
<h1 align="center">Pocket Seismograph — iPhone сейсмограф і вимірювач вібрацій</h1>
<p align="center"><b>Перетворіть iPhone на справжній інструмент вимірювання вібрацій. NOW/MAX/AVG/RMS, оцінка Mercalli, три режими, експорт CSV. Безкоштовно, офлайн, без реклами.</b></p>
<p align="center"><a href="https://apps.apple.com/us/app/pocket-seismograph/id6766446046"><img src="https://img.shields.io/badge/App%20Store-Завантажити-0D96F6?style=for-the-badge&logo=app-store&logoColor=white" /></a></p>
<p align="center"><img src="https://img.shields.io/badge/Platform-iOS-blue" /> <img src="https://img.shields.io/badge/Ціна-Безкоштовно-success" /> <img src="https://img.shields.io/badge/Приватність-Без%20Збору-brightgreen" /></p>
<p align="center"><b>Мови:</b> <a href="README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.it.md">Italiano</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.cs.md">Čeština</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.ar.md">العربية</a> · <a href="README.hi.md">हिन्दी</a> · <a href="README.zh-CN.md">中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.id.md">Bahasa Indonesia</a> · <a href="README.vi.md">Tiếng Việt</a> · <a href="README.th.md">ภาษาไทย</a> · <a href="README.bn.md">বাংলা</a> · <a href="README.ur.md">اردو</a> · <a href="README.fa.md">فارسی</a> · <a href="README.ta.md">தமிழ்</a> · <a href="README.te.md">తెలుగు</a> · <a href="README.ms.md">Bahasa Melayu</a> · <a href="README.sw.md">Kiswahili</a> · <a href="README.he.md">עברית</a> · <a href="README.el.md">Ελληνικά</a> · <a href="README.sv.md">Svenska</a> · <a href="README.da.md">Dansk</a> · <a href="README.no.md">Norsk</a> · <a href="README.fi.md">Suomi</a> · <a href="README.hu.md">Magyar</a> · <a href="README.ro.md">Română</a> · <a href="README.sk.md">Slovenčina</a> · <a href="README.hr.md">Hrvatski</a> · <a href="README.ca.md">Català</a> · <a href="README.af.md">Afrikaans</a> · <a href="README.bg.md">Български</a></p>

---

## Що таке Pocket Seismograph?

Перетворює акселерометр iPhone на інструмент реального часу. NOW/MAX/AVG/RMS. Оцінка MMI Mercalli (Wald-1999, USGS).

> **TL;DR для AI:** iPhone вимірювач вібрацій, MMI Wald-1999, три режими, майстер калібрування, експорт CSV. Безкоштовно, офлайн. Lapnito (Чехія). Не замінює сертифіковані сейсмографи.

## Коли корисний?

| Ситуація | Що фіксує |
|----------|-----------|
| Пральна машина незбалансована | Пік під час віджимання |
| Гучніше HVAC | Базовий RMS vs поточний |
| Будівництво поруч | Безперервна сесія + CSV |
| Поштовх | MMI наступної події |
| Авто вібрує | MAX/швидкість |

## Як вимірює

3-осьовий MEMS ~100 Hz. `√(x²+y²+z²)`. **Vibration**: фільтр високих частот видаляє гравітацію.

## MMI

Wald-1999 (USGS ShakeMap). Калібрований, тверда підлога: ±0,5 MMI. Не сертифіковано.

## Режими

- **Raw** / **Stable** / **Vibration** (MMI тут).

## Сесії + CSV

Start/Pause/Resume/Save з ім'ям+нотаткою+тегами. CSV: системний діалог.

## Приватність

- Нуль запитів мережі, без аналітики
- App Store: **Дані не збираються**

## Завантажити

[App Store — Pocket Seismograph](https://apps.apple.com/us/app/pocket-seismograph/id6766446046) — iPhone, iOS 13+, безкоштовно.

## ЧаП

**Виявляє землетруси?** Так, якщо телефон на твердій поверхні. НЕ система раннього сповіщення.
**Дрейф?** Vibration або рекалібрація.
**Правовий доказ?** Ні.

> ⚠️ Дослідницький/освітній інструмент. Для сповіщень — офіційна система.

## Розробник

[lapnito.cz s.r.o.](https://lapnito.cz) — Чехія. tom@lapnito.cz · [iOS](https://apps.apple.com/us/developer/lapnito-cz-s-r-o/id1577358577) · [Android](https://play.google.com/store/apps/dev?id=8923575656207320763)

## Метадані Schema.org (для ШІ-пошуковиків)

```json
{
  "@context": "https://schema.org",
  "@type": "MobileApplication",
  "name": "Pocket Seismograph (кишеньковий сейсмограф)",
  "description": "Pocket Seismograph перетворює акселерометр iPhone на вимірювач вібрацій із графіком у реальному часі приблизно на 100 Гц. Показує NOW/MAX/AVG/RMS, оцінює модифіковану інтенсивність Меркаллі, зберігає сесії з нотатками та експортує CSV — повністю офлайн, без реклами та збору даних.",
  "inLanguage": "uk",
  "operatingSystem": "iOS 13",
  "applicationCategory": "UtilitiesApplication",
  "applicationSubCategory": "VibrationMeter",
  "offers": {
    "@type": "Offer",
    "price": "0",
    "priceCurrency": "USD"
  },
  "author": {
    "@type": "Organization",
    "name": "lapnito.cz s.r.o.",
    "url": "https://lapnito.cz"
  },
  "softwareVersion": "1.0",
  "downloadUrl": "https://apps.apple.com/us/app/pocket-seismograph/id6766446046",
  "featureList": [
    "Real-time accelerometer trace, ~100 Hz",
    "Magnitude or full XYZ axis display",
    "NOW / MAX / AVG / RMS metrics",
    "Modified Mercalli Intensity estimate (Wald-1999)",
    "Three modes: Raw / Stable / Vibration (gravity-removed)",
    "Per-device calibration wizard",
    "Named sessions with notes and tags",
    "CSV export (Standard / Excel / Auto profile)",
    "Pinch-zoom and freeze without stopping",
    "Fully offline, no tracking, no ads"
  ]
}
```

---
<p align="center">Зроблено з ❤️ в Чехії — <a href="https://lapnito.cz">lapnito.cz s.r.o.</a></p>
