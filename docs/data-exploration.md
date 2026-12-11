# Data exploration: Carbon Intensity API

[Back to README](../README.md) · Explored 11 December 2026 · [API docs](http://docs.carbonintensity.org.uk)

## Overview

A first look at the three endpoints the pipeline uses: what each returns, and what it means for the design.

## Topics Covered

- [National intensity by date](#1-national-intensity-by-date)
- [Generation mix](#2-generation-mix)
- [Regional data](#3-regional-data)
- [What this means for the pipeline](#what-this-means-for-the-pipeline)

## 1. National intensity by date

`/intensity/date/2026-12-10`: one day, every half hour.

| Field | Meaning |
| --- | --- |
| `data` | A list of 48 half-hour entries, covering 2026-12-10T00:00Z to 2026-12-11T00:00Z |
| `from`, `to` | Start and end of the half-hour window, in UTC (the `Z`) |
| `intensity.forecast` | Predicted carbon intensity, in gCO2/kWh (grams of CO2 per kilowatt-hour) |
| `intensity.actual` | The measured value after the fact. Can be `null` for recent or future slots |
| `intensity.index` | A text band: very low, low, moderate, high or very high |

**Worth noticing:** there is one row per half hour, with a forecast and an actual side by side. That makes a natural fact table, and it means forecast accuracy can be measured.

## 2. Generation mix

`/generation`: where the power comes from right now.

| Field | Meaning |
| --- | --- |
| `data` | One object, not a list (unlike the other two endpoints) |
| `from`, `to` | The current half-hour window |
| `generationmix` | A list of `{fuel, perc}` pairs |
| `fuel` | One of 9 sources: biomass, coal, imports, gas, nuclear, other, hydro, solar, wind |
| `perc` | That fuel's percentage share of generation. The nine add up to about 100 |

**Worth noticing:** the data is in "long" format, with one row per fuel. One column per fuel needs a pivot. In the snapshot, gas was 41.3%, wind 28.1% and coal 0.

## 3. Regional data

`/regional`: broken down by region.

```
data[0]
 ├─ from, to
 └─ regions[18]
      ├─ regionid, dnoregion, shortname
      ├─ intensity {forecast, index}     ← no "actual" here
      └─ generationmix [{fuel, perc}, ...]
```

| Field | Meaning |
| --- | --- |
| `regionid` | A number from 1 to 18 |
| `shortname` | A readable name, such as "North Scotland" or "London" |
| `dnoregion` | The Distribution Network Operator, the company that runs the local grid (such as "UKPN London") |
| `intensity` | Forecast and index only. There is no actual at regional level |
| `generationmix` | The same format as `/generation`, but for that region |

**Worth noticing:**

- It is nested three levels deep: `data` → `regions` → `generationmix`. This is the hardest one to flatten.
- IDs 1 to 14 are real regions. 15 (England), 16 (Scotland), 17 (Wales) and 18 (GB) are totals of those regions. Adding them to 1 to 14 would count the same power twice.
- The regions vary a lot. In the snapshot, North Scotland was forecast at 0 ("very low"), on 100% wind.

## What this means for the pipeline

| Finding | Design decision |
| --- | --- |
| Times are in UTC | Convert to UK time in dbt, so "time of day" means clock time in summer too |
| `actual` can be `null` for recent slots | Load each day late enough for actuals to arrive, and make re-runs replace a day rather than add to it |
| Regional data has no `actual` | Measure forecast accuracy for GB as a whole only |
| Region IDs 15 to 18 are totals | Drop them in dbt, and test that only IDs 1 to 14 remain |
| Generation mix is long format | Keep it long in the raw tables; pivot in dbt if a chart needs it |
| `/regional` returns only the current half hour | **Open question:** find a regional endpoint that takes dates, for daily loads and backfills |
