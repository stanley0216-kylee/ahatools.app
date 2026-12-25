[← Back to README](../../README.md) · [Architecture: Determinism & Arithmetic](../architecture/determinism-arithmetic.md)

# Date, Time & Calendar Tools (`datetime` — 11 Tools)

All 11 calendar, business-day, lunar, world-time, epoch, and duration tools compute strictly in pure integer calendar/epoch arithmetic (`lib/datetime/*`), isolating clock lookups cleanly from computation so every result stays deterministic and verifiable.

## Quick Index

| ID | Tool | Engine / APIs | Primary Scope | Live Page |
| :--- | :--- | :--- | :--- | :--- |
| `MOD-051` | [D-Day Calculator](#1-d-day-calculator-mod-051) | Pure civil calendar arithmetic (`lib/datetime/calendar`) | `YYYY-MM-DD`, up to 16 chars/field | [Open](https://ahatools.app/en/tools/dday-calculator/) |
| `MOD-052` | [Business Days Calculator](#2-business-days-calculator-mod-052) | Pure weekday/offset engine (`lib/datetime/business`) | Selectable weekends, offset `<= 2,000` days | [Open](https://ahatools.app/en/tools/business-days-calculator/) |
| `MOD-053` | [Age Calculator](#3-age-calculator-mod-053) | Exact Gregorian age + zodiac (`lib/datetime/age`) | `1900-01-01` up to 120-year span | [Open](https://ahatools.app/en/tools/age-zodiac-calculator/) |
| `MOD-054` | [Lunar Calendar Converter](#4-lunar-calendar-converter-mod-054) | Korean KASI almanac bit table (`lib/datetime/lunar`) | Lunar `1900–2050` / Gregorian `1900-01-31..2051-02-10` | [Open](https://ahatools.app/en/tools/lunar-calendar-converter/) |
| `MOD-055` | [World Time Converter](#5-world-time-converter-mod-055) | `Intl.DateTimeFormat` IANA zones (`lib/datetime/zones`) | 40 global cities + shared working hours | [Open](https://ahatools.app/en/tools/world-time-converter/) |
| `MOD-056` | [Unix Timestamp Converter](#6-unix-timestamp-converter-mod-056) | Exact epoch divider (`lib/datetime/epoch`) | Auto-detects `s` / `ms` / `us`, max 64 chars | [Open](https://ahatools.app/en/tools/unix-timestamp-converter/) |
| `MOD-057` | [Time Duration Calculator](#7-time-duration-calculator-mod-057) | Signed integer-second adder (`lib/datetime/duration`) | Up to `999` rows / `20,000` chars | [Open](https://ahatools.app/en/tools/time-duration-calculator/) |
| `MOD-058` | [ISO Week Number Calculator](#8-iso-week-number-calculator-mod-058) | ISO 8601 week math (`lib/datetime/iso`) | 52/53-week rules, Mon–Sun ranges | [Open](https://ahatools.app/en/tools/week-number-calculator/) |
| `MOD-169` | [Pregnancy Due Date Calculator](#9-pregnancy-due-date-calculator-mod-169) | Integer-day Naegele math (`lib/datetime/iso`) | `1900–2199`, cycle `20–45` days | [Open](https://ahatools.app/en/tools/pregnancy-due-date-calculator/) |
| `MOD-181` | [Lunar Birthday 10-Year Calendar](#10-lunar-birthday-10-year-calendar-mod-181) | KST lunisolar table (`1900–2050`), RFC 5545 `.ics` | Start year `1900–2041` (10-yr span) | [Open](https://ahatools.app/en/tools/lunar-10year-calendar/) |
| `MOD-204` | [Time Card Calculator](#11-time-card-calculator-mod-204) | Integer-minute & cent overtime ledger | Up to 31 rows, 24h `H:MM`, `1.0–5.0×` OT | [Open](https://ahatools.app/en/tools/time-card-calculator/) |

---

## 1. D-Day Calculator (`MOD-051`)
> **Live:** [https://ahatools.app/en/tools/dday-calculator/](https://ahatools.app/en/tools/dday-calculator/) · **KR:** D-Day 계산기

Calculate signed D-Day counts between two Gregorian dates, whole-week splits, and calendar dates for 30th, 100th, 200th, 300th, 500th, and 1,000th milestones.

- **Execution Engine / Web API:** `lib/datetime/calendar` & `lib/datetime/mask` + Clipboard / File API.
- **Standards & Processing Rules:** Uses integer civil-day conversions (`daysFromCivil`) with exact leap-year checking.
- **Input Caps & Refusal Policy:** Up to **16 characters** per `YYYY-MM-DD` field. **3 named refusals** (`unparsable`, `badCalendar`, `outOfRange`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero persistence.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 2. Business Days Calculator (`MOD-052`)
> **Live:** [https://ahatools.app/en/tools/business-days-calculator/](https://ahatools.app/en/tools/business-days-calculator/) · **KR:** 평일 계산기

Count inclusive working days between dates (with customizable weekend days, down to 0 weekend days) or offset forward/backward by working days.

- **Execution Engine / Web API:** `lib/datetime/business`, `calendar`, `iso` + Clipboard / File API.
- **Standards & Processing Rules:** Reports calendar days, days off, first/last real working day, and landing dates deterministically without guessing public holidays.
- **Input Caps & Refusal Policy:** `16` chars per date field, `MAX_OFFSET = 2,000` working days (refuses all-7-day weekends `allWeekend`). **8 named refusals** (`unparsable`, `badCalendar`, `outOfRange`, `allWeekend`, `unparsableOffset`, `decimalOffset`, `offsetTooLarge`, `targetOutOfRange`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero persistence.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 3. Age Calculator (`MOD-053`)
> **Live:** [https://ahatools.app/en/tools/age-zodiac-calculator/](https://ahatools.app/en/tools/age-zodiac-calculator/) · **KR:** 나이 계산기

Compute exact age in years/months/days, total days and hours lived, East Asian Earthly Branch zodiac, Western zodiac sign, and next birthday countdown.

- **Execution Engine / Web API:** `lib/datetime/age` & `lib/datetime/mask` + Clipboard / File API.
- **Standards & Processing Rules:** Evaluates exact calendar months/days including Feb 29 leap birthdays.
- **Input Caps & Refusal Policy:** `10`-char `YYYY-MM-DD` shape from `1900-01-01` up to a `120`-year span. **6 named refusals** (`unparsable`, `badCalendar`, `outOfRange`, `beforeRange`, `futureDate`, `tooOld`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; birthdates never persist.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 4. Lunar Calendar Converter (`MOD-054`)
> **Live:** [https://ahatools.app/en/tools/lunar-calendar-converter/](https://ahatools.app/en/tools/lunar-calendar-converter/) · **KR:** 음력 양력 변환기

Convert bidirectionally between Gregorian dates and Korean lunisolar calendar dates (KASI almanac convention) with explicit leap-month flags in both directions.

- **Execution Engine / Web API:** `lib/datetime/lunar` packed bit-word almanac table + `calendar` + `iso` + Clipboard API.
- **Standards & Processing Rules:** Follows Korean astronomical convention (*Mujungchiyunbeop* — leap month assigned to the first solar-term-free lunar month in 13-month years) directly from a self-contained lookup table — no external API calls.
- **Input Caps & Refusal Policy:** Lunar years **1900 to 2050** (Gregorian **`1900-01-31` to `2051-02-10`**), date `10` chars, year `4`, day `2`. **6 named refusals** (`unparsableDate`, `badCalendar`, `outOfRange`, `badYear`, `unparsableDay`, `badDay`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero persistence.
- **Device Compatibility:** Works 100% offline using its self-contained table.

---

## 5. World Time Converter (`MOD-055`)
> **Live:** [https://ahatools.app/en/tools/world-time-converter/](https://ahatools.app/en/tools/world-time-converter/) · **KR:** 세계 시간 변환기

Pick one base city and wall-clock time to see 40 major world cities simultaneously, complete with day-shift badges and shared working-hour overlap windows.

- **Execution Engine / Web API:** Browser `Intl.DateTimeFormat` IANA timezone database (`lib/datetime/zones`) + `iso` + `calendar`.
- **Standards & Processing Rules:** Detects DST gap times (`gap` refusal) cleanly instead of silently shifting invalid spring-forward wall-clock inputs.
- **Input Caps & Refusal Policy:** **40 IANA cities**, `10`-char `YYYY-MM-DD` and `5`-char 24-hour `HH:MM`. **7 named refusals** (`unparsableDate`, `badCalendar`, `outOfRange`, `unparsableTime`, `unknownZone`, `gap`, `probeFail`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero persistence.
- **Device Compatibility:** Uses OS/browser built-in IANA TZ data (`Intl.DateTimeFormat`); requires zero server timezone lookups.

---

## 6. Unix Timestamp Converter (`MOD-056`)
> **Live:** [https://ahatools.app/en/tools/unix-timestamp-converter/](https://ahatools.app/en/tools/unix-timestamp-converter/) · **KR:** 유닉스 타임스탬프 변환기

Convert Unix timestamps to ISO 8601 / RFC 1123 dates (UTC and local timezone) and back.

- **Execution Engine / Web API:** `lib/datetime/epoch` + Clipboard / File API.
- **Standards & Processing Rules:** Infers precision (`seconds`, `milliseconds`, `microseconds`) transparently from digit width and rejects unsupported nanosecond precision explicitly (`nanoseconds`) rather than truncating sub-microsecond digits.
- **Input Caps & Refusal Policy:** Max **64 characters** per input. **5 named refusals** (`unparsable`, `nanoseconds`, `outOfRange`, `badCalendar`, `badSecond`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero persistence.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 7. Time Duration Calculator (`MOD-057`)
> **Live:** [https://ahatools.app/en/tools/time-duration-calculator/](https://ahatools.app/en/tools/time-duration-calculator/) · **KR:** 시간 합산 계산기

Sum and subtract `H:MM:SS` or `H:MM` duration lines into an accumulating-hours clock, day split, and 2-decimal hours total for timesheets and video timelines.

- **Execution Engine / Web API:** Pure integer-second accumulator (`lib/datetime/duration`) + Clipboard / File API.
- **Standards & Processing Rules:** Accepts signed entries (e.g. `-0:15:00`) and unbounded hours (`24:00:00` = `86,400 s`) while validating `0–59` minutes/seconds cleanly (`99:99` refuses rather than wrapping silently).
- **Input Caps & Refusal Policy:** Up to **999 rows** (`MAX_HOURS = 999,999`) and **20,000 characters**. **4 named refusals** (`badFormat`, `badRange`, `outOfRange`, `tooManyRows`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero persistence.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 8. ISO Week Number Calculator (`MOD-058`)
> **Live:** [https://ahatools.app/en/tools/week-number-calculator/](https://ahatools.app/en/tools/week-number-calculator/) · **KR:** ISO 주 번호 계산기

Convert any civil date to its ISO 8601 week (`YYYY-Www`), weekday, and day-of-year, or reverse any ISO week token back into its Monday-to-Sunday date range.

- **Execution Engine / Web API:** Pure ISO 8601 calendar engine (`lib/datetime/iso`) + Clipboard / File API.
- **Standards & Processing Rules:** Explicitly states the ISO year vs Gregorian year boundary and whether the year holds 52 or 53 weeks.
- **Input Caps & Refusal Policy:** Max **16 characters** per input. **4 named refusals** (`unparsable`, `badCalendar`, `badWeek`, `badWeekday`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero persistence.
- **Device Compatibility:** Full support across desktop and mobile browsers.

---

## 9. Pregnancy Due Date Calculator (`MOD-169`)
> **Live:** [https://ahatools.app/en/tools/pregnancy-due-date-calculator/](https://ahatools.app/en/tools/pregnancy-due-date-calculator/) · **KR:** 출산 예정일 계산기

Estimate due dates via Naegele's rule (`LMP + 280 days`) adjusted for user cycle length, track gestational weeks/days as of any date, and display an estimated ovulation day using timezone-free integer days.

- **Execution Engine / Web API:** Pure integer-day Gregorian math (`lib/datetime/iso`, `lib/math/rational`) + File / Blob / Clipboard APIs.
- **Standards & Processing Rules:** Prints plain 280-day Naegele date beside cycle-adjusted estimate (`+(cycle - 28)`) and estimated ovulation day (`+(cycle - 14)`); keeps signed days-to-estimate counter past due date; explicitly labeled as calendar arithmetic only, never medical or contraceptive advice.
- **Input Caps & Refusal Policy:** Dates `YYYY-MM-DD` within **1900–2199**; whole-day cycle **20–45 days**; fields up to **40 chars**. **7 named refusals** (`tooLong`, `badFormat`, `outOfRange`, `cycleNotWhole`, `cycleRange`, `badDate`, `futureLmp`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero uploads or health tracking storage; exports as `ahatools-pregnancy-due-date-calculator.txt`.
- **Device Compatibility:** Full support across desktop and mobile browsers, DST- and timezone-independent.

---

## 10. Lunar Birthday 10-Year Calendar (`MOD-181`)
> **Live:** [https://ahatools.app/en/tools/lunar-10year-calendar/](https://ahatools.app/en/tools/lunar-10year-calendar/) · **KR:** 음력 생일 10년 달력

Convert any lunar month/day into ten consecutive years of solar dates from an embedded `1900–2050` KST lunisolar table, with explicit leap-month fallback labels and deterministic RFC 5545 `.ics` export.

- **Execution Engine / Web API:** Self-contained `1900–2050` KST lunisolar table + deterministic RFC 5545 `.ics` writer (75-octet UTF-8 folding) + File / Blob / Clipboard APIs.
- **Standards & Processing Rules:** Labels real leap-month hits `leap` and ordinary-month substitutes `fallback` with total count; generates byte-identical all-day `DATE` `.ics` events (`PRODID: -//Ahatools//Lunar 10 Year Calendar//EN`) with stable UIDs; never silently clamps day 30 to day 29 in short months.
- **Input Caps & Refusal Policy:** 4-digit start year **1900–2041** (10-year span ends by `2050`), month **1–12**, day **1–30**, field max **8 chars**. **6 named refusals** (`tooLong`, `badFormat`, `outOfRange`, `yearRange`, `badDate`, `dayNotInMonth`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero uploads; exports `ahatools-lunar-10year-calendar.ics` and `.txt`.
- **Device Compatibility:** Full offline support across desktop and mobile calendar apps.

---

## 11. Time Card Calculator (`MOD-204`)
> **Live:** [https://ahatools.app/en/tools/time-card-calculator/](https://ahatools.app/en/tools/time-card-calculator/) · **KR:** 출퇴근 시간표 계산기

Convert up to 31 clock-in/clock-out shift pairs into paid minutes and total pay, splitting daily and weekly overtime with typed thresholds and multiplier using pure integer minutes and cents.

- **Execution Engine / Web API:** Pure integer minute & cent arithmetic (`UNITS_PER_CENT = 6,000`) + File / Blob / Clipboard APIs.
- **Standards & Processing Rules:** Compares each shift row independently against the typed daily overtime threshold first, then pools remaining regular minutes against the weekly threshold; concludes with one disclosed Half-up rounding step so every penny is auditable without binary float drift.
- **Input Caps & Refusal Policy:** Up to **31 rows**, 24-hour `H:MM` clock pairs, whole-minute breaks **`0–1,440`** (strictly shorter than shift span), hourly rate **`> 0` to `10,000.00`** (`1,000,000` cents), OT multiplier **`1.00×–5.00×`** (`100–500`), daily threshold up to **`1,440 min`**, weekly threshold up to **`10,080 min`**, max **40 chars** per field. **12 named refusals** (`empty`, `tooLong`, `noRows`, `tooManyRows`, `badRate`, `badThreshold`, `badMultiplier`, `missingPair`, `badTime`, `negativeSpan`, `badBreak`, `overBreak`).
- **Storage & Privacy Boundary:** Ephemeral RAM only; zero uploads; exports as `ahatools-time-card-calculator.txt`.
- **Device Compatibility:** Full support across desktop and mobile browsers.
