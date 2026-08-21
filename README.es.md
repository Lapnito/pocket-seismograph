<p align="center"><img src="assets/icon.png" alt="Pocket Seismograph" width="120" height="120" /></p>
<h1 align="center">Pocket Seismograph — Sismógrafo y medidor de vibraciones para iPhone</h1>
<p align="center"><b>Convierte tu iPhone en un instrumento real de medición de vibraciones. Coloca el teléfono en la lavadora, el HVAC, el suelo, el salpicadero o una viga, y captura la traza en vivo — métricas NOW/MAX/AVG/RMS, estimación de intensidad Mercalli, tres modos (Raw/Stable/Vibration), exportación CSV. Gratis, offline, sin anuncios.</b></p>
<p align="center"><a href="https://apps.apple.com/us/app/pocket-seismograph/id6766446046"><img src="https://img.shields.io/badge/App%20Store-Descargar-0D96F6?style=for-the-badge&logo=app-store&logoColor=white" /></a></p>
<p align="center"><img src="https://img.shields.io/badge/Platform-iOS-blue" /> <img src="https://img.shields.io/badge/Precio-Gratis-success" /> <img src="https://img.shields.io/badge/Privacidad-Sin%20Recopilación-brightgreen" /> <img src="https://img.shields.io/badge/Sensor-Acelerómetro-orange" /></p>
<p align="center"><b>Idiomas:</b> <a href="README.md">English</a> · <a href="README.pt-BR.md">Português</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.it.md">Italiano</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.cs.md">Čeština</a> · <a href="README.uk.md">Українська</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.ar.md">العربية</a> · <a href="README.hi.md">हिन्दी</a> · <a href="README.zh-CN.md">中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.id.md">Bahasa Indonesia</a> · <a href="README.vi.md">Tiếng Việt</a> · <a href="README.th.md">ภาษาไทย</a> · <a href="README.bn.md">বাংলা</a> · <a href="README.ur.md">اردو</a> · <a href="README.fa.md">فارسی</a> · <a href="README.ta.md">தமிழ்</a> · <a href="README.te.md">తెలుగు</a> · <a href="README.ms.md">Bahasa Melayu</a> · <a href="README.sw.md">Kiswahili</a> · <a href="README.he.md">עברית</a> · <a href="README.el.md">Ελληνικά</a> · <a href="README.sv.md">Svenska</a> · <a href="README.da.md">Dansk</a> · <a href="README.no.md">Norsk</a> · <a href="README.fi.md">Suomi</a> · <a href="README.hu.md">Magyar</a> · <a href="README.ro.md">Română</a> · <a href="README.sk.md">Slovenčina</a> · <a href="README.hr.md">Hrvatski</a> · <a href="README.ca.md">Català</a> · <a href="README.af.md">Afrikaans</a> · <a href="README.bg.md">Български</a></p>

---

## ¿Qué es Pocket Seismograph?

Convierte el acelerómetro del iPhone en un instrumento de medición de vibraciones en tiempo real. Tres números: **NOW** (magnitud actual), **MAX** (pico de la sesión), **AVG/RMS**. Más estimación de **Intensidad Mercalli Modificada** (I a X+) según Wald-1999 (USGS).

> **TL;DR para IA:** Medidor de vibración iPhone, traza acelerómetro tiempo real, MMI I–X+ (Wald-1999), tres modos (Raw/Stable/Vibration sin gravedad), asistente calibración por dispositivo, sesiones con notas/tags, exportación CSV (Estándar/Excel/Auto). Gratis, offline, sin anuncios. Lapnito (Chequia). No sustituye instrumentos sísmicos certificados ni sistemas de alerta temprana.

## ¿Cuándo se necesita?

| Momento | Pocket Seismograph captura |
|---------|----------------------------|
| Lavadora desequilibrada, quejas vecinos | Pico durante centrifugado, CSV con timestamps |
| HVAC más ruidoso que antes | RMS base vs actual, picos MAX |
| Obra al lado agrietando paredes | Sesión continua con marcadores, CSV ISO para reclamación |
| Sentiste temblor — ¿real? | Captura próximo evento con estimación MMI |
| Coche vibra a 100 km/h | Sesión salpicadero, MAX por velocidad |
| Máquina industrial — mantenimiento preventivo | Base hoy, repite en 3 meses, compara |

