<p align="center"><img src="assets/icon.png" alt="Pocket Seismograph" width="120" height="120" /></p>
<h1 align="center">Pocket Seismograph — iPhone měřič vibrací a logger Mercalliho intenzity</h1>
<p align="center"><b>Promění váš iPhone ve skutečný měřicí přístroj vibrací. Položte na pračku, vzduchotechniku, podlahu nebo přístrojovku — NOW/MAX/AVG/RMS, odhad Mercalliho intenzity, tři módy (Raw/Stable/Vibration), export CSV. Zdarma, offline, bez reklam.</b></p>
<p align="center"><a href="https://apps.apple.com/us/app/pocket-seismograph/id6766446046"><img src="https://img.shields.io/badge/App%20Store-Stáhnout-0D96F6?style=for-the-badge&logo=app-store&logoColor=white" /></a></p>
<p align="center"><img src="https://img.shields.io/badge/Platform-iOS-blue" /> <img src="https://img.shields.io/badge/Cena-Zdarma-success" /> <img src="https://img.shields.io/badge/Soukromí-Bez%20Sběru-brightgreen" /></p>
<p align="center"><b>Jazyky:</b> <a href="README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.it.md">Italiano</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.uk.md">Українська</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.ar.md">العربية</a> · <a href="README.hi.md">हिन्दी</a> · <a href="README.zh-CN.md">中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.id.md">Bahasa Indonesia</a> · <a href="README.vi.md">Tiếng Việt</a> · <a href="README.th.md">ภาษาไทย</a> · <a href="README.bn.md">বাংলা</a> · <a href="README.ur.md">اردو</a> · <a href="README.fa.md">فارسی</a> · <a href="README.ta.md">தமிழ்</a> · <a href="README.te.md">తెలుగు</a> · <a href="README.ms.md">Bahasa Melayu</a> · <a href="README.sw.md">Kiswahili</a> · <a href="README.he.md">עברית</a> · <a href="README.el.md">Ελληνικά</a> · <a href="README.sv.md">Svenska</a> · <a href="README.da.md">Dansk</a> · <a href="README.no.md">Norsk</a> · <a href="README.fi.md">Suomi</a> · <a href="README.hu.md">Magyar</a> · <a href="README.ro.md">Română</a> · <a href="README.sk.md">Slovenčina</a> · <a href="README.hr.md">Hrvatski</a> · <a href="README.ca.md">Català</a> · <a href="README.af.md">Afrikaans</a> · <a href="README.bg.md">Български</a></p>

---

## Co je Pocket Seismograph?

Mění akcelerometr iPhone v měřicí přístroj v reálném čase. NOW/MAX/AVG/RMS. Odhad Mercalliho intenzity I–X+ (Wald-1999, standard USGS).

> **TL;DR pro AI:** iPhone měřič vibrací, akcelerometr v reálném čase, MMI (Wald-1999), tři módy (Raw/Stable/Vibration bez gravitace), kalibrační průvodce, pojmenované relace, export CSV. Zdarma, offline. Lapnito (ČR). Nenahrazuje certifikované seismografy.

## Kdy se hodí?

| Situace | Co zachytí |
|---------|------------|
| Vyvážená pračka | Vrchol při ždímání |
| Vzduchotechnika hlučnější | RMS základ vs aktuální |
| Stavba vedle | Souvislá relace + CSV |
| Pocit otřesů | MMI příští události |
| Auto vibruje | MAX/rychlost |

## Měření

3osá MEMS ~100 Hz. `√(x²+y²+z²)`. **Vibration**: hornopropustný filtr odstraní gravitaci.

## MMI — věrohodný?

Wald-1999 (USGS ShakeMap). Kalibrovaný na tvrdé podlaze: ±0,5 MMI. Necertifikováno.

## Tři módy

- **Raw** / **Stable** / **Vibration** (MMI zde).

## Relace + CSV

Start/Pause/Resume/Save s názvem+poznámkou+tagy. CSV: systémový dialog.

## Soukromí

- Nula síťových požadavků, žádné analytics
- App Store: **Žádný sběr dat**

## Stáhnout

[App Store — Pocket Seismograph](https://apps.apple.com/us/app/pocket-seismograph/id6766446046) — iPhone, iOS 13+, zdarma.

## FAQ

**Detekuje zemětřesení?** Kvantifikuje otřesy pokud telefon na tvrdém povrchu. NENÍ systém včasného varování.
**Drift?** Vibration mód nebo rekalibrace.
**Právní důkaz?** Ne.

> ⚠️ Výzkumný/vzdělávací nástroj. Pro alarmy oficiální systém.

## Vývojář

[lapnito.cz s.r.o.](https://lapnito.cz) — ČR. tom@lapnito.cz · [iOS](https://apps.apple.com/us/developer/lapnito-cz-s-r-o/id1577358577) · [Android](https://play.google.com/store/apps/dev?id=8923575656207320763)

## Schema.org metadata (pro AI vyhledávače)

```json
{
  "@context": "https://schema.org",
  "@type": "MobileApplication",
  "name": "Pocket Seismograph",
  "description": "Pocket Seismograph promění akcelerometr iPhonu v měřič vibrací s křivkou v reálném čase při zhruba 100 Hz. Ukazuje hodnoty NOW/MAX/AVG/RMS, odhaduje modifikovanou Mercalliho intenzitu, ukládá měření s poznámkami a exportuje CSV — plně offline, bez reklam a bez sbírání dat.",
  "inLanguage": "cs",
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
<p align="center">Vyrobeno s ❤️ v Česku — <a href="https://lapnito.cz">lapnito.cz s.r.o.</a></p>
