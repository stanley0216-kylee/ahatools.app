[← Back to README](../../README.md) · [Architecture: Determinism & Arithmetic](../architecture/determinism-arithmetic.md)

# Focus, Timers & Wellness Utilities (`focus` — 10 Tools)

All 10 focus, breathing, noise synthesis, flashcard, nutrition, and tally tools compute schedules cleanly from **wall-clock timestamps (`BigInt` / integer millisecond diffs)** or exact `BigInt` rationals — so backgrounded, sleeping, or reloaded browser tabs catch up accurately (bounded at `86,400,000 ms` / 24 h catchup). Background audio/timers continue running across tab switches on the multi-tab deck while storing **only settings/state keys (`at.*.v1`) locally**.

## Quick Index

| ID | Tool | Engine / APIs | Storage Key | Live Page |
| :--- | :--- | :--- | :--- | :--- |
| `MOD-067` | [Pomodoro Focus Timer](#1-pomodoro-focus-timer-mod-067) | Wall-clock deadline state machine, Web Audio | `at.pomo.v1` | [Open](https://ahatools.app/en/tools/pomodoro-timer/) |
| `MOD-068` | [Interval Timer](#2-interval-timer-mod-068) | Wall-clock phase sequencer, Web Audio oscillators | `at.int.v1` | [Open](https://ahatools.app/en/tools/interval-timer/) |
| `MOD-069` | [Fullscreen Clock & Lap Stopwatch](#3-fullscreen-clock--lap-stopwatch-mod-069) | System-clock delta + `Screen Wake Lock` API | `at.fcs.v1` | [Open](https://ahatools.app/en/tools/fullscreen-clock-stopwatch/) |
| `MOD-070` | [Breathing Timer](#4-breathing-timer-mod-070) | Half-second wall-clock pacer, SVG ring, Web Audio | `at.brt.v1` | [Open](https://ahatools.app/en/tools/breathing-timer/) |
| `MOD-071` | [White Noise Mixer](#5-white-noise-mixer-mod-071) | Pure Web Audio 3-channel noise synthesis | `at.nsm.v1` | [Open](https://ahatools.app/en/tools/white-noise-mixer/) |
| `MOD-072` | [Eye Rest Timer](#6-eye-rest-timer-mod-072) | 20-20-20 real-deadline tracker, Web Audio | `at.ert.v1` | [Open](https://ahatools.app/en/tools/eye-rest-timer/) |
| `MOD-073` | [Tally Counter](#7-tally-counter-mod-073) | Integer / `BigInt` multi-channel counter | `at.tally.v1` | [Open](https://ahatools.app/en/tools/tally-counter/) |
| `MOD-216` | [Countdown Timer](#8-countdown-timer-mod-216) | Target-timestamp clock math, Web Audio | `at.cdt.v1` | [Open](https://ahatools.app/en/tools/countdown-timer/) |
| `MOD-197` | [Flashcard Maker](#9-flashcard-maker-mod-197) | RFC 4180 CSV (`lib/text/csv`) + mulberry32 shuffle | *(none — RAM only)* | [Open](https://ahatools.app/en/tools/local-flashcard-maker/) |
| `MOD-221` | [Macro Split Calculator](#10-macro-split-calculator-mod-221) | `BigInt` exact rational (`lib/math/rational`) Atwater 4/4/9 | *(none — RAM only)* | [Open](https://ahatools.app/en/tools/macro-split-calculator/) |

---

## 1. Pomodoro Focus Timer (`MOD-067`)
> **Live:** [https://ahatools.app/en/tools/pomodoro-timer/](https://ahatools.app/en/tools/pomodoro-timer/) · **KR:** 포모도로 집중 타이머

Clock-anchored Pomodoro timer with work/short-break/long-break chains, local task deck, and live tab badge (`MM:SS`).

- **Execution Engine / Web API:** Wall-clock state machine + Web Audio API cues + Clipboard / File API.
- **Standards & Processing Rules:** Derives phase and cycle progress from real elapsed wall-clock milliseconds rather than `setInterval` ticks (capped at `1,000` catch-up steps).
- **Input Caps & Refusal Policy:** **1–180 whole minutes** per phase, **1–12 rounds** before long break, up to **30 tasks** (`<= 120` chars each), `40` chars max per numeric setting. **4 named refusals** (`tooLong`, `notNumeric`, `notInteger`, `outOfRange`).
- **Storage & Privacy Boundary:** Persists timer settings, cycle state, and user task list locally under **`at.pomo.v1`** — never leaves the device.
- **Device Compatibility:** Works reliably across desktop and mobile tabs even when browsers throttle background timers; Web Audio cues require initial user tap on mobile Safari/Chrome.

---

## 2. Interval Timer (`MOD-068`)
> **Live:** [https://ahatools.app/en/tools/interval-timer/](https://ahatools.app/en/tools/interval-timer/) · **KR:** 인터벌 타이머

HIIT / workout / study interval timer supporting prep, work, rest, and round cycles with synthesized Web Audio oscillator cues.

- **Execution Engine / Web API:** Wall-clock phase sequencer + Web Audio API synthesized cues + Clipboard / File API.
- **Standards & Processing Rules:** Derives active round/phase from wall-clock timestamps (`<= 1,000` catch-up steps, max `86,400,000 ms` catchup); `0` s prep or rest cleanly skips that phase.
- **Input Caps & Refusal Policy:** Prep **0–300 s**, work **1–600 s**, rest **0–600 s**, rounds **1–50**, `40` chars max per input. **4 named refusals** (`tooLong`, `notNumeric`, `notInteger`, `outOfRange`).
- **Storage & Privacy Boundary:** Stores workout configuration and active schedule locally under **`at.int.v1`**.
- **Device Compatibility:** Works across desktop and mobile; Web Audio cues synthesize cleanly offline without MP3 downloads.

---

## 3. Fullscreen Clock & Lap Stopwatch (`MOD-069`)
> **Live:** [https://ahatools.app/en/tools/fullscreen-clock-stopwatch/](https://ahatools.app/en/tools/fullscreen-clock-stopwatch/) · **KR:** 풀스크린 시계 & 랩 스톱워치

Fullscreen wall clock (with `Screen Wake Lock` support) paired with a 1/100-second lap stopwatch computing split and cumulative integer hundredths.

- **Execution Engine / Web API:** System-clock millisecond diff + Screen Wake Lock API + Clipboard / File API.
- **Standards & Processing Rules:** Computes exact integer centiseconds (`1/100 s`) from epoch timestamps (`MAX_ELAPSED_CS = 3,599,999,999`, i.e., `9999:59:59.99`, explicitly reporting when clamped); clock follows local device timezone & DST.
- **Input Caps & Refusal Policy:** Up to **500 laps** per run; plain-text lap log export.
- **Storage & Privacy Boundary:** Stores clock preferences, lap list, and stopwatch timestamps locally under **`at.fcs.v1`**.
- **Device Compatibility:** `Screen Wake Lock` keeps mobile/tablet displays awake on supporting browsers while gracefully degrading where unsupported.

---

## 4. Breathing Timer (`MOD-070`)
> **Live:** [https://ahatools.app/en/tools/breathing-timer/](https://ahatools.app/en/tools/breathing-timer/) · **KR:** 호흡 타이머

Guided visual/audio breathing pacer supporting `4-7-8`, box `4-4-4-4`, coherent `5.5/5.5`, or custom half-second patterns.

- **Execution Engine / Web API:** Wall-clock half-second phase engine + animated SVG ring + Web Audio API cues.
- **Standards & Processing Rules:** Enforces half-second step precision (`0.5 s` increments; `0 s` hold skips cleanly) and recovers exact breath phase after backgrounding (`86,400,000 ms` catch-up guard).
- **Input Caps & Refusal Policy:** Phase lengths **1–60 s** (`0.5 s` steps; holds allow `0`), cycles **0–200** (`0` = continuous), `40` chars max per field. **5 named refusals** (`tooLong`, `notNumeric`, `notHalfStep`, `notInteger`, `outOfRange`).
- **Storage & Privacy Boundary:** Saves pattern configuration locally under **`at.brt.v1`**.
- **Device Compatibility:** Full support on desktop and mobile devices.

---

## 5. White Noise Mixer (`MOD-071`)
> **Live:** [https://ahatools.app/en/tools/white-noise-mixer/](https://ahatools.app/en/tools/white-noise-mixer/) · **KR:** 화이트 노이즈 믹서

Real-time 3-channel noise synthesizer mixing white, pink, and brown noise through named 6-step brightness filters and a clock-driven sleep timer.

- **Execution Engine / Web API:** Pure Web Audio API (in-browser noise synthesis & Biquad filters — **zero audio files downloaded or looped**).
- **Standards & Processing Rules:** Generates continuous noise mathematically in the browser audio graph so seamless playback works 100% offline with zero loop seams.
- **Input Caps & Refusal Policy:** Channel/master levels **0–100%**, sleep timer **0–120 whole minutes**, `40` chars max per numeric field. **5 named refusals** (`tooLong`, `notNumeric`, `notInteger`, `outOfRange`, `badTone`).
- **Storage & Privacy Boundary:** Saves mixer sliders, brightness preset, and timer setting under **`at.nsm.v1`**.
- **Device Compatibility:** Full offline synthesis across desktop, Android, and iOS browsers once started by a user tap.

---

## 6. Eye Rest Timer (`MOD-072`)
> **Live:** [https://ahatools.app/en/tools/eye-rest-timer/](https://ahatools.app/en/tools/eye-rest-timer/) · **KR:** 아이 휴식 타이머

20-20-20 focus/break timer that tracks deadlines across tab switches and credits completed eye breaks only.

- **Execution Engine / Web API:** Wall-clock deadline tracker + Web Audio API break chime + Clipboard / File API.
- **Standards & Processing Rules:** Syncs up to `1,000` catch-up steps within `86,400,000 ms` against real clock timestamps.
- **Input Caps & Refusal Policy:** Focus stretch **1–180 whole minutes**, break **5–120 whole seconds**, `40` chars max per field. **4 named refusals** (`tooLong`, `notNumeric`, `notInteger`, `outOfRange`).
- **Storage & Privacy Boundary:** Persists timer intervals and completed-break state locally under **`at.ert.v1`**.
- **Device Compatibility:** Works reliably across desktop and mobile browsers.

---

## 7. Tally Counter (`MOD-073`)
> **Live:** [https://ahatools.app/en/tools/tally-counter/](https://ahatools.app/en/tools/tally-counter/) · **KR:** 탈리 카운터

Multi-channel mechanical tally board with up to 12 named channels, `+1 / -1 / Reset` controls, a since-midnight `TODAY` delta column, and plain-text export.

- **Execution Engine / Web API:** Pure `BigInt`-guarded integer counters + Clipboard / File API.
- **Standards & Processing Rules:** Enforces symmetric integer bounds (`-999,999` to `999,999`) per channel and prints clean plain-text tallies for copy/download.
- **Input Caps & Refusal Policy:** Up to **12 channels**, signed count range **`-999,999` to `999,999`**, `40` chars max per channel label. **4 named refusals** (`empty`, `tooLong`, `tooManyChannels`, `outOfRange`).
- **Storage & Privacy Boundary:** Saves user channel names and counts locally on-device under **`at.tally.v1`**.
- **Device Compatibility:** Full tactile tap support on mobile, tablet, and desktop.

---

## 8. Countdown Timer (`MOD-216`)
> **Live:** [https://ahatools.app/en/tools/countdown-timer/](https://ahatools.app/en/tools/countdown-timer/) · **KR:** 카운트다운 타이머

Drift-free countdown to any duration (up to `99:59:59`) or validated local deadline (`2000–2100`) driven by one stored target timestamp instead of throttled interval ticks.

- **Execution Engine / Web API:** Wall-clock target-timestamp engine + `AudioContext` visible-only local beep + File / Blob / Clipboard APIs.
- **Standards & Processing Rules:** Recomputes `target - now` every update so hidden-tab throttling never accumulates drift; displays whole-second ceiling (`999 ms` → `00:01`); clamps backward system-clock jumps to session length with explicit disclosure; skips beep while tab is hidden.
- **Input Caps & Refusal Policy:** Duration up to **`99:59:59`** (`359,999,000 ms`), deadlines **`2000-01-01` to `2100-12-31`** (leap-year validated) & strict 24-hour `HH:MM`, max **40 chars** per field. **8 named refusals** (`empty`, `tooLong`, `notNumeric`, `notInteger`, `outOfRange`, `zeroDuration`, `badDate`, `badTime`).
- **Storage & Privacy Boundary:** Persists mode, input numbers, and mute toggle only under **`at.cdt.v1`**; active running sessions never persist and clear on reload.
- **Device Compatibility:** Reliable across desktop and mobile tabs; exports summary as `ahatools-countdown-timer.txt`.

---

## 9. Flashcard Maker (`MOD-197`)
> **Live:** [https://ahatools.app/en/tools/local-flashcard-maker/](https://ahatools.app/en/tools/local-flashcard-maker/) · **KR:** 플래시카드 생성기

Build a study deck from pasted RFC 4180 CSV rows, flip and navigate cards cleanly, shuffle reproducibly with a visible integer seed, and export/re-import strict JSON decks entirely in RAM.

- **Execution Engine / Web API:** RFC 4180 CSV parser (`lib/text/csv`) + deterministic `mulberry32` Fisher-Yates shuffle + File / Blob / Clipboard APIs.
- **Standards & Processing Rules:** Reads front/back pairs across four delimiters with full quote escaping; shuffles cards deterministically from the visible seed (`0` to `4,294,967,295`, default `2026`); enforces strict JSON deck schema (`EXPORT_VERSION = 1`) on round-trip imports.
- **Input Caps & Refusal Policy:** Up to **500 cards**, **2,000 chars** per card side, **200,000 bytes** CSV text. **11 named refusals** (`empty`, `tooLarge`, `tooManyRows`, `unterminatedQuote`, `badQuote`, `badDelimiter`, `tooLong`, `missingBack`, `tooManyColumns`, `badSeed`, `badImport`).
- **Storage & Privacy Boundary:** Ephemeral RAM only — **zero `localStorage` / `sessionStorage`** writes; exports as `ahatools-flashcards.json`.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 10. Macro Split Calculator (`MOD-221`)
> **Live:** [https://ahatools.app/en/tools/macro-split-calculator/](https://ahatools.app/en/tools/macro-split-calculator/) · **KR:** 탄단지 비율 계산기

Split a daily calorie target into protein, carbohydrate, and fat grams using exact Atwater `4 / 4 / 9 kcal/g` fractions, with transparent ratio renormalization and per-meal splits (`1–8` meals).

- **Execution Engine / Web API:** `BigInt` exact rational arithmetic (`lib/math/rational`) + File / Blob / Clipboard APIs.
- **Standards & Processing Rules:** Keeps every macro share as an exact rational until final print (`4 kcal/g` protein, `4 kcal/g` carbs, `9 kcal/g` fat); explicitly discloses renormalized ratios whenever entered percentages do not sum to `100%`; formats grams (`1 dp`), percentages (`2 dp`), and kcal (`6 dp`).
- **Input Caps & Refusal Policy:** Calories **`1–20,000 kcal`**, shares **`0–100`** each (sum `> 0`), **`1–8` meals**, max **40 chars** per field (`15` int / `10` frac digits). **8 named refusals** (`empty`, `tooLong`, `notNumeric`, `tooPrecise`, `badCalories`, `badMeals`, `badRatio`, `zeroSum`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero uploads; exports as `ahatools-macro-split-calculator.txt`.
- **Device Compatibility:** Full support across desktop and mobile browsers.
