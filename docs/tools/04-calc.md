[← Back to README](../../README.md) · [Architecture: Determinism & Arithmetic](../architecture/determinism-arithmetic.md)

# Calculation & Finance Utilities (`calc` — 20 Tools)

All 20 calculators execute using **exact `BigInt` rational/integer arithmetic** (avoiding IEEE 754 floating-point rounding bugs like `0.1 + 0.2`) and print explicit **Half-up** rounding disclosures (`floor((2 * num + den) / (2 * den))`). Numeric inputs require plain ASCII digits (`max 40 chars`, up to `15` integer digits and `10` fractional digits, displayed up to `6` decimal places) — commas, signs, or `%` suffixes are refused explicitly instead of guessed. *(See [`dev` bank](10-dev.md) for Loan Calculator and Compound Interest Simulator.)*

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
| `MOD-160` | [Margin Markup BEP Calculator](#13-margin-markup-bep-calculator-mod-160) | `BigInt` exact rational math, Clipboard | 40 chars/num, 15 int / 10 frac digits | [Open](https://ahatools.app/en/tools/margin-markup-bep-calculator/) |
| `MOD-163` | [VAT Calculator](#14-vat-calculator-mod-163) | `BigInt` exact rational (`lib/math/rational`) | 40 chars/num, rate 0–100%, 3 rounding modes | [Open](https://ahatools.app/en/tools/vat-calculator/) |
| `MOD-212` | [Jeonse to Monthly Rent Converter](#15-jeonse-to-monthly-rent-converter-mod-212) | `BigInt` exact rational (`lib/math/rational`) | Whole won, rate >0–100%, bidirectional | [Open](https://ahatools.app/en/tools/jeonse-monthly-rent-converter/) |
| `MOD-213` | [Severance Pay Calculator](#16-severance-pay-calculator-mod-213) | `BigInt` exact rational + ISO calendar | Dates 1900–2199, >=1 yr anniversary | [Open](https://ahatools.app/en/tools/severance-pay-calculator/) |
| `MOD-214` | [Room Area & Pyeong Calculator](#17-room-area--pyeong-calculator-mod-214) | `BigInt` exact rational (`lib/math/rational`) | Up to 12 rooms (m / ft), 4 dp output | [Open](https://ahatools.app/en/tools/room-area-calculator/) |
| `MOD-222` | [Calories Burned Calculator](#18-calories-burned-calculator-mod-222) | `BigInt` exact rational (`lib/math/rational`) | 14 METs, <=500 kg, <=1,440 min | [Open](https://ahatools.app/en/tools/calories-burned-calculator/) |
| `MOD-170` | [Pet Age & Food Calculator](#19-pet-age--food-calculator-mod-170) | Piecewise age table + Kleiber `70 × W^0.75` DER | Age `0–30 yr`, `0.1–150 kg`, 40 chars | [Open](https://ahatools.app/en/tools/pet-age-food-calculator/) |
| `MOD-168` | [1RM, Pace & Heart Rate](#20-1rm-pace--heart-rate-mod-168) | Epley/Brzycki 1RM + integer pace + Karvonen HR | `<=500 kg`, `1–12 reps`, `<=200 km` | [Open](https://ahatools.app/en/tools/fitness-1rm-pace-hr-calculator/) |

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

---

## 13. Margin Markup BEP Calculator (`MOD-160`)
> **Live:** [https://ahatools.app/en/tools/margin-markup-bep-calculator/](https://ahatools.app/en/tools/margin-markup-bep-calculator/) · **KR:** 마진·마크업·손익분기점 계산기

Compute gross margin, markup percentage, itemized platform fees, and exact/ceiling break-even units (plus target profit) in one pass.

- **Execution Engine / Web API:** `BigInt` exact rational math + File / Blob / Clipboard APIs.
- **Standards & Processing Rules:** Prints margin and markup side by side without conflating denominators; separates percentage/fixed platform fees; displays exact decimal break-even alongside rounded-up whole units and up to **6 decimal places**.
- **Input Caps & Refusal Policy:** Up to **40 characters**, **15 integer digits**, and **10 fractional digits** per field. **9 named refusals** (`tooLong`, `notNumeric`, `outOfRange`, `badPrice`, `badCost`, `badRate`, `badFixed`, `badVariable`, `badContribution`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero uploads; exports as `ahatools-margin-markup-bep-calculator.txt`.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 14. VAT Calculator (`MOD-163`)
> **Live:** [https://ahatools.app/en/tools/vat-calculator/](https://ahatools.app/en/tools/vat-calculator/) · **KR:** 부가가치세 계산기

Add VAT to a net figure or reverse-extract VAT from a gross total at any user-typed rate (`0–100%`) with zero hidden statutory presets.

- **Execution Engine / Web API:** `BigInt` exact rational arithmetic (`lib/math/rational`) + File / Blob / Clipboard APIs.
- **Standards & Processing Rules:** Supports user-selected **Half-up**, **Banker's (half-even)**, and **Down** cent rounding; displays unrounded six-decimal values alongside rounded cents and flags 1-cent reconciliation notes whenever rounded components differ.
- **Input Caps & Refusal Policy:** Up to **40 chars**, **15 integer digits**, **10 fractional digits**; rate **0–100%**. **5 named refusals** (`tooLong`, `badFormat`, `outOfRange`, `negativeAmount`, `rateRange`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero uploads; exports as `ahatools-vat-calculator.txt`.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 15. Jeonse to Monthly Rent Converter (`MOD-212`)
> **Live:** [https://ahatools.app/en/tools/jeonse-monthly-rent-converter/](https://ahatools.app/en/tools/jeonse-monthly-rent-converter/) · **KR:** 전월세 전환율 계산기

Convert bidirectionally between a Korean lump-sum jeonse deposit and monthly rent using a user-typed annual conversion rate with whole-won Half-up rounding.

- **Execution Engine / Web API:** `BigInt` exact rational arithmetic (`lib/math/rational`) + File / Blob / Clipboard APIs.
- **Standards & Processing Rules:** Runs symmetrical forward (`(jeonse - deposit) × rate ÷ 12`) and reverse (`rent × 12 ÷ rate + deposit`) pipelines with zero stale legal presets; prints six-decimal unrounded values whenever division leaves fractional won.
- **Input Caps & Refusal Policy:** Whole non-negative won amounts (no decimals), **40 chars** (`15` int / `10` frac digits), annual rate **`> 0` to `100%`**. **8 named refusals** (`tooLong`, `badFormat`, `outOfRange`, `notWholeWon`, `negativeAmount`, `rateRange`, `rateZero`, `negativeDifference`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero uploads; exports as `ahatools-jeonse-monthly-rent-converter.txt`.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 16. Severance Pay Calculator (`MOD-213`)
> **Live:** [https://ahatools.app/en/tools/severance-pay-calculator/](https://ahatools.app/en/tools/severance-pay-calculator/) · **KR:** 퇴직금 계산기

Estimate Korean statutory severance from the last three months of wages and calendar service dates using exact integer fractions.

- **Execution Engine / Web API:** `BigInt` exact rational arithmetic (`lib/math/rational`) + pure ISO calendar math (`lib/datetime/iso`) + File / Blob / Clipboard APIs.
- **Standards & Processing Rules:** Applies `average daily wage × 30 × (service days ÷ 365)` over the actual three-month calendar window; enforces one-year eligibility by calendar anniversary (including Feb 29 clamping) with single final Half-up rounding and six-decimal unrounded line.
- **Input Caps & Refusal Policy:** Dates `YYYY-MM-DD` within **1900–2199**; **40 chars** (`15` int / `10` frac digits). **7 named refusals** (`tooLong`, `badFormat`, `outOfRange`, `badDate`, `badRange`, `underOneYear`, `wageNotPositive`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero uploads; exports as `ahatools-severance-pay-calculator.txt`.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 17. Room Area & Pyeong Calculator (`MOD-214`)
> **Live:** [https://ahatools.app/en/tools/room-area-calculator/](https://ahatools.app/en/tools/room-area-calculator/) · **KR:** 방 면적·평수 계산기

Sum multiple rooms measured in metres or feet simultaneously into exact `m²`, Korean `pyeong`, and `sq ft` totals.

- **Execution Engine / Web API:** `BigInt` exact rational arithmetic (`lib/math/rational`) + File / Blob / Clipboard APIs.
- **Standards & Processing Rules:** Mixes `m` and `ft` rows independently on one sheet using locked constants (`1 pyeong = 400/121 m²`, `1 ft = 0.3048 m`), summing fractions before rounding once to **4 decimal places** with an exact-vs-rounded precision flag.
- **Input Caps & Refusal Policy:** Up to **12 rooms**; **40 chars** (`15` int / `10` frac digits) per input. **5 named refusals** (`tooLong`, `tooManyRooms`, `badFormat`, `outOfRange`, `notPositive`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero uploads; exports as `ahatools-room-area-calculator.txt`.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 18. Calories Burned Calculator (`MOD-222`)
> **Live:** [https://ahatools.app/en/tools/calories-burned-calculator/](https://ahatools.app/en/tools/calories-burned-calculator/) · **KR:** 칼로리 소모량 계산기

Estimate energy expenditure from body weight, activity duration, and 14 published MET activities, printing exact kilocalories alongside kilojoules.

- **Execution Engine / Web API:** `BigInt` exact rational arithmetic (`lib/math/rational`) + File / Blob / Clipboard APIs.
- **Standards & Processing Rules:** Applies `MET × 3.5 × kg ÷ 200 × minutes` on exact fractions with exact kilojoule twin (`× 4.184`) and six-decimal unrounded disclosures.
- **Input Caps & Refusal Policy:** **14 MET activities**; weight **`> 0` to `500 kg`**; duration **`> 0` to `1,440 min`**; **40 chars** (`15` int / `10` frac digits). **6 named refusals** (`tooLong`, `badFormat`, `outOfRange`, `badActivity`, `weightRange`, `minutesRange`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero uploads; exports as `ahatools-calories-burned-calculator.txt`.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 19. Pet Age & Food Calculator (`MOD-170`)
> **Live:** [https://ahatools.app/en/tools/pet-age-food-calculator/](https://ahatools.app/en/tools/pet-age-food-calculator/) · **KR:** 반려동물 나이·사료량 계산기

Estimate dog or cat human-year age from a printed piecewise table alongside resting energy (`RER = 70 × W^0.75`), daily energy (`DER`) factor table, and daily food weight in grams.

- **Execution Engine / Web API:** Pure `BigInt` integer weight conversion (`45,359,237 / 100,000,000` lb→kg) + double-precision Kleiber power + File / Blob / Clipboard APIs.
- **Standards & Processing Rules:** Replaces the naive `× 7` heuristic with a printed piecewise species/size table (`SENIOR_DOG_H = 7`, `SENIOR_CAT_H = 10`), computes `RER = 70 × W^0.75` (`W` in kg), and multiplies by the selected life-stage/neutered/goal DER factor to calculate daily food grams.
- **Input Caps & Refusal Policy:** Age **`0–30 years`** (2 decimals), weight **`0.1–150 kg`** (or exact lb conversion), max **40 chars** per field. **11 named refusals** (`empty`, `tooLong`, `badSpecies`, `badUnit`, `badNeutered`, `badGoal`, `badFood`, `notNumeric`, `badAge`, `badWeight`, `lossTooYoung`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero uploads; exports as `ahatools-pet-age-food-calculator.txt`.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 20. 1RM, Pace & Heart Rate (`MOD-168`)
> **Live:** [https://ahatools.app/en/tools/fitness-1rm-pace-hr-calculator/](https://ahatools.app/en/tools/fitness-1rm-pace-hr-calculator/) · **KR:** 1RM·페이스·심박수 계산기

Compute Epley and Brzycki one-rep max estimates, exact running pace from integer clock arithmetic, and five Karvonen heart-rate reserve zones on one sheet.

- **Execution Engine / Web API:** Pure integer clock division & arithmetic + File / Blob / Clipboard APIs.
- **Standards & Processing Rules:** Prints both Epley and Brzycki sub-maximal 1RM formulas explicitly; calculates pace from exact integer time seconds divided by fixed distances (`5k`, `10k`, `half = 21.0975 km`, or custom) without floating-point drift; computes five Karvonen training zones from heart-rate reserve (`HR_max - HR_rest`).
- **Input Caps & Refusal Policy:** Lift **`> 0` to `500 kg`**, reps **`1–12`**, custom distance up to **`200 km`** (4 decimals), total time up to **`86,400 s` (24 h)**, pace up to **`3,600 s/km`**, `HR_max` **`100–250`**, `HR_rest` **`30–120`**, max **40 chars** per field. **9 named refusals** (`empty`, `tooLong`, `badDistance`, `notNumeric`, `outOfRange`, `repsOutOfRange`, `badTime`, `paceOverCap`, `badHr`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero uploads; exports as `ahatools-fitness-1rm-pace-hr-calculator.txt`.
- **Device Compatibility:** Full support across desktop and mobile browsers.
