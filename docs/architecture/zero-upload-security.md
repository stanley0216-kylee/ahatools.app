[← Back to README](../../README.md) · [한국어 README](../../README.ko.md)

# Zero-Upload Security & Browser Sandbox Architecture

AhaTools (`https://ahatools.app`) is engineered as a **static, 100% client-side execution deck**. Every file opened, every string pasted, every cryptographic key entered, and every audio/camera stream sampled stays strictly inside the visitor's own device (desktop, tablet, or mobile browser).

---

## 1. Execution & Network Boundary

```mermaid
flowchart LR
  subgraph Device["Visitor Device (PC · Tablet · Mobile)"]
    UI["Static App Shell (HTML/CSS/JS)"]
    RAM["Browser RAM\n(TypedArrays · Canvas · AudioNodes)"]
    WASM["Self-Hosted WASM\n(/wasm/zxing_reader.wasm, pdfjs worker)"]
    STORE["Bounded Settings Storage\n(at.tabs.v1 in sessionStorage\nat.*.v1 <= 128B in localStorage)"]
  end

  Origin["Static Edge Origin\n(Serves static assets only on page load)"]

  Origin -->|"GET static HTML / JS / CSS / WASM"| UI
  UI --> RAM
  RAM <--> WASM
  UI -.->|"Settings & tab list only\n(ZERO user files or text)"| STORE
```

### Hard Invariants Enforced Across All 137 Tools
- **Zero backend endpoints:** There is no API server receiving user files, typed text, or calculation payloads. `run()` functions are pure TypeScript computations executed locally inside the browser tab.
- **No third-party asset CDNs or external fonts:** Requests to Google Fonts, or third-party script CDNs are banned by policy. The UI renders exclusively with OS-native system sans/monospace font stacks and self-hosted SVG/PNG assets.
- **Self-hosted heavy decoders:** Tools requiring WebAssembly (`zxing-wasm` for QR/barcode decoding, `pdfjs-dist` for PDF page rendering) load binaries strictly from same-origin paths only when their specific cartridge mounts — never on the home screen and never from external jsDelivr/unpkg CDNs.
- **URL hygiene (no `?tabs=` crawl traps):** Active workspace tabs and calculator inputs never ride in URL query parameters or hash fragments, preventing accidental leakage into browser history, referer headers, or web logs.
- **Browser language auto-detect without GeoIP:** The root `/` chooser reads `navigator.languages` (plus an explicit `at.lang.v1` local preference if chosen) in client-side JS and never relies on IP/GeoIP headers.

---

## 2. Storage Inventory & Privacy Isolation

AhaTools separates **ephemeral working data** (kept strictly in browser memory) from **UI chrome preferences** (bounded in Web Storage):

| Storage Scope | Key | Max Size / Rule | Stored Content | User Data Stored? |
| :--- | :--- | :--- | :--- | :--- |
| **Browser RAM** | *(unpersisted)* | Ephemeral (freed on unmount/close) | Uploaded files, pasted text, canvas bitmaps, decoded tokens, CSV exports, results tables | Yes — RAM only, dies with tab |
| `sessionStorage` | `at.tabs.v1` | Tab session only | Open cartridge tab IDs, active tab pointer, live timer/telemetry metadata (max 8 concurrent tabs) | **No** (no file bytes or input text) |
| `localStorage` | `at.pins.v1` | Max 8 tool slugs | Pinned tool slugs on the tab strip | **No** |
| `localStorage` | `at.theme.v1` | `'light' \| 'dark'` | Explicit silver/graphite chassis theme override (absent follows OS `prefers-color-scheme`) | **No** |
| `localStorage` | `at.lang.v1` | Active locale code | Explicit language preference chosen in the header picker | **No** |
| `localStorage` | Tool chip keys (`at.<tool>.v1`) | Fixed JSON schema, `<= 128 bytes` | Single mode/chip toggles (e.g. `at.sm.v1`, `at.ci.v1`, `at.lc.v1`, `at.sw.v1`, `at.ts.v1`, `at.mp.v1`, `at.mc.v1`) | **No** (inputs, seeds, amounts, and text are never stored) |

> Tools with zero persistent preferences (such as `reaction-time-test`) write **nothing at all** to `localStorage` or `sessionStorage`. If browser storage is blocked (private/incognito modes or strict embedded browsers), every tool continues computing normally and notifies the user that chip preferences will reset on reload.

---

## 3. Cryptography, Randomness & Local Decoders

- **Web Crypto API only:** Encryption and hashing (`hash-aes-encryptor`), HMAC JWT signature checks (`jwt-decoder`), password entropy (`password-generator`), UUID generation (`uuid-generator`), and reproducible draw seeds (`spin-wheel-randomizer`, `memory-pattern-test`) use standard browser `crypto.subtle`, `crypto.getRandomValues()`, and `crypto.randomUUID()` — never custom hand-rolled crypto or `Math.random()` for security/draws.
- **Explicit legacy warnings:** Where legacy digests (`MD5`, `SHA-1`) are offered for checksum compatibility, they are explicitly labeled as legacy/non-cryptographic.
- **Local-only token & metadata inspection:** Tools such as `jwt-decoder`, `qr-barcode-scanner`, `exif-remover`, and `pdf-metadata` decode everything inside browser RAM and never reach out to external OAuth/JWKS/validation endpoints or fetch `og:image` preview URLs (`seo-meta-generator` renders an explicit wireframe card with no `<img>` request).

---

## 4. Defensive Download & Clipboard Fallbacks (Mobile & In-App WebViews)

Mobile in-app browsers (e.g., KakaoTalk, Instagram, WeChat) frequently block `blob:` URL downloads or restrict `navigator.clipboard`:

1. **Clipboard 3-tier ladder:** `navigator.clipboard.writeText()` -> hidden textarea `document.execCommand('copy')` -> select-and-instruct (`Ctrl+C`) fallback with explicit status notice.
2. **Download 3-rung WebView ladder:**
   - Standard browsers: `blob:` anchor download with immediate `URL.revokeObjectURL()` cleanup.
   - Blocked in-app WebView (`KAKAOTALK`, `Instagram`, `WeChat`, `MicroMessenger`) up to **8,000,000 bytes (8 MB)**: chunked **32 KiB** `data:<mime>;base64,...` URI export.
   - Over 8 MB inside a restricted WebView: explicit `"Open in system browser"` instruction instead of a silent broken button click.

---

## 5. How Anyone Can Independently Verify Zero-Upload

1. Open any tool at `https://ahatools.app/en/tools/<slug>/` (for example, [`jwt-decoder`](https://ahatools.app/en/tools/jwt-decoder/) or [`exif-remover`](https://ahatools.app/en/tools/exif-remover/)).
2. Open Browser DevTools (`F12`) -> **Network** tab -> enable **Preserve log** and clear existing entries.
3. Drop a large image/PDF, paste a JWT/secret, or run conversions — observe **0 outgoing network requests**.
4. Toggle **Offline** mode in DevTools (or turn on Airplane Mode on mobile after page load) and re-run calculations, text transforms, QR generation, or canvas image edits — results continue computing identically.
