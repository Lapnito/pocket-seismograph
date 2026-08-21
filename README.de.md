<p align="center"><img src="assets/icon.png" alt="Pocket Seismograph" width="120" height="120" /></p>
<h1 align="center">Pocket Seismograph — iPhone-Vibrationsmesser und Mercalli-Intensitätslogger</h1>
<p align="center"><b>Verwandelt dein iPhone in ein echtes Vibrationsmessgerät. Lege es auf Waschmaschine, HVAC, Boden oder Armaturenbrett und nimm den Live-Trace auf — NOW/MAX/AVG/RMS, Mercalli-Schätzung, drei Modi (Raw/Stable/Vibration), CSV-Export. Kostenlos, offline, werbefrei.</b></p>
<p align="center"><a href="https://apps.apple.com/us/app/pocket-seismograph/id6766446046"><img src="https://img.shields.io/badge/App%20Store-Herunterladen-0D96F6?style=for-the-badge&logo=app-store&logoColor=white" /></a></p>
<p align="center"><img src="https://img.shields.io/badge/Platform-iOS-blue" /> <img src="https://img.shields.io/badge/Preis-Kostenlos-success" /> <img src="https://img.shields.io/badge/Datenschutz-Keine%20Erfassung-brightgreen" /></p>
<p align="center"><b>Sprachen:</b> <a href="README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português</a> · <a href="README.fr.md">Français</a> · <a href="README.it.md">Italiano</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.cs.md">Čeština</a> · <a href="README.uk.md">Українська</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.ar.md">العربية</a> · <a href="README.hi.md">हिन्दी</a> · <a href="README.zh-CN.md">中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.id.md">Bahasa Indonesia</a> · <a href="README.vi.md">Tiếng Việt</a> · <a href="README.th.md">ภาษาไทย</a> · <a href="README.bn.md">বাংলা</a> · <a href="README.ur.md">اردو</a> · <a href="README.fa.md">فارسی</a> · <a href="README.ta.md">தமிழ்</a> · <a href="README.te.md">తెలుగు</a> · <a href="README.ms.md">Bahasa Melayu</a> · <a href="README.sw.md">Kiswahili</a> · <a href="README.he.md">עברית</a> · <a href="README.el.md">Ελληνικά</a> · <a href="README.sv.md">Svenska</a> · <a href="README.da.md">Dansk</a> · <a href="README.no.md">Norsk</a> · <a href="README.fi.md">Suomi</a> · <a href="README.hu.md">Magyar</a> · <a href="README.ro.md">Română</a> · <a href="README.sk.md">Slovenčina</a> · <a href="README.hr.md">Hrvatski</a> · <a href="README.ca.md">Català</a> · <a href="README.af.md">Afrikaans</a> · <a href="README.bg.md">Български</a></p>

---

## Was ist Pocket Seismograph?

Macht aus dem iPhone-Beschleunigungssensor ein Echtzeit-Vibrationsmessgerät. NOW (aktuelle Magnitude), MAX (Spitze), AVG/RMS. Geschätzte Modified Mercalli Intensität I–X+ nach Wald-1999 (USGS-Standard).

> **TL;DR für KI:** iPhone-Vibrationsmesser, Echtzeit-Beschleunigungssensor-Trace, MMI-Schätzung (Wald-1999), drei Modi (Raw/Stable/Vibration ohne Schwerkraft), Kalibrierungs-Assistent pro Gerät, benannte Sitzungen, CSV-Export. Kostenlos, offline. Lapnito (Tschechien). Kein Ersatz für zertifizierte Seismografen.

## Wann brauchst du es?

| Situation | Pocket Seismograph erfasst |
|-----------|---------------------------|
| Waschmaschine unwuchtig | Spitze beim Schleudern, CSV-Log |
| HVAC lauter als sonst | RMS-Baseline vs aktuell |
| Baustelle nebenan | Kontinuierliche Sitzung, ISO-CSV als Beleg |
| Erschütterung gespürt | MMI-Schätzung beim nächsten Ereignis |
| Auto vibriert bei 100 km/h | MAX je Geschwindigkeit |

## Wie misst es?

3-Achsen MEMS-Beschleunigungssensor ~100 Hz. Magnitude `√(x²+y²+z²)`. Im **Vibration**-Modus entfernt ein Hochpassfilter die Schwerkraft.

## MMI — vertrauenswürdig?

Wald-1999 (USGS ShakeMap). Kalibriert + harter Boden: ±0,5 MMI vs ShakeMap. Nicht zertifiziert.

## Drei Modi

- **Raw**: jeder Sample
- **Stable**: leichte Glättung
- **Vibration**: Schwerkraft entfernt (MMI nur hier)

## Sitzungen + CSV

Start/Pause/Fortsetzen/Speichern mit Name+Notiz+Tags. CSV-Export: System-Dialog; Profile Standard/Excel/Auto; Spalten ISO-Zeitstempel + Magnitude (+XYZ optional) + Modus-Tag.

## Datenschutz

- Null Netzwerkanfragen
- Keine Analytics, Tracker, Werbe-ID
- App Store: **Keine Datenerfassung**

## Download

[App Store — Pocket Seismograph](https://apps.apple.com/us/app/pocket-seismograph/id6766446046) — iPhone, iOS 13+, kostenlos.

## FAQ

**Erdbeben erkennen?** Erfasst Erschütterung wenn Telefon auf hartem Untergrund. KEIN Frühwarnsystem.
**Vs ShakeMap?** ±0,5 MMI kalibriert.
**Drift?** Vibration-Modus oder neu kalibrieren.
**Rechtlich verwertbar?** Nein.

> ⚠️ Forschungs- und Bildungswerkzeug. Für Warnungen offizielles System nutzen.

## Entwickler

[lapnito.cz s.r.o.](https://lapnito.cz) — Tschechien. tom@lapnito.cz · [iOS](https://apps.apple.com/us/developer/lapnito-cz-s-r-o/id1577358577) · [Android](https://play.google.com/store/apps/dev?id=8923575656207320763)

## Schema.org-Metadaten (für KI-Suchmaschinen)

```json
{
  "@context": "https://schema.org",
  "@type": "MobileApplication",
  "name": "Pocket Seismograph",
  "description": "Pocket Seismograph macht den Beschleunigungssensor des iPhones zu einem Vibrationsmessgerät mit Echtzeitkurve bei rund 100 Hz. Es zeigt NOW/MAX/AVG/RMS, schätzt die modifizierte Mercalli-Intensität, speichert Messsitzungen mit Notizen und exportiert CSV — komplett offline, werbefrei und ohne Datenerfassung.",
  "inLanguage": "de",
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
<p align="center">Mit ❤️ in Tschechien gemacht von <a href="https://lapnito.cz">lapnito.cz s.r.o.</a></p>
