[← Back to README](../../README.md) · [Architecture: Determinism & Arithmetic](../architecture/determinism-arithmetic.md)

# Unit & Measurement Converters (`unit` — 8 Tools)

All 8 converters execute via **exact `BigInt` decimal fractions** (`lib/units/factors` and `BigInt` arithmetic) with user-selectable rounding width (`<= 3` decimal places where configurable). Every numeric box accepts plain ASCII decimals up to **16 characters** (`<= 6` integer digits and `<= 6` fractional digits; commas, scientific notation, and inline unit suffixes are refused cleanly instead of misparsed).

## Quick Index

| ID | Tool | Engine / APIs | Key Locked Standards | Live Page |
| :--- | :--- | :--- | :--- | :--- |
| `MOD-059` | [Area Converter](#1-area-converter-mod-059) | `BigInt` exact rational (`lib/units/factors`) | `1 pyeong = 3.305785 m²` (`400/121 m²` at 6 dp) | [Open](https://ahatools.app/en/tools/area-pyeong-converter/) |
| `MOD-060` | [Length Converter](#2-length-converter-mod-060) | `BigInt` exact rational (`lib/units/factors`) | 9 metric/imperial/nautical units | [Open](https://ahatools.app/en/tools/length-converter/) |
| `MOD-061` | [Weight Converter](#3-weight-converter-mod-061) | `BigInt` exact rational (`lib/units/factors`) | Gold `don = 3.75 g`, `geun = 600 g / 375 g` | [Open](https://ahatools.app/en/tools/weight-converter/) |
| `MOD-062` | [Cooking Volume Converter](#4-cooking-volume-converter-mod-062) | `BigInt` exact rational (`lib/units/factors`) | Cup (`240 / 250 / 200 mL`), tbsp/tsp | [Open](https://ahatools.app/en/tools/cooking-volume-converter/) |
| `MOD-063` | [Temperature Converter](#5-temperature-converter-mod-063) | Exact rational (`C`, `F`, `K`, `R`) | Refuses below absolute zero (`0 K`) | [Open](https://ahatools.app/en/tools/temperature-converter/) |
| `MOD-064` | [Speed & Pressure Converter](#6-speed--pressure-converter-mod-064) | `BigInt` exact rational (`lib/units/factors`) | Reciprocal `min/km` pace, `0` pace refusal | [Open](https://ahatools.app/en/tools/speed-pressure-converter/) |
| `MOD-065` | [Data Storage Converter](#7-data-storage-converter-mod-065) | `BigInt` exact rational (`lib/units/factors`) | Decimal SI (`KB..TB`) & binary IEC (`KiB..TiB`) + transfer ETA | [Open](https://ahatools.app/en/tools/data-storage-converter/) |
| `MOD-066` | [Shoe Size Converter](#8-shoe-size-converter-mod-066) | `BigInt` exact formula mapper | Korean mm ↔ US M/W, UK, EU, JP (`>= 200 mm`) | [Open](https://ahatools.app/en/tools/clothing-shoe-size-chart/) |

---

## 1. Area Converter (`MOD-059`)
> **Live:** [https://ahatools.app/en/tools/area-pyeong-converter/](https://ahatools.app/en/tools/area-pyeong-converter/) · **KR:** 면적 변환기

Convert between 5 area units (`pyeong`, `m²`, `ha`, `km²`, `acre`) simultaneously in exact decimal fractions.

- **Execution Engine / Web API:** `BigInt` Exact Arithmetic (`lib/units/factors`) + Clipboard / File API.
- **Standards & Processing Rules:** Locks Korean `pyeong` at **`3.305785 m²`** (legal fraction `400/121 m²` rounded to 6 decimal places) and prints exact outputs across all 5 targets alongside a static reference grid.
- **Input Caps & Refusal Policy:** Plain decimal up to **16 characters** (`<= 6` integer, `<= 6` fractional digits); `MAX_DECIMALS = 3`. **2 named refusals** (`unparsable`, `negative`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero persistence.
- **Device Compatibility:** Full support across desktop and mobile browsers (static reference tables work without JS).

---

## 2. Length Converter (`MOD-060`)
> **Live:** [https://ahatools.app/en/tools/length-converter/](https://ahatools.app/en/tools/length-converter/) · **KR:** 길이 변환기

Convert across 9 length units (`mm`, `cm`, `m`, `km`, `in`, `ft`, `yd`, `mi`, `nmi`) simultaneously using exact decimal fractions.

- **Execution Engine / Web API:** `BigInt` Exact Arithmetic (`lib/units/factors`) + Clipboard / File API.
- **Standards & Processing Rules:** Exact international inch/foot/yard/mile definitions (`1 in = 25.4 mm`) with configurable print width (`<= 3` dp).
- **Input Caps & Refusal Policy:** Plain decimal up to **16 characters** (`<= 6` int / `<= 6` frac digits). **2 named refusals** (`unparsable`, `negative`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero persistence.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 3. Weight Converter (`MOD-061`)
> **Live:** [https://ahatools.app/en/tools/weight-converter/](https://ahatools.app/en/tools/weight-converter/) · **KR:** 무게 변환기

Convert across 9 weight units (`mg`, `g`, `kg`, `t`, `oz`, `lb`, Korean `geun`, `ryeong`, `don`) simultaneously.

- **Execution Engine / Web API:** `BigInt` Exact Arithmetic (`lib/units/factors`) + Clipboard / File API.
- **Standards & Processing Rules:** Locks gold `don` at **`3.75 g`** and allows explicit switching of Korean `geun` between **`600 g`** (produce/standard) and **`375 g`** (meat trade convention).
- **Input Caps & Refusal Policy:** Plain decimal up to **16 characters** (`<= 6` int / `<= 6` frac digits). **2 named refusals** (`unparsable`, `negative`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero persistence.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 4. Cooking Volume Converter (`MOD-062`)
> **Live:** [https://ahatools.app/en/tools/cooking-volume-converter/](https://ahatools.app/en/tools/cooking-volume-converter/) · **KR:** 요리 부피 변환기

Convert across 7 culinary volume units (`mL`, `L`, `cc`, `cup`, `tbsp`, `tsp`, `US fl oz`).

- **Execution Engine / Web API:** `BigInt` Exact Arithmetic (`lib/units/factors`) + Clipboard / File API.
- **Standards & Processing Rules:** Supports explicit cup regional convention toggling between **US legal (`240 mL`)**, **metric (`250 mL`)**, and **Korean (`200 mL`)** with locked tablespoon/teaspoon standards.
- **Input Caps & Refusal Policy:** Plain decimal up to **16 characters** (`<= 6` int / `<= 6` frac digits). **2 named refusals** (`unparsable`, `negative`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero persistence.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 5. Temperature Converter (`MOD-063`)
> **Live:** [https://ahatools.app/en/tools/temperature-converter/](https://ahatools.app/en/tools/temperature-converter/) · **KR:** 온도 변환기

Convert any reading simultaneously across Celsius, Fahrenheit, Kelvin, and Rankine with physical absolute-zero enforcement.

- **Execution Engine / Web API:** Exact rational converter + Clipboard / File API.
- **Standards & Processing Rules:** Uses exact affine conversion constants (`K = C + 273.15`, `F = C × 9/5 + 32`, `R = K × 9/5`) and **refuses physically impossible readings below `0 K`** instead of silently clamping.
- **Input Caps & Refusal Policy:** Optional leading `-` plus `<= 6` integer and `<= 6` fractional digits (no scientific notation or thousands separators). **2 named refusals** (`unparsable`, `belowZero`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero persistence.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 6. Speed & Pressure Converter (`MOD-064`)
> **Live:** [https://ahatools.app/en/tools/speed-pressure-converter/](https://ahatools.app/en/tools/speed-pressure-converter/) · **KR:** 속도·압력 변환기

Convert speeds (`km/h`, `m/s`, `mph`, `knot`, reciprocal `min/km` pace) or pressures (`Pa`, `hPa`, `kPa`, `bar`, `psi`) in exact integer fractions.

- **Execution Engine / Web API:** `BigInt` Exact Arithmetic (`lib/units/factors`) + Clipboard / File API.
- **Standards & Processing Rules:** Handles reciprocal running pace (`min/km`) honestly and refuses division-by-zero pace inputs (`zeroPace`).
- **Input Caps & Refusal Policy:** Plain decimal up to **16 characters** (`<= 6` int / `<= 6` frac digits). **3 named refusals** (`unparsable`, `negative`, `zeroPace`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero persistence.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 7. Data Storage Converter (`MOD-065`)
> **Live:** [https://ahatools.app/en/tools/data-storage-converter/](https://ahatools.app/en/tools/data-storage-converter/) · **KR:** 용량 변환기

Convert across 10 decimal (`bit`, `byte`, `KB..TB` base-1000) and binary (`KiB..TiB` base-1024) units alongside whole-second download time at a chosen transfer speed.

- **Execution Engine / Web API:** `BigInt` Exact Arithmetic (`lib/units/factors`) + Clipboard / File API.
- **Standards & Processing Rules:** Eliminates ambiguity between decimal SI storage marketing units (`10^3`) and OS binary IEC units (`2^10`); computes download time cleanly as exact `size / speed`.
- **Input Caps & Refusal Policy:** Plain decimals up to **16 characters** (`<= 6` int / `<= 6` frac digits) for both size and speed. **4 named refusals** (`unparsable`, `negative`, `emptySpeed`, `zeroSpeed`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero persistence.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 8. Shoe Size Converter (`MOD-066`)
> **Live:** [https://ahatools.app/en/tools/clothing-shoe-size-chart/](https://ahatools.app/en/tools/clothing-shoe-size-chart/) · **KR:** 신발 사이즈 변환기

Convert bidirectionally between Korean foot length (`mm`) and US (Men / Women), UK, EU, and JP shoe sizes.

- **Execution Engine / Web API:** `BigInt` Exact Arithmetic formula mapper + Clipboard / File API.
- **Standards & Processing Rules:** Rounds outputs transparently to the nearest standard retail half/whole size step while printing reference size guidance alongside brand variance disclosures.
- **Input Caps & Refusal Policy:** Plain decimal up to **16 characters** (`MIN_FOOT_MM = 200`); select sizing system from dropdown rather than inline `W`/`M` letters. **3 named refusals** (`unparsable`, `negative`, `tooSmall`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero persistence.
- **Device Compatibility:** Full support across desktop and mobile browsers.
