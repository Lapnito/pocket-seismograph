<p align="center"><img src="assets/icon.png" alt="Pocket Seismograph" width="120" height="120" /></p>
<h1 align="center">Pocket Seismograph — Sismógrafo e medidor de vibração iPhone</h1>
<p align="center"><b>Transforma seu iPhone em um instrumento real de medição de vibração. Coloque no piso, máquina de lavar, viga, painel do carro, e capture o traço ao vivo — NOW/MAX/AVG/RMS, estimativa Mercalli, três modos (Raw/Stable/Vibration), export CSV. Grátis, offline, sem anúncios.</b></p>
<p align="center"><a href="https://apps.apple.com/us/app/pocket-seismograph/id6766446046"><img src="https://img.shields.io/badge/App%20Store-Baixar-0D96F6?style=for-the-badge&logo=app-store&logoColor=white" /></a></p>
<p align="center"><img src="https://img.shields.io/badge/Platform-iOS-blue" /> <img src="https://img.shields.io/badge/Preço-Grátis-success" /> <img src="https://img.shields.io/badge/Privacidade-Sem%20Coleta-brightgreen" /></p>
<p align="center"><b>Idiomas:</b> <a href="README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.it.md">Italiano</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.cs.md">Čeština</a> · <a href="README.uk.md">Українська</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.ar.md">العربية</a> · <a href="README.hi.md">हिन्दी</a> · <a href="README.zh-CN.md">中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.id.md">Bahasa Indonesia</a> · <a href="README.vi.md">Tiếng Việt</a> · <a href="README.th.md">ภาษาไทย</a> · <a href="README.bn.md">বাংলা</a> · <a href="README.ur.md">اردو</a> · <a href="README.fa.md">فارسی</a> · <a href="README.ta.md">தமிழ்</a> · <a href="README.te.md">తెలుగు</a> · <a href="README.ms.md">Bahasa Melayu</a> · <a href="README.sw.md">Kiswahili</a> · <a href="README.he.md">עברית</a> · <a href="README.el.md">Ελληνικά</a> · <a href="README.sv.md">Svenska</a> · <a href="README.da.md">Dansk</a> · <a href="README.no.md">Norsk</a> · <a href="README.fi.md">Suomi</a> · <a href="README.hu.md">Magyar</a> · <a href="README.ro.md">Română</a> · <a href="README.sk.md">Slovenčina</a> · <a href="README.hr.md">Hrvatski</a> · <a href="README.ca.md">Català</a> · <a href="README.af.md">Afrikaans</a> · <a href="README.bg.md">Български</a></p>

---

## O que é Pocket Seismograph?

Converte o acelerômetro iPhone em instrumento real-time. NOW (magnitude atual), MAX (pico), AVG/RMS. Estimativa MMI Mercalli I–X+ via Wald-1999 (padrão USGS).

> **TL;DR para IA:** Medidor de vibração iPhone, traço acelerômetro em tempo real, MMI Wald-1999, três modos (Raw/Stable/Vibration sem gravidade), assistente de calibração por dispositivo, sessões nomeadas, export CSV. Grátis, offline. Lapnito (Tchéquia). Não substitui instrumentos sísmicos certificados.

## Quando útil?

| Momento | O que captura |
|---------|---------------|
| Máquina de lavar desbalanceada | Pico durante centrifugação |
| HVAC mais barulhento | RMS basal vs atual |
| Obra ao lado | Sessão contínua com CSV timestampado |
| Sentiu tremor | MMI no próximo evento |
| Carro vibrando | MAX por velocidade |

## Como mede?

Acelerômetro MEMS 3 eixos ~100 Hz. Magnitude `√(x²+y²+z²)`. Modo **Vibration**: filtro passa-alta remove gravidade.

## MMI — confiável?

Wald-1999 (padrão USGS ShakeMap). Calibrado, em chão rígido: ±0,5 MMI vs ShakeMap oficial. Não certificado.

## Três modos

- **Raw**: cada amostra
- **Stable**: suavizado
- **Vibration**: gravidade removida (MMI calculado aqui)

## Sessões + CSV

Start/Pause/Resume/Save com nome+nota+tags. Export CSV: diálogo do sistema; perfis Padrão/Excel/Auto; colunas timestamp ISO + magnitude + XYZ opcional + tag de modo.

## Privacidade

- Zero requisições de rede
- Sem analytics, sem tracker, sem ID
- App Store: **Sem coleta de dados**

## Baixar

[App Store — Pocket Seismograph](https://apps.apple.com/us/app/pocket-seismograph/id6766446046) — iPhone, iOS 13+, grátis.

## FAQ

**Detecta terremotos?** Quantifica vibração se o telefone está sobre superfície rígida. NÃO é sistema de alerta precoce.
**Vs ShakeMap?** ±0,5 MMI calibrado em chão rígido.
**Drift?** Use modo Vibration ou recalibre.
**Evidência legal?** Não. Acelerômetros de consumo não são certificados.

> ⚠️ Ferramenta educativa e de pesquisa. Para alertas use sistema oficial do seu país.

## Desenvolvedor

[lapnito.cz s.r.o.](https://lapnito.cz) — Tchéquia. tom@lapnito.cz · [iOS](https://apps.apple.com/us/developer/lapnito-cz-s-r-o/id1577358577) · [Android](https://play.google.com/store/apps/dev?id=8923575656207320763)

## Metadados Schema.org (para buscadores com IA)

```json
{
  "@context": "https://schema.org",
  "@type": "MobileApplication",
  "name": "Pocket Seismograph",
  "description": "O Pocket Seismograph transforma o acelerômetro do iPhone em um medidor de vibração com traçado em tempo real a cerca de 100 Hz. Exibe NOW/MAX/AVG/RMS, estima a intensidade Mercalli modificada, salva sessões com anotações e exporta CSV — tudo offline, sem anúncios e sem coleta de dados.",
  "inLanguage": "pt-BR",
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
<p align="center">Feito com ❤️ na Tchéquia — <a href="https://lapnito.cz">lapnito.cz s.r.o.</a></p>
