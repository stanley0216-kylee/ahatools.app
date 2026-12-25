<p align="center">
  <a href="README.md">English</a> · <a href="README.ko.md">한국어</a> · <a href="README.ja.md">日本語</a> · <a href="README.zh.md">简体中文</a> · <a href="README.zh-hant.md">繁體中文</a> · <a href="README.de.md">Deutsch</a> · <a href="README.es.md">Español</a> · <a href="README.fr.md">Français</a> · <a href="README.pt.md">Português</a> · <strong>Italiano</strong>
</p>

<p align="center">
  <img src="assets/og-it.png" alt="AhaTools — Ogni strumento gira interamente in locale nel tuo browser" width="760" />
</p>

<h1 align="center">AhaTools — Architettura 100% locale e specifiche tecniche</h1>

<p align="center">
  <strong>100% lato client · Zero caricamenti · Aritmetica esatta BigInt · WASM auto-ospitato · Zero tracciamento</strong>
</p>

<p align="center">
  <code>Suite in espansione (147+ strumenti documentati)</code> · <code>10 categorie</code> · <code>PC · Tablet · Mobile</code> · <code>Offline dopo il caricamento</code> · <a href="https://ahatools.app/it/">Apri AhaTools ↗</a>
</p>

---

**AhaTools** ([https://ahatools.app/it/](https://ahatools.app/it/)) è una suite statica in crescita di **strumenti web monoscopo eseguiti interamente nella memoria del tuo dispositivo** — desktop, tablet o smartphone.

> **Perché esiste questo repository:** Invece di chiedere fiducia in slogan di marketing, questo archivio documenta in modo verificabile l'**architettura lato client, le API web impiegate, le formule matematiche e regole di arrotondamento, i limiti di input, i rifiuti nominati e i confini di archiviazione** di ogni strumento documentato. *(Solo specifiche tecniche: nessun codice sorgente né dettagli di infrastruttura interna; la documentazione dettagliata in `docs/` è in inglese.)*

---

## Architettura: confine di privacy zero caricamenti

```mermaid
flowchart TB
  subgraph Client["Il tuo dispositivo (PC · Tablet · Browser mobile)"]
    direction TB
    UI["Shell statica e deck multi-scheda\n(Solo font di sistema · Zero CDN esterni)"]
    PURE["Core deterministici TypeScript\n(Frazioni BigInt · Parser RFC · Binari EXIF/ZIP)"]
    NATIVE["API native del browser\n(Web Crypto · Canvas 2D · Web Audio · Speech · PointerEvent)"]
    WASM["WASM auto-ospitato su richiesta\n(/wasm/zxing_reader.wasm · pdfjs worker)"]
    STORE["Archiviazione locale solo preferenze\nsessionStorage (at.tabs.v1)\nlocalStorage (solo opzioni UI, ZERO file/input)"]

    UI --> PURE
    UI --> NATIVE
    UI --> WASM
    UI -.->|"Solo preferenze (mai dati utente)"| STORE
  end

  Edge["Origine statica (ahatools.app)\nFornisce solo HTML/JS/CSS/WASM"]
  Edge -->|"Caricamento iniziale / GET stessa origine"| UI
  Client -.-x|"ZERO upload di file · ZERO testo inviato · Nessuna API"| Edge
```

---

## Verifica in 30 secondi

1. Apri uno strumento qualsiasi — ad esempio [Rimozione EXIF](https://ahatools.app/it/tools/exif-remover/), [Decodificatore JWT](https://ahatools.app/it/tools/jwt-decoder/) o [Password PDF](https://ahatools.app/it/tools/protect-pdf/).
2. Premi `F12` (**DevTools → Network**), attiva **Preserve log** e svuota il log.
3. Carica una foto o un PDF, incolla un token o esegui un calcolo — vedrai **0 richieste in uscita** con i tuoi dati.
4. Dopo il caricamento iniziale, attiva la modalità **Offline** (o la modalità aereo su smartphone) — conversioni, confronti di testo, generazione QR e modifiche su canvas continuano a funzionare offline.

---

## Quattro principi chiave di ingegneria

| Documento architetturale (EN) | Cosa garantisce |
| :--- | :--- |
| **[Zero-Upload Security & Sandbox](docs/architecture/zero-upload-security.md)** | Nessuna API di upload, nessun Google Fonts né CDN esterni, casualità CSPRNG solo via Web Crypto, isolamento delle schede in `sessionStorage` (nessun URL `?tabs=`), `localStorage` limitato alle sole preferenze e 3 livelli di fallback per i download in WebView. |
| **[Determinism & Exact Arithmetic](docs/architecture/determinism-arithmetic.md)** | Matematica esatta con interi e frazioni `BigInt` invece della deriva IEEE 754, arrotondamento esplicito **Half-up**, riproducibilità indipendente dall'orologio e rifiuti nominati al posto del troncamento silenzioso. |
| **[Media, PDF & Self-Hosted WASM Pipeline](docs/architecture/media-wasm-engines.md)** | Scanner doppio `BarcodeDetector` nativo + `zxing-wasm` auto-ospitato, `pdfjs-dist` + `pdf-lib`/`@cantoo/pdf-lib`, rimozione JPEG EXIF senza perdita, writer STORE ZIP/CRC-32 interno, avviso morbido a 50 MB e rilascio esplicito della RAM. |

---

## Catalogo tecnico (10 categorie · 147 strumenti attuali)

| Categoria (Bank) | Strumenti | Motori / API web principali | Specifica (EN) | Live |
| :--- | :---: | :--- | :--- | :--- |
| **01 · Immagini e grafica** | **17** | Canvas 2D, `createImageBitmap`, parser `EXIF` e `STORE ZIP` interni | [01-image.md](docs/tools/01-image.md) | [Apri ↗](https://ahatools.app/it/image/) |
| **02 · PDF e documenti** | **15** | `pdf-lib`, `@cantoo/pdf-lib`, `pdfjs-dist` (WASM/Worker), coda limitata | [02-pdf.md](docs/tools/02-pdf.md) | [Apri ↗](https://ahatools.app/it/pdf/) |
| **03 · Testo e scrittura** | **17** | Motori Unicode UTF-8/code point, IME e romanizzazione, Web Speech | [03-text.md](docs/tools/03-text.md) | [Apri ↗](https://ahatools.app/it/text/) |
| **04 · Calcolo e finanza** | **20** | Aritmetica razionale esatta `BigInt`, MCD euclideo, Half-up / bancario | [04-calc.md](docs/tools/04-calc.md) | [Apri ↗](https://ahatools.app/it/calc/) |
| **05 · Data e ora** | **11** | Matematica civile/ISO 8601, tabella lunare KASI (`1900–2050`), `.ics` | [05-datetime.md](docs/tools/05-datetime.md) | [Apri ↗](https://ahatools.app/it/datetime/) |
| **06 · Convertitori di unità** | **11** | Frazioni esatte `BigInt` e pollici frazionari (SI, IEC, misure) | [06-unit.md](docs/tools/06-unit.md) | [Apri ↗](https://ahatools.app/it/unit/) |
| **07 · Focus e benessere** | **10** | Timer sincronizzati al timestamp target, Web Audio, Wake Lock | [07-focus.md](docs/tools/07-focus.md) | [Apri ↗](https://ahatools.app/it/focus/) |
| **08 · Diagnostica hardware** | **13** | Web Audio (`<= 0.8`), `MediaRecorder`, accordatore YIN, CPS `pointerdown` | [08-diagnostics.md](docs/tools/08-diagnostics.md) | [Apri ↗](https://ahatools.app/it/diagnostics/) |
| **09 · Colore, CSS e arte** | **9** | sRGB intero, contrasto WCAG 2.1, K-means con seed, griglia mm | [09-color.md](docs/tools/09-color.md) | [Apri ↗](https://ahatools.app/it/color/) |
| **10 · QR, sicurezza e dev** | **24** | `BarcodeDetector` + `zxing-wasm`, Web Crypto, parser RFC/Cron | [10-dev.md](docs/tools/10-dev.md) | [Apri ↗](https://ahatools.app/it/dev/) |

---

## Lingue disponibili (10 lingue live)

AhaTools ([https://ahatools.app](https://ahatools.app)) è attivo live in **English (`/en/`)**, **한국어 (`/ko/`)**, **日本語 (`/ja/`)**, **简体中文 (`/zh/`)**, **繁體中文 (`/zh-hant/`)**, **Deutsch (`/de/`)**, **Español (`/es/`)**, **Français (`/fr/`)**, **Português (`/pt/`)** e **Italiano (`/it/`)**.

---

## Risorse del brand

Le icone vettoriali e i banner sono disponibili in [`assets/`](assets/logo.svg):
- Logo / icona app: [`assets/logo.svg`](assets/logo.svg) · [`assets/logo.png`](assets/logo.png) (`512x512` RGBA)
- Banner italiano: [`assets/og-it.png`](assets/og-it.png) (`1280x640`)
