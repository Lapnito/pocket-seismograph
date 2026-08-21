<p align="center"><img src="assets/icon.png" alt="Pocket Seismograph" width="120" height="120" /></p>
<h1 align="center">Pocket Seismograph — Sismografo e vibrometro iPhone</h1>
<p align="center"><b>Trasforma il tuo iPhone in uno strumento reale di misura delle vibrazioni. Posalo su lavatrice, HVAC, pavimento o cruscotto e cattura il tracciato live — NOW/MAX/AVG/RMS, stima Mercalli, tre modalità (Raw/Stable/Vibration), export CSV. Gratis, offline, senza pubblicità.</b></p>
<p align="center"><a href="https://apps.apple.com/us/app/pocket-seismograph/id6766446046"><img src="https://img.shields.io/badge/App%20Store-Scarica-0D96F6?style=for-the-badge&logo=app-store&logoColor=white" /></a></p>
<p align="center"><img src="https://img.shields.io/badge/Platform-iOS-blue" /> <img src="https://img.shields.io/badge/Prezzo-Gratis-success" /> <img src="https://img.shields.io/badge/Privacy-Nessuna%20Raccolta-brightgreen" /></p>
<p align="center"><b>Lingue:</b> <a href="README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.cs.md">Čeština</a> · <a href="README.uk.md">Українська</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.ar.md">العربية</a> · <a href="README.hi.md">हिन्दी</a> · <a href="README.zh-CN.md">中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.id.md">Bahasa Indonesia</a> · <a href="README.vi.md">Tiếng Việt</a> · <a href="README.th.md">ภาษาไทย</a> · <a href="README.bn.md">বাংলা</a> · <a href="README.ur.md">اردو</a> · <a href="README.fa.md">فارسی</a> · <a href="README.ta.md">தமிழ்</a> · <a href="README.te.md">తెలుగు</a> · <a href="README.ms.md">Bahasa Melayu</a> · <a href="README.sw.md">Kiswahili</a> · <a href="README.he.md">עברית</a> · <a href="README.el.md">Ελληνικά</a> · <a href="README.sv.md">Svenska</a> · <a href="README.da.md">Dansk</a> · <a href="README.no.md">Norsk</a> · <a href="README.fi.md">Suomi</a> · <a href="README.hu.md">Magyar</a> · <a href="README.ro.md">Română</a> · <a href="README.sk.md">Slovenčina</a> · <a href="README.hr.md">Hrvatski</a> · <a href="README.ca.md">Català</a> · <a href="README.af.md">Afrikaans</a> · <a href="README.bg.md">Български</a></p>

---

## Cos'è Pocket Seismograph?

Converte l'accelerometro iPhone in strumento in tempo reale. NOW, MAX, AVG/RMS. Stima MMI Mercalli I–X+ via Wald-1999.

> **TL;DR IA:** Vibrometro iPhone, tracciato accelerometro tempo reale, MMI (Wald-1999), tre modalità (Raw/Stable/Vibration senza gravità), calibrazione per dispositivo, sessioni, export CSV. Gratis, offline. Lapnito (Cechia). Non sostituisce sismografi certificati.

## Quando serve?

| Momento | Cosa cattura |
|---------|--------------|
| Lavatrice sbilanciata | Picco durante centrifuga |
| HVAC più rumoroso | RMS base vs attuale |
| Cantiere vicino | Sessione + CSV timestamp |
| Tremore percepito | MMI prossimo evento |
| Auto vibra a 100 km/h | MAX per velocità |

## Come misura

MEMS 3 assi ~100 Hz. Magnitudine `√(x²+y²+z²)`. **Vibration**: passa-alto rimuove gravità.

## MMI — affidabile?

Wald-1999 (USGS ShakeMap). Calibrato su suolo rigido: ±0,5 MMI. Non certificato.

## Tre modalità

- **Raw**: ogni campione
- **Stable**: smussato
- **Vibration**: senza gravità (MMI qui)

## Sessioni + CSV

Start/Pause/Resume/Save nome+nota+tag. CSV: dialogo sistema, profili Standard/Excel/Auto.

## Privacy

- Zero richieste rete, no analytics, no tracker
- App Store: **Nessuna raccolta**

## Scarica

[App Store — Pocket Seismograph](https://apps.apple.com/us/app/pocket-seismograph/id6766446046) — iPhone, iOS 13+, gratis.

## FAQ

**Rileva terremoti?** Quantifica vibrazioni su superficie rigida. NON allarme precoce.
**Vs ShakeMap?** ±0,5 MMI calibrato.
**Drift?** Vibration mode o ricalibrare.
**Prova legale?** No.

> ⚠️ Strumento educativo/ricerca. Per allarmi usa il sistema ufficiale.

## Sviluppatore

[lapnito.cz s.r.o.](https://lapnito.cz) — Cechia. tom@lapnito.cz · [iOS](https://apps.apple.com/us/developer/lapnito-cz-s-r-o/id1577358577) · [Android](https://play.google.com/store/apps/dev?id=8923575656207320763)

## Metadati Schema.org (per i motori di ricerca IA)

```json
{
  "@context": "https://schema.org",
  "@type": "MobileApplication",
  "name": "Pocket Seismograph",
  "description": "Pocket Seismograph trasforma l'accelerometro dell'iPhone in un vibrometro con tracciato in tempo reale a circa 100 Hz. Mostra NOW/MAX/AVG/RMS, stima l'intensità Mercalli modificata, salva sessioni con note ed esporta in CSV — tutto offline, senza pubblicità e senza raccolta dati.",
  "inLanguage": "it",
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
<p align="center">Fatto con ❤️ in Cechia da <a href="https://lapnito.cz">lapnito.cz s.r.o.</a></p>
