# German Electricity Demand Through the Working Week

One runnable notebook (`Vinodh_ElectricityForecast.ipynb`) that models and forecasts German
electricity demand (Open Power System Data, country code `DE`, 2015 to October
2020) through a working-week lens: the target is the **weekday-only weekly
mean** — the average of the hourly load in GW over Monday–Friday hours within
each Sunday-anchored week, with weekend hours excluded. This is the
business-load component a supplier contracts for, freed of the weekend dip
that flattens a full-week average.

## Aim

Compare four benchmark forecasts, a SARIMA model, a SARIMAX model conditioned
on Berlin temperature, two feature-based tree ensembles and an hourly LSTM on
the same final 104-week (two-year) test window, and judge every model against
the seasonal naive benchmark. A dedicated pair of diagnostics measures the
weekday-versus-weekend demand contrast and the behaviour of holiday weeks,
which hit this lens hardest because German public holidays fall on weekdays.

## Data

- Load: OPSD 60-minute file (`time_series_60min_singleindex.csv`), column
  `DE_load_actual_entsoe_transparency`. Downloaded automatically by the
  notebook when not present next to it.
- Temperature: daily Berlin means from the Open-Meteo archive API, cached to
  `berlin_daily_temperature.csv`, with a clearly labelled deterministic
  fallback if both the API and the cache are unavailable.

## Pipeline

1. Slice from 2015-01-01 on the UTC index first, then convert to
   Europe/Berlin, interpolate short gaps, convert MW to GW.
2. Weekly target `wd_week` = mean of Monday–Friday hourly GW per `W` (Sunday)
   week; weeks holding fewer than 110 of the ~120 weekday hours are dropped so
   partial boundary weeks cannot distort the level. A plain daily-mean series
   `all_day` is kept for EDA, and the full hourly series `hr_full` feeds the
   LSTM.
3. Time-ordered split: the final 104 weeks are the test window; everything
   before is training.

## How to run

Open the notebook in Google Colab (or any Jupyter with the packages in
`requirements.txt`) and use *Runtime → Run all*. All paths are relative and
every stochastic component is seeded. `FAST = False` is the submission
setting: the full SARIMA grid (p ∈ [0,6], d ∈ [0,2], q ∈ [0,6] against a
seasonal block (1,1,1)[52], selected by AIC) is screened in parallel across
all cores with a live fit counter and ETA, and the winning order is refit
with full default settings before any diagnostics or forecasting.

## Models

| Topic | Model |
|---|---|
| 2 | Mean, naive, seasonal naive, drift |
| 3 | SARIMA, full AIC grid, residual ACF/histogram/Ljung-Box, 95% intervals |
| 4 | SARIMAX + weekday Berlin temperature (mean, HDD base 14.0, CDD base 22.0) — conditional forecast |
| 5 | Bagged decision trees (primary) and ExtraTrees (secondary), recursive 104-week rollout, feature importances |
| 6 | Hourly LSTM (168-hour look-back), sweep over units {32,64} × dropout {0.1,0.2} × lr 6e-4, genuine free-run rollout aggregated with the same weekday-only weekly mean |

## Evaluation

MAE, RMSE, MASE and Bias on the shared test window; MASE ratio against
seasonal naive; regime diagnostics (festive ISO weeks 52/1/2, five hottest and
five coldest test weeks, holiday-week versus plain-week error); pre-2020
versus 2020 split.

## Leakage policy

Every lag and rolling feature is built from shifted values only; the tree
rollout feeds its own predictions back rather than reading test actuals; LSTM
scaling statistics come from the training portion only and its rollout is a
free run. Realised test-window temperature is used deliberately in SARIMAX and
the result is labelled a conditional forecast, because temperature is not
known at the forecast origin.

## Outputs

A full run writes `outputs/figures/master_forecast_comparison.png`,
`outputs/forecasts/all_forecasts.csv` and `outputs/metrics/model_comparison.csv`.

## Files

- `Vinodh_ElectricityForecast.ipynb` — the complete analysis, Topics 1–9
- `README.md` — this file
- `requirements.txt` — plain package list
- `berlin_daily_temperature.csv` — small temperature cache (written on first run)
