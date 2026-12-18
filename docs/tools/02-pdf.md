[← Back to README](../../README.md) · [Architecture: Media & WASM](../architecture/media-wasm-engines.md)

# PDF & Document Tools (`pdf` — 10 Tools)

All 10 PDF utilities run completely inside browser RAM using lazy-loaded, self-hosted `pdf-lib`, `@cantoo/pdf-lib`, and `pdfjs-dist` workers — **zero server upload, zero document queue, zero retention**. Files larger than **50 MB** (`50,000,000 bytes`) trigger a confirmation prompt via `Dropzone` before loading; restricted in-app WebViews automatically route exports <= 8 MB through chunked Data URIs and guide larger documents to a system browser.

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
