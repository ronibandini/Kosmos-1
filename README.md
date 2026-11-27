# Kosmos-1 Y2K Date Converter

> **Also available as an Android app:** [android/](android/README.md) — a native
> converter that prepopulates the date of interest with today. Install the
> included [kosmos1-converter.apk](android/kosmos1-converter.apk) on Android 8+.
> Same 21,252-day algorithm, verified against this web converter.

<img width="692" height="812" alt="Kosmos1" src="https://github.com/user-attachments/assets/35e2e5a8-eabf-4253-bc46-539a75beea64" />


[https://ronibandini.github.io/Kosmos-1/](https://ronibandini.github.io/Kosmos-1/)

A dependency-free web utility for converting a **birth date + date of interest** into the two dates that can be entered into the original **Kosmos-1 Biorhythm Computer and Calculator**.

## How it works

The three Kosmos cycles are 23, 28 and 33 days.

**23 × 28 × 33 = 21,252 days**

The converter subtracts complete 21,252-day periods from **both dates simultaneously** until both dates fit inside the Kosmos-1's 1901–1999 two-digit-year range.

Both dates must be shifted together. Converting them independently can make the target date earlier than the birth date and produce the wrong interval.

Because both dates are shifted by exactly the same number of days, their elapsed interval is preserved. Since 21,252 is also divisible by 7, the weekday is preserved.

### Example

Birth date:

**June 17, 1974**

Date of interest:

**October 8, 2026**

The converter returns:

```text
Birth: 04 10 16
Date:  08 01 68
```

Enter those two dates into the Kosmos-1.

