# Uber Express POOL — Should We Wait 5 Minutes?

**Analysis of a Boston switchback experiment (126 three-hour windows, both wait-time policies) to answer one question: do the cost savings of a 5-minute wait justify the riders it loses?**

MSc Business Analytics coursework (Bayes Business School, City, University of London). Analysis and write-up are the group's; the dataset is not redistributed (see [`data/README.md`](data/README.md)).

---

## TL;DR

- **Demand did not fall** when waits went from 2 to 5 minutes (total requests p = .29; regression p = .72). The feared demand collapse did not happen.
- **Cancellations rose, and only there does the treatment hurt consistently** (p < .001; and *more* during commute hours, β = 0.0090, p < .001).
- **Riders substituted toward POOL and away from Express** (pool share up, Express share down, both p < .001) — the longer wait made Express feel like the inferior product, not the cheaper one.
- Matching got **better in quality, worse in quantity**: double-match rate up (p < .001), overall match rate down (p < .001).
- **The cost win is at the trip level only.** Driver payout per trip fell by ~$0.38 (p < .001) while **cost per rider did not move** (p = .87) — the savings come from packing cars, and they are consumed by the riders the policy loses.
- A random forest confirms the hierarchy: **commute** (permutation importance 0.64) dominates cancellations, **treatment** is second (0.22), hour-of-day barely matters (~0).
- **Recommendation: keep the 2-minute wait through the 12-city launch experiment, then run a dedicated wait-time experiment.** Do not break the five-week freeze. A commute-only 5-minute policy is the most promising variant, but it cannot be evaluated inside the current experiment.

---

## The decision

In March 2018 Uber was midway through a 12-city Express POOL launch experiment (2-minute waits, five-week data freeze) when Boston switchback results suggested **5-minute waits cut costs per ride** — and also pushed cancellations up. The team had to weigh three things that do not point the same way:

| Priority | What the data says |
|---|---|
| **Customer experience** | Cancellations rise with wait time; riders dislike waiting. |
| **Unit economics** | Cost per trip falls; but see below — per rider it does not. |
| **Experimental integrity** | Breaking a freeze mid-flight contaminates the only clean baseline Uber gets. |

## Data

| | |
|---|---|
| Rows | **126** three-hour windows |
| Columns | **11** raw → **~25** engineered |
| Design | **Switchback**: algorithm alternates between 2-minute (control) and 5-minute (treatment) waits every 160 minutes, Boston, 19 Feb – 5 Mar 2018 |
| Raw fields | `city_id`, `period_start`, `wait_time`, `treat` (bool), `commute` (bool), `trips_pool`, `trips_express`, `rider_cancellations`, `total_driver_payout`, `total_matches`, `total_double_matches` |
| Missing values | none |
| Duplicates | none |

**Engineering, in five families:** demand (`total_requests`, `total_shared_trips`), matching efficiency (`double_match_rate`, `overall_match_rate`), customer experience (`cancellation_rate`), product mix (`pool_share`, `express_share`), operational and cost efficiency (`occupancy_per_trip`, `occupied_seats_per_min`, `driver_payout_per_trip`, `driver_cost_per_rider`), plus hour and commute structure.

## Method

1. **EDA by policy, segment and hour** — requests, shared trips, cancellations, product mix, matching, cost (see [`figures/`](figures)).
2. **Segment definition** — non-rush weekday, non-rush weekend, rush weekday, plus commute flags, so treatment effects are not averaged over incompatible conditions.
3. **Six hypotheses, tested twice** — t-tests per segment, then OLS regressions with time and interaction terms. A hypothesis only counted as supported when both agreed.
4. **Tree-based robustness** — random forest on cancellation rate with permutation importance, to check whether the regression's "hour effects" were real or an artefact of commute structure.

![Requests, trips and cancellations over the day](figures/01_requests_trips_cancellations.png)

## Results

**Hypothesis scoreboard** (t-test + regression consensus):

| Hypothesis | Verdict | Evidence |
|---|---|---|
| H1 — demand falls | **Not supported** | requests p = .29 (test), p = .72 (regression) |
| H2 — experience worsens | **Supported** | cancellation rate up, p < .001; larger in commute |
| H3 — riders shift to POOL | **Supported** | pool share ↑, Express share ↓, both p < .001 |
| H4 — match quality ↑, match frequency ↓ | **Supported** | double-match ↑, overall match ↓, both p < .001 |
| H5 — operational efficiency falls | **Partially supported** | seats/min flat (p = .51), occupancy/trip ↓ (p = .03) |
| H6 — trip cost ↓, rider cost flat | **Supported** | payout/trip ↓ (p < .001), cost/rider p = .87 |

