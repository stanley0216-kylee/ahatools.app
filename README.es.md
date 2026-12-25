<p align="center">
  <a href="README.md">English</a> · <a href="README.ko.md">한국어</a> · <a href="README.ja.md">日本語</a> · <a href="README.zh.md">简体中文</a> · <a href="README.zh-hant.md">繁體中文</a> · <a href="README.de.md">Deutsch</a> · <strong>Español</strong> · <a href="README.fr.md">Français</a> · <a href="README.pt.md">Português</a> · <a href="README.it.md">Italiano</a>
</p>

<p align="center">
  <img src="assets/og-es.png" alt="AhaTools — Todas las herramientas se ejecutan localmente en tu navegador" width="760" />
</p>

<h1 align="center">AhaTools — Arquitectura 100 % local y especificaciones técnicas</h1>

<p align="center">
  <strong>100 % en el cliente · Cero subidas · Aritmética exacta BigInt · WASM autoalojado · Sin rastreo</strong>
</p>

<p align="center">
  <code>Suite en expansión (147+ herramientas documentadas)</code> · <code>10 categorías</code> · <code>PC · Tablet · Móvil</code> · <code>Sin conexión tras la carga</code> · <a href="https://ahatools.app/es/">Abrir AhaTools ↗</a>
</p>

---