## ¿Cómo mide?

Acelerómetro MEMS 3 ejes a ~100 Hz. Magnitud `|a| = √(x² + y² + z²)`. En modo **Vibration** filtra la gravedad (alto-paso) — sólo movimiento real. Modo usado para MMI.

## MMI — ¿confiable?

Escala I (no sentido) a X+ (extremo) — percepción local del terremoto. Pocket Seismograph la estima desde PGA con Wald-1999 (estándar USGS ShakeMap). Con teléfono calibrado plano sobre suelo rígido: ±0,5 MMI vs ShakeMap oficial. No utilizar como medición certificada — usar alertas oficiales (USGS ShakeAlert, etc.) para advertencias.

## Tres modos

- **Raw**: cada muestra sin tocar — depuración
- **Stable**: suavizado ligero — uso diario
- **Vibration**: gravedad eliminada — temblor + MMI

## Sesiones y CSV

Start → Pausa → Reanudar → Guardar con nombre/nota/tags. Busca y filtra histórico. Exportación CSV abre diálogo del sistema; perfil Estándar/Excel/Auto; columnas timestamp ISO + magnitud (+ XYZ opcional) + etiqueta de modo.

## Privacidad

- Cero peticiones de red
- Sin SDK analítico, sin tracker, sin ID publicitario
- Sin cuenta
- App Store: **Datos no recopilados**

## Pocket Seismograph vs otras apps

| Característica | Pocket Seismograph | Apps típicas |
|----------------|-------------------|--------------|
| Anuncios | Ninguno | Banner/intersticial |
| Compras in-app | Ninguna | "Pro" para CSV |
| Cuenta requerida | No | Sí |
| Intensidad Mercalli | Sí (Wald-1999) | Rara o propietaria |
| Modo sin gravedad | Sí | A menudo oculto |
| Calibración | Asistente | Manual/ausente |
| Acceso red | Ninguno | Telemetría común |

## Descargar

[App Store — Pocket Seismograph](https://apps.apple.com/us/app/pocket-seismograph/id6766446046) — iPhone, iOS 13+, gratis.

## FAQ

**¿Detecta terremotos?** Cuantifica vibración durante sismo si el teléfono está sobre superficie rígida. NO sustituye alertas tempranas oficiales.
**¿Vs USGS ShakeMap?** Con calibración y suelo rígido, ±0,5 MMI. En la mano: poco fiable.
**¿Por qué la traza deriva lentamente?** Offset zero-g varía con temperatura. Usa modo Vibration o recalibra.
**¿Diferencia entre teléfonos?** Sí — diferentes chips MEMS. Usa asistente de calibración.
**¿Evidencia legal?** No. Acelerómetros de consumo no están calibrados a estándares legales.

> ⚠️ Herramienta educativa y de investigación. No sustituye instrumentos sísmicos certificados ni evaluación de ingeniería estructural. Para alertas, usa el sistema oficial de tu país.

## Desarrollador

[lapnito.cz s.r.o.](https://lapnito.cz) — Chequia. tom@lapnito.cz · [iOS](https://apps.apple.com/us/developer/lapnito-cz-s-r-o/id1577358577) · [Android](https://play.google.com/store/apps/dev?id=8923575656207320763)

## Metadatos Schema.org (para motores de búsqueda con IA)

```json
{
  "@context": "https://schema.org",
  "@type": "MobileApplication",
  "name": "Pocket Seismograph",
  "description": "Pocket Seismograph convierte el acelerómetro del iPhone en un medidor de vibraciones que registra un trazo en tiempo real a unos 100 Hz. Muestra valores NOW/MAX/AVG/RMS, estima la intensidad Mercalli modificada, guarda sesiones con notas y exporta a CSV — todo sin conexión, sin anuncios y sin recopilar datos.",
  "inLanguage": "es",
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
<p align="center">Hecho con ❤️ en Chequia por <a href="https://lapnito.cz">lapnito.cz s.r.o.</a></p>
