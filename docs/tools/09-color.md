[← Back to README](../../README.md) · [Architecture: Determinism & Arithmetic](../architecture/determinism-arithmetic.md)

# Color, CSS & Art Tools (`color` — 9 Tools)

All 9 color, WCAG accessibility, CSS unit/effect, and printable art-grid tools compute strictly inside the browser using integer device **sRGB** arithmetic (`lib/color/parse`, `lib/color/hsl`, `lib/color/kmeans`) or exact **`BigInt` rational math** (`lib/math/rational`) — with **zero server calls** and strict pixel/primitive limits.

## Quick Index

| ID | Tool | Engine / APIs | Storage Key | Live Page |
| :--- | :--- | :--- | :--- | :--- |
| `MOD-083` | [Color Palette Generator](#1-color-palette-generator-mod-083) | HSL 5-harmony roll (`lib/color/hsl`), Keyboard/Clipboard | `at.cpg.v1` | [Open](https://ahatools.app/en/tools/color-palette-generator/) |
| `MOD-084` | [Color Code Converter](#2-color-code-converter-mod-084) | Device sRGB parser/formatter (`lib/color/parse`), Clipboard | `at.ccv.v1` | [Open](https://ahatools.app/en/tools/color-code-converter/) |
| `MOD-085` | [Image Color Picker](#3-image-color-picker-mod-085) | Canvas 2D pixel loupe + seeded K-means (`lib/color/kmeans`) | `at.icp.v1` | [Open](https://ahatools.app/en/tools/image-color-picker/) |
| `MOD-086` | [Contrast Checker](#4-contrast-checker-mod-086) | WCAG 2.1 relative luminance (`lib/color/parse`), Clipboard | `at.cch.v1` | [Open](https://ahatools.app/en/tools/contrast-checker/) |
| `MOD-087` | [CSS Gradient Generator](#5-css-gradient-generator-mod-087) | Linear/radial/conic CSS builder, Pointer/Clipboard | `at.cgg.v1` | [Open](https://ahatools.app/en/tools/css-gradient-generator/) |
| `MOD-088` | [CSS Shadow Generator](#6-css-shadow-generator-mod-088) | Multi-layer `box-shadow` + glassmorphism builder, Clipboard | `at.csg.v1` | [Open](https://ahatools.app/en/tools/css-shadow-generator/) |
| `MOD-089` | [Drawing Grid Generator](#7-drawing-grid-generator-mod-089) | Pure mm geometry → Canvas PNG / PDF (`lib/pdf/save`), Clipboard | `at.dgg.v1` | [Open](https://ahatools.app/en/tools/drawing-grid-generator/) |
| `MOD-090` | [Reference Art Grid Overlay & Value Posterizer](#8-reference-art-grid-overlay--value-posterizer-mod-090) | Canvas 2D grid + 2–8 step luminance posterizer | `at.ago.v1` | [Open](https://ahatools.app/en/tools/art-grid-overlay/) |
| `MOD-157` | [PX to REM Converter](#9-px-to-rem-converter-mod-157) | `BigInt` exact rational (`lib/math/rational`) + Tailwind v3.4 table | *(none)* | [Open](https://ahatools.app/en/tools/px-rem-tailwind-converter/) |

---

## 1. Color Palette Generator (`MOD-083`)
> **Live:** [https://ahatools.app/en/tools/color-palette-generator/](https://ahatools.app/en/tools/color-palette-generator/) · **KR:** 색상 팔레트 생성기

Generate 5-swatch color palettes using 5 HSL harmony rules with per-swatch locking (`Space` or click) and HEX/CSS export.

- **Execution Engine / Web API:** `lib/color/hsl` + KeyboardEvent / Clipboard / File APIs.
- **Standards & Processing Rules:** Rolls base hue `0–359°`, saturation `45–85%`, lightness `38–62%`, bounding every generated swatch within `33–91%` saturation and `12–90%` lightness (preventing crushed black or blown white).
- **Input Caps & Refusal Policy:** **5 swatches** per palette. **1 named refusal** (`allLocked`).
- **Storage & Privacy Boundary:** Saves palette settings locally under **`at.cpg.v1`** (capped `<= 16,384` bytes).
- **Device Compatibility:** Full support on desktop (`Space` shortcut) and touch devices.

---

## 2. Color Code Converter (`MOD-084`)
> **Live:** [https://ahatools.app/en/tools/color-code-converter/](https://ahatools.app/en/tools/color-code-converter/) · **KR:** 색상 코드 변환기

Convert any color across `HEX`, `rgb()`, `hsl()`, and `cmyk()` derived cleanly from integer device sRGB.

- **Execution Engine / Web API:** `lib/color/parse` & `lib/color/hsl` + Clipboard / File API.
- **Standards & Processing Rules:** Accepts 3/4/6/8-digit HEX, uniform-unit `rgb()` (`0–255` or `0–100%`, refusing mixed units), `hsl()`, and `cmyk()` (`0–100%`). Computes pure integer device sRGB math with no hidden gamma/ICC profile translation.
- **Input Caps & Refusal Policy:** Up to **128 characters** per input (`40`-char refusal echoes). **9 named refusals** (`badInputMode`, `badHexCase`, `badExportFormat`, `tooLong`, `unsupportedKeyword`, `formatMismatch`, `mixedRgbUnits`, `outOfRange`, `badSyntax`).
- **Storage & Privacy Boundary:** Persists converter notation/settings under **`at.ccv.v1`** (`<= 16,384` bytes).
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 3. Image Color Picker (`MOD-085`)
> **Live:** [https://ahatools.app/en/tools/image-color-picker/](https://ahatools.app/en/tools/image-color-picker/) · **KR:** 이미지 색상 추출기

Inspect pixel colors with an integer-magnified loupe (`HEX` / `rgb()`) and extract dominant colors + share percentages using deterministic seeded K-means clustering.

- **Execution Engine / Web API:** HTML5 Canvas 2D (`lib/img/canvas`) + `lib/color/kmeans` + Pointer/Keyboard/Clipboard APIs.
- **Standards & Processing Rules:** Samples pixels using a fixed deterministic stride (max **200,000 sampled pixels**), making dominant palette clustering 100% reproducible on any run.
- **Input Caps & Refusal Policy:** Images up to **16,000,000 pixels (16 MP)**, max **24 pinned swatches**, 50 MB `Dropzone` soft cap. **6 named refusals** (`emptyFile`, `unsupportedFile`, `decodeFailed`, `zeroPixel`, `tooBig`, `allTransparent`).
- **Storage & Privacy Boundary:** Persists pinned UI state under **`at.icp.v1`** (`<= 16,384` bytes); uploaded image bytes never touch storage.
- **Device Compatibility:** Works with mouse hover and mobile touch sampling.

---

## 4. Contrast Checker (`MOD-086`)
> **Live:** [https://ahatools.app/en/tools/contrast-checker/](https://ahatools.app/en/tools/contrast-checker/) · **KR:** 명도 대비 검사기

Calculate exact **WCAG 2.1** contrast ratios between foreground and background colors and verify AA / AAA pass thresholds.

- **Execution Engine / Web API:** `lib/color/parse` & WCAG relative luminance arithmetic + Clipboard API.
- **Standards & Processing Rules:** Evaluates WCAG 2.1 sRGB linearization and relative luminance ratio; supports alpha blending over solid backgrounds for the foreground while explicitly refusing translucent backgrounds (`bgHasAlpha`).
- **Input Caps & Refusal Policy:** Up to **128 characters** per color field. **7 named refusals** (`badHexCase`, `tooLong`, `unsupportedKeyword`, `mixedRgbUnits`, `outOfRange`, `badSyntax`, `bgHasAlpha`).
- **Storage & Privacy Boundary:** Persists checker colors/prefs under **`at.cch.v1`**.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 5. CSS Gradient Generator (`MOD-087`)
> **Live:** [https://ahatools.app/en/tools/css-gradient-generator/](https://ahatools.app/en/tools/css-gradient-generator/) · **KR:** CSS 그라디언트 생성기

Construct linear, radial, and conic CSS gradients interactively and copy the exact CSS declaration driving the live preview.

- **Execution Engine / Web API:** `lib/color/parse` + Pointer Events + Clipboard / File APIs.
- **Standards & Processing Rules:** Wraps angles cleanly modulo `360°`, accepts `2–12` whole-percent stops (`0–100%`), and enforces strict CSS color parsing without invalid unit mixing.
- **Input Caps & Refusal Policy:** **2 to 12 stops**, up to **128 characters** per color value. **14 named refusals** (`badType`, `badRadialShape`, `badRadialSize`, `badHexCase`, `badAngle`, `badCenter`, `tooFewStops`, `tooManyStops`, `unsupportedKeyword`, `mixedRgbUnits`, `outOfRange`, `badSyntax`, `tooLong`, `badPosition`).
- **Storage & Privacy Boundary:** Persists gradient parameters under **`at.cgg.v1`**.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 6. CSS Shadow Generator (`MOD-088`)
> **Live:** [https://ahatools.app/en/tools/css-shadow-generator/](https://ahatools.app/en/tools/css-shadow-generator/) · **KR:** CSS 그림자 생성기

Layer multi-pass `box-shadow` elevations and frosted-glass (`backdrop-filter`) card parameters with exact copy-ready CSS.

- **Execution Engine / Web API:** `lib/color/parse` + Pointer Events + Clipboard / File APIs.
- **Standards & Processing Rules:** Generates deterministic CSS declarations matching every preview property 1:1.
- **Input Caps & Refusal Policy:** **1–8 layers**, X/Y offset **`-200..200 px`**, blur **`0..200 px`**, spread **`-100..100 px`**, border **`0–8 px`**, radius **`0–64 px`**, glass blur **`0–60 px`**, saturation **`0–250%`**, brightness **`50–150%`**, color strings `<= 128` chars. **18 named refusals**.
- **Storage & Privacy Boundary:** Persists shadow/glass config under **`at.csg.v1`**.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 7. Drawing Grid Generator (`MOD-089`)
> **Live:** [https://ahatools.app/en/tools/drawing-grid-generator/](https://ahatools.app/en/tools/drawing-grid-generator/) · **KR:** 그리기 격자 생성기

Build millimeter-accurate handwriting guides, bisong grids, ruled/graph sheets, isometric grids, and perspective layouts exported as PNG or PDF.

- **Execution Engine / Web API:** HTML5 Canvas 2D (`lib/img/canvas`) + `lib/color/parse` + `lib/pdf/save` + Clipboard API.
- **Standards & Processing Rules:** Computes layout strictly from integer millimeters (`margin 5–40 mm`, `DPI 72–600`) and validates vanishing-point/fit constraints before rendering.
- **Input Caps & Refusal Policy:** PNG ceiling **16,777,216 pixels**, max edge **8,192 px**, max **12,000 dot primitives**, color strings `<= 128` chars (opaque colors only: `alphaNotAllowed`). **22 named refusals**.
- **Storage & Privacy Boundary:** Saves grid layout presets locally under **`at.dgg.v1`** (`<= 8,192` bytes).
- **Device Compatibility:** Full support on desktop, tablet, and mobile browsers.

---

## 8. Reference Art Grid Overlay & Value Posterizer (`MOD-090`)
> **Live:** [https://ahatools.app/en/tools/art-grid-overlay/](https://ahatools.app/en/tools/art-grid-overlay/) · **KR:** 그리기 격자 오버레이 & 명도 포스터라이저

Overlay proportional drawing grids (`1–64` divisions + diagonals) onto reference photos and optionally posterize tonal values into `2–8` brightness steps.

- **Execution Engine / Web API:** HTML5 Canvas 2D (`lib/img/canvas`) + `lib/color/parse` + `lib/pdf/save`.
- **Standards & Processing Rules:** Computes grid cells, stroke weights (`1–8 px`), diagonals (`<= 2,048` segments), and tonal value quantization locally in browser memory.
- **Input Caps & Refusal Policy:** Max **16,777,216 pixels**, max edge **8,192 px**, 50 MB `Dropzone` soft cap, opaque line colors only (`alphaNotAllowed`). **19 named refusals**.
- **Storage & Privacy Boundary:** Saves overlay settings locally under **`at.ago.v1`** (`<= 8,192` bytes); uploaded photos never persist.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 9. PX to REM Converter (`MOD-157`)
> **Live:** [https://ahatools.app/en/tools/px-rem-tailwind-converter/](https://ahatools.app/en/tools/px-rem-tailwind-converter/) · **KR:** PX ↔ REM 변환기

Convert any CSS length across `px`, `rem`, `em`, and `pt` using exact `BigInt` rational arithmetic on user-chosen root and `em` bases, paired with exact **Tailwind CSS v3.4** default spacing lookup.

- **Execution Engine / Web API:** `BigInt` exact rational arithmetic (`lib/math/rational`) + pinned Tailwind `v3.4` spacing table + File / Blob / Clipboard APIs.
- **Standards & Processing Rules:** Applies `rem = px / root`, `em = px / emBase`, and CSS reference inch **`96 px = 72 pt`** (`1 pt = 4/3 px` exact); prints up to 6 decimals with an explicit exactness flag; matches Tailwind v3.4 spacing keys by **exact integer eighths of a `rem`** (never fuzzy rounding).
- **Input Caps & Refusal Policy:** Values **`0–10,000`**, root and `em` bases **`1–500 px`**, max **40 chars** per field (`15` int / `10` frac digits). **9 named refusals** (`empty`, `tooLong`, `badUnit`, `notNumeric`, `tooPrecise`, `negative`, `valueTooLarge`, `badRoot`, `badEmBase`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero uploads; exports as `ahatools-px-rem-tailwind-converter.txt`.
- **Device Compatibility:** Full support across desktop and mobile browsers.
