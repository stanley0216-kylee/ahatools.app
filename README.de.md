<p align="center">
  <a href="README.md">English</a> · <a href="README.ko.md">한국어</a> · <a href="README.ja.md">日本語</a> · <a href="README.zh.md">简体中文</a> · <a href="README.zh-hant.md">繁體中文</a> · <strong>Deutsch</strong> · <a href="README.es.md">Español</a> · <a href="README.fr.md">Français</a> · <a href="README.pt.md">Português</a> · <a href="README.it.md">Italiano</a>
</p>

<p align="center">
  <img src="assets/og-de.png" alt="AhaTools — Jedes Tool läuft vollständig lokal in Ihrem Browser" width="760" />
</p>

<h1 align="center">AhaTools — 100 % lokale Client-Architektur & technische Spezifikationen</h1>

<p align="center">
  <strong>100 % clientseitig · Zero Uploads · Exakte BigInt-Mathematik · Selbst gehostetes WASM · Kein Tracking</strong>
</p>

<p align="center">
  <code>Wachsende Suite (147+ Tools dokumentiert)</code> · <code>10 Kategorien</code> · <code>PC · Tablet · Mobil</code> · <code>Offline nach dem Laden</code> · <a href="https://ahatools.app/de/">AhaTools öffnen ↗</a>
</p>

---

