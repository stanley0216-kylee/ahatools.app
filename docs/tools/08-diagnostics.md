[← Back to README](../../README.md) · [Architecture: Media & WASM](../architecture/media-wasm-engines.md)

# Hardware, Audio & Input Diagnostics (`diagnostics` — 13 Tools)

All 13 audio, microphone, screen capture, display, keyboard, mouse, and touchscreen test benches synthesize/capture signals and measure input events **strictly inside the local browser session** — **zero media uploaded remotely, zero keystrokes logged, zero external assets**. Every tone generator enforces an **80% / 85% hardware output ceiling** (`0.8` gain limiter) to protect ears and speakers.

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
| `MOD-125` | [Audio Trimmer & Fade](#10-audio-trimmer--fade-mod-125) | `AudioContext.decodeAudioData`, 16-bit PCM WAV, Canvas | *(none)* | [Open](https://ahatools.app/en/tools/audio-trimmer-cutter/) |
| `MOD-133` | [Screen Recorder](#11-screen-recorder-mod-133) | `getDisplayMedia`, `MediaRecorder` (video-only WebM/MP4) | *(none)* | [Open](https://ahatools.app/en/tools/screen-recorder/) |
| `MOD-134` | [Voice Recorder](#12-voice-recorder-mod-134) | `getUserMedia`, `AudioContext`, mono 16-bit WAV | *(none)* | [Open](https://ahatools.app/en/tools/voice-recorder/) |
| `MOD-188` | [Mouse CPS Test](#13-mouse-cps-test-mod-188) | `pointerdown` timestamps, `BigInt`, wheel health | *(none)* | [Open](https://ahatools.app/en/tools/mouse-cps-test/) |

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

---

## 10. Audio Trimmer & Fade (`MOD-125`)
> **Live:** [https://ahatools.app/en/tools/audio-trimmer-cutter/](https://ahatools.app/en/tools/audio-trimmer-cutter/) · **KR:** 오디오 자르기 및 페이드

Decode MP3, AAC, OGG, FLAC, or WAV via the browser's own codecs, slice millisecond sample ranges, apply linear fade-in/out ramps, and export lossless 16-bit PCM RIFF WAV (`ahatools-audio-trim.wav`).

- **Execution Engine / Web API:** `AudioContext.decodeAudioData` + HTML5 Canvas 2D waveform + custom 44-byte RIFF WAV writer + File / Blob / Clipboard APIs.
- **Standards & Processing Rules:** Converts ms bounds to rounded integer sample positions; multiplies overlapping linear fades; clamps samples to signed 16-bit PCM via round-half-away; intentionally excludes lossy MP3 encoding (no heavy WASM encoder or server upload); preview plays raw un-faded cut.
- **Input Caps & Refusal Policy:** Input up to **50 MB** (`50,000,000 B`), decoded Float32 buffer up to **300 MB**, exported WAV up to **50 MB**; fades up to **5,000 ms** per side; sample rates **8,000–192,000 Hz** (mono/stereo). **12 named refusals** (`unsupported`, `decodeFailed`, `emptyAudio`, `overDecoded`, `badAudio`, `overFileCap`, `badRange`, `emptySelection`, `endPastDuration`, `fadeRange`, `fadeOverlap`, `overExport`) + `noFile` idle state.
- **Storage & Privacy Boundary:** Ephemeral tab RAM only; zero uploads or persistence.
- **Device Compatibility:** Works across modern desktop and mobile browsers (supported input codecs depend on the host browser).

---

## 11. Screen Recorder (`MOD-133`)
> **Live:** [https://ahatools.app/en/tools/screen-recorder/](https://ahatools.app/en/tools/screen-recorder/) · **KR:** 화면 녹화기

Record a screen, window, or browser tab chosen in the native picker as video-only WebM or MP4 kept entirely in tab memory until downloaded.

- **Execution Engine / Web API:** `navigator.mediaDevices.getDisplayMedia` + `MediaRecorder` + `performance.now` + File / Blob / Clipboard APIs.
- **Standards & Processing Rules:** Requests **video only** (zero audio track); negotiates containers in fixed priority (`VP9 WebM` → `VP8 WebM` → `WebM` → `MP4`) with no transcoding; full mechanical teardown stops every `MediaStreamTrack`, clears chunks, and cancels timers on stop/reset.
- **Input Caps & Refusal Policy:** Requires HTTPS or `localhost` and picker approval; auto-stops at **30 minutes** (`1,800,000 ms`) and caps at **500 MB** (`500,000,000 B`). **12 named refusals** (`unsupported`, `insecureContext`, `noMime`, `permissionDenied`, `noDisplay`, `captureBusy`, `alreadyRecording`, `recorderFailed`, `badElapsed`, `overDuration`, `overBudget`, `emptyRecording`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero uploads; metadata sheet exports as `ahatools-screen-recorder.txt`.
- **Device Compatibility:** Designed for modern desktop Chrome, Edge, and Firefox (mobile browsers generally lack `getDisplayMedia`).

---

## 12. Voice Recorder (`MOD-134`)
> **Live:** [https://ahatools.app/en/tools/voice-recorder/](https://ahatools.app/en/tools/voice-recorder/) · **KR:** 음성 녹음기

Capture mono microphone audio inside the tab and assemble a 16-bit PCM RIFF WAV (`ahatools-voice-recording.wav`) at the device's native hardware sample rate with instant track release.

- **Execution Engine / Web API:** `navigator.mediaDevices.getUserMedia` + `AudioContext` + 44-byte RIFF WAV writer + File / Blob / Clipboard APIs.
- **Standards & Processing Rules:** Captures mono with **zero resampling** (preserves real hardware rate, typically `48 kHz` or `44.1 kHz`); uses one unified teardown path on Stop, Reset, and page exit so the browser mic indicator shuts off immediately; disables hidden background recording.
- **Input Caps & Refusal Policy:** Auto-stops at **60 minutes** (`3,600,000 ms`) or **200 MB** (`200,000,000 B`, ~35 min at 48 kHz mono); rates **8,000–192,000 Hz**. **12 named refusals** (`unsupported`, `insecureContext`, `permissionDenied`, `noMic`, `micBusy`, `alreadyRecording`, `recorderFailed`, `badElapsed`, `badAudio`, `overDuration`, `overBudget`, `emptyRecording`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero uploads, transcription, or persistence.
- **Device Compatibility:** Requires HTTPS or `localhost` and microphone permission on desktop and mobile browsers.

---

## 13. Mouse CPS Test (`MOD-188`)
> **Live:** [https://ahatools.app/en/tools/mouse-cps-test/](https://ahatools.app/en/tools/mouse-cps-test/) · **KR:** 마우스 CPS 테스트

Measure clicks per second by timestamping every `pointerdown` event over exact elapsed milliseconds, reporting peak second, shortest interval, and scroll-wheel encoder health.

- **Execution Engine / Web API:** `pointerdown` + monotonic `performance.now` + `BigInt` integer rounding + File / Blob / Clipboard APIs.
- **Standards & Processing Rules:** Divides click count by actual elapsed ms rounded Half-up to 2 decimals; supports `Space`/`Enter` on focused pad; wheel tab evaluates raw `deltaY` and flags `Spiky` when >=10 events contain a delta `> 3×` the prior nonzero magnitude.
- **Input Caps & Refusal Policy:** Windows of **1 / 5 / 10 / 30 / 60 s**; max **1,000 wheel samples** (`WHEEL_MIN_EVENTS = 10`, `WHEEL_JUMP_FACTOR = 3`). **7 named refusals** (`badMode`, `badTimestamps`, `badElapsed`, `overDuration`, `noDuration`, `badWheel`, `tooManyWheel`).
- **Storage & Privacy Boundary:** Ephemeral RAM only (`0` bytes stored); strict `32 px` ad-clearance layout rule around pad and action keys; exports `ahatools-mouse-cps-test.txt`.
- **Device Compatibility:** Full desktop, tablet, and touch support.
