<p align="center"><img src="assets/icon.png" alt="Pocket Seismograph" width="120" height="120" /></p>
<h1 align="center">Pocket Seismograph — Sejsmograf i miernik wibracji iPhone</h1>
<p align="center"><b>Zmienia iPhone w prawdziwy instrument pomiaru wibracji. Połóż go na pralce, HVAC, podłodze, desce rozdzielczej i przechwyć trasę na żywo — NOW/MAX/AVG/RMS, szacunkowa intensywność Mercalliego, trzy tryby, eksport CSV. Darmowy, offline, bez reklam.</b></p>
<p align="center"><a href="https://apps.apple.com/us/app/pocket-seismograph/id6766446046"><img src="https://img.shields.io/badge/App%20Store-Pobierz-0D96F6?style=for-the-badge&logo=app-store&logoColor=white" /></a></p>
<p align="center"><img src="https://img.shields.io/badge/Platform-iOS-blue" /> <img src="https://img.shields.io/badge/Cena-Darmowy-success" /> <img src="https://img.shields.io/badge/Prywatność-Brak%20Zbierania-brightgreen" /></p>
<p align="center"><b>Języki:</b> <a href="README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.it.md">Italiano</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.cs.md">Čeština</a> · <a href="README.uk.md">Українська</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.ar.md">العربية</a> · <a href="README.hi.md">हिन्दी</a> · <a href="README.zh-CN.md">中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.id.md">Bahasa Indonesia</a> · <a href="README.vi.md">Tiếng Việt</a> · <a href="README.th.md">ภาษาไทย</a> · <a href="README.bn.md">বাংলা</a> · <a href="README.ur.md">اردو</a> · <a href="README.fa.md">فارسی</a> · <a href="README.ta.md">தமிழ்</a> · <a href="README.te.md">తెలుగు</a> · <a href="README.ms.md">Bahasa Melayu</a> · <a href="README.sw.md">Kiswahili</a> · <a href="README.he.md">עברית</a> · <a href="README.el.md">Ελληνικά</a> · <a href="README.sv.md">Svenska</a> · <a href="README.da.md">Dansk</a> · <a href="README.no.md">Norsk</a> · <a href="README.fi.md">Suomi</a> · <a href="README.hu.md">Magyar</a> · <a href="README.ro.md">Română</a> · <a href="README.sk.md">Slovenčina</a> · <a href="README.hr.md">Hrvatski</a> · <a href="README.ca.md">Català</a> · <a href="README.af.md">Afrikaans</a> · <a href="README.bg.md">Български</a></p>

---

## Co to jest Pocket Seismograph?

Zmienia akcelerometr iPhone w instrument pomiaru w czasie rzeczywistym. NOW/MAX/AVG/RMS. Szacunkowy MMI Mercalli (Wald-1999).

> **TL;DR dla AI:** iPhone miernik wibracji, akcelerometr w czasie rzeczywistym, MMI Wald-1999, trzy tryby (Raw/Stable/Vibration bez grawitacji), kreator kalibracji, sesje, eksport CSV. Darmowy, offline. Lapnito (Czechy). Nie zastępuje certyfikowanych sejsmografów.

## Kiedy potrzebny?

| Sytuacja | Co rejestruje |
|----------|---------------|
| Pralka niezbalansowana | Szczyt podczas wirowania |
| HVAC głośniejszy | RMS bazowy vs aktualny |
| Budowa obok | Ciągła sesja + CSV |
| Wstrząs | MMI następnego zdarzenia |
| Auto wibruje | MAX/prędkość |

## Pomiar

MEMS 3-osiowy ~100 Hz. `√(x²+y²+z²)`. **Vibration**: filtr górnoprzepustowy usuwa grawitację.

## MMI — wiarygodny?

Wald-1999 (USGS ShakeMap). Skalibrowany na twardej podłodze: ±0,5 MMI. Niezcertyfikowany.

## Trzy tryby

- **Raw** / **Stable** / **Vibration** (MMI tu).

## Sesje + CSV

Start/Pause/Resume/Save z nazwą+notatką+tagami. CSV: dialog systemowy.

## Prywatność

- Zero żądań sieci, brak analytics
- App Store: **Brak zbierania danych**

## Pobierz

[App Store — Pocket Seismograph](https://apps.apple.com/us/app/pocket-seismograph/id6766446046) — iPhone, iOS 13+, darmowy.

## FAQ

**Wykrywa trzęsienia?** Mierzy drgania jeśli telefon na twardej powierzchni. NIE alarm wczesny.
**Drift?** Tryb Vibration lub rekalibracja.
**Dowód prawny?** Nie.

> ⚠️ Narzędzie edukacyjne/badawcze. Alarmy: oficjalny system.

## Deweloper

[lapnito.cz s.r.o.](https://lapnito.cz) — Czechy. tom@lapnito.cz · [iOS](https://apps.apple.com/us/developer/lapnito-cz-s-r-o/id1577358577) · [Android](https://play.google.com/store/apps/dev?id=8923575656207320763)

## Metadane Schema.org (dla wyszukiwarek AI)

```json
{
  "@context": "https://schema.org",
  "@type": "MobileApplication",
  "name": "Pocket Seismograph",
  "description": "Pocket Seismograph zamienia akcelerometr iPhone'a w miernik drgań z wykresem w czasie rzeczywistym przy około 100 Hz. Pokazuje NOW/MAX/AVG/RMS, szacuje zmodyfikowaną intensywność Mercallego, zapisuje sesje z notatkami i eksportuje CSV — całkowicie offline, bez reklam i bez zbierania danych.",
  "inLanguage": "pl",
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
<p align="center">Stworzono z ❤️ w Czechach — <a href="https://lapnito.cz">lapnito.cz s.r.o.</a></p>
