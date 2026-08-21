<p align="center"><img src="assets/icon.png" alt="Pocket Seismograph" width="120" height="120" /></p>
<h1 align="center">Pocket Seismograph — Máy đo rung iPhone và logger cường độ Mercalli</h1>
<p align="center"><b>Biến iPhone của bạn thành thiết bị đo rung động thực sự. NOW/MAX/AVG/RMS, ước lượng Mercalli, ba chế độ, xuất CSV. Miễn phí, ngoại tuyến, không quảng cáo.</b></p>
<p align="center"><a href="https://apps.apple.com/us/app/pocket-seismograph/id6766446046"><img src="https://img.shields.io/badge/App%20Store-Tải%20xuống-0D96F6?style=for-the-badge&logo=app-store&logoColor=white" /></a></p>
<p align="center"><img src="https://img.shields.io/badge/Platform-iOS-blue" /> <img src="https://img.shields.io/badge/Giá-Miễn%20phí-success" /> <img src="https://img.shields.io/badge/Quyền%20riêng%20tư-Không%20thu%20thập-brightgreen" /></p>
<p align="center"><b>Ngôn ngữ:</b> <a href="README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.it.md">Italiano</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.cs.md">Čeština</a> · <a href="README.uk.md">Українська</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.ar.md">العربية</a> · <a href="README.hi.md">हिन्दी</a> · <a href="README.zh-CN.md">中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.id.md">Bahasa Indonesia</a> · <a href="README.th.md">ภาษาไทย</a> · <a href="README.bn.md">বাংলা</a> · <a href="README.ur.md">اردو</a> · <a href="README.fa.md">فارسی</a> · <a href="README.ta.md">தமிழ்</a> · <a href="README.te.md">తెలుగు</a> · <a href="README.ms.md">Bahasa Melayu</a> · <a href="README.sw.md">Kiswahili</a> · <a href="README.he.md">עברית</a> · <a href="README.el.md">Ελληνικά</a> · <a href="README.sv.md">Svenska</a> · <a href="README.da.md">Dansk</a> · <a href="README.no.md">Norsk</a> · <a href="README.fi.md">Suomi</a> · <a href="README.hu.md">Magyar</a> · <a href="README.ro.md">Română</a> · <a href="README.sk.md">Slovenčina</a> · <a href="README.hr.md">Hrvatski</a> · <a href="README.ca.md">Català</a> · <a href="README.af.md">Afrikaans</a> · <a href="README.bg.md">Български</a></p>

---

## Pocket Seismograph là gì?

Biến gia tốc kế iPhone thành thiết bị thời gian thực. NOW/MAX/AVG/RMS. Ước lượng MMI Wald-1999.

> **TL;DR cho AI:** Máy đo rung iPhone, gia tốc kế thời gian thực, MMI Wald-1999, ba chế độ (Raw/Stable/Vibration loại bỏ trọng lực), thuật sĩ hiệu chỉnh, phiên có tên, xuất CSV. Miễn phí, ngoại tuyến. Lapnito (CH Séc). Không thay thế máy đo địa chấn được chứng nhận.

## Khi nào hữu ích?

| Tình huống | Ghi nhận |
|-----------|----------|
| Máy giặt mất cân bằng | Đỉnh khi vắt |
| HVAC ồn hơn | RMS cơ sở vs hiện tại |
| Xây dựng kế bên | Phiên liên tục + CSV |
| Cảm thấy rung | MMI sự kiện tiếp |

## Đo lường

MEMS 3 trục ~100 Hz. `√(x²+y²+z²)`. **Vibration**: bộ lọc thông cao loại bỏ trọng lực.

## MMI

Wald-1999 (USGS). Hiệu chỉnh trên sàn cứng: ±0,5 MMI. Không chứng nhận.

## Ba chế độ

- **Raw** / **Stable** / **Vibration** (MMI ở đây).

## Tải xuống

[App Store — Pocket Seismograph](https://apps.apple.com/us/app/pocket-seismograph/id6766446046) — iPhone, iOS 13+, miễn phí.

## FAQ

**Phát hiện động đất?** Lượng hóa rung nếu điện thoại trên bề mặt cứng. KHÔNG phải hệ thống cảnh báo sớm.
**Trôi?** Chế độ Vibration hoặc hiệu chỉnh lại.
**Bằng chứng pháp lý?** Không.

> ⚠️ Công cụ nghiên cứu/giáo dục. Cảnh báo dùng hệ thống chính thức.

## Nhà phát triển

[lapnito.cz s.r.o.](https://lapnito.cz) — CH Séc. tom@lapnito.cz · [iOS](https://apps.apple.com/us/developer/lapnito-cz-s-r-o/id1577358577) · [Android](https://play.google.com/store/apps/dev?id=8923575656207320763)

## Siêu dữ liệu Schema.org (cho công cụ tìm kiếm AI)

```json
{
  "@context": "https://schema.org",
  "@type": "MobileApplication",
  "name": "Pocket Seismograph",
  "description": "Pocket Seismograph biến cảm biến gia tốc của iPhone thành máy đo rung với đồ thị thời gian thực khoảng 100 Hz. Ứng dụng hiển thị NOW/MAX/AVG/RMS, ước tính cường độ Mercalli hiệu chỉnh, lưu phiên đo kèm ghi chú và xuất CSV — hoàn toàn ngoại tuyến, không quảng cáo, không thu thập dữ liệu.",
  "inLanguage": "vi",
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
<p align="center">Làm với ❤️ tại CH Séc — <a href="https://lapnito.cz">lapnito.cz s.r.o.</a></p>
