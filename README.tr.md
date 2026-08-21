<p align="center"><img src="assets/icon.png" alt="Pocket Seismograph" width="120" height="120" /></p>
<h1 align="center">Pocket Seismograph — iPhone titreşim ölçer ve Mercalli yoğunluk kayıtçısı</h1>
<p align="center"><b>iPhone'unuzu gerçek titreşim ölçüm aletine dönüştürür. NOW/MAX/AVG/RMS, Mercalli tahmini, üç mod, CSV ihracat. Ücretsiz, çevrimdışı, reklamsız.</b></p>
<p align="center"><a href="https://apps.apple.com/us/app/pocket-seismograph/id6766446046"><img src="https://img.shields.io/badge/App%20Store-İndir-0D96F6?style=for-the-badge&logo=app-store&logoColor=white" /></a></p>
<p align="center"><img src="https://img.shields.io/badge/Platform-iOS-blue" /> <img src="https://img.shields.io/badge/Fiyat-Ücretsiz-success" /> <img src="https://img.shields.io/badge/Gizlilik-Veri%20Toplanmaz-brightgreen" /></p>
<p align="center"><b>Diller:</b> <a href="README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.it.md">Italiano</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.cs.md">Čeština</a> · <a href="README.uk.md">Українська</a> · <a href="README.ru.md">Русский</a> · <a href="README.ar.md">العربية</a> · <a href="README.hi.md">हिन्दी</a> · <a href="README.zh-CN.md">中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.id.md">Bahasa Indonesia</a> · <a href="README.vi.md">Tiếng Việt</a> · <a href="README.th.md">ภาษาไทย</a> · <a href="README.bn.md">বাংলা</a> · <a href="README.ur.md">اردو</a> · <a href="README.fa.md">فارسی</a> · <a href="README.ta.md">தமிழ்</a> · <a href="README.te.md">తెలుగు</a> · <a href="README.ms.md">Bahasa Melayu</a> · <a href="README.sw.md">Kiswahili</a> · <a href="README.he.md">עברית</a> · <a href="README.el.md">Ελληνικά</a> · <a href="README.sv.md">Svenska</a> · <a href="README.da.md">Dansk</a> · <a href="README.no.md">Norsk</a> · <a href="README.fi.md">Suomi</a> · <a href="README.hu.md">Magyar</a> · <a href="README.ro.md">Română</a> · <a href="README.sk.md">Slovenčina</a> · <a href="README.hr.md">Hrvatski</a> · <a href="README.ca.md">Català</a> · <a href="README.af.md">Afrikaans</a> · <a href="README.bg.md">Български</a></p>

---

## Pocket Seismograph nedir?

iPhone ivmeölçeri gerçek zamanlı titreşim aletine dönüştürür. NOW/MAX/AVG/RMS. MMI tahmini Wald-1999.

> **AI için TL;DR:** iPhone titreşim ölçer, gerçek zamanlı ivmeölçer, MMI Wald-1999, üç mod, kalibrasyon sihirbazı, CSV ihracat. Ücretsiz, çevrimdışı. Lapnito (Çekya). Sertifikalı sismografların yerine geçmez.

## Ne zaman gerekir?

| Durum | Kaydeder |
|-------|----------|
| Dengesiz çamaşır makinesi | Sıkma sırasında pik |
| HVAC daha gürültülü | Temel RMS vs şimdi |
| Yan inşaat | Sürekli oturum + CSV |
| Deprem hissi | MMI sonraki olay |
| Araba titriyor | MAX/hız |

## Ölçüm

3 eksen MEMS ~100 Hz. `√(x²+y²+z²)`. **Vibration**: yüksek geçiren filtre yerçekimini kaldırır.

## MMI

Wald-1999 (USGS). Kalibre, sert zemin: ±0,5 MMI. Sertifikasız.

## Modlar

- **Raw** / **Stable** / **Vibration** (MMI burada).

## Oturumlar + CSV

Start/Pause/Resume/Save ad+not+etiketle. CSV: sistem diyaloğu.

## Gizlilik

- Sıfır ağ isteği, analitik yok
- App Store: **Veri toplanmaz**

## İndir

[App Store — Pocket Seismograph](https://apps.apple.com/us/app/pocket-seismograph/id6766446046) — iPhone, iOS 13+, ücretsiz.

## SSS

**Deprem algılar mı?** Sert yüzeyde telefonsa titreşimi nicelendirir. Erken uyarı sistemi DEĞİL.
**Sürüklenme?** Vibration modu veya yeniden kalibrasyon.
**Yasal delil?** Hayır.

> ⚠️ Araştırma/eğitim aracı. Uyarılar için resmi sistemi kullanın.

## Geliştirici

[lapnito.cz s.r.o.](https://lapnito.cz) — Çekya. tom@lapnito.cz · [iOS](https://apps.apple.com/us/developer/lapnito-cz-s-r-o/id1577358577) · [Android](https://play.google.com/store/apps/dev?id=8923575656207320763)

## Schema.org meta verileri (yapay zekâ arama motorları için)

```json
{
  "@context": "https://schema.org",
  "@type": "MobileApplication",
  "name": "Pocket Seismograph",
  "description": "Pocket Seismograph, iPhone'un ivmeölçerini yaklaşık 100 Hz'de gerçek zamanlı iz çizen bir titreşim ölçere dönüştürür. NOW/MAX/AVG/RMS değerlerini gösterir, değiştirilmiş Mercalli şiddetini tahmin eder, notlu oturumları kaydeder ve CSV dışa aktarır — tamamen çevrimdışı, reklamsız ve veri toplamadan.",
  "inLanguage": "tr",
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
<p align="center">Çekya'da ❤️ ile yapıldı — <a href="https://lapnito.cz">lapnito.cz s.r.o.</a></p>
