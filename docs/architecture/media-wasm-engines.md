[← Back to README](../../README.md) · [한국어 README](../../README.ko.md)

# Client-Side Media, PDF & Self-Hosted WASM Pipeline

Processing images, PDFs, barcodes, and audio completely inside a mobile or desktop browser requires strict memory discipline and self-contained decoders. AhaTools isolates all heavy engines per cartridge and enforces explicit cleanup guards.

---

## 1. Zero-CDN Self-Hosted Engine Stack

| Domain | Client-Side Engine / Library | Deployment Pattern |
| :--- | :--- | :--- |
| **Barcode / QR Decoding** (`qr-barcode-scanner`) | **Primary:** Native `BarcodeDetector` API · **Fallback:** self-hosted `zxing-wasm` (`3.1.9`, `/wasm/zxing_reader.wasm`) | Native probed first (zero WASM download on supported Chromium/Android). Browsers without `BarcodeDetector` (iOS Safari, Firefox) lazy-fetch the ~1 MB same-origin WASM binary once on demand — **never** from external CDNs. |
| **PDF Inspection & Rendering** (`split-pdf`, `organize-pdf`, `pdf-to-images`, `pdf-to-text`, `protect-pdf`) | `pdfjs-dist` (`6.5.438`) | Lazy-loaded dynamically (`ssr: false` cartridge mount only); pages rendered through bounded concurrency queues instead of unbounded parallel canvases. |
| **PDF Assembly, Editing & Encryption** (`merge-pdf`, `split-pdf`, `organize-pdf`, `images-to-pdf`, `pdf-watermark`, `pdf-metadata`, `printable-paper-generator`, `protect-pdf`) | `pdf-lib` (`1.17.1`) & `@cantoo/pdf-lib` (`2.11.1`) | Pure in-memory `Uint8Array` PDF manipulation including RC4/AES password protection (`protect-pdf`) and indirect `/Info` + XMP metadata rewriting (`pdf-metadata`). |
| **Lossless JPEG EXIF Scrubber** (`exif-remover`) | Custom zero-dependency `APP1/TIFF-IFD` parser (`lib/bin/exif.ts`) | Walks JPEG marker segments up to `SOS` (`0xFFDA`), parses PII tags (`GPS*`, `SerialNumber`, `OwnerName`, `CameraSerialNumber`, `MakerNote`, `XMP`, `COM`), and **copies compressed scan bytes byte-verbatim without re-encoding pixels**. |
| **Multi-File ZIP Export** (`image-*`, `instagram-grid-splitter`, `pdf-to-images`, `favicon-generator`) | Custom zero-dependency `STORE` ZIP + reflected `CRC-32` (`0xEDB88320`) writer (`lib/bin/zip.ts`) | Outputs deterministic ZIP archives without compression overhead (images are already compressed), rejects traversal (`..`, `/`, drive letters) and `> 65,535` files / `> 4 GiB`, and uses fixed DOS timestamp `1980-01-01` unless injected. |
| **Image Raster & Orientation Pipeline** | `createImageBitmap` + HTML5 Canvas 2D (`lib/img/canvas.ts`) | Applies exact integer `setTransform` matrices for all 8 EXIF orientations (`1..8`), half-up integer scaling (`exact`/`fit`/`fill`), and honest upscale flags. |

---

## 2. Memory & OOM Prevention Guards

Mobile browsers (especially iOS Safari and mid-range Android devices) terminate tabs aggressively when canvas allocations or parallel PDF renders spike RAM:

1. **50 MB Decimal Soft Cap (`Dropzone.tsx`):**
   - Files exceeding `50,000,000 bytes` (50 MB) are **not auto-processed**. They park in a `pending` confirmation gate showing `[Load anyway]` / `[Skip]`, preventing accidental tab freezes while still letting power users proceed knowingly.
2. **Bounded Concurrency Queue (`lib/pdf/queue.ts`):**
   - Multi-page PDF thumbnail generation (`organize-pdf`, `pdf-to-images`) uses `mapLimit` to bound concurrent page renders into fixed lanes, isolating per-page failures so one corrupted page reports an error in its own slot without losing adjacent pages.
3. **Explicit Teardown Lifecycle:**
   - Immediately after `toBlob` export or cartridge unmount: `URL.revokeObjectURL()` frees every created object URL, canvas `width`/`height` are zeroed, `ImageBitmap.close()` releases GPU textures, and active `AudioContext` nodes / camera `MediaStream` tracks / `rAF` timers are stopped.

---

## 3. Dual-Door Scanner & Hardware Diagnostics Architecture

- **QR & Barcode Scanner (`qr-barcode-scanner`):**
  - Resolves the engine *before* opening `getUserMedia` or decoding bitmaps. If WASM fails to load (e.g., blocked network/CSP), it fails sticky with `readerLoadFailed` without turning on the camera light or re-fetching repeatedly.
  - Both camera frames and uploaded images pass identical format normalization (`intersectFormats`) and explicitly disclose `UPC-A -> EAN-13` / `UPC-E` normalization behavior and mobile autofocus limitations (iOS WebViews/Safari do not expose manual AF controls to web JS).
- **Audio & Sensor Diagnostics (`speaker-water-eject`, `tone-generator`, `headphone-stereo-test`, `mic-decibel-meter`, `metronome-tuner`):**
  - Synthesize tones (`AudioContext` oscillators, stereo panning nodes, Web Audio precise clock scheduling) and analyze microphone RMS/FFT buffers strictly inside the local audio graph without recording or transmitting audio.
  - Browser permissions follow same-origin `Permissions-Policy: camera=(self), microphone=(self)`.

---

## 4. Device Compatibility Matrix (PC · Tablet · Mobile)

| Capability | Desktop (Chrome / Edge / Firefox / Safari) | Android Mobile / Tablet | iOS Safari / Mobile Browsers | In-App WebViews (Kakao / IG / WeChat) |
| :--- | :--- | :--- | :--- | :--- |
| **Pure JS / Math / Text / Dev Tools** | Full support | Full support | Full support | Full support |
| **Canvas Image & Lossless EXIF** | Full support | Full support (50 MB soft cap guard) | Full support (watch large canvas MP limits) | Full support + Data URI export <= 8 MB |
| **PDF Merge / Split / Render / Protect** | Full support | Full support via bounded queue | Full support via bounded queue | Save `> 8 MB` guides to system browser |
| **QR Camera Scan** | Native or bundled WASM | Native `BarcodeDetector` (fast) or WASM | Bundled `zxing-wasm` (no manual web AF API) | Requires camera permission in WebView |
| **Speech to Text / TTS** | Browser/OS dependent (`SpeechRecognition` mainly Chromium/Safari) | Full on Chrome Android | Partial (`SpeechRecognition` availability varies by iOS version) | Often blocked in embedded WebViews |
| **Mouse Polling / Keyboard / Touch** | Full (`PointerEvent` / `KeyboardEvent`) | Touch tester full; mouse polling requires external mouse | Touch tester full | Full inside viewport |
