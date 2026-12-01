---
license: cc-by-4.0
pretty_name: Nepali Calendar (Bikram Sambat) to Gregorian 2000-2090 BS (1943-2034 AD)
language:
  - en
  - ne
tags:
  - nepali-calendar
  - bikram-sambat
  - nepali-date
  - date-conversion
  - calendar
  - nepal
size_categories:
  - 10K<n<100K
configs:
  - config_name: daily
    data_files: nepali-calendar-daily.csv
  - config_name: months
    data_files: nepali-calendar-months.csv
  - config_name: years
    data_files: nepali-calendar-years.csv
---

# Nepali Calendar (Bikram Sambat) to Gregorian, 2000-2090 BS

Every day from 1 Baisakh 2000 BS (14 April 1943) to the last day of Chaitra 2090 BS (13 April 2034) with its Gregorian (AD) date. Also included: the length of every Nepali month and year, and the AD date of each Nepali New Year (1 Baisakh). Month names are given in English and Nepali (बैशाख, जेठ, असार ...).

The data comes from the same code as the free [Date Converter on ToolWix](https://toolwix.com/date-converter/), which converts dates between the Gregorian, Nepali, Hijri, Hebrew, Persian and Indian national calendars.

## Key figures

| BS year | Nepali New Year (1 Baisakh) | Days in year |
|---|---|---|
| 2081 | Saturday 13 April 2024 | 366 |
| 2082 | Monday 14 April 2025 | 365 |
| 2083 | Tuesday 14 April 2026 | 365 |
| 2084 | Wednesday 14 April 2027 | 366 |
| 2085 | Friday 14 April 2028 | 365 |

Nepali months are 29 to 32 days long, and the same month can have a different length from one year to the next. Of the 1,092 months in the file, 182 have 29 days, 394 have 30, 372 have 31 and 144 have 32. Years have 365 or 366 days.

## Accuracy: read before use

- Bikram Sambat month lengths do not follow a fixed formula. They come from astronomical calculation and are set when Nepal's official calendar (patro) for the year is published. Any table for future years is therefore a projection that may change when the official calendar comes out.
- The month lengths come from the table in the open-source library [nepali-date-converter](https://github.com/subeshb1/Nepali-Date) version 3.4.0 (MIT licence), which the ToolWix Date Converter uses.
- **No year has been checked against an official Nepali calendar yet**, so every row has `verified = false`. A year is marked `true` only after its 12 month lengths are compared with an official calendar for that year; the source and date will be written here.
- A Nepali day is counted from midnight to midnight here, like the Gregorian day.

## Files

| File | Rows | Contents |
|---|---|---|
| `nepali-calendar-daily.csv` | 33,238 | One row per day: AD date, weekday, BS date |
| `nepali-calendar-months.csv` | 1,092 | One row per BS month: length, first and last AD date |
| `nepali-calendar-years.csv` | 91 | One row per BS year: length, AD date of 1 Baisakh and of the last day |
| `nepali-calendar.json` | | All of the above (except the daily rows) in one nested file |

### Columns

- `ad_date`: Gregorian date, `YYYY-MM-DD`. `weekday`: its English weekday.
- `bs_date`: Nepali date, `YYYY-MM-DD` in BS numbers (for example `2083-01-01` is 1 Baisakh 2083).
- `bs_year`, `bs_month` (1 = Baisakh ... 12 = Chaitra), `bs_month_name`, `bs_day`.
- `month_name_nepali`: the month name in Devanagari.
- `days`: length of the month or year in days. `ad_start`, `ad_end`: first and last AD date of the month. `new_year_ad`: AD date of 1 Baisakh.
- `verified`: `true` only for years checked against an official Nepali calendar (none yet).

## Method

The script converts every BS date in the library's range to AD with the Date Converter's `fromNepali` function, and converts every AD date back with `toNepali`. All 33,238 days agree in both directions, every month's length matches its AD span, and consecutive years join without gaps. The script stops with an error if any of these checks fails.

## License and attribution

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may use, share and adapt the data, including commercially, if you give credit. Please credit it as:

> Source: ToolWix, [Date Converter](https://toolwix.com/date-converter/)

The month-length table comes from [nepali-date-converter](https://github.com/subeshb1/Nepali-Date) (MIT licence, copyright 2020 Subesh Bhandari).

## Updates

Regenerated when the library's table changes or a year is checked against the official calendar. To regenerate from the ToolWix repository: `node docs/datasets/nepali-calendar/generate.mjs`.

Corrections are welcome through the [ToolWix contact page](https://toolwix.com/contact/). If you have an official calendar that shows a different month length, please tell us the year and month.
