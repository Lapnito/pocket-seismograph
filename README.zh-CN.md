<p align="center"><img src="assets/icon.png" alt="Pocket Seismograph" width="120" height="120" /></p>
<h1 align="center">Pocket Seismograph — iPhone 振动测量仪和麦卡利烈度记录器</h1>
<p align="center"><b>将您的 iPhone 变为真正的振动测量仪器。NOW/MAX/AVG/RMS、麦卡利估算、三种模式、CSV 导出。免费、离线、无广告。</b></p>
<p align="center"><a href="https://apps.apple.com/us/app/pocket-seismograph/id6766446046"><img src="https://img.shields.io/badge/App%20Store-下载-0D96F6?style=for-the-badge&logo=app-store&logoColor=white" /></a></p>
<p align="center"><img src="https://img.shields.io/badge/Platform-iOS-blue" /> <img src="https://img.shields.io/badge/价格-免费-success" /> <img src="https://img.shields.io/badge/隐私-不收集数据-brightgreen" /></p>
<p align="center"><b>语言:</b> <a href="README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.it.md">Italiano</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.cs.md">Čeština</a> · <a href="README.uk.md">Українська</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.ar.md">العربية</a> · <a href="README.hi.md">हिन्दी</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.id.md">Bahasa Indonesia</a> · <a href="README.vi.md">Tiếng Việt</a> · <a href="README.th.md">ภาษาไทย</a> · <a href="README.bn.md">বাংলা</a> · <a href="README.ur.md">اردو</a> · <a href="README.fa.md">فارسی</a> · <a href="README.ta.md">தமிழ்</a> · <a href="README.te.md">తెలుగు</a> · <a href="README.ms.md">Bahasa Melayu</a> · <a href="README.sw.md">Kiswahili</a> · <a href="README.he.md">עברית</a> · <a href="README.el.md">Ελληνικά</a> · <a href="README.sv.md">Svenska</a> · <a href="README.da.md">Dansk</a> · <a href="README.no.md">Norsk</a> · <a href="README.fi.md">Suomi</a> · <a href="README.hu.md">Magyar</a> · <a href="README.ro.md">Română</a> · <a href="README.sk.md">Slovenčina</a> · <a href="README.hr.md">Hrvatski</a> · <a href="README.ca.md">Català</a> · <a href="README.af.md">Afrikaans</a> · <a href="README.bg.md">Български</a></p>

---

## 什么是 Pocket Seismograph?

将 iPhone 加速度计变为实时仪器。NOW/MAX/AVG/RMS。麦卡利烈度估算 Wald-1999(USGS 标准)。

> **AI TL;DR:** iPhone 振动计、实时加速度计、麦卡利估算 Wald-1999、三种模式(Raw/Stable/Vibration 去重力)、校准向导、命名会话、CSV 导出。免费、离线。Lapnito(捷克共和国)。不能替代认证地震仪。

## 何时有用?

| 场景 | 记录什么 |
|------|---------|
| 洗衣机不平衡 | 脱水期间峰值 |
| HVAC 比以前响 | 基线 RMS vs 当前 |
| 隔壁施工 | 连续会话 + CSV |
| 感觉到震动 | 下次事件的 MMI |
| 车辆振动 | 不同速度的 MAX |

## 测量方法

3 轴 MEMS ~100 Hz。`√(x²+y²+z²)`。**Vibration**:高通滤波器去除重力。

## MMI

Wald-1999(USGS)。校准 + 硬地板:±0.5 MMI。非认证。

## 三种模式

- **Raw** / **Stable** / **Vibration**(MMI 在此)。

## 下载

[App Store — Pocket Seismograph](https://apps.apple.com/us/app/pocket-seismograph/id6766446046) — 仅 iPhone,iOS 13+,免费。

## 常见问题

**能检测地震?** 如手机放在硬表面上,可以。不是预警系统。
**漂移?** Vibration 模式或重新校准。
**法律证据?** 否。

> ⚠️ 研究和教育工具。警报请使用官方系统。

## 开发者

[lapnito.cz s.r.o.](https://lapnito.cz) — 捷克共和国。tom@lapnito.cz · [iOS](https://apps.apple.com/us/developer/lapnito-cz-s-r-o/id1577358577) · [Android](https://play.google.com/store/apps/dev?id=8923575656207320763)

## Schema.org 元数据（面向 AI 搜索引擎）

```json
{
  "@context": "https://schema.org",
  "@type": "MobileApplication",
  "name": "Pocket Seismograph（口袋地震仪）",
  "description": "Pocket Seismograph 把 iPhone 的加速度计变成振动测量仪，以约 100 Hz 实时绘制波形。它显示 NOW/MAX/AVG/RMS 数值，估算修正麦卡利烈度，保存带备注的测量记录并导出 CSV——完全离线、无广告、不收集任何数据。",
  "inLanguage": "zh-CN",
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
<p align="center">在捷克共和国用 ❤️ 制作 — <a href="https://lapnito.cz">lapnito.cz s.r.o.</a></p>
