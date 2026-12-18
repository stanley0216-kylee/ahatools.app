[← Back to README](../../README.md) · [Architecture: Media & WASM](../architecture/media-wasm-engines.md)

# Hardware, Audio & Input Diagnostics (`diagnostics` — 9 Tools)

All 9 audio, microphone, display, keyboard, mouse, and touchscreen test benches synthesize signals and measure input events **strictly inside the local browser session** — **zero microphone audio recorded or sent remotely, zero keystrokes logged, zero external assets**. Every sound generator enforces an **80% / 85% hardware output ceiling** (`0.8` gain limiter) to protect ears and speakers.

## Quick Index

| ID | Tool | Engine / APIs | Storage Key | Live Page |
| :--- | :--- | :--- | :--- | :--- |
| `MOD-074` | [Speaker Water Eject](#1-speaker-water-eject-mod-074) | Web Audio sine/dust sweep + live Canvas scope | `at.swe.v1` | [Open](https://ahatools.app/en/tools/speaker-water-eject/) |
| `MOD-075` | [Tone Generator](#2-tone-generator-mod-075) | Web Audio log slider (`20–20k Hz`, 4 waves) + scope | `at.tg.v1` | [Open](https://ahatools.app/en/tools/tone-generator/) |
| `MOD-076` | [Headphone Stereo Test](#3-headphone-stereo-test-mod-076) | Web Audio L/C/R, polarity cancellation, sub-bass sweep | `at.hst.v1` | [Open](https://ahatools.app/en/tools/headphone-stereo-test/) |
| `MOD-077` | [Microphone Decibel Meter](#4-microphone-decibel-meter-mod-077) | `getUserMedia` + Web Audio dBFS + RAM playback buffer | `at.mdm.v1` | [Open](https://ahatools.app/en/tools/mic-decibel-meter/) |
| `MOD-078` | [Keyboard Tester](#5-keyboard-tester-mod-078) | `KeyboardEvent` ANSI matrix + N-key rollover + chatter detector | `at.kbt.v1` | [Open](https://ahatools.app/en/tools/keyboard-tester/) |
| `MOD-079` | [Mouse Polling Rate Tester](#6-mouse-polling-rate-tester-mod-079) | Coalesced `PointerEvent` delta telemetry + 50 ms bounce check | `at.mpt.v1` | [Open](https://ahatools.app/en/tools/mouse-polling-tester/) |
| `MOD-080` | [Dead Pixel Test](#7-dead-pixel-test-mod-080) | Full-screen 8-color Canvas/viewport fields + fault marks | `at.dpt.v1` | [Open](https://ahatools.app/en/tools/dead-pixel-test/) |
| `MOD-081` | [Metronome & 440 Hz Tuner](#8-metronome--440-hz-tuner-mod-081) | Web Audio clock lookahead + `getUserMedia` YIN pitch detector | `at.mt.v1` | [Open](https://ahatools.app/en/tools/metronome-tuner/) |
| `MOD-082` | [Touchscreen Dead-Zone Test](#9-touchscreen-dead-zone-test-mod-082) | Multi-touch `PointerEvent` grid + stroke trail tracker | `at.tst.v1` | [Open](https://ahatools.app/en/tools/touchscreen-tester/) |

---

## 1. Speaker Water Eject (`MOD-074`)
> **Live:** [https://ahatools.app/en/tools/speaker-water-eject/](https://ahatools.app/en/tools/speaker-water-eject/) · **KR:** 스피커 물기 제거

Play a calibrated low-frequency sine wave (`165 Hz` default) or alternating `165 / 250 Hz` (`2 s` step) tone with a live oscilloscope.

- **Execution Engine / Web API:** Web Audio API + HTML5 Canvas 2D scope (`86,400,000 ms` clock catchup guard).
- **Standards & Processing Rules:** Synthesizes tones mathematically with a declared **85%** maximum volume level (`MAX_VOL_PCT = 85`).
- **Input Caps & Refusal Policy:** Frequency **80–500 Hz**, duration **5–180 s**, level **1–85%**, `40` chars max per field. **6 named refusals** (`empty`, `tooLong`, `notNumeric`, `notInteger`, `outOfRange`, `badMode`).
- **Storage & Privacy Boundary:** Saves settings locally under **`at.swe.v1`**.
- **Device Compatibility:** Works across mobile and desktop speakers after user-tap audio unlock.

---

## 2. Tone Generator (`MOD-075`)
> **Live:** [https://ahatools.app/en/tools/tone-generator/](https://ahatools.app/en/tools/tone-generator/) · **KR:** 톤 제너레이터

Generate sine, square, sawtooth, and triangle waves across a logarithmic `20 Hz – 20,000 Hz` range plus a 10-step `100 Hz – 18 kHz` hearing probe.

- **Execution Engine / Web API:** Web Audio API (`OscillatorNode` + `GainNode` capped at `0.8` linear / **80%** full scale) + HTML5 Canvas 2D scope.
- **Standards & Processing Rules:** Scales frequency slider logarithmically to match human pitch perception while locking maximum gain output safely below clipping.
- **Input Caps & Refusal Policy:** **20–20,000 Hz**, level **1–100%** (mapped to `<= 0.8` gain), `40` chars max per field. **6 named refusals** (`empty`, `tooLong`, `notNumeric`, `notInteger`, `outOfRange`, `badWaveform`).
- **Storage & Privacy Boundary:** Persists settings under **`at.tg.v1`**.
- **Device Compatibility:** Full support on desktop and mobile browsers (actual frequency reproduction bounded by physical speaker/headphone drivers).

---

## 3. Headphone Stereo Test (`MOD-076`)
> **Live:** [https://ahatools.app/en/tools/headphone-stereo-test/](https://ahatools.app/en/tools/headphone-stereo-test/) · **KR:** 헤드폰 스테레오 테스트

Check hard Left/Center/Right channel panning (`100–8,000 Hz`), fixed `220 Hz` in-phase vs out-of-phase polarity (with mono-cancellation guide), and rising `20–120 Hz` sub-bass sweeps.

- **Execution Engine / Web API:** Web Audio API (`StereoPannerNode`, shared `0.8` / **80%** limiter) + Canvas 2D channel meters.
- **Standards & Processing Rules:** Evaluates channel output directly from the local audio graph; phase test explicitly illustrates stereo cancellation when summed to mono.
- **Input Caps & Refusal Policy:** Pan tone **100–8,000 Hz**, polarity fixed **220 Hz**, sweep **20–120 Hz** over **4–30 s**, level **1–100%**. **8 named refusals**.
- **Storage & Privacy Boundary:** Persists settings under **`at.hst.v1`**.
- **Device Compatibility:** Requires wired or stereo Bluetooth headphones (browser OS accessibility "Mono Audio" setting merges L/R if enabled).

---

## 4. Microphone Decibel Meter (`MOD-077`)
> **Live:** [https://ahatools.app/en/tools/mic-decibel-meter/](https://ahatools.app/en/tools/mic-decibel-meter/) · **KR:** 마이크 데시벨 미터

Measure live and peak microphone input levels (`-90 to +6 dBFS` digital scale) with selectable response speed, `1.5 s` peak hold + `20 dB/s` fall, oscilloscope, and local-only playback check.

- **Execution Engine / Web API:** `MediaDevices.getUserMedia` + Web Audio API (`AnalyserNode`) + HTML5 Canvas 2D.
- **Standards & Processing Rules:** Reports honest **digital `dBFS`** relative to full scale (refusing to invent uncalibrated SPL `dBA` claims without hardware calibration); recorded playback buffers live solely in browser RAM and clear on close.
- **Input Caps & Refusal Policy:** Recording cap **5–180 seconds**, `40` chars max per field. **7 named refusals** (`empty`, `tooLong`, `notNumeric`, `notInteger`, `outOfRange`, `badSpeed`, `badPeakHold`).
- **Storage & Privacy Boundary:** Saves meter speed/hold prefs under **`at.mdm.v1`**; audio buffers never touch storage or network.
- **Device Compatibility:** Requires HTTPS/localhost and same-origin `microphone=(self)` permission on desktop and mobile browsers.

---

## 5. Keyboard Tester (`MOD-078`)
> **Live:** [https://ahatools.app/en/tools/keyboard-tester/](https://ahatools.app/en/tools/keyboard-tester/) · **KR:** 키보드 테스터

Visualize key presses on an ANSI matrix, measure simultaneous rollover keys, and detect switch chatter when rapid bounce repeats hit inside a configurable millisecond window.

- **Execution Engine / Web API:** `KeyboardEvent` API (`keydown` / `keyup`) + File / Clipboard API.
- **Standards & Processing Rules:** Evaluates chatter against release-to-down or down-to-down intervals within **`5–200 ms`**; bounds history to `200` events and `256` tracked keys without logging typed secrets outside RAM.
- **Input Caps & Refusal Policy:** Bounce window **5–200 ms**, `40` chars max per setting. **7 named refusals** (`empty`, `tooLong`, `notNumeric`, `notInteger`, `outOfRange`, `badBounceMode`, `badLayout`).
- **Storage & Privacy Boundary:** Persists layout/bounce settings under **`at.kbt.v1`**; zero keystrokes saved or sent.
- **Device Compatibility:** Best on hardware keyboards connected to PC, laptop, or tablet.

---

## 6. Mouse Polling Rate Tester (`MOD-079`)
> **Live:** [https://ahatools.app/en/tools/mouse-polling-tester/](https://ahatools.app/en/tools/mouse-polling-tester/) · **KR:** 마우스 폴링 레이트 테스터

Measure real browser-observed mouse polling rates (`125 / 250 / 500 / 1,000 / 2,000 / 4,000 / 8,000 Hz` tiers) from `PointerEvent.getCoalescedEvents()` timestamps and flag double-click switch bounce at `<= 50 ms`.

- **Execution Engine / Web API:** Pointer Events API (`getCoalescedEvents`) + KeyboardEvent / Clipboard / File API.
- **Standards & Processing Rules:** Filters OS batch jitter (`< 50 us`) and hand pauses (`> 100 ms`) separately instead of distorting averages; requires `>= 10` samples and `CV <= 0.25` to snap a tier with confidence grading (`none`, `low`, `medium`, `high`).
- **Input Caps & Refusal Policy:** Sampling windows **`60` / `120` / `240` deltas**, max **`100` logged bounce events**, fixed **`50 ms`** bounce threshold. **3 named refusals** (`badWindowPreset`, `badButtonScope`, `badUseCoalesced`).
- **Storage & Privacy Boundary:** Saves test window/scope settings under **`at.mpt.v1`**.
- **Device Compatibility:** Requires physical mouse pointer movement; ultra-high polling (`2,000–8,000 Hz`) visibility depends on OS/browser `getCoalescedEvents` coalescing granularity.

---

## 7. Dead Pixel Test (`MOD-080`)
> **Live:** [https://ahatools.app/en/tools/dead-pixel-test/](https://ahatools.app/en/tools/dead-pixel-test/) · **KR:** 데드픽셀 테스트

Display solid full-screen color fields across 8 test colors to inspect displays for dead, stuck, or dim subpixels with click/tap fault tallies.

- **Execution Engine / Web API:** Pointer Events + KeyboardEvent + Fullscreen display + Clipboard / File API.
- **Standards & Processing Rules:** Tracks per-color fault marks with full undo history.
- **Input Caps & Refusal Policy:** **8 preset colors**, up to **99 marks per color**, **200 total marks** and `200`-step undo stack. **3 named refusals** (`badPaletteMode`, `badCyclerPreset`, `badShowHud`).
- **Storage & Privacy Boundary:** Stores preset/HUD state locally under **`at.dpt.v1`** (`<= 16,384` bytes).
- **Device Compatibility:** Works across monitors, laptops, tablets, and mobile screens.

---

## 8. Metronome & 440 Hz Tuner (`MOD-081`)
> **Live:** [https://ahatools.app/en/tools/metronome-tuner/](https://ahatools.app/en/tools/metronome-tuner/) · **KR:** 메트로놈 & 440Hz 튜너

High-precision Web Audio clock-scheduled metronome (`30–250 BPM`) paired with a microphone **YIN pitch detector** (`~55–2,000 Hz` against `A4 = 435–445 Hz`).

- **Execution Engine / Web API:** Web Audio API lookahead scheduler (capped at **80%** / `0.8` gain) + `MediaDevices.getUserMedia` + YIN autocorrelation pitch estimator.
- **Standards & Processing Rules:** Schedules clicks directly against hardware audio clock (`AudioContext.currentTime`); if browser background throttling drops beats, missed beats are **counted and reported rather than burst-fired**.
- **Input Caps & Refusal Policy:** **30–250 BPM**, `2/3/4/6` beats per bar, A4 calibration **435–445 Hz**, level **1–100%** (capped `<= 0.8` gain). **7 named refusals**.
- **Storage & Privacy Boundary:** Persists BPM/tuning prefs locally under **`at.mt.v1`**; mic audio never leaves browser RAM.
- **Device Compatibility:** Tuner requires mic permission; desktop and mobile browsers throttle background visual tabs cleanly without burst-fire artifacts.

---

## 9. Touchscreen Dead-Zone Test (`MOD-082`)
> **Live:** [https://ahatools.app/en/tools/touchscreen-tester/](https://ahatools.app/en/tools/touchscreen-tester/) · **KR:** 터치스크린 사각지대 테스트

Sweep fingers across a `48`, `96`, or `192`-cell full-screen grid to map touch coverage and count simultaneous multi-touch pointers.

- **Execution Engine / Web API:** Multi-touch Pointer Events API + KeyboardEvent / Clipboard / File API.
- **Standards & Processing Rules:** Enforces bounded session safety so touch buffers never grow indefinitely on unattended open tabs.
- **Input Caps & Refusal Policy:** Grid sizes **48 / 96 / 192 cells**, tracks up to **20 simultaneous pointers**, **240-point** rolling stroke trail, auto-freezes after **30 minutes** (`1,800,000 ms`). **3 named refusals** (`badMode`, `badGridDensity`, `badShowNumbers`).
- **Storage & Privacy Boundary:** Persists test grid preferences under **`at.tst.v1`** (`<= 16,384` bytes).
- **Device Compatibility:** Designed specifically for smartphones, tablets, and touchscreen laptops.
