## Benchmarks

```bash
uv run python -m benchmarks.run --demo
uv run python -m benchmarks.run_all
uv run python -m benchmarks.performance
```

The full command downloads versioned, checksum-verified data to `data/` and writes reproducible outputs to `results/`. Experiments compare seasonal naive, calendar-free regression, sktime HolidayFeatures and HoliCast HolidayDistance on German electricity load, Turkish electricity supply and a seeded synthetic series.

<div align="center">
  <img src="https://raw.githubusercontent.com/ahmershahdev/holicast/main/docs/assets/germany-mae.svg" alt="German electricity load mean absolute error by model and holiday category" width="720">
</div>

The German backtest shows lower holiday and near-holiday error for HoliCast than the indicator baseline. Seasonal naive performs best on normal German days and across the Turkish evaluation categories. See the [benchmark report](https://github.com/ahmershahdev/holicast/blob/main/docs/benchmarks.md) for sample sizes, calibration and limitations and [data sources](https://github.com/ahmershahdev/holicast/blob/main/docs/data.md) for licences and publication dates.

## Evaluation stages

```mermaid
flowchart TD
    A[Versioned dataset] --> B[Checksum verification]
    B --> C[Local civil day aggregation]
    C --> D[Expanding training windows]
    D --> E[Select calendar records known at origin]
    E --> F[Fit and predict for each baseline]
    F --> G[Group error by final holiday category]
    G --> H[Metrics CSV and MAE figure]
```

See [data source licences](https://github.com/ahmershahdev/holicast/blob/main/docs/data.md), [benchmark report](https://github.com/ahmershahdev/holicast/blob/main/docs/benchmarks.md), and [reproduction scripts](https://github.com/ahmershahdev/holicast/blob/main/benchmarks/).
