[← Back to README](../../README.md) · [Architecture: Media & WASM](../architecture/media-wasm-engines.md)

# PDF & Document Tools (`pdf` — 15 Tools)

All 15 PDF utilities run completely inside browser RAM using lazy-loaded, self-hosted `pdf-lib`, `@cantoo/pdf-lib`, and `pdfjs-dist` workers — **zero server upload, zero document queue, zero retention**. Files larger than **50 MB** (`50,000,000 bytes`) trigger a confirmation prompt via `Dropzone` before loading; restricted in-app WebViews automatically route exports <= 8 MB through chunked Data URIs and guide larger documents to a system browser.

## Quick Index

| ID | Tool | Engine / APIs | Primary Limit | Live Page |
| :--- | :--- | :--- | :--- | :--- |
| `MOD-015` | [Merge PDF](#1-merge-pdf-mod-015) | `pdf-lib`, File/Blob | Up to 20 files / 120 MB total | [Open](https://ahatools.app/en/tools/merge-pdf/) |
| `MOD-016` | [Split PDF](#2-split-pdf-mod-016) | `pdf-lib`, STORE ZIP (`lib/bin/zip`), File/Blob | 120 MB file / 200-page ZIP burst | [Open](https://ahatools.app/en/tools/split-pdf/) |
| `MOD-017` | [Organize PDF Pages](#3-organize-pdf-pages-mod-017) | `pdfjs-dist`, `pdf-lib`, Canvas 2D, Bounded Queue | 120 MB / 300 pages in grid | [Open](https://ahatools.app/en/tools/organize-pdf/) |
| `MOD-018` | [Images to PDF](#4-images-to-pdf-mod-018) | `pdf-lib`, Canvas 2D, File/Blob | 20 images / 120 MB total | [Open](https://ahatools.app/en/tools/images-to-pdf/) |
| `MOD-019` | [PDF to Images](#5-pdf-to-images-mod-019) | `pdfjs-dist`, Canvas 2D, Bounded Queue, STORE ZIP | 120 MB / 20 pages / 8,000 px side | [Open](https://ahatools.app/en/tools/pdf-to-images/) |
| `MOD-020` | [PDF to Text](#6-pdf-to-text-mod-020) | `pdfjs-dist`, Bounded Queue, File/Blob | 120 MB / 100 pages / 2M chars | [Open](https://ahatools.app/en/tools/pdf-to-text/) |
| `MOD-021` | [PDF Watermark](#7-pdf-watermark-mod-021) | `pdf-lib`, File/Blob | 120 MB / 200 pages / 120-char stamp | [Open](https://ahatools.app/en/tools/pdf-watermark/) |
| `MOD-022` | [PDF Password](#8-pdf-password-mod-022) | `@cantoo/pdf-lib`, Web Crypto, File/Blob | 120 MB / 200 pages / 127B password | [Open](https://ahatools.app/en/tools/protect-pdf/) |
| `MOD-023` | [PDF Metadata](#9-pdf-metadata-mod-023) | `pdf-lib`, File/Blob | 120 MB / 200 pages / 500-char field | [Open](https://ahatools.app/en/tools/pdf-metadata/) |
| `MOD-024` | [Printable Paper Generator](#10-printable-paper-generator-mod-024) | `pdf-lib`, Canvas 2D, File/Blob | 20 vector pages / pure geometry | [Open](https://ahatools.app/en/tools/printable-paper-generator/) |
| `MOD-119` | [Signature & Seal Maker](#11-signature--seal-maker-mod-119) | Canvas 2D, `pdf-lib`, File/Blob | 20,000 pts / 20-char seal / A4 card | [Open](https://ahatools.app/en/tools/online-signature-maker/) |
| `MOD-135` | [PDF Compressor](#12-pdf-compressor-mod-135) | `pdfjs-dist`, `pdf-lib`, Canvas 2D, `BigInt` | 50 MB soft / 120 MB hard / 40 pages | [Open](https://ahatools.app/en/tools/pdf-compressor/) |
| `MOD-136` | [Sign PDF](#13-sign-pdf-mod-136) | `pdf-lib`, Canvas 2D, File/Blob | 50 MB soft / 120 MB hard / 60-char label | [Open](https://ahatools.app/en/tools/sign-pdf/) |
| `MOD-143` | [Invoice PDF Generator](#14-invoice-pdf-generator-mod-143) | `pdf-lib`, `BigInt` rational math, File/Blob | 20 line items / WinAnsi check / A4 PDF | [Open](https://ahatools.app/en/tools/invoice-pdf-generator/) |
| `MOD-144` | [Resume PDF Builder](#15-resume-pdf-builder-mod-144) | Print-to-PDF CSS + canonical JSON export | 8 roles / 6 edu / 6 skills / A4 & Letter | [Open](https://ahatools.app/en/tools/resume-pdf-builder/) |

---

## 1. Merge PDF (`MOD-015`)
> **Live:** [https://ahatools.app/en/tools/merge-pdf/](https://ahatools.app/en/tools/merge-pdf/) · **KR:** PDF 병합

Combine multiple PDF documents into a single PDF in user-defined order directly inside the browser tab.

- **Execution Engine / Web API:** `pdf-lib` (`PDFDocument.load` / `copyPages`) + File / Blob API (`lib/pdf/save`).
- **Standards & Processing Rules:** Previews every input file's exact page count before merge; copies page trees in exact tray sequence without rasterizing vector paths or fonts.
- **Input Caps & Refusal Policy:** Max **20 files**, max **120 MB** (`120,000,000 bytes`) combined total; 50 MB per-file soft cap prompt. **4 named refusals** (`single`, `tooMany`, `overTotal`, `writeFail`).
- **Storage & Privacy Boundary:** Ephemeral browser RAM only (`0` bytes written to `localStorage`/`sessionStorage`).
- **Device Compatibility (PC / Tablet / Mobile):** Full support across desktop and mobile browsers; WebView exports above 8 MB prompt to open in a system browser.

---

## 2. Split PDF (`MOD-016`)
> **Live:** [https://ahatools.app/en/tools/split-pdf/](https://ahatools.app/en/tools/split-pdf/) · **KR:** PDF 분할

Extract explicit page ranges (e.g., `1-3, 5`) into a new PDF or burst every page into individual PDFs packed in one ZIP archive.

- **Execution Engine / Web API:** `pdf-lib` + custom `STORE` ZIP writer (`lib/bin/zip` with reflected CRC-32) + File / Blob API.
- **Standards & Processing Rules:** Parses and previews the exact output page sequence before export, preserving vector objects and rejecting typos instead of guessing.
- **Input Caps & Refusal Policy:** Max **120 MB** (`120,000,000 bytes`) input file; max **200 pages** in per-page ZIP burst mode. **7 named refusals** (`locked`, `unreadable`, `overBudget`, `burstTooMany`, `rangeEmpty`, `writeFail`, `noPages`).
- **Storage & Privacy Boundary:** Ephemeral browser RAM only; zero local persistence.
- **Device Compatibility (PC / Tablet / Mobile):** Full support across desktop and mobile; uses chunked Data URI fallback up to 8 MB in restricted in-app WebViews.

---

## 3. Organize PDF Pages (`MOD-017`)
> **Live:** [https://ahatools.app/en/tools/organize-pdf/](https://ahatools.app/en/tools/organize-pdf/) · **KR:** PDF 페이지 정리

Render page thumbnails locally, then reorder, rotate, and delete pages before exporting the rearranged PDF.

- **Execution Engine / Web API:** `pdfjs-dist` (Worker/WASM for thumbnails) + `pdf-lib` (final document assembly) + HTML5 Canvas 2D + bounded concurrency queue (`lib/pdf/queue`).
- **Standards & Processing Rules:** Thumbnails render in bounded parallel lanes so a corrupted or slow page cannot stall or erase surrounding thumbnails; output PDF re-orders and rotates existing PDF page dictionaries losslessly.
- **Input Caps & Refusal Policy:** Max **120 MB** (`120,000,000 bytes`) file and **300 pages** in the thumbnail grid. **6 named refusals** (`locked`, `unreadable`, `overBudget`, `gridTooMany`, `nothingKept`, `writeFail`).
- **Storage & Privacy Boundary:** Ephemeral browser RAM only; rendered thumbnail canvases release immediately on teardown.
- **Device Compatibility (PC / Tablet / Mobile):** Bounded concurrency queue prevents mobile Safari/Android OOM spikes on multi-page PDFs.

---

## 4. Images to PDF (`MOD-018`)
> **Live:** [https://ahatools.app/en/tools/images-to-pdf/](https://ahatools.app/en/tools/images-to-pdf/) · **KR:** 이미지를 PDF로

Place PNG and JPEG images one per A4 or Letter PDF page with configurable millimeter margins.

- **Execution Engine / Web API:** `pdf-lib` (`embedPng` / `embedJpg`) + HTML5 Canvas 2D + File / Blob API.
- **Standards & Processing Rules:** Embeds original PNG and JPEG byte streams directly into PDF XObjects without lossy re-compression and reports effective print DPI per row.
- **Input Caps & Refusal Policy:** Max **20 images**, **120 MB** (`120,000,000 bytes`) combined total, margins **0 to 50 mm**. **7 named refusals** (`tooMany`, `overTotal`, `nothingKept`, `badMargin`, `noFit`, `allRejected`, `writeFail`).
- **Storage & Privacy Boundary:** Ephemeral browser RAM only; zero persistence.
- **Device Compatibility (PC / Tablet / Mobile):** Full support across desktop and mobile browsers.

---

## 5. PDF to Images (`MOD-019`)
> **Live:** [https://ahatools.app/en/tools/pdf-to-images/](https://ahatools.app/en/tools/pdf-to-images/) · **KR:** PDF를 이미지로

Rasterize PDF pages into PNG or JPEG files at selectable DPI (`96`, `150`, or `300 DPI`) and bundle them into a ZIP archive.

- **Execution Engine / Web API:** `pdfjs-dist` (Worker/WASM) + HTML5 Canvas 2D + bounded queue (`lib/pdf/queue`) + custom `STORE` ZIP writer (`lib/bin/zip`).
- **Standards & Processing Rules:** Renders each page cleanly at requested DPI without silent downsampling; immediately revokes temporary buffers after encoding each page.
- **Input Caps & Refusal Policy:** Max **120 MB** (`120,000,000 bytes`) PDF, **20 exported pages**, and **8,000 px** maximum page edge at chosen DPI (refuses instead of silently shrinking). **7 named refusals** (`overBudget`, `tooManyPages`, `noPages`, `locked`, `unreadable`, `edgeCap`, `writeFail`).
- **Storage & Privacy Boundary:** Ephemeral browser RAM only; zero persistence.
- **Device Compatibility (PC / Tablet / Mobile):** Bounded queue and 8,000 px edge guard prevent canvas allocation crashes on mobile Safari/Chrome.

---

## 6. PDF to Text (`MOD-020`)
> **Live:** [https://ahatools.app/en/tools/pdf-to-text/](https://ahatools.app/en/tools/pdf-to-text/) · **KR:** PDF를 텍스트로

Extract embedded text layers page-by-page into a plain UTF-8 `.txt` document.

- **Execution Engine / Web API:** `pdfjs-dist` (`getTextContent` via bounded queue) + File / Blob API (`lib/pdf/save`).
- **Standards & Processing Rules:** Reconstructs lines and paragraphs directly from PDF text matrix coordinates; explicitly informs the user when a scanned/image-only PDF contains no text layer rather than outputting a misleading blank file.
- **Input Caps & Refusal Policy:** Max **120 MB** (`120,000,000 bytes`), **100 pages**, and **2,000,000 characters** extracted text. **8 named refusals** (`overBudget`, `tooManyPages`, `noPages`, `locked`, `unreadable`, `noTextLayer`, `overText`, `writeFail`).
- **Storage & Privacy Boundary:** Ephemeral browser RAM only; extracted text never persists.
- **Device Compatibility (PC / Tablet / Mobile):** Full support across all modern browsers (no OCR upload required; strictly inspects PDF text operators).

---

## 7. PDF Watermark (`MOD-021`)
> **Live:** [https://ahatools.app/en/tools/pdf-watermark/](https://ahatools.app/en/tools/pdf-watermark/) · **KR:** PDF 워터마크

Stamp a diagonal text watermark (with `5–60%` opacity and optional `N / TOTAL` page numbers) across every page of a PDF.

- **Execution Engine / Web API:** `pdf-lib` (`drawText` with rotation/opacity along page diagonal) + File / Blob API.
- **Standards & Processing Rules:** Draws clean single-line diagonal stamps scaled cleanly to each page's dimensions and verifies that page count remains invariant (`pagesChanged` refusal check).
- **Input Caps & Refusal Policy:** Max **120 MB** (`120,000,000 bytes`), **200 pages**, stamp text up to **120 characters** (Latin characters for embedded standard PDF font), font size **8–64 pt**. **11 named refusals** (`overBudget`, `overPages`, `noPages`, `noText`, `textTooLong`, `nonLatin`, `badOpacity`, `locked`, `unreadable`, `writeFail`, `pagesChanged`).
- **Storage & Privacy Boundary:** Ephemeral browser RAM only; zero persistence.
- **Device Compatibility (PC / Tablet / Mobile):** Full support across desktop and mobile browsers.

---

## 8. PDF Password (`MOD-022`)
> **Live:** [https://ahatools.app/en/tools/protect-pdf/](https://ahatools.app/en/tools/protect-pdf/) · **KR:** PDF 비밀번호

Apply an opening password and permission flags to a PDF (AES-256) or unlock an encrypted PDF locally.

- **Execution Engine / Web API:** `@cantoo/pdf-lib` + Web Crypto API + File / Blob API.
- **Standards & Processing Rules:** Rewrites encrypted object streams strictly in browser memory, then **re-opens and proof-tests the generated PDF bytes before offering download** (verifying locked files refuse unauthorized opens and unlocked files open cleanly).
- **Input Caps & Refusal Policy:** Max **120 MB** (`120,000,000 bytes`), **200 pages**, password up to **127 UTF-8 bytes** (refuses passwords exceeding byte ceiling cleanly, noting CJK multi-byte lengths). **11 named refusals** (`overBudget`, `overPages`, `noPassword`, `passwordTooLong`, `locked`, `wrongPassword`, `unreadable`, `writeFail`, `notProtected`, `stillLocked`, `pagesChanged`).
- **Storage & Privacy Boundary:** Passwords and document bytes live only in RAM during execution; never saved, logged, or transmitted.
- **Device Compatibility (PC / Tablet / Mobile):** Full support on desktop and mobile devices.

---

## 9. PDF Metadata (`MOD-023`)
> **Live:** [https://ahatools.app/en/tools/pdf-metadata/](https://ahatools.app/en/tools/pdf-metadata/) · **KR:** PDF 메타데이터

Inspect PDF document metadata and edit or wipe `Author`, `Creator`, and `Producer` — including hidden embedded XMP streams.

- **Execution Engine / Web API:** `pdf-lib` + File / Blob API (`lib/pdf/save`).
- **Standards & Processing Rules:** Reads indirect `/Info` dictionaries cleanly, scrubs/updates identity fields across **both `/Info` and embedded XMP metadata streams** so residual names cannot leak, and re-parses the output bytes to verify invariants before download (`xmpSurvived`, `metadataMismatch`).
- **Input Caps & Refusal Policy:** Max **120 MB** (`120,000,000 bytes`), **200 pages**, up to **500 characters** per edited metadata field. **9 named refusals** (`overBudget`, `overPages`, `locked`, `unreadable`, `fieldTooLong`, `writeFail`, `pagesChanged`, `xmpSurvived`, `metadataMismatch`).
- **Storage & Privacy Boundary:** Ephemeral browser RAM only; zero persistence.
- **Device Compatibility (PC / Tablet / Mobile):** Full support across desktop and mobile browsers.

---

## 10. Printable Paper Generator (`MOD-024`)
> **Live:** [https://ahatools.app/en/tools/printable-paper-generator/](https://ahatools.app/en/tools/printable-paper-generator/) · **KR:** 인쇄용 노트지 생성기

Generate clean, print-ready vector PDF stationery (graph grid, Cornell notes, or music manuscript staff) on A4 or Letter sheets.

- **Execution Engine / Web API:** `pdf-lib` + HTML5 Canvas 2D (live preview) + File / Blob API.
- **Standards & Processing Rules:** Emits pure PDF vector paths/lines with **zero embedded font bloat** in user-chosen ink colors, margins (in whole mm), and grid spacings; verifies page count and sheet dimensions against the generated PDF before download.
- **Input Caps & Refusal Policy:** Up to **20 pages** per PDF with validated millimeter margins and spacing bounds. **8 named refusals** (`badPages`, `overPages`, `badMargin`, `badSpacing`, `noFit`, `writeFail`, `pagesChanged`, `sizeChanged`).
- **Storage & Privacy Boundary:** Ephemeral browser RAM only; zero persistence.
- **Device Compatibility (PC / Tablet / Mobile):** Full support across PC, tablet, and mobile browsers with crisp vector printing at any printer DPI.

---

## 11. Signature & Seal Maker (`MOD-119`)
> **Live:** [https://ahatools.app/en/tools/online-signature-maker/](https://ahatools.app/en/tools/online-signature-maker/) · **KR:** 온라인 서명 및 도장 만들기

Draw a signature with mouse or touch, or create a personal stamp seal in any script, and export a tightly trimmed transparent PNG (`ahatools-signature.png` / `ahatools-seal.png`) or a one-page A4 placement PDF card (`ahatools-signature.pdf`).

- **Execution Engine / Web API:** HTML5 Canvas 2D + `pdf-lib` (`lib/pdf/save`) + File / Blob / Clipboard APIs.
- **Standards & Processing Rules:** Trims drawn signatures tightly to ink bounds with transparent padding; exports A4 placement cards at 96 dpi with 36 pt margins and printed point coordinates; clearly labeled as a visual signature (not a PKI/cryptographic certificate).
- **Input Caps & Refusal Policy:** Up to **20,000 stroke points** on an `800×300` pad; seal text up to **20 characters** (any script). **3 named refusals** (`tooLong`, `badPoint`, `tooManyPoints`).
- **Storage & Privacy Boundary:** Ephemeral browser RAM only (`0` bytes persisted); zero uploads.
- **Device Compatibility:** Smooth mouse and touch drawing across desktop, tablet, and mobile browsers.

---

## 12. PDF Compressor (`MOD-135`)
> **Live:** [https://ahatools.app/en/tools/pdf-compressor/](https://ahatools.app/en/tools/pdf-compressor/) · **KR:** PDF 용량 줄이기

Shrink PDFs locally either by re-rendering pages as JPEG at chosen DPI/quality (Raster mode) or repacking object streams to preserve selectable text (Repack mode), reporting exact byte math.

- **Execution Engine / Web API:** Self-hosted `pdfjs-dist` + `pdf-lib` + Canvas 2D + `BigInt` exact byte math (`lib/pdf/save`).
- **Standards & Processing Rules:** Offers Raster mode (`72 / 96 / 150 / 200 DPI`, JPEG quality `0.6 / 0.75 / 0.85`) and text-preserving Repack mode; **refuses output explicitly whenever the rebuilt PDF is not strictly smaller than the original**.
- **Input Caps & Refusal Policy:** **50 MB soft cap** (confirm once) / **120 MB hard cap**; max **40 pages**; rendered page side capped at **4,096 px**. **9 named refusals** (`overBudget`, `overSoftCap`, `badPages`, `overPages`, `badDpi`, `badQuality`, `badPdf`, `renderFailed`, `notSmaller`).
- **Storage & Privacy Boundary:** Ephemeral browser RAM only; zero uploads or retention.
- **Device Compatibility:** Works across desktop and mobile; the 40-page / 4,096 px ceilings prevent mobile tab OOM.

---

## 13. Sign PDF (`MOD-136`)
> **Live:** [https://ahatools.app/en/tools/sign-pdf/](https://ahatools.app/en/tools/sign-pdf/) · **KR:** PDF 서명

Draw a signature, add an optional name or date label in any script, and embed both onto any PDF page using exact percentage-to-point coordinate mapping.

- **Execution Engine / Web API:** `pdf-lib` + HTML5 Canvas 2D + File / Blob / Clipboard APIs (`lib/pdf/save`).
- **Standards & Processing Rules:** Maps UI percentage positions accurately to PDF point coordinates while preserving aspect ratio; runs pre-flight checks rejecting clipped boxes and rotated pages; clearly labeled as a visual signature rather than a cryptographic digital signature.
- **Input Caps & Refusal Policy:** **50 MB soft cap** / **120 MB hard cap**; labels up to **60 characters**. **10 named refusals** (`overBudget`, `overSoftCap`, `noSignature`, `badPage`, `rotatedPage`, `badPlacement`, `badImage`, `textTooLong`, `outsidePage`, `badPdf`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero uploads; sheet summary exports as `ahatools-sign-pdf.txt`.
- **Device Compatibility:** Full desktop and mobile touch support.

---

## 14. Invoice PDF Generator (`MOD-143`)
> **Live:** [https://ahatools.app/en/tools/invoice-pdf-generator/](https://ahatools.app/en/tools/invoice-pdf-generator/) · **KR:** 인보이스 PDF 생성기

Build a line-item A4 invoice with quantities, unit prices, and any user-typed tax rate, choosing per-line or invoice-total rounding with the mode printed directly on the PDF.

- **Execution Engine / Web API:** `pdf-lib` + `BigInt` exact rational math (`lib/math/rational`) + File / Blob / Clipboard APIs (`lib/pdf/save`).
- **Standards & Processing Rules:** Uses integer-cent line math with disclosed Half-up rounding; lets users pick per-line or invoice-total tax rounding and prints the active rule directly on the generated A4 PDF; enforces explicit WinAnsi checking so missing glyph boxes never appear silently.
- **Input Caps & Refusal Policy:** Up to **20 line items**; headers **60 chars**, descriptions **80 chars**; numbers up to **40 chars** (`15` integer / `10` fractional digits); tax rate `0–100%`. **10 named refusals** (`tooLong`, `tooManyItems`, `incompleteItem`, `badFormat`, `outOfRange`, `nonLatin`, `qtyNotPositive`, `priceNegative`, `pricePrecision`, `badTaxRate`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero uploads, accounts, or watermarks.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 15. Resume PDF Builder (`MOD-144`)
> **Live:** [https://ahatools.app/en/tools/resume-pdf-builder/](https://ahatools.app/en/tools/resume-pdf-builder/) · **KR:** 이력서 PDF 빌더

Compose a single-column résumé sized for A4 or US Letter (`16 mm` margins), print or save directly to PDF via the browser, and export/reload a portable canonical JSON backup (`ahatools-resume-pdf-builder.json`).

- **Execution Engine / Web API:** Browser print-to-PDF layout + canonical JSON serializer/parser + File / Blob / Clipboard APIs.
- **Standards & Processing Rules:** Escapes all HTML output and restricts links strictly to `http://` and `https://`; rejects control characters and malformed JSON backups explicitly.
- **Input Caps & Refusal Policy:** Up to **8 work roles**, **6 education entries**, **6 skill lines**; short fields **80 chars**, summary/notes **600 chars**, links **120 chars**. **6 named refusals** (`tooLong`, `tooManyEntries`, `noName`, `controlChar`, `badLink`, `badJson`).
- **Storage & Privacy Boundary:** Ephemeral RAM only (`0` bytes persisted); zero uploads or accounts.
- **Device Compatibility:** Works offline after load across desktop and mobile browsers with native PDF printing.
