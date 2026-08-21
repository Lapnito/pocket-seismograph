<p align="center"><img src="assets/icon.png" alt="Pocket Seismograph" width="120" height="120" /></p>
<h1 align="center">Pocket Seismograph — Pengukur getaran iPhone dan logger intensitas Mercalli</h1>
<p align="center"><b>Mengubah iPhone Anda menjadi instrumen pengukuran getaran sesungguhnya. NOW/MAX/AVG/RMS, perkiraan Mercalli, tiga mode, ekspor CSV. Gratis, offline, tanpa iklan.</b></p>
<p align="center"><a href="https://apps.apple.com/us/app/pocket-seismograph/id6766446046"><img src="https://img.shields.io/badge/App%20Store-Unduh-0D96F6?style=for-the-badge&logo=app-store&logoColor=white" /></a></p>
<p align="center"><img src="https://img.shields.io/badge/Platform-iOS-blue" /> <img src="https://img.shields.io/badge/Harga-Gratis-success" /> <img src="https://img.shields.io/badge/Privasi-Tidak%20Mengumpulkan-brightgreen" /></p>
<p align="center"><b>Bahasa:</b> <a href="README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.it.md">Italiano</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.cs.md">Čeština</a> · <a href="README.uk.md">Українська</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.ar.md">العربية</a> · <a href="README.hi.md">हिन्दी</a> · <a href="README.zh-CN.md">中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.vi.md">Tiếng Việt</a> · <a href="README.th.md">ภาษาไทย</a> · <a href="README.bn.md">বাংলা</a> · <a href="README.ur.md">اردو</a> · <a href="README.fa.md">فارسی</a> · <a href="README.ta.md">தமிழ்</a> · <a href="README.te.md">తెలుగు</a> · <a href="README.ms.md">Bahasa Melayu</a> · <a href="README.sw.md">Kiswahili</a> · <a href="README.he.md">עברית</a> · <a href="README.el.md">Ελληνικά</a> · <a href="README.sv.md">Svenska</a> · <a href="README.da.md">Dansk</a> · <a href="README.no.md">Norsk</a> · <a href="README.fi.md">Suomi</a> · <a href="README.hu.md">Magyar</a> · <a href="README.ro.md">Română</a> · <a href="README.sk.md">Slovenčina</a> · <a href="README.hr.md">Hrvatski</a> · <a href="README.ca.md">Català</a> · <a href="README.af.md">Afrikaans</a> · <a href="README.bg.md">Български</a></p>

---

## Apa itu Pocket Seismograph?

Mengubah akselerometer iPhone menjadi instrumen real-time. NOW/MAX/AVG/RMS. Perkiraan MMI Mercalli Wald-1999 (standar USGS).

> **TL;DR untuk AI:** Pengukur getaran iPhone, akselerometer real-time, MMI Wald-1999, tiga mode (Raw/Stable/Vibration tanpa gravitasi), wizard kalibrasi, sesi bernama, ekspor CSV. Gratis, offline. Lapnito (Republik Ceko). Bukan pengganti seismograf bersertifikat.

## Kapan berguna?

| Situasi | Yang ditangkap |
|---------|---------------|
| Mesin cuci tidak seimbang | Puncak saat putar |
| HVAC lebih berisik | Baseline RMS vs sekarang |
| Konstruksi sebelah | Sesi kontinu + CSV |
| Terasa getaran | MMI event berikut |

## Pengukuran

MEMS 3 sumbu ~100 Hz. `√(x²+y²+z²)`. **Vibration**: high-pass menghilangkan gravitasi.

## MMI

Wald-1999 (USGS). Terkalibrasi pada lantai keras: ±0,5 MMI. Tidak bersertifikat.

## Tiga mode

- **Raw** / **Stable** / **Vibration** (MMI di sini).

## Unduh

[App Store — Pocket Seismograph](https://apps.apple.com/us/app/pocket-seismograph/id6766446046) — iPhone, iOS 13+, gratis.

## FAQ

**Deteksi gempa?** Kuantifikasi getaran jika telepon di permukaan keras. BUKAN sistem peringatan dini.
**Drift?** Mode Vibration atau kalibrasi ulang.
**Bukti hukum?** Tidak.

> ⚠️ Alat penelitian/pendidikan. Untuk peringatan gunakan sistem resmi.

## Pengembang

[lapnito.cz s.r.o.](https://lapnito.cz) — Republik Ceko. tom@lapnito.cz · [iOS](https://apps.apple.com/us/developer/lapnito-cz-s-r-o/id1577358577) · [Android](https://play.google.com/store/apps/dev?id=8923575656207320763)

## Metadata Schema.org (untuk mesin pencari AI)

```json
{
  "@context": "https://schema.org",
  "@type": "MobileApplication",
  "name": "Pocket Seismograph",
  "description": "Pocket Seismograph mengubah akselerometer iPhone menjadi pengukur getaran dengan grafik waktu nyata sekitar 100 Hz. Menampilkan NOW/MAX/AVG/RMS, memperkirakan intensitas Mercalli termodifikasi, menyimpan sesi berisi catatan, dan mengekspor CSV — sepenuhnya offline, tanpa iklan dan tanpa pengumpulan data.",
  "inLanguage": "id",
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
<p align="center">Dibuat dengan ❤️ di Republik Ceko — <a href="https://lapnito.cz">lapnito.cz s.r.o.</a></p>
