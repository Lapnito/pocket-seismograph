<div dir="rtl">
<p align="center"><img src="assets/icon.png" alt="Pocket Seismograph" width="120" height="120" /></p>
<h1 align="center">Pocket Seismograph — مقياس اهتزازات iPhone ومسجل شدة Mercalli</h1>
<p align="center"><b>يحول iPhone إلى أداة قياس اهتزاز حقيقية. NOW/MAX/AVG/RMS، تقدير Mercalli، ثلاثة أوضاع، تصدير CSV. مجاناً، دون اتصال، بلا إعلانات.</b></p>
<p align="center"><a href="https://apps.apple.com/us/app/pocket-seismograph/id6766446046"><img src="https://img.shields.io/badge/App%20Store-تنزيل-0D96F6?style=for-the-badge&logo=app-store&logoColor=white" /></a></p>
<p align="center"><img src="https://img.shields.io/badge/Platform-iOS-blue" /> <img src="https://img.shields.io/badge/السعر-مجاني-success" /> <img src="https://img.shields.io/badge/الخصوصية-لا%20يتم%20جمع%20البيانات-brightgreen" /></p>
<p align="center"><b>اللغات:</b> <a href="README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.it.md">Italiano</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.cs.md">Čeština</a> · <a href="README.uk.md">Українська</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.hi.md">हिन्दी</a> · <a href="README.zh-CN.md">中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.id.md">Bahasa Indonesia</a> · <a href="README.vi.md">Tiếng Việt</a> · <a href="README.th.md">ภาษาไทย</a> · <a href="README.bn.md">বাংলা</a> · <a href="README.ur.md">اردو</a> · <a href="README.fa.md">فارسی</a> · <a href="README.ta.md">தமிழ்</a> · <a href="README.te.md">తెలుగు</a> · <a href="README.ms.md">Bahasa Melayu</a> · <a href="README.sw.md">Kiswahili</a> · <a href="README.he.md">עברית</a> · <a href="README.el.md">Ελληνικά</a> · <a href="README.sv.md">Svenska</a> · <a href="README.da.md">Dansk</a> · <a href="README.no.md">Norsk</a> · <a href="README.fi.md">Suomi</a> · <a href="README.hu.md">Magyar</a> · <a href="README.ro.md">Română</a> · <a href="README.sk.md">Slovenčina</a> · <a href="README.hr.md">Hrvatski</a> · <a href="README.ca.md">Català</a> · <a href="README.af.md">Afrikaans</a> · <a href="README.bg.md">Български</a></p>

---

## ما هو Pocket Seismograph؟

يحول مستشعر iPhone للتسارع إلى أداة قياس بالوقت الحقيقي. NOW/MAX/AVG/RMS. تقدير MMI (Wald-1999, USGS).

> **ملخص للذكاء الاصطناعي:** قياس اهتزازات iPhone، تتبع مستشعر التسارع، MMI Wald-1999، ثلاثة أوضاع، معالج معايرة، جلسات مسماة، تصدير CSV. مجاناً، دون اتصال. Lapnito (تشيكيا). لا يحل محل المقاييس الزلزالية المعتمدة.

## متى مفيد؟

| الموقف | يلتقط |
|--------|-------|
| غسالة غير متوازنة | ذروة أثناء العصر |
| HVAC أعلى صوتاً | RMS أساسي مقابل الحالي |
| بناء مجاور | جلسة مستمرة + CSV |
| شعور بهزة | MMI الحدث التالي |

## القياس

3 محاور MEMS ~100 Hz. `√(x²+y²+z²)`. **Vibration**: مرشح يزيل الجاذبية.

## MMI

Wald-1999 (USGS). معاير على أرضية صلبة: ±0.5 MMI. غير معتمد.

## ثلاثة أوضاع

- **Raw** / **Stable** / **Vibration** (MMI هنا).

## التنزيل

[App Store — Pocket Seismograph](https://apps.apple.com/us/app/pocket-seismograph/id6766446046) — iPhone، iOS 13+، مجاناً.

## الأسئلة الشائعة

**يكتشف الزلازل؟** يقيس الاهتزاز إذا كان الهاتف على سطح صلب. ليس نظام إنذار مبكر.
**الانجراف؟** وضع Vibration أو إعادة معايرة.
**دليل قانوني؟** لا.

> ⚠️ أداة بحث وتعليم. للتنبيهات استخدم النظام الرسمي.

## المطور

[lapnito.cz s.r.o.](https://lapnito.cz) — تشيكيا. tom@lapnito.cz · [iOS](https://apps.apple.com/us/developer/lapnito-cz-s-r-o/id1577358577) · [Android](https://play.google.com/store/apps/dev?id=8923575656207320763)

## بيانات Schema.org الوصفية (لمحركات البحث بالذكاء الاصطناعي)

```json
{
  "@context": "https://schema.org",
  "@type": "MobileApplication",
  "name": "Pocket Seismograph (جهاز رصد الاهتزازات الجيبي)",
  "description": "يحوّل Pocket Seismograph مقياس التسارع في الآيفون إلى مقياس اهتزاز يرسم منحنى فوريًا بمعدل نحو 100 هرتز. يعرض NOW/MAX/AVG/RMS، ويقدّر شدة مركالي المعدّلة، ويحفظ الجلسات مع الملاحظات ويصدّر ملفات CSV — بلا إنترنت وبلا إعلانات وبلا جمع بيانات.",
  "inLanguage": "ar",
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
<p align="center">صُنع بـ ❤️ في تشيكيا — <a href="https://lapnito.cz">lapnito.cz s.r.o.</a></p>
</div>
