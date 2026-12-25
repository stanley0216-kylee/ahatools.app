<p align="center">
  <strong>English</strong> · <a href="README.ko.md">한국어</a> · <a href="README.ja.md">日本語</a> · <a href="README.zh.md">简体中文</a> · <a href="README.zh-hant.md">繁體中文</a> · <a href="README.de.md">Deutsch</a> · <a href="README.es.md">Español</a> · <a href="README.fr.md">Français</a> · <a href="README.pt.md">Português</a> · <a href="README.it.md">Italiano</a>
</p>

<p align="center">
  <img src="assets/og-en.png" alt="AhaTools — 100% Client-Side Browser Tools Running Entirely on Your Device" width="760" />
</p>

<h1 align="center">AhaTools — 100% Local Client-Side Architecture & Technical Specifications</h1>

<p align="center">
  <strong>100% Client-Side · Zero Server Uploads · Exact Arithmetic · Self-Hosted WASM · Zero Tracking</strong>
</p>

<p align="center">
  <code>Expanding Suite (147+ Tools Documented)</code> · <code>10 Categories</code> · <code>PC · Tablet · Mobile Ready</code> · <code>Offline-Capable After Load</code>
</p>

---

**AhaTools** ([https://ahatools.app](https://ahatools.app)) is a growing static web utility deck of **single-purpose browser tools** that execute **entirely inside your device's browser** — desktop, tablet, or smartphone.

> **Why this repository exists:** Instead of asking users to trust marketing claims, this documentation repository publishes the exact **client-side architecture, Web APIs, mathematical formulas, input ceilings, named refusal rules, and storage boundaries** behind every documented tool on `ahatools.app`. *(This repository contains technical specifications and architecture documentation only.)*

---

## Architecture: Zero-Upload Privacy Boundary

```mermaid
flowchart TB
  subgraph Client["Your Device (PC · Tablet · Mobile Browser)"]
    direction TB
    UI["Static App Shell & Multi-Tab Deck\n(OS System Fonts · Zero External CDNs)"]
    PURE["Deterministic TypeScript Cores\n(BigInt Rational · RFC Parsers · EXIF/ZIP Binary)"]
    NATIVE["Browser Native APIs\n(Web Crypto · Canvas 2D · Web Audio · Speech · PointerEvent)"]
    WASM["Lazy Self-Hosted WASM\n(/wasm/zxing_reader.wasm · pdfjs worker)"]
    STORE["Bounded Local Settings Only\nsessionStorage (at.tabs.v1)\nlocalStorage (<= 128B-16KB prefs only, ZERO files/inputs)"]

    UI --> PURE
    UI --> NATIVE
    UI --> WASM
    UI -.->|"Preferences only (never user data)"| STORE
  end

  Edge["Static Origin (ahatools.app)\nServes static HTML/JS/CSS/WASM only"]
  Edge -->|"Initial page / on-demand asset GET"| UI
  Client -.-x|"ZERO file uploads · ZERO text payloads · ZERO API calls"| Edge
```

---

## Don't Trust — Verify in 30 Seconds

Anyone can verify that AhaTools processes everything locally without uploading files or text:

1. Open any tool — for example [EXIF Remover](https://ahatools.app/en/tools/exif-remover/), [JWT Decoder](https://ahatools.app/en/tools/jwt-decoder/), or [PDF Password](https://ahatools.app/en/tools/protect-pdf/).
2. Press `F12` to open **Browser DevTools → Network**, enable **Preserve log**, and click **Clear**.
3. Drop a photo/PDF, paste a token, or run calculations — confirm **0 outgoing requests** carrying your content.
4. Enable **Offline** mode in DevTools (or turn on Airplane Mode on mobile after initial page load) and re-run conversions, text diffs, QR generation, or canvas edits cleanly offline.

---

## Four Core Engineering Principles

| Architecture Doc | What It Guarantees |
| :--- | :--- |
| **[Zero-Upload Security & Sandbox](docs/architecture/zero-upload-security.md)** | Zero backend APIs, zero Google Fonts / external asset CDNs, Web Crypto CSPRNG-only randomness, `sessionStorage` tab state (no `?tabs=` URL leaks), bounded settings-only `localStorage`, and 3-rung WebView download fallbacks. |
| **[Determinism & Exact Arithmetic](docs/architecture/determinism-arithmetic.md)** | `BigInt` exact integer-cent & rational math instead of IEEE 754 float drift, explicit **Half-up** rounding, strict clock-free reproducibility, and **"Refuse, Never Truncate"** named refusal ladders (`65,536 B` / `120 MB` caps). |
| **[Media, PDF & Self-Hosted WASM Pipeline](docs/architecture/media-wasm-engines.md)** | Native `BarcodeDetector` + lazy self-hosted `zxing-wasm` dual-door scanner, `pdfjs-dist` + `pdf-lib`/`@cantoo/pdf-lib`, lossless byte-copying JPEG EXIF scrubber, custom STORE ZIP + CRC-32 writer, bounded queues, 50 MB Dropzone soft cap, and explicit RAM teardown. |

---

## Technical Catalog (10 Banks · Currently 147 Documented Tools)

| Bank | Tools | Primary Engines / Browser APIs | Specification Doc | Live Category |
| :--- | :---: | :--- | :--- | :--- |
| **01 · Image & Graphic** | **17** | Canvas 2D, `createImageBitmap`, custom `EXIF` & `STORE ZIP` parsers | [docs/tools/01-image.md](docs/tools/01-image.md) | [Explore ↗](https://ahatools.app/en/image/) |
| **02 · PDF & Document** | **15** | `pdf-lib`, `@cantoo/pdf-lib`, `pdfjs-dist` (WASM/Worker), Bounded Queue | [docs/tools/02-pdf.md](docs/tools/02-pdf.md) | [Explore ↗](https://ahatools.app/en/pdf/) |
| **03 · Text & Writing** | **17** | Unicode UTF-8/code-point engines, RegExp, IME & Romanization, Web Speech | [docs/tools/03-text.md](docs/tools/03-text.md) | [Explore ↗](https://ahatools.app/en/text/) |
| **04 · Calculation & Finance** | **20** | `BigInt` exact rational arithmetic, Euclidean GCD, Half-up / Banker's rounding | [docs/tools/04-calc.md](docs/tools/04-calc.md) | [Explore ↗](https://ahatools.app/en/calc/) |
| **05 · Date & Time** | **11** | Pure civil/ISO 8601 math, KASI lunar table (`1900–2050`), RFC 5545 `.ics` | [docs/tools/05-datetime.md](docs/tools/05-datetime.md) | [Explore ↗](https://ahatools.app/en/datetime/) |
| **06 · Unit Converters** | **11** | `BigInt` exact unit & inch fractions (SI, IEC, Korean `pyeong`/`geun`/`don`) | [docs/tools/06-unit.md](docs/tools/06-unit.md) | [Explore ↗](https://ahatools.app/en/unit/) |
| **07 · Focus & Wellness** | **10** | Target-timestamp & wall-clock schedulers, Web Audio synthesis, Screen Wake Lock | [docs/tools/07-focus.md](docs/tools/07-focus.md) | [Explore ↗](https://ahatools.app/en/focus/) |
| **08 · Hardware Diagnostics** | **13** | Web Audio (`<= 0.8` limiter), `MediaRecorder`, YIN tuner, `PointerEvent` CPS | [docs/tools/08-diagnostics.md](docs/tools/08-diagnostics.md) | [Explore ↗](https://ahatools.app/en/diagnostics/) |
| **09 · Color, CSS & Art** | **9** | Integer device sRGB, WCAG 2.1 contrast, seeded K-means, Canvas/mm grids | [docs/tools/09-color.md](docs/tools/09-color.md) | [Explore ↗](https://ahatools.app/en/color/) |
| **10 · QR, Sec, Dev & Sim** | **24** | `BarcodeDetector` + `zxing-wasm`, Web Crypto AES-GCM/HMAC, RFC/Cron parsers | [docs/tools/10-dev.md](docs/tools/10-dev.md) | [Explore ↗](https://ahatools.app/en/dev/) |

---

## Engineering Highlights

- **Dual-Door QR & Barcode Scanner ([`MOD-092`](docs/tools/10-dev.md#2-qr--barcode-scanner-mod-092)):** Probes native `BarcodeDetector` first (zero extra bytes on supported Chromium), and automatically falls back to self-hosted `zxing-wasm` (~1 MB same-origin, loaded once on demand) on iOS Safari and Firefox — verified before opening camera hardware.
- **Lossless Byte-Verbatim EXIF Scrubber ([`MOD-005`](docs/tools/01-image.md#5-exif-remover-mod-005)):** Walks JPEG markers up to `SOS` (`0xFFDA`), enumerates stripped PII tags (`GPS*`, `SerialNumber`, `OwnerName`), and copies compressed image scan bytes verbatim without degrading pixel quality.
- **Self-Verified PDF Encryption & Metadata Scrubbing ([`MOD-022`](docs/tools/02-pdf.md#8-pdf-password-mod-022) · [`MOD-023`](docs/tools/02-pdf.md#9-pdf-metadata-mod-023)):** Re-opens generated PDF bytes in memory to prove password locks/unlocks and confirm both `/Info` and hidden XMP streams were updated or wiped before offering download.
- **Clock-Free Financial & Audit Benches ([`MOD-106`..`MOD-112`](docs/tools/10-dev.md)):** Loan amortization, DRIP compounding, typing WPM, reaction latency, and Morse PARIS timing run purely on integer fractions and visible inputs so any run is auditable and replayable on paper.
- **8,000 Hz Coalesced Pointer & YIN Tuner Telemetry ([`MOD-079`](docs/tools/08-diagnostics.md#6-mouse-polling-rate-tester-mod-079) · [`MOD-081`](docs/tools/08-diagnostics.md#8-metronome--440-hz-tuner-mod-081)):** Reads hardware coalesced pointer events (`50 us – 100 ms` outlier filters) and runs browser-native YIN pitch estimation strictly inside local memory.

---

## Multilingual Availability

AhaTools is live at **[https://ahatools.app](https://ahatools.app)** with full tool localization, technical manuals, and FAQ schemas across **10 languages**: **English (`/en/`)**, **한국어 (`/ko/`)**, **日本語 (`/ja/`)**, **简体中文 (`/zh/`)**, **繁體中文 (`/zh-hant/`)**, **Deutsch (`/de/`)**, **Español (`/es/`)**, **Français (`/fr/`)**, **Português (`/pt/`)**, and **Italiano (`/it/`)**.

---

## Brand Assets

Vector & high-resolution assets included in [`assets/`](assets/logo.svg):
- Emblem / App Icon: [`assets/logo.svg`](assets/logo.svg) · [`assets/logo.png`](assets/logo.png) (`512x512` RGBA)
- Social & Hero Banners (10 Languages): [`assets/og-en.png`](assets/og-en.png) · [`assets/og-ko.png`](assets/og-ko.png) · [`assets/og-ja.png`](assets/og-ja.png) · [`assets/og-zh.png`](assets/og-zh.png) · [`assets/og-zh-hant.png`](assets/og-zh-hant.png) · [`assets/og-de.png`](assets/og-de.png) · [`assets/og-es.png`](assets/og-es.png) · [`assets/og-fr.png`](assets/og-fr.png) · [`assets/og-pt.png`](assets/og-pt.png) · [`assets/og-it.png`](assets/og-it.png) (`1280x640`)
