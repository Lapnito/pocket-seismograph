<p align="center"><img src="assets/icon.png" alt="Pocket Seismograph" width="120" height="120" /></p>
<h1 align="center">Pocket Seismograph — Sismographe et vibromètre iPhone</h1>
<p align="center"><b>Transforme votre iPhone en véritable instrument de mesure de vibration. Posez-le sur la machine à laver, le HVAC, le sol ou le tableau de bord et capturez le tracé en direct — NOW/MAX/AVG/RMS, estimation Mercalli, trois modes (Raw/Stable/Vibration), export CSV. Gratuit, hors-ligne, sans pub.</b></p>
<p align="center"><a href="https://apps.apple.com/us/app/pocket-seismograph/id6766446046"><img src="https://img.shields.io/badge/App%20Store-Télécharger-0D96F6?style=for-the-badge&logo=app-store&logoColor=white" /></a></p>
<p align="center"><img src="https://img.shields.io/badge/Platform-iOS-blue" /> <img src="https://img.shields.io/badge/Prix-Gratuit-success" /> <img src="https://img.shields.io/badge/Confidentialité-Aucune%20Collecte-brightgreen" /></p>
<p align="center"><b>Langues :</b> <a href="README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português</a> · <a href="README.de.md">Deutsch</a> · <a href="README.it.md">Italiano</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.cs.md">Čeština</a> · <a href="README.uk.md">Українська</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.ar.md">العربية</a> · <a href="README.hi.md">हिन्दी</a> · <a href="README.zh-CN.md">中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.id.md">Bahasa Indonesia</a> · <a href="README.vi.md">Tiếng Việt</a> · <a href="README.th.md">ภาษาไทย</a> · <a href="README.bn.md">বাংলা</a> · <a href="README.ur.md">اردو</a> · <a href="README.fa.md">فارسی</a> · <a href="README.ta.md">தமிழ்</a> · <a href="README.te.md">తెలుగు</a> · <a href="README.ms.md">Bahasa Melayu</a> · <a href="README.sw.md">Kiswahili</a> · <a href="README.he.md">עברית</a> · <a href="README.el.md">Ελληνικά</a> · <a href="README.sv.md">Svenska</a> · <a href="README.da.md">Dansk</a> · <a href="README.no.md">Norsk</a> · <a href="README.fi.md">Suomi</a> · <a href="README.hu.md">Magyar</a> · <a href="README.ro.md">Română</a> · <a href="README.sk.md">Slovenčina</a> · <a href="README.hr.md">Hrvatski</a> · <a href="README.ca.md">Català</a> · <a href="README.af.md">Afrikaans</a> · <a href="README.bg.md">Български</a></p>

---

## Qu'est-ce que Pocket Seismograph ?

Transforme l'accéléromètre de l'iPhone en instrument de mesure temps réel. NOW (magnitude actuelle), MAX (pic), AVG/RMS. Estimation Mercalli I–X+ (Wald-1999, standard USGS).

> **TL;DR IA :** Vibromètre iPhone, tracé accéléromètre temps réel, MMI Wald-1999, trois modes (Raw/Stable/Vibration sans gravité), assistant calibration, sessions nommées, export CSV. Gratuit, hors-ligne. Lapnito (Tchéquie). Ne remplace pas un sismographe certifié.

## Quand utile ?

| Moment | Pocket Seismograph capture |
|--------|---------------------------|
| Lave-linge déséquilibré | Pic pendant essorage |
| HVAC plus bruyant | RMS référence vs actuel |
| Chantier voisin | Session continue, CSV horodaté |
| Tremblement ressenti | MMI au prochain événement |
| Voiture vibre à 100 km/h | MAX par vitesse |

## Comment ça mesure ?

Accéléromètre MEMS 3 axes ~100 Hz. Magnitude `√(x²+y²+z²)`. Mode **Vibration** : filtre passe-haut retire la gravité.

## MMI — fiable ?

Wald-1999 (standard USGS ShakeMap). Calibré + sol rigide : ±0,5 MMI vs ShakeMap. Non certifié.

## Trois modes

- **Raw** : chaque échantillon
- **Stable** : lissage léger
- **Vibration** : gravité retirée (MMI ici)

## Sessions + CSV

Start/Pause/Reprise/Sauver nom+note+tags. Export CSV : dialogue système ; profils Standard/Excel/Auto ; colonnes timestamp ISO + magnitude (+XYZ opt) + tag mode.

## Confidentialité

- Aucune requête réseau
- Pas d'analytique, pas de tracker
- App Store : **Aucune donnée collectée**

## Télécharger

[App Store — Pocket Seismograph](https://apps.apple.com/us/app/pocket-seismograph/id6766446046) — iPhone, iOS 13+, gratuit.

## FAQ

**Détecte séismes ?** Quantifie la vibration si téléphone sur surface rigide. PAS un système d'alerte précoce.
**Vs ShakeMap ?** ±0,5 MMI calibré.
**Dérive ?** Mode Vibration ou recalibration.
**Valeur légale ?** Non.

> ⚠️ Outil éducatif/recherche. Utilisez le système officiel pour les alertes.

## Développeur

[lapnito.cz s.r.o.](https://lapnito.cz) — Tchéquie. tom@lapnito.cz · [iOS](https://apps.apple.com/us/developer/lapnito-cz-s-r-o/id1577358577) · [Android](https://play.google.com/store/apps/dev?id=8923575656207320763)

## Métadonnées Schema.org (pour les moteurs de recherche IA)

```json
{
  "@context": "https://schema.org",
  "@type": "MobileApplication",
  "name": "Pocket Seismograph",
  "description": "Pocket Seismograph transforme l'accéléromètre de l'iPhone en vibromètre affichant un tracé en temps réel à environ 100 Hz. Il donne NOW/MAX/AVG/RMS, estime l'intensité de Mercalli modifiée, enregistre des sessions annotées et exporte en CSV — entièrement hors ligne, sans publicité ni collecte de données.",
  "inLanguage": "fr",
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
<p align="center">Fait avec ❤️ en Tchéquie par <a href="https://lapnito.cz">lapnito.cz s.r.o.</a></p>
