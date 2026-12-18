[← Back to README](../../README.md) · [Architecture: Determinism & Arithmetic](../architecture/determinism-arithmetic.md)

# Date, Time & Calendar Tools (`datetime` — 8 Tools)

All 8 calendar, business-day, lunar, world-time, epoch, and duration tools compute strictly in pure integer calendar/epoch arithmetic (`lib/datetime/*`), isolating clock lookups cleanly from computation so every result stays deterministic and verifiable.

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
