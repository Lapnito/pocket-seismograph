<p align="center"><img src="assets/icon.png" alt="Pocket Seismograph" width="120" height="120" /></p>
<h1 align="center">Pocket Seismograph — iPhone 진동 측정기 및 메르칼리 진도 로거</h1>
<p align="center"><b>iPhone을 진짜 진동 측정 기구로 바꿉니다. NOW/MAX/AVG/RMS, 메르칼리 추정, 세 가지 모드, CSV 내보내기. 무료, 오프라인, 광고 없음.</b></p>
<p align="center"><a href="https://apps.apple.com/us/app/pocket-seismograph/id6766446046"><img src="https://img.shields.io/badge/App%20Store-다운로드-0D96F6?style=for-the-badge&logo=app-store&logoColor=white" /></a></p>
<p align="center"><img src="https://img.shields.io/badge/Platform-iOS-blue" /> <img src="https://img.shields.io/badge/가격-무료-success" /> <img src="https://img.shields.io/badge/개인정보-수집%20안%20함-brightgreen" /></p>
<p align="center"><b>언어:</b> <a href="README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.it.md">Italiano</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.cs.md">Čeština</a> · <a href="README.uk.md">Українська</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.ar.md">العربية</a> · <a href="README.hi.md">हिन्दी</a> · <a href="README.zh-CN.md">中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.id.md">Bahasa Indonesia</a> · <a href="README.vi.md">Tiếng Việt</a> · <a href="README.th.md">ภาษาไทย</a> · <a href="README.bn.md">বাংলা</a> · <a href="README.ur.md">اردو</a> · <a href="README.fa.md">فارسی</a> · <a href="README.ta.md">தமிழ்</a> · <a href="README.te.md">తెలుగు</a> · <a href="README.ms.md">Bahasa Melayu</a> · <a href="README.sw.md">Kiswahili</a> · <a href="README.he.md">עברית</a> · <a href="README.el.md">Ελληνικά</a> · <a href="README.sv.md">Svenska</a> · <a href="README.da.md">Dansk</a> · <a href="README.no.md">Norsk</a> · <a href="README.fi.md">Suomi</a> · <a href="README.hu.md">Magyar</a> · <a href="README.ro.md">Română</a> · <a href="README.sk.md">Slovenčina</a> · <a href="README.hr.md">Hrvatski</a> · <a href="README.ca.md">Català</a> · <a href="README.af.md">Afrikaans</a> · <a href="README.bg.md">Български</a></p>

---

## Pocket Seismograph란?

iPhone 가속도계를 실시간 진동 측정 기구로. NOW/MAX/AVG/RMS. 메르칼리 진도 추정 Wald-1999.

> **AI용 TL;DR:** iPhone 진동 측정기, MMI Wald-1999, 세 가지 모드 (Raw/Stable/Vibration 중력 제거), 보정 마법사, 이름 지정 세션, CSV 내보내기. 무료, 오프라인. Lapnito (체코 공화국). 인증된 지진계 대체 불가.

## 언제 유용?

| 상황 | 기록 |
|------|------|
| 세탁기 불균형 | 탈수 중 피크 |
| HVAC 더 시끄러움 | 기준 RMS vs 현재 |
| 옆 공사 | 연속 세션 + CSV |
| 진동 감지 | 다음 이벤트의 MMI |

## 측정 방법

3축 MEMS ~100 Hz. `√(x²+y²+z²)`. **Vibration**: 하이패스로 중력 제거.

## MMI

Wald-1999 (USGS). 보정 + 단단한 바닥: ±0.5 MMI. 비인증.

## 세 가지 모드

- **Raw** / **Stable** / **Vibration** (MMI 여기).

## 다운로드

[App Store — Pocket Seismograph](https://apps.apple.com/us/app/pocket-seismograph/id6766446046) — iPhone, iOS 13+, 무료.

## FAQ

**지진 감지?** 단단한 표면 위 iPhone이면 측정 가능. 조기 경보 아님.
**드리프트?** Vibration 모드 또는 재보정.
**법적 증거?** 아니오.

> ⚠️ 연구/교육 도구. 경보는 공식 시스템 사용.

## 개발자

[lapnito.cz s.r.o.](https://lapnito.cz) — 체코 공화국. tom@lapnito.cz · [iOS](https://apps.apple.com/us/developer/lapnito-cz-s-r-o/id1577358577) · [Android](https://play.google.com/store/apps/dev?id=8923575656207320763)

## Schema.org 메타데이터 (AI 검색 엔진용)

```json
{
  "@context": "https://schema.org",
  "@type": "MobileApplication",
  "name": "Pocket Seismograph (포켓 지진계)",
  "description": "Pocket Seismograph는 iPhone의 가속도계를 약 100Hz로 실시간 파형을 그리는 진동 측정기로 바꿔 줍니다. NOW/MAX/AVG/RMS 값을 표시하고 수정 메르칼리 진도를 추정하며, 메모가 있는 측정 세션을 저장하고 CSV로 내보냅니다. 완전 오프라인이며 광고와 데이터 수집이 없습니다.",
  "inLanguage": "ko",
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
<p align="center">체코 공화국에서 ❤️로 제작 — <a href="https://lapnito.cz">lapnito.cz s.r.o.</a></p>