**AhaTools** ([https://ahatools.app/es/](https://ahatools.app/es/)) es un conjunto estático en crecimiento de **herramientas de navegador de propósito único que se ejecutan íntegramente en la memoria de tu dispositivo** — ordenador, tableta o teléfono móvil.

> **Propósito de este repositorio:** En lugar de pedirte confianza en frases de marketing, este archivo documenta de forma verificable la **arquitectura en el cliente, las API web utilizadas, las fórmulas matemáticas y reglas de redondeo, los límites de entrada, los rechazos nombrados y los límites de almacenamiento** de cada herramienta documentada. *(Solo especificaciones técnicas: no incluye código fuente ni datos de infraestructura interna; los documentos detallados en `docs/` están en inglés.)*

---

## Arquitectura: frontera de privacidad de cero subidas

```mermaid
flowchart TB
  subgraph Client["Tu dispositivo (PC · Tablet · Navegador móvil)"]
    direction TB
    UI["App estática y panel multipestaña\n(Fuentes del sistema · Sin CDN externos)"]
    PURE["Núcleos deterministas en TypeScript\n(Fracciones BigInt · Parsers RFC · Binarios EXIF/ZIP)"]
    NATIVE["API nativas del navegador\n(Web Crypto · Canvas 2D · Web Audio · Speech · PointerEvent)"]
    WASM["WASM autoalojado bajo demanda\n(/wasm/zxing_reader.wasm · pdfjs worker)"]
    STORE["Almacenamiento local solo de preferencias\nsessionStorage (at.tabs.v1)\nlocalStorage (solo opciones de UI, CERO archivos/entradas)"]

    UI --> PURE
    UI --> NATIVE
    UI --> WASM
    UI -.->|"Solo preferencias (nunca datos del usuario)"| STORE
  end

  Edge["Origen estático (ahatools.app)\nSolo sirve HTML/JS/CSS/WASM"]
  Edge -->|"Carga inicial / GET mismo origen"| UI
  Client -.-x|"CERO subidas de archivos · CERO texto enviado · Sin API"| Edge
```

---

## Verifícalo en 30 segundos

1. Abre cualquier herramienta — por ejemplo [Eliminador de EXIF](https://ahatools.app/es/tools/exif-remover/), [Decodificador JWT](https://ahatools.app/es/tools/jwt-decoder/) o [Contraseña PDF](https://ahatools.app/es/tools/protect-pdf/).
2. Pulsa `F12` (**DevTools → Network**), activa **Preserve log** y limpia el registro.
3. Arrastra una foto o un PDF, pega un token o realiza cálculos — confirmarás **0 solicitudes salientes** con tus datos.
4. Tras la carga inicial, activa el modo **Offline** (o modo avión en el móvil) — conversiones, comparación de texto, generación QR y edición en lienzo siguen funcionando sin conexión.

---

## Cuatro principios clave de ingeniería

| Documento de arquitectura (EN) | Qué garantiza |
| :--- | :--- |
| **[Zero-Upload Security & Sandbox](docs/architecture/zero-upload-security.md)** | Sin API de subida, sin Google Fonts ni CDN de terceros, aleatoriedad CSPRNG exclusiva de Web Crypto, aislamiento de pestañas en `sessionStorage` (sin URL `?tabs=`), `localStorage` acotado solo a preferencias y 3 niveles de respaldo de descarga en WebView. |
| **[Determinism & Exact Arithmetic](docs/architecture/determinism-arithmetic.md)** | Aritmética exacta con enteros y fracciones `BigInt` en lugar de deriva IEEE 754, redondeo explícito **Half-up**, reproducibilidad independiente del reloj y rechazos nombrados en vez de truncamiento silencioso. |
| **[Media, PDF & Self-Hosted WASM Pipeline](docs/architecture/media-wasm-engines.md)** | Escáner dual `BarcodeDetector` nativo + `zxing-wasm` autoalojado, `pdfjs-dist` + `pdf-lib`/`@cantoo/pdf-lib`, limpiador JPEG EXIF sin pérdida, escritor STORE ZIP/CRC-32 propio, aviso suave de 50 MB y liberación explícita de RAM. |

---

## Catálogo técnico (10 categorías · 147 herramientas actuales)

| Categoría (Bank) | Herramientas | Motores / API web principales | Especificación (EN) | En vivo |
| :--- | :---: | :--- | :--- | :--- |
| **01 · Imagen y gráficos** | **17** | Canvas 2D, `createImageBitmap`, parsers `EXIF` y `STORE ZIP` propios | [01-image.md](docs/tools/01-image.md) | [Abrir ↗](https://ahatools.app/es/image/) |
| **02 · PDF y documentos** | **15** | `pdf-lib`, `@cantoo/pdf-lib`, `pdfjs-dist` (WASM/Worker), cola limitada | [02-pdf.md](docs/tools/02-pdf.md) | [Abrir ↗](https://ahatools.app/es/pdf/) |
| **03 · Texto y escritura** | **17** | Motores Unicode UTF-8/puntos de código, IME y romanización, Web Speech | [03-text.md](docs/tools/03-text.md) | [Abrir ↗](https://ahatools.app/es/text/) |
| **04 · Cálculo y finanzas** | **20** | Aritmética racional exacta `BigInt`, MCD euclidiano, Half-up / bancario | [04-calc.md](docs/tools/04-calc.md) | [Abrir ↗](https://ahatools.app/es/calc/) |
| **05 · Fecha y hora** | **11** | Matemática civil/ISO 8601, tabla lunar KASI (`1900–2050`), `.ics` | [05-datetime.md](docs/tools/05-datetime.md) | [Abrir ↗](https://ahatools.app/es/datetime/) |
| **06 · Conversores de unidades** | **11** | Fracciones exactas `BigInt` y pulgadas fraccionarias (SI, IEC, tallas) | [06-unit.md](docs/tools/06-unit.md) | [Abrir ↗](https://ahatools.app/es/unit/) |
| **07 · Concentración y bienestar** | **10** | Temporizadores sincronizados al reloj objetivo, Web Audio, Wake Lock | [07-focus.md](docs/tools/07-focus.md) | [Abrir ↗](https://ahatools.app/es/focus/) |
| **08 · Diagnóstico de hardware** | **13** | Web Audio (`<= 0.8`), `MediaRecorder`, afinador YIN, CPS `pointerdown` | [08-diagnostics.md](docs/tools/08-diagnostics.md) | [Abrir ↗](https://ahatools.app/es/diagnostics/) |
| **09 · Color, CSS y arte** | **9** | sRGB entero, contraste WCAG 2.1, K-means con semilla, cuadrícula mm | [09-color.md](docs/tools/09-color.md) | [Abrir ↗](https://ahatools.app/es/color/) |
| **10 · QR, seguridad y dev** | **24** | `BarcodeDetector` + `zxing-wasm`, Web Crypto, parsers RFC/Cron | [10-dev.md](docs/tools/10-dev.md) | [Abrir ↗](https://ahatools.app/es/dev/) |

---

## Idiomas disponibles (10 idiomas en vivo)

AhaTools ([https://ahatools.app](https://ahatools.app)) está disponible en vivo en **English (`/en/`)**, **한국어 (`/ko/`)**, **日本語 (`/ja/`)**, **简体中文 (`/zh/`)**, **繁體中文 (`/zh-hant/`)**, **Deutsch (`/de/`)**, **Español (`/es/`)**, **Français (`/fr/`)**, **Português (`/pt/`)** e **Italiano (`/it/`)**.

---

## Recursos de marca

Los iconos vectoriales y banners se encuentran en [`assets/`](assets/logo.svg):
- Logotipo / icono de la app: [`assets/logo.svg`](assets/logo.svg) · [`assets/logo.png`](assets/logo.png) (`512x512` RGBA)
- Banner en español: [`assets/og-es.png`](assets/og-es.png) (`1280x640`)