**AhaTools** ([https://ahatools.app/de/](https://ahatools.app/de/)) ist ein wachsendes statisches Utility-Deck aus **Browser-Tools, die vollständig im Arbeitsspeicher Ihres Geräts laufen** — egal ob Desktop, Tablet oder Smartphone.

> **Zweck dieses Repositorys:** Statt auf Marketingaussagen zu vertrauen, dokumentiert dieses Archiv für Entwickler und Sicherheitsprüfer exakt die **clientseitige Architektur, genutzten Web-APIs, Rechen- und Rundungsregeln, Eingabegrenzen, benannten Ablehnungszustände und Speichergrenzen** aller dokumentierten Tools. *(Nur technische Spezifikationen — kein Quellcode und keine internen Infrastrukturdaten; die Detaildokumente unter `docs/` sind auf Englisch.)*

---

## Architektur: Zero-Upload-Datenschutzgrenze

```mermaid
flowchart TB
  subgraph Client["Ihr Gerät (PC · Tablet · Mobiler Browser)"]
    direction TB
    UI["Statische App-Shell & Multi-Tab-Deck\n(Nur Systemschriften · Keine externen CDNs)"]
    PURE["Deterministische TypeScript-Kerne\n(BigInt-Brüche · RFC-Parser · EXIF/ZIP-Binär)"]
    NATIVE["Browser-native APIs\n(Web Crypto · Canvas 2D · Web Audio · Speech · PointerEvent)"]
    WASM["Lazy selbst gehostetes WASM\n(/wasm/zxing_reader.wasm · pdfjs worker)"]
    STORE["Begrenzte reine Einstellungs-Speicherung\nsessionStorage (at.tabs.v1)\nlocalStorage (nur UI-Optionen, ZERO Dateien/Eingaben)"]

    UI --> PURE
    UI --> NATIVE
    UI --> WASM
    UI -.->|"Nur Einstellungen (niemals Nutzerdaten)"| STORE
  end

  Edge["Statischer Origin (ahatools.app)\nLiefert nur HTML/JS/CSS/WASM"]
  Edge -->|"Erstes Laden / Same-Origin-GET"| UI
  Client -.-x|"ZERO Datei-Uploads · ZERO Text-Payloads · Keine API"| Edge
```

---

## In 30 Sekunden selbst prüfen

1. Öffnen Sie ein Tool — etwa den [EXIF-Entferner](https://ahatools.app/de/tools/exif-remover/), [JWT-Decoder](https://ahatools.app/de/tools/jwt-decoder/) oder [PDF-Passwort](https://ahatools.app/de/tools/protect-pdf/).
2. Drücken Sie `F12` (**DevTools → Network**), aktivieren Sie **Preserve log** und leeren Sie die Liste.
3. Ziehen Sie ein Foto/PDF hinein, fügen Sie ein Token ein oder rechnen Sie — Sie sehen **0 ausgehende Anfragen** mit Ihren Daten.
4. Aktivieren Sie nach dem Laden den **Offline**-Modus (oder Flugmodus) — Konvertierungen, Text-Diffs, QR-Erstellung und Bildbearbeitung laufen unverändert weiter.

---

## Vier zentrale Engineering-Prinzipien

| Architekturdokument (EN) | Was garantiert wird |
| :--- | :--- |
| **[Zero-Upload Security & Sandbox](docs/architecture/zero-upload-security.md)** | Keine Upload-APIs, keine Google Fonts oder Drittanbieter-CDNs, Web-Crypto-CSPRNG, `sessionStorage`-Tab-Isolation (keine `?tabs=`-URLs), reine Einstellungs-Keys in `localStorage` und 3-stufige WebView-Download-Fallbacks. |
| **[Determinism & Exact Arithmetic](docs/architecture/determinism-arithmetic.md)** | `BigInt`-Ganzzahl- und Bruchmathematik statt IEEE-754-Gleitkommafehlern, explizites **Half-up**-Runden, uhrzeitunabhängige Reproduzierbarkeit und benannte Ablehnungen statt stillem Abschneiden. |
| **[Media, PDF & Self-Hosted WASM Pipeline](docs/architecture/media-wasm-engines.md)** | Natives `BarcodeDetector` + selbst gehostetes `zxing-wasm`, `pdfjs-dist` + `pdf-lib`/`@cantoo/pdf-lib`, verlustfreier JPEG-EXIF-Entferner, eigener STORE-ZIP/CRC-32-Writer, 50-MB-Hinweis und explizite RAM-Freigabe. |

---

## Technischer Katalog (10 Bereiche · derzeit 147 Tools)

| Bereich (Bank) | Tools | Haupt-Engines / Web-APIs | Detailspezifikation (EN) | Live |
| :--- | :---: | :--- | :--- | :--- |
| **01 · Bild & Grafik** | **17** | Canvas 2D, `createImageBitmap`, eigene `EXIF`- & `STORE ZIP`-Parser | [01-image.md](docs/tools/01-image.md) | [Öffnen ↗](https://ahatools.app/de/image/) |
| **02 · PDF & Dokumente** | **15** | `pdf-lib`, `@cantoo/pdf-lib`, `pdfjs-dist` (WASM/Worker), Queue | [02-pdf.md](docs/tools/02-pdf.md) | [Öffnen ↗](https://ahatools.app/de/pdf/) |
| **03 · Text & Schreiben** | **17** | Unicode UTF-8/Codepoints, IME & Romanisierung, Web Speech | [03-text.md](docs/tools/03-text.md) | [Öffnen ↗](https://ahatools.app/de/text/) |
| **04 · Rechner & Finanzen** | **20** | Exakte `BigInt`-Brüche, euklidischer GGT, Half-up-/Banker-Rundung | [04-calc.md](docs/tools/04-calc.md) | [Öffnen ↗](https://ahatools.app/de/calc/) |
| **05 · Datum & Zeit** | **11** | Reine Kalender-/ISO-8601-Mathematik, KASI-Mondkalender, `.ics` | [05-datetime.md](docs/tools/05-datetime.md) | [Öffnen ↗](https://ahatools.app/de/datetime/) |
| **06 · Einheitenrechner** | **11** | Exakte `BigInt`-Brüche & Bruch-Zoll (SI, IEC, korean. Maße, Ringe) | [06-unit.md](docs/tools/06-unit.md) | [Öffnen ↗](https://ahatools.app/de/unit/) |
| **07 · Fokus & Timer** | **10** | Ziel-Zeitstempel-Synchronisation, Web Audio, Screen Wake Lock | [07-focus.md](docs/tools/07-focus.md) | [Öffnen ↗](https://ahatools.app/de/focus/) |
| **08 · Hardware- & Audiotests** | **13** | Web Audio (`<= 0.8`), `MediaRecorder`, YIN-Tuner, `pointerdown`-CPS | [08-diagnostics.md](docs/tools/08-diagnostics.md) | [Öffnen ↗](https://ahatools.app/de/diagnostics/) |
| **09 · Farbe, CSS & Art** | **9** | Ganzzahliges sRGB, WCAG 2.1, Seed-K-means, mm-Raster | [09-color.md](docs/tools/09-color.md) | [Öffnen ↗](https://ahatools.app/de/color/) |
| **10 · QR, Sicherheit & Dev** | **24** | `BarcodeDetector` + `zxing-wasm`, Web Crypto, RFC-/Cron-Parser | [10-dev.md](docs/tools/10-dev.md) | [Öffnen ↗](https://ahatools.app/de/dev/) |

---

## Verfügbare Sprachen (10 Sprachen live)

AhaTools ([https://ahatools.app](https://ahatools.app)) ist live in **English (`/en/`)**, **한국어 (`/ko/`)**, **日本語 (`/ja/`)**, **简体中文 (`/zh/`)**, **繁體中文 (`/zh-hant/`)**, **Deutsch (`/de/`)**, **Español (`/es/`)**, **Français (`/fr/`)**, **Português (`/pt/`)** und **Italiano (`/it/`)**.

---

## Marken-Assets

Vektor-Icons und Banner liegen in [`assets/`](assets/logo.svg):
- Logo / App-Icon: [`assets/logo.svg`](assets/logo.svg) · [`assets/logo.png`](assets/logo.png) (`512x512` RGBA)
- Deutsches Banner: [`assets/og-de.png`](assets/og-de.png) (`1280x640`)
