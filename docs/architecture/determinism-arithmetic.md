[← Back to README](../../README.md) · [한국어 README](../../README.ko.md)

# Determinism, Exact Arithmetic & Refusal Engineering

Browser JavaScript is notorious for two silent failure modes in everyday utilities: **IEEE 754 binary floating-point drift** (`0.1 + 0.2 !== 0.3`) and **silent input truncation** (quietly slicing or guessing malformed input). AhaTools eliminates both by treating every cartridge as a deterministic, paper-checkable pure function.

---

## 1. Pure Deterministic Execution Model

Every tool separates **pure domain logic** from **browser host side effects**:

```text
User Input (boxes / chips / files)
        │
        ▼  pure validation & named-refusal ladder
   refused? ──yes──▶ Stop immediately · name field, bound, line/col & 40-char echo
        │
        no
        ▼  exact arithmetic / standard parser (no hidden clock, no server)
  Result + Metrics + CSV/Text Export
```

- **Clock isolation:** Calculators and audit benches (`compound-interest-calculator`, `loan-calculator`, `seo-meta-generator`, `typing-speed-test`, `reaction-time-test`, `memory-pattern-test`, `morse-code-translator`, ZIP DOS timestamps defaulting to `1980-01-01`) never read `Date.now()` inside their math core. Time horizons, dates (`lastmod`), elapsed milliseconds, and random seeds are visible, editable fields — making every output **100% reproducible across browsers and machines**.
- **Sample-first transparency:** Each tool pre-loads a hand-verified sample fixture and displays worked reference plates alongside the rules ("The law of this bench") so users can check the engine's arithmetic on paper before entering real data.

---

## 2. Avoiding IEEE 754 Float Drift

Financial, timing, unit, and geometry tools avoid binary floats wherever precision matters:

| Strategy | Where Applied | Concrete Rule |
| :--- | :--- | :--- |
| **Integer-cent / rational exact arithmetic** | `compound-interest-calculator`, `loan-calculator`, `percentage-calculator`, `discount-calculator`, `split-bill-calculator`, `unit-price-calculator` | Values accrue as exact integer cents or rational fractions (e.g., monthly loan rate over denominator `120,000` with integer powers) and round **only once at print**. On loans, the closing row absorbs the rounding remainder so the final balance lands on exact `0.00`. |
| **`BigInt` exact conversions** | `number-base-converter`, `unix-timestamp-converter`, `data-storage-converter` | Arbitrary-precision base conversion (binary/octal/decimal/hex without `2^53` precision loss) and microsecond/millisecond/second epoch math. |
| **Explicit Half-Up rounding** | Financial schedules, `typing-speed-test` accuracy, `reaction-time-test` mean/median, `memory-pattern-test` accuracy, `lib/img/canvas` `scaledDims` | Consistently rounds `.5` upward (`floor((2 * num + den) / (2 * den))` or `floor(x + 0.5)`) rather than banker's half-even rounding — e.g., `157 / 160` prints `98.13%` (never `98.12%`), `0.03` at `50%` prints `0.05` (never `0.04`). |
| **Strict ASCII numeric grammar** | Financial & test benches (`compound-interest`, `loan`, `typing-speed`, `reaction-time`, `memory-pattern`, `spin-wheel`) | Accepts plain ASCII digits (plus optional `.` up to 2 decimals where specified) and refuses commas, `%`, signs, or fullwidth digits by name rather than silently guessing locale separators. |

---

## 3. Refuse, Never Truncate (Named Refusal Ladder)

Instead of slicing pasted text at an arbitrary cutoff or silently stripping unparseable characters, AhaTools tools enforce **strict input rails** and return **structured, named refusals** with both **cause** and **remediation action**:

1. **Byte / character ceiling check first:** Many text/dev benches enforce a shared `65,536 UTF-8 bytes` input cap (and specific line/row ceilings such as `200` rows in `seo-meta-generator`, `spin-wheel-randomizer`, `reaction-time-test`, `memory-pattern-test`). Over-cap inputs refuse completely so an unannounced truncation never produces a wrong result.
2. **Unicode & control character hygiene:** Detects and names **lone UTF-16 surrogates** and unexpected **invisible control characters** (`U+XXXX`, e.g., stray `U+000D` carriage return vs valid `LF`/`CRLF` structure).
3. **Strict standard compliance instead of auto-repair:**
   - `jwt-decoder` rejects Base64 padding (`=`) or `+`/`/` in `base64url` segments (RFC 7515), rejects non-zero pad bits (RFC 4648 §3.5), rejects deep JSON nesting bombs (`> 100` levels), and detects `alg: none` or unsupported RSA/ECDSA signatures explicitly.
   - `seo-meta-generator` checks `lastmod` `YYYY-MM-DD` against real calendar days including leap years, keeps unknown `robots.txt` keys and duplicate sitemap URLs instead of deleting them, and halts mid-render at `196,608` escaped output characters (`3x` input cap).
   - `morse-code-translator` validates all tokens against the 53-entry ITU-R M.1677-1 table before converting and names the exact `line` and `column` of the first invalid symbol (e.g., `!` is absent from the standard table and refused explicitly).
4. **40-code-point safe echoes:** Refusal messages quote the offending fragment clipped to `40` Unicode code points so users can spot the exact issue without freezing the UI.

---

## 4. Replayable Seeded Tools (Auditable Randomness)

Interactive benches that involve randomness expose their seed transparently:
- **`spin-wheel-randomizer`:** Draws a 32-bit integer seed (`0` to `4,294,967,295`) via browser `crypto.getRandomValues()` and prints it on every result row. Repeat mode selects `seed mod N`; No-repeat mode executes a seeded **Fisher-Yates** walk using a Lehmer sequence (`seed mod 2,147,483,646 + 1`, multiplier `16,807 mod 2,147,483,647`), explicitly documenting both the `seed 0 == seed 2,147,483,646` collision and the `< 1 in 2^32` modulo bias bound.
- **`memory-pattern-test`:** Draws one 32-bit seed per round via Web Crypto, logs `[grid, level, seed, matched]` as an editable text line, and rebuilds the exact grid pattern from those numbers anywhere.
- **`lorem-ipsum-generator`:** Uses a deterministic PRNG seed so identical seed + language + count yields byte-identical output.
