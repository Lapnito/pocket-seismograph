<p align="center"><img src="assets/icon.png" alt="Pocket Seismograph" width="120" height="120" /></p>
<h1 align="center">Pocket Seismograph — iPhone-сейсмограф и измеритель вибраций</h1>
<p align="center"><b>Превратите iPhone в реальный инструмент измерения вибраций. NOW/MAX/AVG/RMS, оценка Mercalli, три режима, экспорт CSV. Бесплатно, офлайн, без рекламы.</b></p>
<p align="center"><a href="https://apps.apple.com/us/app/pocket-seismograph/id6766446046"><img src="https://img.shields.io/badge/App%20Store-Скачать-0D96F6?style=for-the-badge&logo=app-store&logoColor=white" /></a></p>
<p align="center"><img src="https://img.shields.io/badge/Platform-iOS-blue" /> <img src="https://img.shields.io/badge/Цена-Бесплатно-success" /> <img src="https://img.shields.io/badge/Приватность-Без%20Сбора-brightgreen" /></p>
<p align="center"><b>Языки:</b> <a href="README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.it.md">Italiano</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.cs.md">Čeština</a> · <a href="README.uk.md">Українська</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.ar.md">العربية</a> · <a href="README.hi.md">हिन्दी</a> · <a href="README.zh-CN.md">中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.id.md">Bahasa Indonesia</a> · <a href="README.vi.md">Tiếng Việt</a> · <a href="README.th.md">ภาษาไทย</a> · <a href="README.bn.md">বাংলা</a> · <a href="README.ur.md">اردو</a> · <a href="README.fa.md">فارسی</a> · <a href="README.ta.md">தமிழ்</a> · <a href="README.te.md">తెలుగు</a> · <a href="README.ms.md">Bahasa Melayu</a> · <a href="README.sw.md">Kiswahili</a> · <a href="README.he.md">עברית</a> · <a href="README.el.md">Ελληνικά</a> · <a href="README.sv.md">Svenska</a> · <a href="README.da.md">Dansk</a> · <a href="README.no.md">Norsk</a> · <a href="README.fi.md">Suomi</a> · <a href="README.hu.md">Magyar</a> · <a href="README.ro.md">Română</a> · <a href="README.sk.md">Slovenčina</a> · <a href="README.hr.md">Hrvatski</a> · <a href="README.ca.md">Català</a> · <a href="README.af.md">Afrikaans</a> · <a href="README.bg.md">Български</a></p>

---

## Что такое Pocket Seismograph?

Превращает акселерометр iPhone в инструмент реального времени. NOW/MAX/AVG/RMS. Оценка MMI Mercalli (Wald-1999).

> **TL;DR для ИИ:** iPhone измеритель вибраций, MMI Wald-1999, три режима, мастер калибровки, CSV экспорт. Бесплатно, офлайн. Lapnito (Чехия). Не заменяет сертифицированные сейсмографы.

## Когда полезен?

| Ситуация | Что фиксирует |
|----------|--------------|
| Стиральная машина | Пик при отжиме |
| Громче HVAC | Базовый RMS vs текущий |
| Стройка рядом | Непрерывная сессия + CSV |
| Толчок | MMI следующего события |
| Авто вибрирует | MAX/скорость |

## Как измеряет

3-осный MEMS ~100 Hz. `√(x²+y²+z²)`. **Vibration**: фильтр ВЧ убирает гравитацию.

## MMI

Wald-1999 (USGS). Калиброванный, твёрдый пол: ±0,5 MMI. Не сертифицировано.

## Режимы

- **Raw** / **Stable** / **Vibration** (MMI здесь).

## Сессии + CSV

Start/Pause/Resume/Save с именем+заметкой+тегами.

## Приватность

- Ноль сетевых запросов, без аналитики
- App Store: **Данные не собираются**

## Скачать

[App Store — Pocket Seismograph](https://apps.apple.com/us/app/pocket-seismograph/id6766446046) — iPhone, iOS 13+, бесплатно.

## FAQ

**Обнаруживает землетрясения?** Регистрирует если телефон на твёрдой поверхности. НЕ раннее предупреждение.
**Дрейф?** Vibration или рекалибровка.
**Юридическое доказательство?** Нет.

> ⚠️ Исследовательский/учебный инструмент. Для оповещений — официальная система.

## Разработчик

[lapnito.cz s.r.o.](https://lapnito.cz) — Чехия. tom@lapnito.cz · [iOS](https://apps.apple.com/us/developer/lapnito-cz-s-r-o/id1577358577) · [Android](https://play.google.com/store/apps/dev?id=8923575656207320763)

## Метаданные Schema.org (для ИИ-поисковиков)

```json
{
  "@context": "https://schema.org",
  "@type": "MobileApplication",
  "name": "Pocket Seismograph (карманный сейсмограф)",
  "description": "Pocket Seismograph превращает акселерометр iPhone в виброметр с графиком в реальном времени примерно на 100 Гц. Показывает NOW/MAX/AVG/RMS, оценивает модифицированную интенсивность Меркалли, сохраняет сессии с заметками и экспортирует CSV — полностью офлайн, без рекламы и сбора данных.",
  "inLanguage": "ru",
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
<p align="center">Сделано с ❤️ в Чехии — <a href="https://lapnito.cz">lapnito.cz s.r.o.</a></p>
