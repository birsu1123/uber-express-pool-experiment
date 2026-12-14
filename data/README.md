# Data

The raw workbook (`uber_data.xlsx`, sheet **`Switchbacks`**) comes from the course case study and is **not published in this repository** — it is listed in `.gitignore` and removed from version control. It remains in this folder locally so the notebook runs.

## Schema

`data/data_uber.xlsx`, sheet `Switchbacks` — **126 rows × 11 columns**, no missing values, no duplicates.

| Column | Type | Notes |
|---|---|---|
| `city_id` | text | Boston (single-city switchback experiment) |
| `period_start` | datetime | start of the three-hour window; 19 Feb – 5 Mar 2018 |
| `wait_time` | text | `2 mins` (control) / `5 mins` (treatment) |
| `treat` | bool | 1 = 5-minute policy |
| `commute` | bool | rush/commute window flag |
| `trips_pool` | int | UberPOOL trips in window |
| `trips_express` | int | Express POOL trips in window |
| `rider_cancellations` | int | rider-initiated cancellations |
| `total_driver_payout` | float | total driver payout, USD (cost proxy) |
| `total_matches` | int | matches formed |
| `total_double_matches` | int | matches with three riders |

**Design:** switchback — the matching algorithm alternates between 2-minute and 5-minute waits every **160 minutes**, so treatment and control are interleaved within the same days and cities rather than split by time.

## Engineered variables

| Family | Variables |
|---|---|
| Demand | `total_requests`, `total_shared_trips` |
| Matching efficiency | `double_match_rate`, `overall_match_rate` |
| Customer experience | `cancellation_rate` |
| Product mix | `pool_share`, `express_share` |
| Operational efficiency | `occupancy_per_trip`, `occupied_seats_per_min` |
| Cost efficiency | `driver_payout_per_trip`, `driver_cost_per_rider` |
| Time / structure | `hour`, `commute` |

## Getting it back

A fresh clone will not contain the workbook. Request it from the course material (`uber_data.xlsx`) and place it at:

```
data/data_uber.xlsx     # sheet name: "Switchbacks"
```

Do not commit it: `.gitignore` blocks `data/*.xlsx` and `data/*.csv`, and only this README is tracked under `data/`.

## Ethics / sensitivity

Real (anonymised) marketplace operations data from a live Uber experiment. Even at window-aggregate level, treat it as commercially sensitive: no re-publication, no attempt to attribute figures to individual drivers or riders.
