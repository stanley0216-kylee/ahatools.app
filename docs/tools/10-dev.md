[← Back to README](../../README.md) · [Architecture: Zero-Upload Security](../architecture/zero-upload-security.md)

# QR, Security, Developer & Simulation Benches (`dev` — 24 Tools)

The 24 developer, encoding, crypto, formatting, SEO, finance, and human/timing benches enforce strict specification parsing, Web Crypto randomness, exact integer arithmetic, and bounded **`<= 128 B` – `2 KiB` settings-only storage keys** (never persisting payloads, secrets, URLs, or financial numbers).

## Quick Index

| ID | Tool | Engine / APIs | Storage Key | Live Page |
| :--- | :--- | :--- | :--- | :--- |
| `MOD-091` | [QR Code Generator](#1-qr-code-generator-mod-091) | Pure ISO 18004 encoder + Canvas PNG / SVG | `at.qrg.v1` | [Open](https://ahatools.app/en/tools/qr-code-generator/) |
| `MOD-092` | [QR & Barcode Scanner](#2-qr--barcode-scanner-mod-092) | `BarcodeDetector` + self-hosted `zxing-wasm` | `at.qbs.v1` | [Open](https://ahatools.app/en/tools/qr-barcode-scanner/) |
| `MOD-093` | [Barcode Generator](#3-barcode-generator-mod-093) | Pure EAN-13/8, UPC-A, Code 39/128 encoder + Canvas | `at.bcg.v1` | [Open](https://ahatools.app/en/tools/barcode-generator/) |
| `MOD-094` | [Password Generator](#4-password-generator-mod-094) | `crypto.getRandomValues` rejection sampling | `at.pwg.v1` | [Open](https://ahatools.app/en/tools/password-generator/) |
| `MOD-095` | [Hash & AES Encryptor](#5-hash--aes-encryptor-mod-095) | Web Crypto SHA-1/256/384/512 + PBKDF2 AES-256-GCM | `at.hae.v1` | [Open](https://ahatools.app/en/tools/hash-aes-encryptor/) |
| `MOD-096` | [UUID, ULID & API Token Generator](#6-uuid-ulid--api-token-generator-mod-096) | Web Crypto CSPRNG + monotonic Crockford Base32 | `at.uug.v1` | [Open](https://ahatools.app/en/tools/uuid-generator/) |
| `MOD-097` | [JSON Formatter & Tree Viewer](#7-json-formatter--tree-viewer-mod-097) | Strict parser, depth/precision guard | `at.jf.v1` | [Open](https://ahatools.app/en/tools/json-formatter/) |
| `MOD-098` | [Data Format Converter](#8-data-format-converter-mod-098) | JSON ↔ CSV ↔ XML ↔ YAML hand-written engines | `at.dfc.v1` | [Open](https://ahatools.app/en/tools/data-format-converter/) |
| `MOD-099` | [Base64, URL & HTML Encoder](#9-base64-url--html-encoder-mod-099) | RFC 4648 base64/url, percent-encoding, HTML entities | `at.b64.v1` | [Open](https://ahatools.app/en/tools/base64-url-encoder/) |
| `MOD-100` | [JWT Decoder](#10-jwt-decoder-mod-100) | RFC 7515/7519 decoder + Web Crypto HS256/384/512 | `at.jwt.v1` | [Open](https://ahatools.app/en/tools/jwt-decoder/) |
| `MOD-101` | [Regex Tester](#11-regex-tester-mod-101) | Native JS RegExp `indices` + zero-length guard | `at.rt.v1` | [Open](https://ahatools.app/en/tools/regex-tester/) |
| `MOD-102` | [Markdown Editor](#12-markdown-editor-mod-102) | AST parser, HTML escaper, `javascript:` scheme block | `at.md.v1` | [Open](https://ahatools.app/en/tools/markdown-editor/) |
| `MOD-103` | [Code Minifier](#13-code-minifier-mod-103) | Hand-written HTML/CSS/JS scanner | `at.cm.v1` | [Open](https://ahatools.app/en/tools/code-minifier/) |
| `MOD-104` | [UTM Builder](#14-utm-builder-mod-104) | RFC 3986 percent encoder & query inspector | `at.ut.v1` | [Open](https://ahatools.app/en/tools/utm-builder/) |
| `MOD-105` | [SEO Meta Generator](#15-seo-meta-generator-mod-105) | Head tags + `robots.txt` + `sitemap.xml` + wireframe | `at.sm.v1` | [Open](https://ahatools.app/en/tools/seo-meta-generator/) |
| `MOD-106` | [Dividend & Compound Interest Simulator](#16-dividend--compound-interest-simulator-mod-106) | Integer-cent `P(1+r/n)^(nt)` + SVG chart + CSV | `at.ci.v1` | [Open](https://ahatools.app/en/tools/compound-interest-calculator/) |
| `MOD-107` | [Loan Calculator](#17-loan-calculator-mod-107) | Exact integer amortization + SVG + CSV | `at.lc.v1` | [Open](https://ahatools.app/en/tools/loan-calculator/) |
| `MOD-108` | [Spin Wheel Randomizer](#18-spin-wheel-randomizer-mod-108) | Seeded `seed mod N` & Fisher-Yates Lehmer walk | `at.sw.v1` | [Open](https://ahatools.app/en/tools/spin-wheel-randomizer/) |
| `MOD-109` | [Typing Speed Test](#19-typing-speed-test-mod-109) | Clock-free integer CPM/WPM & Half-up accuracy | `at.ts.v1` | [Open](https://ahatools.app/en/tools/typing-speed-test/) |
| `MOD-110` | [Reaction Time Test](#20-reaction-time-test-mod-110) | Whole-ms trials, Half-up stats, 9 fixed buckets | *(none)* | [Open](https://ahatools.app/en/tools/reaction-time-test/) |
| `MOD-111` | [Memory Pattern Test](#21-memory-pattern-test-mod-111) | Crypto seed → deterministic grid walk & Half-up stats | `at.mp.v1` | [Open](https://ahatools.app/en/tools/memory-pattern-test/) |
| `MOD-112` | [Morse Code Translator](#22-morse-code-translator-mod-112) | ITU-R M.1677-1 + PARIS ms ledger + 600 Hz Web Audio | `at.mc.v1` | [Open](https://ahatools.app/en/tools/morse-code-translator/) |
| `MOD-146` | [Cron Expression Parser](#23-cron-expression-parser-mod-146) | Pure 5/6-field Vixie-cron scanner (UTC & KST) | *(none)* | [Open](https://ahatools.app/en/tools/cron-expression-parser/) |
| `MOD-150` | [SQL Formatter](#24-sql-formatter-mod-150) | Pure tokenizer (MySQL/Postgres/SQLite), format & minify | *(none)* | [Open](https://ahatools.app/en/tools/sql-formatter/) |

---

## 1. QR Code Generator (`MOD-091`)
> **Live:** [https://ahatools.app/en/tools/qr-code-generator/](https://ahatools.app/en/tools/qr-code-generator/) · **KR:** QR 코드 만들기

Generate scannable QR codes (URL, Wi-Fi, vCard, SMS, Email, Geo) displaying exact ISO version, mask pattern, and byte capacity.

- **Execution Engine / Web API:** Pure JS QR encoder + HTML5 Canvas 2D / SVG + `lib/color/parse` + `lib/pdf/save`.
- **Standards & Processing Rules:** Supports payloads up to Version 40-L (**2,953 bytes** / 7,089 numeric digits); validates colors (`alphaNotAllowed`, `identicalColors`) and canvas size before allocation.
- **Input Caps & Refusal Policy:** URL `<= 2,953` chars, Wi-Fi SSID `<= 128`, password `<= 256`, module `2–32 px`, quiet zone `0–16`, PNG max `4,096×4,096` / `8,192 px` edge / `16,777,216 px`, SVG `< 1 MiB` (`1,048,576` bytes). **29 named refusals**.
- **Storage & Privacy Boundary:** Persists UI options only under **`at.qrg.v1`** (`<= 2,048` bytes).
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 2. QR & Barcode Scanner (`MOD-092`)
> **Live:** [https://ahatools.app/en/tools/qr-barcode-scanner/](https://ahatools.app/en/tools/qr-barcode-scanner/) · **KR:** QR·바코드 스캐너

Decode QR, Data Matrix, PDF417, Aztec, EAN-13/8, UPC-A/E, Code 128, Code 39, ITF, and Codabar via live camera or image upload inside the tab.

- **Execution Engine / Web API:** **Primary:** Native `BarcodeDetector` API · **Fallback:** Self-hosted `zxing-wasm` (~1 MB same-origin `/wasm/zxing_reader.wasm`, loaded once on demand) + `MediaDevices.getUserMedia` + Web Audio beep + Canvas 2D.
- **Standards & Processing Rules:** Resolves reader before requesting camera access (`readerLoadFailed` fails sticky without turning on camera LED if WASM fails). Pictures decode in at most `2` passes (`1,280 px` first pass, up to `8,388,608 px` fallback pass). Discloses `UPC-A -> EAN-13` / `UPC-E` normalization transparently.
- **Input Caps & Refusal Policy:** Max source **16,777,216 px** / **8,192 px** edge (50 MB Dropzone soft cap), camera limit **240 frames** (~60 s), memory list **20 results** (`8,192` chars max/result). **10 named refusals**.
- **Storage & Privacy Boundary:** Settings only under **`at.qbs.v1`** (`<= 256` bytes); scan history stays solely in RAM.
- **Device Compatibility:** Works across Android Chrome/Edge (native fast path) and iOS Safari / Desktop Firefox / Windows & Linux Chrome (bundled self-hosted WASM path; note iOS web omits manual autofocus controls).

---

## 3. Barcode Generator (`MOD-093`)
> **Live:** [https://ahatools.app/en/tools/barcode-generator/](https://ahatools.app/en/tools/barcode-generator/) · **KR:** 바코드 생성기

Generate EAN-13, EAN-8, UPC-A, Code 39, and Code 128 barcodes with check-digit computation/verification and module metrics.

- **Execution Engine / Web API:** Pure JS barcode renderer + HTML5 Canvas 2D (`lib/img/canvas`) + `lib/pdf/save`.
- **Standards & Processing Rules:** Enforces symbology-specific quiet zones (`11/7`, `7/7`, `9/9`, `10/10` modules) and prints physical dimensions assuming 300 DPI.
- **Input Caps & Refusal Policy:** EAN-13 (`12/13` digits), EAN-8 (`7/8`), UPC-A (`11/12`), Code 39 `<= 48` chars, Code 128 `<= 64` printable ASCII, `2–48 px/module`, max `8,192 px` edge / `16,777,216 px` total. **10 named refusals**.
- **Storage & Privacy Boundary:** Settings only under **`at.bcg.v1`** (`<= 256` bytes).
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 4. Password Generator (`MOD-094`)
> **Live:** [https://ahatools.app/en/tools/password-generator/](https://ahatools.app/en/tools/password-generator/) · **KR:** 비밀번호 생성기

Generate high-entropy passwords using unbiased `crypto.getRandomValues()` rejection sampling and print exact Shannon entropy bits.

- **Execution Engine / Web API:** Browser `crypto.getRandomValues()` (Web Crypto API) + Clipboard / File API.
- **Standards & Processing Rules:** Rejects modulo bias cleanly via rejection sampling across 94 printable ASCII chars (`88` excluding 6 look-alikes); refuses cleanly if CSPRNG is absent (`rngUnavailable`) rather than falling back to `Math.random()`.
- **Input Caps & Refusal Policy:** Length **8–128 characters**, batch **1–20 passwords**. **5 named refusals** (`badLength`, `badBatch`, `badToggle`, `emptyClasses`, `rngUnavailable`).
- **Storage & Privacy Boundary:** Character-pool chips only under **`at.pwg.v1`** (`<= 256` bytes); generated passwords never enter storage.
- **Device Compatibility:** Full support across desktop and mobile browsers with Web Crypto.

---

## 5. Hash & AES Encryptor (`MOD-095`)
> **Live:** [https://ahatools.app/en/tools/hash-aes-encryptor/](https://ahatools.app/en/tools/hash-aes-encryptor/) · **KR:** 해시 & AES 암호화

Compute SHA-1/256/384/512 digests and encrypt/decrypt text locally with **AES-256-GCM** using a **PBKDF2**-derived key.

- **Execution Engine / Web API:** Browser `crypto.subtle` + `crypto.getRandomValues()` (Web Crypto API) + Clipboard / File API.
- **Standards & Processing Rules:** Draws a fresh **16-byte salt** and **12-byte IV** per encryption with a **16-byte GCM authentication tag**; explicitly labels SHA-1 as legacy-only.
- **Input Caps & Refusal Policy:** Text **65,536 UTF-8 bytes (64 KiB)**, passphrase **1,024 UTF-8 bytes**, ciphertext blob **87,451 chars**. **7 named refusals**.
- **Storage & Privacy Boundary:** Mode/algorithm chip only under **`at.hae.v1`** (`<= 128` bytes); keys, passphrases, and plaintext never persist.
- **Device Compatibility:** Requires HTTPS/localhost Web Crypto secure context (`cryptoUnavailable` refusal otherwise).

---

## 6. UUID, ULID & API Token Generator (`MOD-096`)
> **Live:** [https://ahatools.app/en/tools/uuid-generator/](https://ahatools.app/en/tools/uuid-generator/) · **KR:** UUID, ULID & API 토큰 생성기

Generate batches of UUID v4 (RFC 4122), monotonic Crockford Base32 ULIDs, or random tokens strictly from browser CSPRNG.

- **Execution Engine / Web API:** Browser Web Crypto CSPRNG + `BigInt` monotonic timestamp counter + Clipboard / File API.
- **Standards & Processing Rules:** Enforces monotonic ULID ordering within the same millisecond (`ulidOverflow` guard) and refuses if CSPRNG is missing.
- **Input Caps & Refusal Policy:** **1–1,000 IDs** per batch; custom tokens **8–256 chars**. **9 named refusals**.
- **Storage & Privacy Boundary:** Settings chip only under **`at.uug.v1`** (`<= 256` bytes).
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 7. JSON Formatter & Tree Viewer (`MOD-097`)
> **Live:** [https://ahatools.app/en/tools/json-formatter/](https://ahatools.app/en/tools/json-formatter/) · **KR:** JSON 포매터, 검증기 & 트리 뷰어

Validate JSON with line/column diagnostics, format/minify/sort keys, and inspect collapsible trees locally.

- **Execution Engine / Web API:** Pure JS recursive/depth-checked JSON scanner + Clipboard / File API.
- **Standards & Processing Rules:** Flags integers exceeding IEEE 754 safe integer `9,007,199,254,740,991` (`Number.MAX_SAFE_INTEGER`) and refuses non-finite overflows (`Infinity`).
- **Input Caps & Refusal Policy:** Input **4,194,304 UTF-8 bytes (4 MiB)**, max nesting **100 levels**, tree view **50,000 nodes**, output **16,000,000 chars**. **10 named refusals**.
- **Storage & Privacy Boundary:** Formatting chip only under **`at.jf.v1`** (`<= 128` bytes).
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 8. Data Format Converter (`MOD-098`)
> **Live:** [https://ahatools.app/en/tools/data-format-converter/](https://ahatools.app/en/tools/data-format-converter/) · **KR:** 데이터 포맷 변환기

Convert strictly between **JSON**, **CSV**, **XML**, and **YAML** using hand-written parsers/emitters with zero silent guesswork.

- **Execution Engine / Web API:** Zero-dependency hand-rolled JSON / CSV / XML / YAML parsers & serializers.
- **Standards & Processing Rules:** Detects ragged CSV rows, nested values incompatible with flat tables, XML mismatch/entities/control chars, YAML multi-docs/duplicate keys, and lone surrogates across **41 named refusals**.
- **Input Caps & Refusal Policy:** **4 MiB** (`4,194,304` bytes) input, **16,000,000** output chars, **100** nesting depth, **50,000** CSV rows, **1,000** CSV columns.
- **Storage & Privacy Boundary:** Options only under **`at.dfc.v1`** (`<= 128` bytes).
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 9. Base64, URL & HTML Encoder (`MOD-099`)
> **Live:** [https://ahatools.app/en/tools/base64-url-encoder/](https://ahatools.app/en/tools/base64-url-encoder/) · **KR:** Base64, URL & HTML 인코더

Encode and decode Base64 (standard & `base64url`), percent-encoding, and HTML entities with strict RFC 4648 compliance.

- **Execution Engine / Web API:** Pure TypeScript codecs (UTF-8 strict validation, RFC 4648 §3.5 canonical pad-bit checks) + Clipboard / File API.
- **Standards & Processing Rules:** Refuses non-canonical pad bits, invalid UTF-8 sequences, unknown HTML entities, and lone surrogate halves rather than substituting replacement characters.
- **Input Caps & Refusal Policy:** **4 MiB** (`4,194,304` bytes) input (`3,145,728`-byte Base64 decode wall), **16,000,000** output chars. **19 named refusals**.
- **Storage & Privacy Boundary:** Format chip only under **`at.b64.v1`** (`<= 128` bytes).
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 10. JWT Decoder (`MOD-100`)
> **Live:** [https://ahatools.app/en/tools/jwt-decoder/](https://ahatools.app/en/tools/jwt-decoder/) · **KR:** JWT 디코더

Decode JSON Web Tokens under strict RFC 7515/7519 validation, inspect `exp`/`nbf`/`iat` UTC countdowns, and verify `HS256`/`HS384`/`HS512` signatures locally.

- **Execution Engine / Web API:** Strict hand-written `base64url` + JSON validator + Web Crypto `HMAC` verification.
- **Standards & Processing Rules:** Rejects `+`/`/` or `=` padding in JWT segments, refuses encrypted 5-segment JWE tokens (`jweRefused`), validates `NumericDate < 253,402,300,800` (year 10000), labels `alg: none` explicitly as `UNSIGNED`, and discloses unsupported RSA/ECDSA verification scope honestly.
- **Input Caps & Refusal Policy:** Token **65,536 UTF-8 bytes**, HMAC secret **4,096 bytes**, output **1,000,000 chars**, nesting **100 levels**. **26 named refusals**.
- **Storage & Privacy Boundary:** Mode chip only under **`at.jwt.v1`** (`<= 128` bytes); tokens and HMAC secrets never touch storage or network.
- **Device Compatibility:** Verification uses Web Crypto (`https`/localhost); decoding runs in every browser.

---

## 11. Regex Tester (`MOD-101`)
> **Live:** [https://ahatools.app/en/tools/regex-tester/](https://ahatools.app/en/tools/regex-tester/) · **KR:** 정규식 테스터

Run JavaScript regular expressions locally with exact match/group index spans (`indices` flag `d`) and zero-length match advance guards.

- **Execution Engine / Web API:** Browser ECMAScript `RegExp` engine + Clipboard / File API.
- **Standards & Processing Rules:** Guards against catastrophic zero-length loops (`zeroLengthGuard`) and stops cleanly past match ceilings (`tooManyMatches`).
- **Input Caps & Refusal Policy:** Pattern **1,024 UTF-8 bytes**, subject **16,384 UTF-8 bytes**, max **1,000 matches**, **20 numbered groups**, report **1,000,000 chars** (visual fold at `100,000` chars). **22 named refusals**.
- **Storage & Privacy Boundary:** Flag settings only under **`at.rt.v1`** (`<= 128` bytes).
- **Device Compatibility:** Full support across modern desktop and mobile browsers supporting `RegExp` `d` indices.

---

## 12. Markdown Editor (`MOD-102`)
> **Live:** [https://ahatools.app/en/tools/markdown-editor/](https://ahatools.app/en/tools/markdown-editor/) · **KR:** 마크다운 편집기

Parse a deterministic Markdown subset into both live preview and standalone `.html` from one parse tree while escaping raw HTML and blocking unsafe URL schemes.

- **Execution Engine / Web API:** Hand-written Markdown AST parser & HTML emitter + Clipboard / File API.
- **Standards & Processing Rules:** Escapes raw HTML tags as plain text and blocks `javascript:` link schemes (`badLinkScheme`).
- **Input Caps & Refusal Policy:** Input **65,536 UTF-8 bytes**, **2,000 lines**, **4,000 blocks**, **20,000 inline nodes**, **100 nesting levels**, HTML output **500,000 chars**. **14 named refusals**.
- **Storage & Privacy Boundary:** Chip only under **`at.md.v1`** (`<= 128` bytes).
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 13. Code Minifier (`MOD-103`)
> **Live:** [https://ahatools.app/en/tools/code-minifier/](https://ahatools.app/en/tools/code-minifier/) · **KR:** 코드 미니파이어

Minify or beautify explicit HTML, CSS, or JavaScript with a hand-written scanner that reports exact unterminated strings, comments, or ambiguous regex slashes.

- **Execution Engine / Web API:** Zero-dependency hand-written HTML/CSS/JS lexer + Clipboard / File API.
- **Standards & Processing Rules:** Requires explicit language chip selection (never auto-guesses); flags risky template expressions (`templateExpression`) or ambiguous `/` tokens (`unsafeSlash`) by line number.
- **Input Caps & Refusal Policy:** **65,536 UTF-8 bytes**, **2,000 lines**, beautify depth **100**, output **500,000 chars**. **20 named refusals**.
- **Storage & Privacy Boundary:** Mode/language chip only under **`at.cm.v1`** (`<= 128` bytes).
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 14. UTM Builder (`MOD-104`)
> **Live:** [https://ahatools.app/en/tools/utm-builder/](https://ahatools.app/en/tools/utm-builder/) · **KR:** UTM 빌더

Build campaign URLs cleanly or inspect existing URLs to detect look-alike parameter keys, `+` space handling, and duplicate keys without silent resolution.

- **Execution Engine / Web API:** Hand-written RFC 3986 percent codec & URL parser + Clipboard / File API.
- **Standards & Processing Rules:** Keeps duplicate query parameters visible and flagged rather than silently picking first/last winner.
- **Input Caps & Refusal Policy:** **65,536 UTF-8 bytes**, max **200 query parameters**, output **196,608 chars**. **18 named refusals**.
- **Storage & Privacy Boundary:** Mode chip only under **`at.ut.v1`** (`<= 128` bytes); no campaign URL ever saved.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 15. SEO Meta Generator (`MOD-105`)
> **Live:** [https://ahatools.app/en/tools/seo-meta-generator/](https://ahatools.app/en/tools/seo-meta-generator/) · **KR:** SEO 메타 생성기

Assemble `<head>` meta/OG/Twitter tags, normalize `robots.txt` drafts into fixed blocks, and emit `sitemap.xml` documents locally with a pure wireframe card preview.

- **Execution Engine / Web API:** Hand-written 5-entity XML/HTML escaper (`& < > " '`), `robots.txt` & `urlset` builders.
- **Standards & Processing Rules:** Wireframe social card **never requests `og:image` URLs over the network**; validates `lastmod` (`YYYY-MM-DD`) calendar/leap rules manually without reading a clock; preserves unknown `robots.txt` directives and duplicate sitemap rows with line-numbered warnings.
- **Input Caps & Refusal Policy:** **65,536 UTF-8 bytes**, **200 lines** (`robots`), **200 URL rows** (`sitemap`), **196,608 output chars**. **20 named refusals**.
- **Storage & Privacy Boundary:** Mode chip only under **`at.sm.v1`** (`<= 128` bytes).
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 16. Dividend & Compound Interest Simulator (`MOD-106`)
> **Live:** [https://ahatools.app/en/tools/compound-interest-calculator/](https://ahatools.app/en/tools/compound-interest-calculator/) · **KR:** 배당·복리 시뮬레이터

Simulate `P(1 + r/n)^(nt)` growth in **exact integer cents** across Reinvest (DRIP) and Pay-out modes with an SVG chart and CSV export.

- **Execution Engine / Web API:** `BigInt` exact rational arithmetic + Inline SVG chart + CSV export.
- **Standards & Processing Rules:** Evaluates exact integer fractions across up to `1,200` monthly periods, rounding **once at print (Half-up)** (`0.03` at `50%` = `0.05`, never `0.04`).
- **Input Caps & Refusal Policy:** **65,536 UTF-8 bytes**, principal `<= 1,000,000,000.00`, monthly contribution `<= 100,000,000.00`, rate `<= 100.00%`, horizon **1–100 years**. **10 named refusals**.
- **Storage & Privacy Boundary:** Mode chip only under **`at.ci.v1`** (`<= 128` bytes).
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 17. Loan Calculator (`MOD-107`)
> **Live:** [https://ahatools.app/en/tools/loan-calculator/](https://ahatools.app/en/tools/loan-calculator/) · **KR:** 대출 계산기

Compute fixed-rate monthly payments (`P·i / (1 - (1+i)^-N)`) and monthly/yearly amortization schedules in exact integer cents.

- **Execution Engine / Web API:** `BigInt` exact rational powers over denominator `120,000` + Inline SVG balance chart + CSV export.
- **Standards & Processing Rules:** Half-up rounding per printed payment/interest row, with the closing row absorbing remaining cents so the ending balance hits exact `0.00`.
- **Input Caps & Refusal Policy:** **65,536 UTF-8 bytes**, loan amount `<= 1,000,000,000.00`, rate `<= 100.00%`, term **1–600 months**. **9 named refusals**.
- **Storage & Privacy Boundary:** View chip only under **`at.lc.v1`** (`<= 128` bytes).
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 18. Spin Wheel Randomizer (`MOD-108`)
> **Live:** [https://ahatools.app/en/tools/spin-wheel-randomizer/](https://ahatools.app/en/tools/spin-wheel-randomizer/) · **KR:** 룰렛 뽑기

Deterministic list wheel powered by browser CSPRNG seeds (`seed mod N` repeat mode or seeded Fisher-Yates no-repeat rounds) so any draw replays identically.

- **Execution Engine / Web API:** Web Crypto `crypto.getRandomValues()` + Lehmer seeded Fisher-Yates + Inline SVG wheel + CSV exports.
- **Standards & Processing Rules:** Prints every 32-bit draw seed alongside results; discloses `seed 0 == seed 2,147,483,646` Lehmer walk collision and `< 1 in 2^32` modulo bias bound openly.
- **Input Caps & Refusal Policy:** **2–200 entries**, `<= 60` chars/entry, **65,536 UTF-8 bytes**, seed `0..4,294,967,295`, **200** logged results. **12 named refusals**.
- **Storage & Privacy Boundary:** Chip state only under **`at.sw.v1`** (`<= 128` bytes); entry lists die with the tab.
- **Device Compatibility:** Full support across desktop and mobile; graceful manual seed fallback if Web Crypto is unavailable.

---

## 19. Typing Speed Test (`MOD-109`)
> **Live:** [https://ahatools.app/en/tools/typing-speed-test/](https://ahatools.app/en/tools/typing-speed-test/) · **KR:** 타이핑 속도 테스트

Replayable typing bench scoring Raw CPM, Raw/Adjusted WPM (5-char word rule), and Half-up accuracy purely from 3 visible editable fields (`passage`, `typed`, `elapsedMs`).

- **Execution Engine / Web API:** Integer arithmetic (`BigInt`-safe) + IME-composition-safe page timer + CSV export.
- **Standards & Processing Rules:** Supports CJK/Hangul IME composition cleanly before finalizing; optionally folds ASCII `A–Z` only (`chip_case`); rounds accuracy Half-up (`157/160` -> `98.13%`).
- **Input Caps & Refusal Policy:** Passage **20–2,000 chars**, typed `<= 2,000 chars`, **65,536 UTF-8 bytes**, elapsed **1–86,400,000 ms**, board **200 sessions**. **12 named refusals**.
- **Storage & Privacy Boundary:** Case chip only under **`at.ts.v1`** (`<= 128` bytes); keystrokes never persist.
- **Device Compatibility:** Works with desktop keyboards and mobile/IME keyboards.

---

## 20. Reaction Time Test (`MOD-110`)
> **Live:** [https://ahatools.app/en/tools/reaction-time-test/](https://ahatools.app/en/tools/reaction-time-test/) · **KR:** 반응 속도 테스트

Audit-friendly reaction test storing each trial as an editable whole-millisecond line and computing Half-up mean, median, spread, and 9 fixed latency buckets.

- **Execution Engine / Web API:** Page event-loop timer (4 fixed deterministic waits: `1,400 / 2,200 / 1,700 / 2,500 ms`) + integer math + CSV export.
- **Standards & Processing Rules:** Counts false starts separately without polluting trials; discloses browser event-loop/display-refresh latency and sub-80 ms flags openly without inventing unverified human norms.
- **Input Caps & Refusal Policy:** **1–200 trials**, `1–86,400,000 ms` (`<= 8` digits/line), **65,536 UTF-8 bytes**, **200 sessions**. **10 named refusals**.
- **Storage & Privacy Boundary:** **Zero persistence** (`0` bytes in `localStorage` or `sessionStorage`).
- **Device Compatibility:** Full click/spacebar/tap support on desktop and mobile.

---

## 21. Memory Pattern Test (`MOD-111`)
> **Live:** [https://ahatools.app/en/tools/memory-pattern-test/](https://ahatools.app/en/tools/memory-pattern-test/) · **KR:** 기억 패턴 테스트

Grid sequence recall bench (`3×3`, `4×4`, `5×5`) where every round exports as editable `size,level,seed,matched` lines for deterministic replay.

- **Execution Engine / Web API:** Browser `crypto.getRandomValues()` + Lehmer grid walk + Half-up accuracy + CSV export.
- **Standards & Processing Rules:** Displays numbered cells (`600 ms + 300 ms/cell`) while timing never enters the score; discloses `seed 0 == seed 2,147,483,646` walk equivalence.
- **Input Caps & Refusal Policy:** **1–200 rounds**, grids **3/4/5**, levels **1–23**, seed `0..4,294,967,295`, `10`-digit column limit, **65,536 UTF-8 bytes**, **200 sessions**. **13 named refusals**.
- **Storage & Privacy Boundary:** Grid size chip only under **`at.mp.v1`**.
- **Device Compatibility:** Full click and touch support across desktop, tablet, and mobile.

---

## 22. Morse Code Translator (`MOD-112`)
> **Live:** [https://ahatools.app/en/tools/morse-code-translator/](https://ahatools.app/en/tools/morse-code-translator/) · **KR:** 모스 부호 변환기

Bidirectional ITU-R M.1677-1 International Morse converter (53 entries) with PARIS integer millisecond ledgers (`5–60 WPM`), 600 Hz Web Audio playback, and symbol CSV export.

- **Execution Engine / Web API:** Pure 53-entry ITU-R M.1677-1 codec + `AudioContext` `600 Hz` oscillator scheduler + CSV export.
- **Standards & Processing Rules:** Unit duration equals exact `floor(1200 / WPM) ms` (`PARIS` = 50 units with word space, `43` alone); audits entire input before converting and names exact line/column on unknown chars (such as `!`, absent from ITU-R M.1677-1).
- **Input Caps & Refusal Policy:** Max **2,000 code points**, **65,536 UTF-8 bytes**, **5–60 WPM**, code tokens `<= 7` marks. **11 named refusals**.
- **Storage & Privacy Boundary:** Direction/speed chip only under **`at.mc.v1`**.
- **Device Compatibility:** Works across all browsers; gracefully disables only audio playback if Web Audio is unavailable.

---

## 23. Cron Expression Parser (`MOD-146`)
> **Live:** [https://ahatools.app/en/tools/cron-expression-parser/](https://ahatools.app/en/tools/cron-expression-parser/) · **KR:** 크론 표현식 파서

Parse any 5- or 6-field cron expression and compute the next ten run times simultaneously in UTC and KST using classic Vixie-cron rules.

- **Execution Engine / Web API:** Pure deterministic cron tokenizer/scanner + File / Blob / Clipboard APIs.
- **Standards & Processing Rules:** Implements classic Vixie-cron **DOM OR DOW** semantics when both fields are restricted; supports steps, ranges, comma lists, `7` as Sunday, named months (`JAN–DEC`), named weekdays (`SUN–SAT`), and exclusive start moment (explicit one-click `Use current time` avoids silent clock dependency).
- **Input Caps & Refusal Policy:** Expressions up to **96 characters**, start moment (`YYYY-MM-DD HH:MM`) up to **32 characters**, scans up to **12 years ahead** for 10 upcoming runs (minute precision in 5-field, second precision in 6-field). **8 named refusals** (`tooLong`, `badFieldCount`, `badToken`, `outOfRange`, `badRange`, `stepZero`, `never`, `badFrom`).
- **Storage & Privacy Boundary:** Ephemeral RAM only (`0` bytes persisted); zero uploads; exports as `ahatools-cron-expression-parser.txt`.
- **Device Compatibility:** Full support across desktop and mobile browsers, offline after load.

---

## 24. SQL Formatter (`MOD-150`)
> **Live:** [https://ahatools.app/en/tools/sql-formatter/](https://ahatools.app/en/tools/sql-formatter/) · **KR:** SQL 포맷터

Format messy SQL statements into readable clause-per-line queries or minify to one line using a hand-written zero-dependency tokenizer that preserves literals, quoted identifiers, and comments byte-for-byte.

- **Execution Engine / Web API:** Pure hand-written SQL tokenizer/formatter (`mysql`, `postgres`, `sqlite`) + File / Blob / Clipboard APIs.
- **Standards & Processing Rules:** Merges multi-word SQL clause phrases longest-match first (e.g. `GROUP BY`, `LEFT OUTER JOIN`, `INSERT INTO`); guarantees byte-verbatim preservation of string literals, quoted identifiers, and SQL comments; explicitly states token-stream formatting (no full AST dialect guarantee).
- **Input Caps & Refusal Policy:** Up to **65,536 bytes** of input, **20,000 merged tokens**, 3 dialects (`mysql`, `postgres`, `sqlite`), 2 modes (`format`, `minify`). **10 named refusals** (`empty`, `tooLong`, `badDialect`, `badMode`, `tooManyTokens`, `unterminatedString`, `unterminatedIdent`, `unterminatedComment`, `badChar`, `unbalancedParens`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero uploads; exports as `ahatools-sql-formatter.sql`.
- **Device Compatibility:** Full support across desktop and mobile browsers, offline after load.
