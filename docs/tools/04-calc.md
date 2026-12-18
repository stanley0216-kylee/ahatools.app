[← Back to README](../../README.md) · [Architecture: Determinism & Arithmetic](../architecture/determinism-arithmetic.md)

# Calculation & Finance Utilities (`calc` — 12 Tools)

All 12 calculators execute using **exact `BigInt` rational/integer arithmetic** (avoiding IEEE 754 floating-point rounding bugs like `0.1 + 0.2`) and print explicit **Half-up** rounding disclosures (`floor((2 * num + den) / (2 * den))`). Numeric inputs require plain ASCII digits (`max 40 chars`, up to `15` integer digits and `10` fractional digits, displayed up to `6` decimal places) — commas, signs, or `%` suffixes are refused explicitly instead of guessed. *(See [`dev` bank](10-dev.md) for Loan Calculator and Compound Interest Simulator.)*

## Quick Index

| ID | Tool | Engine / APIs | Primary Limit | Live Page |
| :--- | :--- | :--- | :--- | :--- |
| `MOD-039` | [Percentage Calculator](#1-percentage-calculator-mod-039) | `BigInt` exact rational math, Clipboard | 40 chars/num, 15 int / 10 frac digits | [Open](https://ahatools.app/en/tools/percentage-calculator/) |
| `MOD-040` | [Discount Calculator](#2-discount-calculator-mod-040) | `BigInt` exact rational math, Clipboard | 40 chars/num, stacked % + coupon | [Open](https://ahatools.app/en/tools/discount-calculator/) |
| `MOD-041` | [Unit Price Calculator](#3-unit-price-calculator-mod-041) | `BigInt` exact rational math, Clipboard | Up to 5 items / 1,000 total chars | [Open](https://ahatools.app/en/tools/unit-price-calculator/) |
| `MOD-042` | [Split Bill Calculator](#4-split-bill-calculator-mod-042) | `BigInt` exact rational math, Clipboard | Up to 8 rounds / 12 people | [Open](https://ahatools.app/en/tools/split-bill-calculator/) |
| `MOD-043` | [BMI, BMR & TDEE Calculator](#5-bmi-bmr--tdee-calculator-mod-043) | `BigInt` exact rational math, Clipboard | Age 16–100, 120–230 cm, 30–300 kg | [Open](https://ahatools.app/en/tools/bmi-tdee-calculator/) |
| `MOD-044` | [Daily Water Intake Calculator](#6-daily-water-intake-calculator-mod-044) | `BigInt` exact rational math, Clipboard | 30–300 kg, 0–600 exercise min | [Open](https://ahatools.app/en/tools/water-intake-calculator/) |
| `MOD-045` | [90-Minute Sleep Cycle Calculator](#7-90-minute-sleep-cycle-calculator-mod-045) | Exact whole-minute modular math, Clipboard | `00:00–23:59`, 90m cycles + 14m latency | [Open](https://ahatools.app/en/tools/sleep-cycle-calculator/) |
| `MOD-046` | [University GPA Calculator](#8-university-gpa-calculator-mod-046) | `BigInt` exact rational math, Clipboard | Up to 30 courses / 3,000 chars | [Open](https://ahatools.app/en/tools/gpa-calculator/) |
| `MOD-047` | [Electricity Cost Calculator](#9-electricity-cost-calculator-mod-047) | `BigInt` exact rational math, Clipboard | Up to 30 appliances / 3,000 chars | [Open](https://ahatools.app/en/tools/electricity-cost-calculator/) |
| `MOD-048` | [Wage Calculator](#10-wage-calculator-mod-048) | `BigInt` exact rational math, Clipboard | Wage <= 10,000,000/h, deduction 0–100% | [Open](https://ahatools.app/en/tools/wage-calculator/) |
| `MOD-049` | [Aspect Ratio & PPI Calculator](#11-aspect-ratio--ppi-calculator-mod-049) | `BigInt` rational + GCD reduction, Clipboard | Dimensions 1–65,536 px, <= 200 in | [Open](https://ahatools.app/en/tools/aspect-ratio-ppi-calculator/) |
| `MOD-050` | [Number Base Converter](#12-number-base-converter-mod-050) | `BigInt` arbitrary-radix math, Clipboard | Radix 2–36 (64 chars), Roman 1–3,999 | [Open](https://ahatools.app/en/tools/number-base-converter/) |

---

## 1. Percentage Calculator (`MOD-039`)
> **Live:** [https://ahatools.app/en/tools/percentage-calculator/](https://ahatools.app/en/tools/percentage-calculator/) · **KR:** 퍼센트 계산기

Compute X% of Y, X as a percentage share of Y, percentage change, and reverse base recovery before a known percent.

- **Execution Engine / Web API:** `BigInt` Exact Arithmetic + Clipboard / File API.
- **Standards & Processing Rules:** Represents every decimal exactly as `numerator / 10^k` and prints exact or Half-up rounded outputs up to 6 decimal places.
- **Input Caps & Refusal Policy:** **40 characters** per input (`15` integer, `10` fractional digits). **4 named refusals** (`tooLong`, `notNumeric`, `outOfRange`, `divZero`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero persistence.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 2. Discount Calculator (`MOD-040`)
> **Live:** [https://ahatools.app/en/tools/discount-calculator/](https://ahatools.app/en/tools/discount-calculator/) · **KR:** 할인 계산기

Compute sequential compound discounts (e.g., `30%` then `10%` = `37%` effective reduction, never `40%`) followed by flat coupon deductions.

- **Execution Engine / Web API:** `BigInt` Exact Arithmetic + Clipboard / File API.
- **Standards & Processing Rules:** Multiplies discount factors sequentially (`(1 - d1/100) * (1 - d2/100)`), subtracts flat coupon after percent discounts, and reports true effective combined discount rate.
- **Input Caps & Refusal Policy:** **40 characters** per input (`15` int / `10` frac digits). **7 named refusals** (`tooLong`, `notNumeric`, `outOfRange`, `badPrice`, `badRate`, `negativeCoupon`, `exceedsPrice`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero persistence.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 3. Unit Price Calculator (`MOD-041`)
> **Live:** [https://ahatools.app/en/tools/unit-price-calculator/](https://ahatools.app/en/tools/unit-price-calculator/) · **KR:** 단위 가격 계산기

Normalize up to 5 pack/size options to an exact per-100-unit price to highlight the cheapest option and expose exact ties.

- **Execution Engine / Web API:** `BigInt` Exact Arithmetic + Clipboard / File API.
- **Standards & Processing Rules:** Rejects incompatible mixed unit families rather than converting incomparable packs silently.
- **Input Caps & Refusal Policy:** Up to **5 items**, **1,000 total characters**, **60 chars/name**, **40 chars/number**. **11 named refusals** (`inputTooLong`, `tooManyItems`, `badFormat`, `nameTooLong`, `tooLong`, `notNumeric`, `outOfRange`, `badUnit`, `badPrice`, `badQty`, `mixedUnits`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero persistence.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 4. Split Bill Calculator (`MOD-042`)
> **Live:** [https://ahatools.app/en/tools/split-bill-calculator/](https://ahatools.app/en/tools/split-bill-calculator/) · **KR:** 더치페이 계산기

Settle multi-round bills where different people joined each round, including per-round tip rates and grand-total cent reconciliation.

- **Execution Engine / Web API:** `BigInt` Exact Arithmetic + Clipboard / File API.
- **Standards & Processing Rules:** Distributes each round strictly across its participants and verifies the sum of per-person shares against the grand total.
- **Input Caps & Refusal Policy:** Up to **8 rounds**, **12 distinct people**, **1,000 total chars**, **60 chars/name**. **11 named refusals** (`inputTooLong`, `tooManyRounds`, `badFormat`, `nameTooLong`, `tooLong`, `notNumeric`, `outOfRange`, `badTip`, `badAmount`, `duplicateName`, `tooManyPeople`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero persistence.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 5. BMI, BMR & TDEE Calculator (`MOD-043`)
> **Live:** [https://ahatools.app/en/tools/bmi-tdee-calculator/](https://ahatools.app/en/tools/bmi-tdee-calculator/) · **KR:** BMI, BMR & TDEE 계산기

Calculate BMI, Mifflin-St Jeor BMR, activity-adjusted TDEE, and `±250` / `±500 kcal` target rows with an explicit `1,200 kcal` safety floor notice.

- **Execution Engine / Web API:** `BigInt` Exact Arithmetic (`7,700 kcal/kg` reference) + Clipboard / File API.
- **Standards & Processing Rules:** Metric-only exact fraction evaluation of the Mifflin-St Jeor formula, printing the formula explicitly with zero unstated rounding.
- **Input Caps & Refusal Policy:** Age **16–100**, height **120–230 cm**, weight **30–300 kg**, `1,200 kcal` minimum safety marker. **8 named refusals** (`tooLong`, `badSex`, `badActivity`, `notNumeric`, `outOfRange`, `badAge`, `badHeight`, `badWeight`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; health numbers never persist.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 6. Daily Water Intake Calculator (`MOD-044`)
> **Live:** [https://ahatools.app/en/tools/water-intake-calculator/](https://ahatools.app/en/tools/water-intake-calculator/) · **KR:** 일일 수분 섭취량 계산기

Estimate daily fluid target (`35 mL/kg` baseline + `500 mL` per `60 min` activity) reported in exact mL and whole `250 mL` cups + exact remainder (`e.g. 11 cups + 75 mL`).

- **Execution Engine / Web API:** `BigInt` Exact Arithmetic + Clipboard / File API.
- **Standards & Processing Rules:** Avoids vague fractional cup rounding by printing whole cups plus exact remaining milliliters.
- **Input Caps & Refusal Policy:** Weight **30–300 kg**, exercise **0–600 whole minutes**. **5 named refusals** (`tooLong`, `notNumeric`, `outOfRange`, `badWeight`, `badMinutes`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero persistence.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 7. 90-Minute Sleep Cycle Calculator (`MOD-045`)
> **Live:** [https://ahatools.app/en/tools/sleep-cycle-calculator/](https://ahatools.app/en/tools/sleep-cycle-calculator/) · **KR:** 90분 수면 주기 계산기

Calculate optimal bedtimes from a wake alarm — or wake times from bedtime — in 90-minute cycles plus a 14-minute sleep-onset latency.

- **Execution Engine / Web API:** Whole-minute modular arithmetic (`1,440 min/day`, `90 min` cycle, `14 min` latency) + Clipboard / File API.
- **Standards & Processing Rules:** Labels every result explicitly as previous day, same day, or next day without touching a system clock.
- **Input Caps & Refusal Policy:** 24-hour `HH:MM` (`00:00–23:59`), up to **40 characters**. **4 named refusals** (`tooLong`, `badMode`, `badTime`, `outOfRange`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero persistence.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 8. University GPA Calculator (`MOD-046`)
> **Live:** [https://ahatools.app/en/tools/gpa-calculator/](https://ahatools.app/en/tools/gpa-calculator/) · **KR:** 대학 학점 계산기

Compute credit-weighted GPA across `4.5`, `4.3`, and `4.0` letter-grade scales alongside the exact `GPA / scale` percentage ratio.

- **Execution Engine / Web API:** `BigInt` Exact Arithmetic + Clipboard / File API.
- **Standards & Processing Rules:** Closed grade-point schedules with exact rational division weighted by course credits.
- **Input Caps & Refusal Policy:** Up to **30 courses**, **3,000 total chars**, **60 chars/name**, **<= 30 credits/course**. **10 named refusals** (`badScale`, `inputTooLong`, `tooManyRows`, `badFormat`, `nameTooLong`, `tooLong`, `notNumeric`, `outOfRange`, `badCredits`, `badGrade`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; grades never leave the tab.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 9. Electricity Cost Calculator (`MOD-047`)
> **Live:** [https://ahatools.app/en/tools/electricity-cost-calculator/](https://ahatools.app/en/tools/electricity-cost-calculator/) · **KR:** 전기요금 계산기

Compute monthly (`30 days`) and yearly kWh and energy cost from appliance wattage, daily hours, and user-entered unit tariff with per-appliance share breakdown.

- **Execution Engine / Web API:** `BigInt` Exact Arithmetic + Clipboard / File API.
- **Standards & Processing Rules:** Uses user-supplied flat rate rather than guessing regional tiered utility brackets; marks whether any printed decimal rounded.
- **Input Caps & Refusal Policy:** Up to **30 appliances**, **3,000 total chars**, **60 chars/name**, watts `<= 1,000,000 W`, hours `<= 24/day`, rate `0–1,000,000`. **10 named refusals** (`inputTooLong`, `tooManyRows`, `badFormat`, `nameTooLong`, `tooLong`, `notNumeric`, `outOfRange`, `badRate`, `badWatts`, `badHours`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero persistence.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 10. Wage Calculator (`MOD-048`)
> **Live:** [https://ahatools.app/en/tools/wage-calculator/](https://ahatools.app/en/tools/wage-calculator/) · **KR:** 시급 계산기

Compute weekly, monthly, and yearly gross/net pay from hourly wage, hours/day, days/week, optional one-fifth weekly holiday allowance (`>= 15 hrs/week`), and custom deduction percentage.

- **Execution Engine / Web API:** `BigInt` Exact Arithmetic (`1/5` allowance rule at `>= 15` weekly hours) + Clipboard / File API.
- **Standards & Processing Rules:** Applies explicit user-configured deduction percentage rather than hardcoding tax brackets.
- **Input Caps & Refusal Policy:** Rate `> 0` to `10,000,000`, hours `<= 24`, days `<= 7`, deduction `0–100%`, max **40 chars/field**. **7 named refusals** (`tooLong`, `notNumeric`, `outOfRange`, `badRate`, `badHours`, `badDays`, `badDeduction`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; salary data never stored.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 11. Aspect Ratio & PPI Calculator (`MOD-049`)
> **Live:** [https://ahatools.app/en/tools/aspect-ratio-ppi-calculator/](https://ahatools.app/en/tools/aspect-ratio-ppi-calculator/) · **KR:** 화면비율 계산기

Compute exact GCD-reduced aspect ratio, total megapixels, diagonal pixel length, PPI/PPcm pixel density (`2.54 cm/in`), and true percentage deviation from standard screen ratios (`16:9`, `16:10`, `21:9`, etc.).

- **Execution Engine / Web API:** `BigInt` Exact Arithmetic + Euclidean GCD + Clipboard / File API.
- **Standards & Processing Rules:** Refuses fractional pixel dimensions (`notInteger`) instead of flooring silently; quantifies true aspect deviation rather than forcing a marketing label.
- **Input Caps & Refusal Policy:** Whole-pixel width/height **1 to 65,536**, diagonal **> 0 to 200 in**. **6 named refusals** (`tooLong`, `notNumeric`, `outOfRange`, `notInteger`, `badDimension`, `badDiagonal`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero persistence.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 12. Number Base Converter (`MOD-050`)
> **Live:** [https://ahatools.app/en/tools/number-base-converter/](https://ahatools.app/en/tools/number-base-converter/) · **KR:** 진법 변환기

Convert integers across any radix from **2 to 36** (binary, octal, decimal, hexadecimal, base 36) without floating-point overflow, plus historical Roman numerals when in valid range.

- **Execution Engine / Web API:** Arbitrary-precision `BigInt` radix parser/emitter + Clipboard / File API.
- **Standards & Processing Rules:** Refuses fractional numbers explicitly (`notInteger`), accepts trailing-zero integers (`10.0`), and prints Roman numerals strictly within `1..3,999` (explaining out-of-range omissions).
- **Input Caps & Refusal Policy:** Max **64 characters** per field, radix **2–36**, Roman **1–3,999**. **5 named refusals** (`tooLong`, `notNumeric`, `notInteger`, `outOfRange`, `badDigit`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero persistence.
- **Device Compatibility:** Full support across desktop and mobile browsers.
