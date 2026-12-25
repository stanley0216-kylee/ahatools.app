[← Back to README](../../README.md) · [Architecture: Media & WASM](../architecture/media-wasm-engines.md)

# Image & Graphic Tools (`image` — 17 Tools)

All 17 image tools decode, transform, and encode strictly inside the local browser tab using `createImageBitmap`, HTML5 Canvas 2D, custom zero-dependency binary parsers (`lib/bin/exif`, `lib/bin/zip`, `lib/bin/imgfmt`), and explicit memory teardown (`URL.revokeObjectURL`, canvas `0×0` reset, `ImageBitmap.close()`). Files larger than **50 MB** (`50,000,000 bytes`) trigger a `Dropzone` user confirmation before loading.

## Quick Index

| ID | Tool | Engine / APIs | Primary Limit | Live Page |
| :--- | :--- | :--- | :--- | :--- |
| `MOD-001` | [Image Compressor](#1-image-compressor-mod-001) | Canvas 2D, File/Blob | 40 MP (`40,000,000 px`), quality 10–95 | [Open](https://ahatools.app/en/tools/image-compressor/) |
| `MOD-002` | [Image Converter](#2-image-converter-mod-002) | Canvas 2D, `lib/bin/imgfmt` (BMP/ICO), File/Blob | 40 MP, quality 10–95 | [Open](https://ahatools.app/en/tools/image-converter/) |
| `MOD-003` | [Image Resizer](#3-image-resizer-mod-003) | Canvas 2D, File/Blob | 40 MP / 1–30,000 px side / 1–500% | [Open](https://ahatools.app/en/tools/image-resizer/) |
| `MOD-004` | [Image Rotate & Flip](#4-image-rotate--flip-mod-004) | Canvas 2D, File/Blob | 40 MP, angle -89°..+89° + 90° steps | [Open](https://ahatools.app/en/tools/image-rotate-flip/) |
| `MOD-005` | [EXIF Remover](#5-exif-remover-mod-005) | Custom JPEG APP1/IFD parser (`lib/bin/exif`), File/Blob | 50 MB JPEG / up to 24 listed fields | [Open](https://ahatools.app/en/tools/exif-remover/) |
| `MOD-006` | [Image Blur Censor](#6-image-blur-censor-mod-006) | Canvas 2D, Pointer Events, File/Blob | 40 MP, block size 4–96 px | [Open](https://ahatools.app/en/tools/image-blur-censor/) |
| `MOD-007` | [Image Watermark](#7-image-watermark-mod-007) | Canvas 2D, File/Blob | 40 MP, font 12–200 px | [Open](https://ahatools.app/en/tools/image-watermark/) |
| `MOD-008` | [Photo Filters](#8-photo-filters-mod-008) | Canvas 2D (`ctx.filter`), File/Blob | 40 MP export / 1,400 px preview edge | [Open](https://ahatools.app/en/tools/photo-filters/) |
| `MOD-009` | [Image Collage Maker](#9-image-collage-maker-mod-009) | Canvas 2D, File/Blob | 2–9 images / 40 MP each / 60 MP total | [Open](https://ahatools.app/en/tools/image-collage-maker/) |
| `MOD-010` | [Instagram Grid Splitter](#10-instagram-grid-splitter-mod-010) | Canvas 2D, STORE ZIP (`lib/bin/zip`), File/Blob | 40 MP (`3×1`, `3×2`, `3×3` ZIP) | [Open](https://ahatools.app/en/tools/instagram-grid-splitter/) |
| `MOD-011` | [Image to Base64](#11-image-to-base64-mod-011) | Pure Base64 encoder/decoder, Clipboard, File/Blob | 20 MB input / 26.7M Base64 chars | [Open](https://ahatools.app/en/tools/image-to-base64/) |
| `MOD-012` | [Favicon Generator](#12-favicon-generator-mod-012) | Canvas 2D, STORE ZIP (`lib/bin/zip`), File/Blob | 40 MP logo → 6 PNGs + ICO + manifest ZIP | [Open](https://ahatools.app/en/tools/favicon-generator/) |
| `MOD-013` | [SVG Optimizer & PNG Rasterizer](#13-svg-optimizer--png-rasterizer-mod-013) | `DOMParser`, Canvas 2D, Clipboard, File/Blob | 5 MB SVG / 16,384 px & 40 MP PNG | [Open](https://ahatools.app/en/tools/svg-optimizer/) |
| `MOD-014` | [Image to ASCII Art](#14-image-to-ascii-art-mod-014) | Canvas 2D luminance sampling, Clipboard, File/Blob | 40 MP source / 200 ASCII output rows | [Open](https://ahatools.app/en/tools/image-to-ascii/) |
| `MOD-120` | [Meme Caption Maker](#15-meme-caption-maker-mod-120) | Canvas 2D, System fonts, File/Blob | 15 MB / 6,000 px in / 2,000 px PNG out | [Open](https://ahatools.app/en/tools/meme-caption-generator/) |
| `MOD-117` | [Screenshot Mockup Generator](#16-screenshot-mockup-generator-mod-117) | Canvas 2D, `createImageBitmap`, File/Blob | 15 MB in, 4 frames, 1x/2x/3x PNG/WebP | [Open](https://ahatools.app/en/tools/screenshot-mockup-generator/) |
| `MOD-118` | [Code to Image Generator](#17-code-to-image-generator-mod-118) | Canvas 2D, inline tokenizer, System mono | 65,536 B, 80 cols × 200 rows, 1,080 px PNG | [Open](https://ahatools.app/en/tools/code-to-image-generator/) |

---

## 1. Image Compressor (`MOD-001`)
> **Live:** [https://ahatools.app/en/tools/image-compressor/](https://ahatools.app/en/tools/image-compressor/) · **KR:** 이미지 압축기

Re-encode an image locally as JPEG or WebP at user-controlled quality with exact pre-download byte savings readouts.

- **Execution Engine / Web API:** HTML5 Canvas 2D + `lib/img/canvas` (`encodeCanvas`) + File / Blob API.
- **Standards & Processing Rules:** Applies EXIF orientation normalization (1–8) before re-encoding; reports exact original bytes, compressed bytes, signed byte delta, and percentage change.
- **Input Caps & Refusal Policy:** Up to **40,000,000 pixels (40 MP)**; quality **10–95**; 50 MB `Dropzone` soft cap warning. **7 named refusals** (`empty`, `undecodable`, `unreadable`, `tooBig`, `badQuality`, `no-encode`, `encode-failed`).
- **Storage & Privacy Boundary:** RAM-only processing (`0` bytes persisted); revokes ObjectURLs and resets canvas on export/unmount.
- **Device Compatibility:** Full support on desktop and mobile; WebP encode support checked dynamically via `toBlob` refusal union.

---

## 2. Image Converter (`MOD-002`)
> **Live:** [https://ahatools.app/en/tools/image-converter/](https://ahatools.app/en/tools/image-converter/) · **KR:** 이미지 변환기

Convert images between PNG, JPEG, WebP, BMP, and ICO locally with explicit transparency and byte readouts.

- **Execution Engine / Web API:** HTML5 Canvas 2D + custom binary format writers (`lib/bin/imgfmt`) + File / Blob API.
- **Standards & Processing Rules:** Handles EXIF orientation, composites transparency cleanly when converting to opaque targets (JPEG/BMP), and builds valid BMP/ICO binary headers directly in TypedArrays.
- **Input Caps & Refusal Policy:** Up to **40,000,000 pixels (40 MP)**; lossy quality **10–95**. **9 named refusals** (`empty`, `undecodable`, `unreadable`, `zeroDim`, `tooBig`, `badTarget`, `badQuality`, `no-encode`, `encode-failed`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero persistence.
- **Device Compatibility:** Full support across desktop and mobile browsers (custom BMP/ICO encoders work even when native Canvas lacks those MIME encoders).

---

## 3. Image Resizer (`MOD-003`)
> **Live:** [https://ahatools.app/en/tools/image-resizer/](https://ahatools.app/en/tools/image-resizer/) · **KR:** 이미지 리사이저

Resize images by percentage or explicit pixel bounds with aspect-ratio lock and social/ID presets.

- **Execution Engine / Web API:** HTML5 Canvas 2D (`lib/img/canvas` `scaledDims` half-up integer sizing) + File / Blob API.
- **Standards & Processing Rules:** Computes exact integer dimensions using half-up rounding (`Math.floor(x + 0.5)`) and flags upscaling transparently; preview may scale to viewport while exports use full target pixels.
- **Input Caps & Refusal Policy:** Max **40,000,000 pixels** output, side bounds **1 to 30,000 px**, scale **1% to 500%**. **9 named refusals** (`empty`, `undecodable`, `unreadable`, `zeroDim`, `badPct`, `badDim`, `tooBig`, `no-encode`, `encode-failed`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero persistence.
- **Device Compatibility:** Full support on desktop and mobile; avoids mobile canvas OOM via 40 MP ceiling.

---

## 4. Image Rotate & Flip (`MOD-004`)
> **Live:** [https://ahatools.app/en/tools/image-rotate-flip/](https://ahatools.app/en/tools/image-rotate-flip/) · **KR:** 이미지 회전·반전 도구

Rotate photos by exact 90° steps plus fine angles (`-89°` to `+89°`) and mirror horizontally or vertically.

- **Execution Engine / Web API:** HTML5 Canvas 2D + `lib/img/canvas` + File / Blob API.
- **Standards & Processing Rules:** Computes exact rotated bounding box dimensions prior to export; re-encodes lossy targets once at quality `0.92`.
- **Input Caps & Refusal Policy:** Up to **40,000,000 pixels** both in and out; fine angle `-89°` to `+89°`. **8 named refusals** (`empty`, `undecodable`, `unreadable`, `zeroDim`, `badAngle`, `tooBig`, `no-encode`, `encode-failed`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero persistence.
- **Device Compatibility:** Full support on desktop and mobile browsers.

---

## 5. EXIF Remover (`MOD-005`)
> **Live:** [https://ahatools.app/en/tools/exif-remover/](https://ahatools.app/en/tools/exif-remover/) · **KR:** EXIF 제거기

Strip EXIF, GPS coordinates, camera serial numbers, XMP, and JPEG comments losslessly while listing every removed field.

- **Execution Engine / Web API:** Custom zero-dependency JPEG marker & TIFF-IFD parser (`lib/bin/exif`) + File / Blob API.
- **Standards & Processing Rules:** Walks JPEG segments up to `SOS` (`0xFFDA`), parses `IFD0`/`EXIF`/`GPS`/`Interop` tags (displaying up to `24` enumerated fields), strips metadata segments (`APP1-Exif`, `XMP`, `MPF`, `COM`), and **copies compressed scan bytes byte-verbatim — zero pixel re-encoding**.
- **Input Caps & Refusal Policy:** JPEGs up to **50,000,000 bytes (50 MB)**. **5 named refusals** (`empty`, `notJpeg`, `truncated`, `unreadable`, `tooBig`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; original EXIF fields never stored.
- **Device Compatibility:** Full lossless support on every browser (pure `Uint8Array` parsing, independent of Canvas decoders).

---

## 6. Image Blur Censor (`MOD-006`)
> **Live:** [https://ahatools.app/en/tools/image-blur-censor/](https://ahatools.app/en/tools/image-blur-censor/) · **KR:** 이미지 모자이크

Draw rectangular blur or pixelation boxes over sensitive regions with non-destructive undo and full-resolution export.

- **Execution Engine / Web API:** HTML5 Canvas 2D + Pointer Events API + File / Blob API.
- **Standards & Processing Rules:** Stores censorship rectangles as normalized coordinates and replays every stroke directly from the untouched source image on full-resolution export.
- **Input Caps & Refusal Policy:** Up to **40,000,000 pixels**; mosaic block size **4–96 px**. **3 named refusals** (`unreadable`, `zeroDim`, `tooBig`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero persistence.
- **Device Compatibility:** Works with mouse, stylus, and mobile touch dragging via `PointerEvent`.

---

## 7. Image Watermark (`MOD-007`)
> **Live:** [https://ahatools.app/en/tools/image-watermark/](https://ahatools.app/en/tools/image-watermark/) · **KR:** 이미지 워터마크

Stamp single or tiled text/logo watermarks with configurable angle, corner/center placement, and opacity.

- **Execution Engine / Web API:** HTML5 Canvas 2D + File / Blob API.
- **Standards & Processing Rules:** Renders overlays freshly from the original bitmap on every tweak so repeated adjustments never degrade image quality.
- **Input Caps & Refusal Policy:** Up to **40,000,000 pixels**; watermark font size **12–200 px**. **3 named refusals** (`unreadable`, `zeroDim`, `tooBig`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero persistence.
- **Device Compatibility:** Full support on desktop and mobile browsers.

---

## 8. Photo Filters (`MOD-008`)
> **Live:** [https://ahatools.app/en/tools/photo-filters/](https://ahatools.app/en/tools/photo-filters/) · **KR:** 사진 필터 도구

Apply 6 named color looks or fine-tune 6 filter sliders (brightness, contrast, saturation, grayscale, sepia, invert) live.

- **Execution Engine / Web API:** HTML5 Canvas 2D (`ctx.filter`) + File / Blob API.
- **Standards & Processing Rules:** Emits all 6 CSS filter functions in fixed canonical order with half-up 2-decimal formatting; preview renders up to **1,400 px** on the longest edge while final export renders full resolution (lossy saves at quality `0.92`).
- **Input Caps & Refusal Policy:** Up to **40,000,000 pixels**; impossible slider values are refused rather than silently clamped. **9 named refusals** (`empty`, `undecodable`, `unreadable`, `tooBig`, `badPct`, `emptyState`, `no-filter`, `no-encode`, `encode-failed`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero persistence.
- **Device Compatibility:** Full support on modern desktop and mobile browsers supporting Canvas 2D `ctx.filter`.

---

## 9. Image Collage Maker (`MOD-009`)
> **Live:** [https://ahatools.app/en/tools/image-collage-maker/](https://ahatools.app/en/tools/image-collage-maker/) · **KR:** 이미지 콜라주 메이커

Lay 2 to 9 photos into preset grids (`1×2`, `1×3`, `1×4`, `2×2`, `2×3`, `3×2`, `3×3`, `4×1`) with shared cell geometry.

- **Execution Engine / Web API:** HTML5 Canvas 2D (`lib/img/canvas`) + File / Blob API.
- **Standards & Processing Rules:** Uses a uniform cell sized to fit photos without cropping or stretching, scaling the whole grid proportionally via integer-first math when output exceeds `4,096 px` on a side.
- **Input Caps & Refusal Policy:** Up to **40,000,000 pixels** per photo and **60,000,000 pixels (60 MP)** combined across 2–9 photos. **4 named refusals** (`unreadable`, `tooBig`, `tooBigTotal`, `badCount`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero persistence.
- **Device Compatibility:** 60 MP aggregate ceiling protects mobile RAM during multi-photo composition.

---

## 10. Instagram Grid Splitter (`MOD-010`)
> **Live:** [https://ahatools.app/en/tools/instagram-grid-splitter/](https://ahatools.app/en/tools/instagram-grid-splitter/) · **KR:** 인스타그램 격자 분할기

Slice a photo into `3×1`, `3×2`, or `3×3` square grid tiles (`tile-01` upward) bundled into one ZIP download.

- **Execution Engine / Web API:** HTML5 Canvas 2D + custom `STORE` ZIP writer (`lib/bin/zip`) + File / Blob API.
- **Standards & Processing Rules:** Displays the exact centered square-grid crop area before slicing; packs tiles deterministically with reflected CRC-32 and fixed `1980-01-01` DOS timestamps.
- **Input Caps & Refusal Policy:** Up to **40,000,000 pixels (40 MP)**. **4 named refusals** (`unreadable`, `tooBig`, `tooSmall`, `zipFail`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero persistence.
- **Device Compatibility:** Full support on desktop and mobile; WebView ZIP exports fall back safely cleanly within the 8 MB Data URI ladder.

---

## 11. Image to Base64 (`MOD-011`)
> **Live:** [https://ahatools.app/en/tools/image-to-base64/](https://ahatools.app/en/tools/image-to-base64/) · **KR:** 이미지 Base64 변환기

Encode images to `data:` URIs / CSS / HTML snippets cleanly at copy time, or decode pasted Base64 back into an image preview.

- **Execution Engine / Web API:** Pure `Uint8Array ↔ Base64` converter + HTML5 Canvas 2D / File / Clipboard APIs.
- **Standards & Processing Rules:** Wrappers (`url(...)`, `<img ...>`) are generated only on copy to avoid holding 20 MB strings three times in RAM; proves decoded image MIME from actual binary bytes.
- **Input Caps & Refusal Policy:** Max **20,000,000 bytes (20 MB)** raw input and **26,700,000 Base64 characters**. **9 named refusals** (`empty`, `overCap`, `unreadable`, `tooBig`, `badUri`, `badBase64`, `badPercent`, `notImage`, `preview`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero persistence.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 12. Favicon Generator (`MOD-012`)
> **Live:** [https://ahatools.app/en/tools/favicon-generator/](https://ahatools.app/en/tools/favicon-generator/) · **KR:** 파비콘 생성기

Generate 6 web icon sizes (`16` to `512 px`), a multi-resolution `favicon.ico`, and a ready `site.webmanifest` packed as one ZIP.

- **Execution Engine / Web API:** HTML5 Canvas 2D + custom binary `STORE` ZIP & ICO builder (`lib/bin/zip`) + File / Blob API.
- **Standards & Processing Rules:** Square-crops cleanly, scales each icon using deterministic integer canvas steps, and packages deterministic archive members.
- **Input Caps & Refusal Policy:** Source logos up to **40,000,000 pixels (40 MP)**. **3 named refusals** (`unreadable`, `tooBig`, `zipFail`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero persistence.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 13. SVG Optimizer & PNG Rasterizer (`MOD-013`)
> **Live:** [https://ahatools.app/en/tools/svg-optimizer/](https://ahatools.app/en/tools/svg-optimizer/) · **KR:** SVG 최적화기·PNG 래스터화기

Strip comments, `<metadata>`, editor namespaces (`inkscape`, `sodipodi`, `illustrator`), optional root defaults, and excess geometry decimals — plus rasterize high-DPI PNGs.

- **Execution Engine / Web API:** Browser native `DOMParser` validation + HTML5 Canvas 2D + Clipboard + File / Blob API.
- **Standards & Processing Rules:** Never uses risky path rewriting or exponent-corrupting regex; counts every stripped item explicitly, re-parses the optimized markup via browser `DOMParser` before output, and rasterizes PNGs at integer scale multipliers.
- **Input Caps & Refusal Policy:** SVG text up to **5,000,000 bytes (5 MB)**; PNG export capped at **16,384 px** per side and **40,000,000 pixels**. **6 named refusals** (`empty`, `notSvg`, `tooBig`, `noParse`, `clipboardFail`, `rasterFail`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero persistence.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 14. Image to ASCII Art (`MOD-014`)
> **Live:** [https://ahatools.app/en/tools/image-to-ascii/](https://ahatools.app/en/tools/image-to-ascii/) · **KR:** 이미지를 ASCII 아트로

Convert photos into monospace ASCII or Unicode block-character art with aspect-corrected cell height.

- **Execution Engine / Web API:** HTML5 Canvas 2D pixel sampling + Clipboard + File / Blob API.
- **Standards & Processing Rules:** Samples pixel luminance across configurable character ramps and corrects line-height geometry so characters keep true visual proportions.
- **Input Caps & Refusal Policy:** Source images up to **40,000,000 pixels**; ASCII text capped at **200 output rows** (shrinks column width proportionally instead of distorting aspect ratio). **3 named refusals** (`unreadable`, `zeroDim`, `tooBig`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero persistence.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 15. Meme Caption Maker (`MOD-120`)
> **Live:** [https://ahatools.app/en/tools/meme-caption-generator/](https://ahatools.app/en/tools/meme-caption-generator/) · **KR:** 밈 캡션 생성기

Add classic white-on-black-stroke top and bottom captions to any image inside the browser with deterministic wrapping, system fonts only, and clean watermark-free PNG export (`ahatools-meme-caption.png`).

- **Execution Engine / Web API:** HTML5 Canvas 2D + File / Blob / Clipboard APIs (system fonts only, zero external CDN fonts).
- **Standards & Processing Rules:** Applies deterministic line wrapping so identical text breaks consistently across devices; font size scales as a percentage of output canvas height (`4%–30%`) with rounded black stroke and proportional margins; announces downscaling whenever output hits the 2,000 px ceiling.
- **Input Caps & Refusal Policy:** Input up to **15,000,000 bytes (15 MB)** and **6,000 px** per side; output capped at **2,000 px**; captions up to **160 characters** and **4 lines**; font **4%–30%** of output height. **9 named refusals** (`empty`, `overBudget`, `badImage`, `imageTooLarge`, `tooLong`, `badFontSize`, `tooManyLines`, `blocksOverlap`, `decodeFailed`).
- **Storage & Privacy Boundary:** Ephemeral RAM only (`0` bytes persisted); zero uploads or watermarks.
- **Device Compatibility:** Full support across desktop and mobile browsers; revokes ObjectURLs cleanly after export.

---

## 16. Screenshot Mockup Generator (`MOD-117`)
> **Live:** [https://ahatools.app/en/tools/screenshot-mockup-generator/](https://ahatools.app/en/tools/screenshot-mockup-generator/) · **KR:** 스크린샷 목업 생성기

Composite any screenshot into a browser or phone device frame at exact `1×`, `2×`, or `3×` canvas pixels, with `contain` or `cover` fitting and PNG/WebP export inside the local browser tab.

- **Execution Engine / Web API:** HTML5 Canvas 2D + `createImageBitmap` + `toBlob` + `URL.createObjectURL` / `revokeObjectURL` + Clipboard API (`savePathFor` download ladder).
- **Standards & Processing Rules:** Renders four printed frames — browser (`1280 × 800`, 72 px chrome strip, 12 px corners), compact browser (`1024 × 640`), modern phone (`390 × 844`, 12 px bezel, 44 px corners), and classic phone (`375 × 667`) — multiplying frame dimensions by exact integer DPR (`1×`, `2×`, `3×`); decodes a bundled inline SVG sample (`1440 × 900`) on load with zero external template requests.
- **Input Caps & Refusal Policy:** Input images up to **15,000,000 bytes (15 MB)**, DPR `{1, 2, 3}`, formats `png` / `webp`, fit modes `contain` / `cover`. **8 named refusals** (`noFile`, `overFileCap`, `badImage`, `badFrame`, `badFit`, `badDpr`, `badFormat`, `decodeFailed`).
- **Storage & Privacy Boundary:** Ephemeral RAM only (`0` bytes persisted); zero uploads or external assets.
- **Device Compatibility:** Full support across desktop and mobile browsers; revokes ObjectURLs cleanly after export.

---

## 17. Code to Image Generator (`MOD-118`)
> **Live:** [https://ahatools.app/en/tools/code-to-image-generator/](https://ahatools.app/en/tools/code-to-image-generator/) · **KR:** 코드 이미지 생성기

Turn code snippets into clean `1,080 px`-wide shareable PNG cards rendered on HTML5 Canvas using an in-file tokenizer and system monospace fonts only.

- **Execution Engine / Web API:** Pure in-file tokenizer (`javascript`, `python`, `json`, `sql`) + HTML5 Canvas 2D (`toBlob`) + Clipboard / `savePathFor` download ladder.
- **Standards & Processing Rules:** Expands tabs deterministically to **2-column stops** before measurement, hard-wraps lines at **80 code points**, colors keywords/strings/comments/numbers/identifiers/punctuation in `midnight` or `paper` themes, and renders with the OS monospace stack (`ui-monospace, SFMono-Regular, Menlo, Consolas, 'Liberation Mono', monospace`) — zero external highlighter libraries or CDN fonts.
- **Input Caps & Refusal Policy:** Up to **65,536 bytes** of code, **40 chars** title, **80 columns**, **200 wrapped rows**, `1,080 px` output width (`48 px` padding, `64 px` header, `34 px` line height, `18 px` font). **9 named refusals** (`empty`, `tooLong`, `titleTooLong`, `tooManyLines`, `badLanguage`, `badTheme`, `badChar`, `unterminatedString`, `unterminatedComment`).
- **Storage & Privacy Boundary:** Ephemeral RAM only (`0` bytes persisted); zero uploads.
- **Device Compatibility:** Full support across desktop and mobile browsers; revokes ObjectURLs cleanly after PNG export.