![POOL vs Express share](figures/02_pool_vs_express_share.png)

![Matching and occupancy by segment](figures/03_efficiency_grid.png)

The cost result is the one that decides the case — and it is smaller than it looks:

![Cost per trip vs cost per rider](figures/04_cost_per_trip_vs_rider.png)

![Cost over the day by segment](figures/05_cost_over_day.png)

| | 2-min (control) | 5-min (treatment) | Change |
|---|---|---|---|
| Cost per trip | $7.36 | $6.99 | **−$0.38** |
| Cost per rider | $11.35 (median) | $11.30 (median) | **≈ 0** |
| Trips (back-of-envelope) | 3,967 | 3,880 | −87 |

**Back-of-envelope on the policy choice.** Cost saving × trips is positive for 5-minute-everywhere, but it shrinks fast as the assumed value of a lost trip rises; the **commute-only hybrid goes net negative**, because the per-trip saving collapses to $0.04 while it still loses riders. Profitability here is entirely a bet on how much a lost rider is worth.

![Feature importance for cancellations](figures/06_feature_importance.png)

The random-forest check matters: regression suggested strong hour-of-day effects, but once **commute** is in the model, hourly features contribute ~0. So the honest reading is *commute structure drives cancellations, time-of-day does not* — and the treatment effect is second-order to it.

## Recommendation

1. **Keep the 2-minute wait for the remainder of the 12-city experiment.** Uber gets one clean baseline; contaminating it trades a certain, reusable answer for a marginal cost gain.
2. **Finish, then read the result** — demand, substitution, market-level impact under clean conditions.
3. **Fix the measurement gap** before optimising: revenue, take rate, contribution margin, and experience measures beyond cancellations (retention, satisfaction).
4. **Run a dedicated wait-time experiment** afterwards: 2 / 5 / commute-targeted arms, powered to detect the cancellation effect.
5. **Then** revisit product positioning and pricing of Express versus POOL — the substitution we measured suggests Express needs a value story, not just a cost story.

## Limitations

- **No revenue, no profit.** Only `total_driver_payout` is observed, so profitability is inferred from a cost proxy plus assumptions.
- **Cancellations are the only experience signal** — no satisfaction, retention or brand-perception data, and short-term cancellations may overstate long-run churn.
- **Boston in winter, 2018.** Weather, a single city, and one moment in time; nothing guarantees other cities respond the same way to walking and waiting.
- **Switchback windows are not independent** — adjacent three-hour windows share demand conditions, which makes the standard errors in the OLS optimistic.
- **The back-of-envelope is a scenario, not an estimate** — its output is sensitive to the value of a lost trip, which the data cannot pin down.

## Where I would take it next

1. **Cluster-robust or block-bootstrap standard errors** at the switchback-window level, since windows are serially correlated.
2. **Estimate the value of a lost trip** from the substitution and cancellation behaviour, so the back-of-envelope stops being a guess.
3. **Power the follow-up experiment properly** — the cancellation effect is real but small, and the current design would miss it in a shorter run.
4. **Model the commute interaction directly** as a policy variable (5 minutes only when commute = 1), which is the variant the analysis actually points to.

## Repository structure

```
uber-express-pool-business-analytics/
├── notebook/
│   └── Uber_analysis.ipynb    # full analysis, outputs included
├── figures/                   # key charts exported for this README
├── data/
│   └── README.md              # dataset schema + access notes (raw file not committed)
└── README.md
```

## Running it

```bash
pip install pandas numpy scikit-learn statsmodels matplotlib seaborn openpyxl jupyterlab
# place the workbook at data/data_uber.xlsx (sheet: "Switchbacks")
jupyter lab notebook/Uber_analysis.ipynb
```

The raw workbook is not in this repository — see [`data/README.md`](data/README.md).

## Credits

Group coursework for the MSc Business Analytics programme, Bayes Business School (City, University of London). The Express POOL case and dataset come from the course material.

*Maintainer's note: add one line here stating your own contribution before publishing.*
