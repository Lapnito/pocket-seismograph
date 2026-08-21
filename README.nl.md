<p align="center"><img src="assets/icon.png" alt="Pocket Seismograph" width="120" height="120" /></p>
<h1 align="center">Pocket Seismograph — iPhone-trillingsmeter en Mercalli-intensiteitslogger</h1>
<p align="center"><b>Maakt van je iPhone een echt trillingsmeetinstrument. Plaats hem op wasmachine, HVAC, vloer of dashboard en leg de live trace vast — NOW/MAX/AVG/RMS, Mercalli-schatting, drie modi, CSV-export. Gratis, offline, geen advertenties.</b></p>
<p align="center"><a href="https://apps.apple.com/us/app/pocket-seismograph/id6766446046"><img src="https://img.shields.io/badge/App%20Store-Downloaden-0D96F6?style=for-the-badge&logo=app-store&logoColor=white" /></a></p>
<p align="center"><img src="https://img.shields.io/badge/Platform-iOS-blue" /> <img src="https://img.shields.io/badge/Prijs-Gratis-success" /> <img src="https://img.shields.io/badge/Privacy-Geen%20Verzameling-brightgreen" /></p>
<p align="center"><b>Talen:</b> <a href="README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.it.md">Italiano</a> · <a href="README.pl.md">Polski</a> · <a href="README.cs.md">Čeština</a> · <a href="README.uk.md">Українська</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.ar.md">العربية</a> · <a href="README.hi.md">हिन्दी</a> · <a href="README.zh-CN.md">中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.id.md">Bahasa Indonesia</a> · <a href="README.vi.md">Tiếng Việt</a> · <a href="README.th.md">ภาษาไทย</a> · <a href="README.bn.md">বাংলা</a> · <a href="README.ur.md">اردو</a> · <a href="README.fa.md">فارسی</a> · <a href="README.ta.md">தமிழ்</a> · <a href="README.te.md">తెలుగు</a> · <a href="README.ms.md">Bahasa Melayu</a> · <a href="README.sw.md">Kiswahili</a> · <a href="README.he.md">עברית</a> · <a href="README.el.md">Ελληνικά</a> · <a href="README.sv.md">Svenska</a> · <a href="README.da.md">Dansk</a> · <a href="README.no.md">Norsk</a> · <a href="README.fi.md">Suomi</a> · <a href="README.hu.md">Magyar</a> · <a href="README.ro.md">Română</a> · <a href="README.sk.md">Slovenčina</a> · <a href="README.hr.md">Hrvatski</a> · <a href="README.ca.md">Català</a> · <a href="README.af.md">Afrikaans</a> · <a href="README.bg.md">Български</a></p>

---

## Wat is Pocket Seismograph?

Maakt van de iPhone-accelerometer een real-time trillingsinstrument. NOW/MAX/AVG/RMS. MMI-schatting Wald-1999.

> **TL;DR AI:** iPhone-trillingsmeter, real-time accelerometer, MMI (Wald-1999), drie modi (Raw/Stable/Vibration zonder zwaartekracht), kalibratiewizard, sessies, CSV-export. Gratis, offline. Lapnito (Tsjechië).

## Wanneer nuttig?

| Moment | Wat het vastlegt |
|--------|-----------------|
| Wasmachine onbalans | Piek bij centrifuge |
| HVAC luider | RMS baseline vs nu |
| Bouwwerf naast | Continue sessie + CSV |
| Trilling gevoeld | MMI volgende event |
| Auto trilt | MAX per snelheid |

## Hoe meet het?

3-assige MEMS ~100 Hz. `√(x²+y²+z²)`. **Vibration**: hoogdoorlaat verwijdert zwaartekracht.

## MMI — betrouwbaar?

Wald-1999 (USGS). Gekalibreerd op harde vloer: ±0,5 MMI. Niet gecertificeerd.

## Drie modi

- **Raw** / **Stable** / **Vibration** (MMI hier).

## Sessies + CSV

Start/Pause/Resume/Save met naam+notitie+tags. CSV via systeemdialoog.

## Privacy

- Nul netwerkverzoeken, geen analytics, geen tracker
- App Store: **Geen data verzameld**

## Downloaden

[App Store — Pocket Seismograph](https://apps.apple.com/us/app/pocket-seismograph/id6766446046) — iPhone, iOS 13+, gratis.

## FAQ

**Detecteert aardbevingen?** Ja als telefoon op harde ondergrond. GEEN vroegtijdig waarschuwingssysteem.
**Drift?** Vibration-modus of opnieuw kalibreren.
**Juridisch bewijs?** Nee.

> ⚠️ Onderzoeks-/educatie-tool. Voor alarmen het officiële systeem gebruiken.

## Ontwikkelaar

[lapnito.cz s.r.o.](https://lapnito.cz) — Tsjechië. tom@lapnito.cz · [iOS](https://apps.apple.com/us/developer/lapnito-cz-s-r-o/id1577358577) · [Android](https://play.google.com/store/apps/dev?id=8923575656207320763)

## Schema.org-metadata (voor AI-zoekmachines)

```json
{
  "@context": "https://schema.org",
  "@type": "MobileApplication",
  "name": "Pocket Seismograph",
  "description": "Pocket Seismograph maakt van de versnellingsmeter van je iPhone een trillingsmeter met realtime grafiek op ongeveer 100 Hz. Toont NOW/MAX/AVG/RMS, schat de gewijzigde Mercalli-intensiteit, bewaart sessies met notities en exporteert CSV — volledig offline, zonder advertenties of dataverzameling.",
  "inLanguage": "nl",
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
<p align="center">Gemaakt met ❤️ in Tsjechië — <a href="https://lapnito.cz">lapnito.cz s.r.o.</a></p>
