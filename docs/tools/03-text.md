[← Back to README](../../README.md) · [Architecture: Zero-Upload Security](../architecture/zero-upload-security.md)

# Text & Writing Tools (`text` — 17 Tools)

All 17 text, encoding, diff, formatting, and speech utilities operate strictly inside browser RAM — **zero text payloads transmitted, zero telemetry, zero persisted documents**. Voice features (`text-to-speech`, `speech-to-text`) use OS/browser-native Web Speech engines with explicit error classification and strict character caps.

## Quick Index

| ID | Tool | Engine / APIs | Primary Limit | Live Page |
| :--- | :--- | :--- | :--- | :--- |
| `MOD-025` | [Character Counter](#1-character-counter-mod-025) | `lib/text/count` (Unicode + UTF-8), Clipboard | `200,000` chars | [Open](https://ahatools.app/en/tools/character-counter/) |
| `MOD-026` | [Word Frequency Counter](#2-word-frequency-counter-mod-026) | Pure tokenizer & counter, Clipboard | `200,000` chars (top `20` table rows) | [Open](https://ahatools.app/en/tools/word-frequency-counter/) |
| `MOD-027` | [Text Diff Checker](#3-text-diff-checker-mod-027) | Pure line/word LCS diff, Clipboard | `50,000` chars & `1,200` lines per side | [Open](https://ahatools.app/en/tools/text-diff-checker/) |
| `MOD-028` | [Remove Duplicate Lines](#4-remove-duplicate-lines-mod-028) | Pure line deduplicator, Clipboard | `200,000` chars / `20,000` lines | [Open](https://ahatools.app/en/tools/remove-duplicate-lines/) |
| `MOD-029` | [Sort Text Lines](#5-sort-text-lines-mod-029) | Pure sorter & deterministic shuffle, Clipboard | `200,000` chars / `20,000` lines | [Open](https://ahatools.app/en/tools/sort-text-lines/) |
| `MOD-030` | [Case Converter](#6-case-converter-mod-030) | Pure 9-case word parser, Clipboard | `200,000` chars / `20,000` lines | [Open](https://ahatools.app/en/tools/case-converter/) |
| `MOD-031` | [Find & Replace](#7-find--replace-mod-031) | Literal & RegExp engine (`$1` captures), Clipboard | `200,000` chars / `20,000` lines | [Open](https://ahatools.app/en/tools/find-and-replace/) |
| `MOD-032` | [Symbol & Emoji Picker](#8-symbol--emoji-picker-mod-032) | Curated 300+ Unicode table, Clipboard | `200`-char search filter | [Open](https://ahatools.app/en/tools/symbol-emoji-picker/) |
| `MOD-033` | [Unicode Text Styler](#9-unicode-text-styler-mod-033) | 13 Unicode Mathematical Alphanumeric maps, Clipboard | `3,000` chars | [Open](https://ahatools.app/en/tools/unicode-text-styler/) |
| `MOD-034` | [Lorem Ipsum Generator](#10-lorem-ipsum-generator-mod-034) | Seeded PRNG generator (4 languages), Clipboard | `1–20` paragraphs | [Open](https://ahatools.app/en/tools/lorem-ipsum-generator/) |
| `MOD-035` | [Text to Speech Reader](#11-text-to-speech-reader-mod-035) | `window.speechSynthesis`, Clipboard | `1,000` chars per reading | [Open](https://ahatools.app/en/tools/text-to-speech/) |
| `MOD-036` | [Speech to Text Dictation](#12-speech-to-text-dictation-mod-036) | `SpeechRecognition` / `webkitSpeechRecognition`, Clipboard | `50,000` transcript chars | [Open](https://ahatools.app/en/tools/speech-to-text/) |
| `MOD-037` | [Add Line Numbers & Affixes](#13-add-line-numbers--affixes-mod-037) | Pure formatter (`1.`, `a)`, `I)`, `001`), Clipboard | `200,000` chars / `20,000` lines / Roman `<= 3,999` | [Open](https://ahatools.app/en/tools/add-line-numbers/) |
| `MOD-038` | [Fullwidth ↔ Halfwidth Converter](#14-fullwidth--halfwidth-converter-mod-038) | Exact 95-pair ASCII/CJK table, Clipboard | `200,000` Unicode code points | [Open](https://ahatools.app/en/tools/fullwidth-halfwidth-converter/) |
| `MOD-176` | [Korean Romanizer](#15-korean-romanizer-mod-176) | Official 2000 Ch. 2 spelling tables, Clipboard | `400` Unicode code points | [Open](https://ahatools.app/en/tools/korean-romanizer/) |
| `MOD-177` | [Korean English Typo Converter](#16-korean-english-typo-converter-mod-177) | Two-beolsik IME automaton, Clipboard | `2,000` characters | [Open](https://ahatools.app/en/tools/ko-en-typo-converter/) |
| `MOD-182` | [Number to Words & Check Amount](#17-number-to-words--check-amount-mod-182) | Single `BigInt` 3-script formatter, Clipboard | `40` chars / `20` integer digits | [Open](https://ahatools.app/en/tools/number-to-words-currency/) |

---

## 1. Character Counter (`MOD-025`)
> **Live:** [https://ahatools.app/en/tools/character-counter/](https://ahatools.app/en/tools/character-counter/) · **KR:** 글자 수 세기

Live count of Unicode code points, characters with/without spaces, words, lines, paragraphs, and exact UTF-8 byte lengths (RFC 3629).

- **Execution Engine / Web API:** Pure TypeScript (`lib/text/count` + `TextEncoder`) + File / Clipboard APIs.
- **Standards & Processing Rules:** Iterates Unicode code points cleanly so astral emojis and multi-byte Hangul/CJK characters count accurately instead of splitting UTF-16 surrogate pairs.
- **Input Caps & Refusal Policy:** Up to **200,000 characters** in browser RAM (`0` silent truncation).
- **Storage & Privacy Boundary:** RAM-only; typed or pasted text never touches storage or network.
- **Device Compatibility:** Full support on all desktop, tablet, and mobile browsers.

---

## 2. Word Frequency Counter (`MOD-026`)
> **Live:** [https://ahatools.app/en/tools/word-frequency-counter/](https://ahatools.app/en/tools/word-frequency-counter/) · **KR:** 글자 빈도 분석

Rank words by occurrence count and exact percentage share live in the browser.

- **Execution Engine / Web API:** Pure TypeScript frequency mapper + File / Clipboard APIs.
- **Standards & Processing Rules:** Ranks tokens deterministically with top **20** rows highlighted alongside full counts and share percentages.
- **Input Caps & Refusal Policy:** Up to **200,000 characters**.
- **Storage & Privacy Boundary:** RAM-only; zero persistence.
- **Device Compatibility:** Full support across desktop and mobile devices.

---

## 3. Text Diff Checker (`MOD-027`)
> **Live:** [https://ahatools.app/en/tools/text-diff-checker/](https://ahatools.app/en/tools/text-diff-checker/) · **KR:** 텍스트 비교

Compare two text blocks side-by-side with line additions, deletions, modifications, and inline word-level change highlights.

- **Execution Engine / Web API:** Pure TypeScript diff engine + File / Clipboard APIs.
- **Standards & Processing Rules:** Computes line diffs and runs inline word highlighting when lines stay under inline comparison budgets (`2,000 chars`), bounding DOM output rows cleanly (`800` painted rows max) to keep scrolling responsive.
- **Input Caps & Refusal Policy:** Max **50,000 characters** and **1,200 lines** per side.
- **Storage & Privacy Boundary:** RAM-only; compared drafts never persist or leave the tab.
- **Device Compatibility:** Full support across desktop and mobile viewports.

---

## 4. Remove Duplicate Lines (`MOD-028`)
> **Live:** [https://ahatools.app/en/tools/remove-duplicate-lines/](https://ahatools.app/en/tools/remove-duplicate-lines/) · **KR:** 중복 줄 삭제

Deduplicate lines while preserving first-occurrence ordering, with optional blank-line removal and edge trimming.

- **Execution Engine / Web API:** Pure deterministic `Set` pass + File / Clipboard APIs.
- **Standards & Processing Rules:** Preserves order deterministically without hidden case folding unless requested.
- **Input Caps & Refusal Policy:** Up to **200,000 characters** and **20,000 lines**.
- **Storage & Privacy Boundary:** RAM-only; zero persistence.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 5. Sort Text Lines (`MOD-029`)
> **Live:** [https://ahatools.app/en/tools/sort-text-lines/](https://ahatools.app/en/tools/sort-text-lines/) · **KR:** 줄 정렬

Sort lines ascending/descending, numerically, by length, or deterministically shuffled inside one tab.

- **Execution Engine / Web API:** Pure TypeScript comparator + File / Clipboard APIs.
- **Standards & Processing Rules:** Deterministic ordering per selected rule without external dependencies.
- **Input Caps & Refusal Policy:** Up to **200,000 characters** and **20,000 lines**.
- **Storage & Privacy Boundary:** RAM-only; zero persistence.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 6. Case Converter (`MOD-030`)
> **Live:** [https://ahatools.app/en/tools/case-converter/](https://ahatools.app/en/tools/case-converter/) · **KR:** 대소문자 변환

Transform identifiers and prose across 9 naming conventions (`UPPER`, `lower`, `Title`, `Sentence`, `camelCase`, `PascalCase`, `snake_case`, `kebab-case`, `CONSTANT_CASE`).

- **Execution Engine / Web API:** Pure TypeScript word-boundary parser + File / Clipboard APIs.
- **Standards & Processing Rules:** Splits compound identifiers cleanly across spaces, underscores, hyphens, and camelCase transitions.
- **Input Caps & Refusal Policy:** Up to **200,000 characters** and **20,000 lines**.
- **Storage & Privacy Boundary:** RAM-only; zero persistence.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 7. Find & Replace (`MOD-031`)
> **Live:** [https://ahatools.app/en/tools/find-and-replace/](https://ahatools.app/en/tools/find-and-replace/) · **KR:** 찾기 및 바꾸기

Bulk find-and-replace supporting plain text or ECMAScript regular expressions with `$1` capture-group substitution.

- **Execution Engine / Web API:** Pure browser `RegExp` / string engine + File / Clipboard APIs.
- **Standards & Processing Rules:** Handles invalid regex patterns explicitly without crashing; never transmits patterns or input data.
- **Input Caps & Refusal Policy:** Up to **200,000 characters** and **20,000 lines**.
- **Storage & Privacy Boundary:** RAM-only; zero persistence.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 8. Symbol & Emoji Picker (`MOD-032`)
> **Live:** [https://ahatools.app/en/tools/symbol-emoji-picker/](https://ahatools.app/en/tools/symbol-emoji-picker/) · **KR:** 기호·이모지 픽커

Browse and search 300+ curated Unicode symbols and emojis across 13 categories with exact `U+XXXX` codepoint labels.

- **Execution Engine / Web API:** Static Unicode catalog + Clipboard API (with `execCommand`/select fallback).
- **Standards & Processing Rules:** Instant client-side search across symbol names and categories with click-to-copy feedback.
- **Input Caps & Refusal Policy:** Search box capped at **200 characters**.
- **Storage & Privacy Boundary:** RAM-only; zero persistence.
- **Device Compatibility:** Full support across desktop and mobile; renders using OS system emoji fonts (no external CDN icon packs).

---

## 9. Unicode Text Styler (`MOD-033`)
> **Live:** [https://ahatools.app/en/tools/unicode-text-styler/](https://ahatools.app/en/tools/unicode-text-styler/) · **KR:** 유니코드 텍스트 스타일러

Map ASCII text into 13 Unicode Mathematical Alphanumeric / stylized sets (`bold`, `italic`, `script`, `fraktur`, monospace, etc.) while preserving line breaks cleanly for social posts.

- **Execution Engine / Web API:** Pure code-point table mapper + File / Clipboard APIs.
- **Standards & Processing Rules:** Preserves non-ASCII scripts (e.g., Korean, Japanese, punctuation) untouched while converting supported Latin/digit code points.
- **Input Caps & Refusal Policy:** Up to **3,000 characters**.
- **Storage & Privacy Boundary:** RAM-only; zero persistence.
- **Device Compatibility:** Full support across desktop and mobile (OS glyph availability determines visual rendering of mathematical plane symbols).

---

## 10. Lorem Ipsum Generator (`MOD-034`)
> **Live:** [https://ahatools.app/en/tools/lorem-ipsum-generator/](https://ahatools.app/en/tools/lorem-ipsum-generator/) · **KR:** 라임 입숨 생성기

Generate reproducible placeholder paragraphs in 4 languages from an explicit deterministic seed.

- **Execution Engine / Web API:** Pure seeded PRNG text generator + File / Clipboard APIs.
- **Standards & Processing Rules:** Identical seed + language + paragraph count produces identical output across any browser session.
- **Input Caps & Refusal Policy:** **1 to 20 paragraphs** per generation.
- **Storage & Privacy Boundary:** RAM-only; zero persistence.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 11. Text to Speech Reader (`MOD-035`)
> **Live:** [https://ahatools.app/en/tools/text-to-speech/](https://ahatools.app/en/tools/text-to-speech/) · **KR:** 텍스트 음성 변환 리더

Read text aloud locally using device-installed OS/browser voices with rate, pitch, and volume controls.

- **Execution Engine / Web API:** Browser `window.speechSynthesis` (Web Speech Synthesis API) + Clipboard API.
- **Standards & Processing Rules:** Lists only voices exposed locally by the user's device; estimates duration deterministically (`350 chars/min` baseline scaled by rate).
- **Input Caps & Refusal Policy:** Up to **1,000 characters** per reading.
- **Storage & Privacy Boundary:** RAM-only; spoken text stays inside the device speech engine.
- **Device Compatibility:** Supported across desktop Chrome/Edge/Safari/Firefox and iOS/Android browsers; available offline voices depend on OS voice packs installed.

---

## 12. Speech to Text Dictation (`MOD-036`)
> **Live:** [https://ahatools.app/en/tools/speech-to-text/](https://ahatools.app/en/tools/speech-to-text/) · **KR:** 음성 인식 받아쓰기 (STT)

Real-time microphone dictation directly into an editable transcript box with `.txt` export and locale selection (`en-US`, `ko-KR`, `ja-JP`, `zh-CN`, `zh-TW`, `de-DE`, `es-ES`, `fr-FR`, `pt-BR`, `it-IT`).

- **Execution Engine / Web API:** Browser `SpeechRecognition` / `webkitSpeechRecognition` + Clipboard / File APIs.
- **Standards & Processing Rules:** Delegates capture to the browser's own speech engine and refuses chunks that would cross the transcript ceiling instead of silently discarding text; same-origin `Permissions-Policy: microphone=(self)` permits mic access.
- **Input Caps & Refusal Policy:** Max **50,000 characters** in transcript box (`maxAlternatives=1`). **9 named refusals** (`unsupported`, `notAllowed`, `noAudio`, `noSpeech`, `network`, `aborted`, `langUnsupported`, `engineError`, `overCap`).
- **Storage & Privacy Boundary:** Transcript never saved to `localStorage`/`sessionStorage`; note that browser-native `SpeechRecognition` engines in some browsers (e.g., Chrome) may use the browser vendor's speech backend.
- **Device Compatibility:** Requires a browser exposing `SpeechRecognition`/`webkitSpeechRecognition` (desktop Chrome/Edge/Safari, Android Chrome; often unsupported in Firefox or embedded in-app WebViews).

---

## 13. Add Line Numbers & Affixes (`MOD-037`)
> **Live:** [https://ahatools.app/en/tools/add-line-numbers/](https://ahatools.app/en/tools/add-line-numbers/) · **KR:** 줄 번호 및 접두사·접미사 추가

Number lines (`1.`, `a)`, `I)`, `001`) and wrap lines in quotes, HTML tags, or custom prefixes/suffixes, optionally skipping blank lines without breaking count continuity.

- **Execution Engine / Web API:** Pure TypeScript formatter + File / Clipboard APIs.
- **Standards & Processing Rules:** Enforces strict bounds on Roman numeral indices (`1–3,999`) and starting numbers (`<= 1,000,000`).
- **Input Caps & Refusal Policy:** Max **200,000 characters**, **20,000 lines**, and **200 characters** per prefix/suffix; Roman mode capped at **3,999**. **5 named refusals** (`overChars`, `overLines`, `affixTooLong`, `badStart`, `romanRange`).
- **Storage & Privacy Boundary:** RAM-only; zero persistence.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 14. Fullwidth ↔ Halfwidth Converter (`MOD-038`)
> **Live:** [https://ahatools.app/en/tools/fullwidth-halfwidth-converter/](https://ahatools.app/en/tools/fullwidth-halfwidth-converter/) · **KR:** 전각 ↔ 반각 변환기

Convert CJK fullwidth ASCII/punctuation (`U+FF01..U+FF5E`) and ideographic space (`U+3000`) to/from plain halfwidth ASCII (`U+0021..U+007E`, `U+0020`).

- **Execution Engine / Web API:** Exact 95-pair Unicode code-point mapper + File / Clipboard APIs.
- **Standards & Processing Rules:** Strictly scoped to the 95 reversible ASCII ↔ Fullwidth pairs so compatibility ligatures/symbols (`①`, `ﬁ`, `㎡`) are never corrupted.
- **Input Caps & Refusal Policy:** Up to **200,000 Unicode code points**. **1 named refusal** (`overChars`).
- **Storage & Privacy Boundary:** RAM-only; zero persistence.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 15. Korean Romanizer (`MOD-176`)
> **Live:** [https://ahatools.app/en/tools/korean-romanizer/](https://ahatools.app/en/tools/korean-romanizer/) · **KR:** 한글 로마자 변환기

Convert Hangul syllable by syllable into the official Revised Romanization of Korean (Notification No. 2000-8, amended 2014) spelling tables, with per-syllable initials and surname convention notes.

- **Execution Engine / Web API:** Pure Unicode Hangul decomposition + Chapter 2 spelling tables + File / Blob / Clipboard APIs.
- **Standards & Processing Rules:** Applies before-vowel consonant movement (`gapsi`, `ilgeo`, `hangugeo`) and intra-word double-`l` (`ulleung`, `mulli`); explicitly discloses that Chapter 3 dictionary-dependent pronunciation respelling is excluded (`sinra`, `jongro`); prints `Gim/Kim`, `I/Lee`, `Bak/Park` notes without altering output; passes Latin, digits, punctuation, and Hanja through untouched.
- **Input Caps & Refusal Policy:** Up to **400 Unicode code points** per run (`0` silent truncation). **1 named refusal** (`tooLong`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero uploads or history; exports as `ahatools-korean-romanizer.txt`.
- **Device Compatibility:** Full support across desktop and mobile browsers, offline after load.

---

## 16. Korean English Typo Converter (`MOD-177`)
> **Live:** [https://ahatools.app/en/tools/ko-en-typo-converter/](https://ahatools.app/en/tools/ko-en-typo-converter/) · **KR:** 한영 오타 변환기

Restore Hangul typed on an English keyboard (e.g., `gkrry` → `학교`) or convert Hangul back into exact Latin keystrokes using a deterministic two-beolsik IME automaton.

- **Execution Engine / Web API:** Pure two-beolsik IME state machine + File / Blob / Clipboard APIs.
- **Standards & Processing Rules:** Handles compound jamo, delayed final consonants, and silent `ㅇ` with no dictionary guessing; supports Auto, forced Latin-to-Hangul, and forced Hangul-to-Latin modes while leaving digits, spaces, and punctuation intact; includes a 26-key reference table.
- **Input Caps & Refusal Policy:** Up to **2,000 characters** per conversion. **1 named refusal** (`tooLong`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero uploads; exports as `ahatools-ko-en-typo-converter.txt`.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 17. Number to Words & Check Amount (`MOD-182`)
> **Live:** [https://ahatools.app/en/tools/number-to-words-currency/](https://ahatools.app/en/tools/number-to-words-currency/) · **KR:** 금액 한글·한자·영문 변환기

Generate all three contract/cheque amount readings from one exact `BigInt`: Korean words (`일금 ... 원 정`), formal anti-fraud or plain Hanja (`金 ... 圓 整`), and uppercase English short-scale cheque wording (`DOLLAR`/`DOLLARS` + `ONLY`).

- **Execution Engine / Web API:** Single `BigInt` integer parser + three deterministic word walkers + File / Blob / Clipboard APIs.
- **Standards & Processing Rules:** Avoids IEEE 754 `2^53` precision loss; preserves spoken `일` prefix before `십`/`백`/`천` in Korean; switches formal `갖은자` (`壹, 貳, 參`) vs plain (`一, 二, 三`) Hanja over identical grouping; omits `AND` in English cheque wording to deter alterations.
- **Input Caps & Refusal Policy:** Up to **40 characters** typed and **20 integer digits** (up through Korean `경` / ninety-nine quintillion); whole won only (all-zero tails like `12.00` accepted; nonzero fractions and negatives declined without rounding). **6 named refusals** (`empty`, `tooLong`, `badFormat`, `negativeAmount`, `fractionalWon`, `outOfRange`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero uploads; exports as `ahatools-number-to-words-currency.txt`.
- **Device Compatibility:** Full support across desktop and mobile browsers, offline after load.
