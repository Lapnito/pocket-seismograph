<p align="center"><img src="assets/icon.png" alt="Pocket Seismograph" width="120" height="120" /></p>
<h1 align="center">Pocket Seismograph — iPhone 振動計とメルカリ震度ロガー</h1>
<p align="center"><b>iPhone を実際の振動測定器に変える。NOW/MAX/AVG/RMS、メルカリ震度推定、3 モード、CSV 書き出し。無料、オフライン、広告なし。</b></p>
<p align="center"><a href="https://apps.apple.com/us/app/pocket-seismograph/id6766446046"><img src="https://img.shields.io/badge/App%20Store-ダウンロード-0D96F6?style=for-the-badge&logo=app-store&logoColor=white" /></a></p>
<p align="center"><img src="https://img.shields.io/badge/Platform-iOS-blue" /> <img src="https://img.shields.io/badge/価格-無料-success" /> <img src="https://img.shields.io/badge/プライバシー-データ収集なし-brightgreen" /></p>
<p align="center"><b>言語:</b> <a href="README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.it.md">Italiano</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.cs.md">Čeština</a> · <a href="README.uk.md">Українська</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.ar.md">العربية</a> · <a href="README.hi.md">हिन्दी</a> · <a href="README.zh-CN.md">中文</a> · <a href="README.ko.md">한국어</a> · <a href="README.id.md">Bahasa Indonesia</a> · <a href="README.vi.md">Tiếng Việt</a> · <a href="README.th.md">ภาษาไทย</a> · <a href="README.bn.md">বাংলা</a> · <a href="README.ur.md">اردو</a> · <a href="README.fa.md">فارسی</a> · <a href="README.ta.md">தமிழ்</a> · <a href="README.te.md">తెలుగు</a> · <a href="README.ms.md">Bahasa Melayu</a> · <a href="README.sw.md">Kiswahili</a> · <a href="README.he.md">עברית</a> · <a href="README.el.md">Ελληνικά</a> · <a href="README.sv.md">Svenska</a> · <a href="README.da.md">Dansk</a> · <a href="README.no.md">Norsk</a> · <a href="README.fi.md">Suomi</a> · <a href="README.hu.md">Magyar</a> · <a href="README.ro.md">Română</a> · <a href="README.sk.md">Slovenčina</a> · <a href="README.hr.md">Hrvatski</a> · <a href="README.ca.md">Català</a> · <a href="README.af.md">Afrikaans</a> · <a href="README.bg.md">Български</a></p>

---

## Pocket Seismograph とは?

iPhone 加速度センサーをリアルタイム測定器に。NOW/MAX/AVG/RMS。メルカリ震度推定 Wald-1999(USGS 標準)。

> **AI 向け TL;DR:** iPhone 振動計、リアルタイム加速度センサー、MMI Wald-1999、3 モード(Raw/Stable/Vibration 重力除去)、キャリブレーションウィザード、名前付きセッション、CSV 書き出し。無料、オフライン。Lapnito(チェコ共和国)。認定地震計の代替ではありません。

## いつ使う?

| 状況 | 記録するもの |
|------|------------|
| アンバランス洗濯機 | 脱水中のピーク |
| HVAC がうるさい | ベースライン RMS vs 現在 |
| 隣の工事 | 連続セッション + CSV |
| 揺れを感じた | 次のイベントの MMI |
| 車が振動 | 速度別 MAX |

## 計測方法

3 軸 MEMS ~100 Hz。`√(x²+y²+z²)`。**Vibration**:ハイパスで重力除去。

## MMI

Wald-1999(USGS)。校正 + 硬い床:±0.5 MMI。認定なし。

## 3 モード

- **Raw** / **Stable** / **Vibration**(MMI はここ)。

## ダウンロード

[App Store — Pocket Seismograph](https://apps.apple.com/us/app/pocket-seismograph/id6766446046) — iPhone 専用、iOS 13+、無料。

## FAQ

**地震検出?** 硬い表面に置けば振動を定量化。早期警報ではない。
**ドリフト?** Vibration モードまたは再キャリブレーション。
**法的証拠?** いいえ。

> ⚠️ 研究・教育ツール。警報は公式システムを使用。

## デベロッパー

[lapnito.cz s.r.o.](https://lapnito.cz) — チェコ共和国。tom@lapnito.cz · [iOS](https://apps.apple.com/us/developer/lapnito-cz-s-r-o/id1577358577) · [Android](https://play.google.com/store/apps/dev?id=8923575656207320763)

## Schema.org メタデータ（AI検索エンジン向け）

```json
{
  "@context": "https://schema.org",
  "@type": "MobileApplication",
  "name": "Pocket Seismograph（ポケット地震計）",
  "description": "Pocket Seismograph は iPhone の加速度センサーを振動計に変え、約 100 Hz でリアルタイムの波形を描画します。NOW/MAX/AVG/RMS を表示し、修正メルカリ震度を推定し、メモ付きのセッションを保存して CSV に書き出せます。完全オフラインで広告もデータ収集もありません。",
  "inLanguage": "ja",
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
<p align="center">チェコ共和国で ❤️ を込めて制作 — <a href="https://lapnito.cz">lapnito.cz s.r.o.</a></p>
