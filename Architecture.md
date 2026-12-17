## Architecture

```mermaid
flowchart LR
    A["Calendar sources<br/>holidays · hijridate · exchange calendars"] --> B["Calendar observations<br/>known at cutoff"]
    B --> C["Stable sktime<br/>feature transformers"]
    B --> D["Weighted holiday<br/>date scenarios"]
    E["Historical time series"] --> F["Existing sktime forecaster"]
    C --> F
    D --> F
    F --> G["Point forecast or<br/>skpro predictive mixture"]
    G --> H["Rolling evaluation<br/>metrics and calibration"]
```

### Date uncertainty

```mermaid
sequenceDiagram
    participant O as Forecast origin
    participant C as Calendar
    participant M as Forecaster
    participant P as Predictive mixture
    O->>C: Select observations known at cutoff
    C-->>O: Candidate dates and weights
    loop Each candidate date
        O->>M: Scenario-specific features
        M-->>P: Conditional predictive distribution
    end
    P-->>O: Weighted probabilistic forecast
```

### Logical data model

These entities describe Python records and generated benchmark tables. HoliCast uses local files and in-memory objects.

```mermaid
erDiagram
    HOLIDAY_EVENT ||--o{ CALENDAR_DATE : has_observations
    HOLIDAY_EVENT ||--o{ DATE_REVISION : has_revisions
    HOLIDAY_EVENT ||--o{ SCENARIO : has_candidates
    FORECAST_ORIGIN ||--o{ PREDICTION : produces
    HOLIDAY_EVENT {
        string event_id
        string name
    }
    CALENDAR_DATE {
        date day
        string status
        date known_at
    }
    DATE_REVISION {
        date estimated
        date confirmed
        date known_at
    }
    SCENARIO {
        date day
        float weight
    }
    FORECAST_ORIGIN {
        date cutoff
    }
    PREDICTION {
        date timestamp
        string model
        float actual
        float prediction
    }
```

## Repository layout

| Path | Responsibility |
| --- | --- |
| `holicast/calendars/` | Calendar observations and publication cutoffs |
| `holicast/transformations/` | Stable sktime feature transformers |
| `holicast/uncertainty.py` | Weighted scenarios and predictive distributions |
| `holicast/pooling.py` | Shared holiday-effect estimates |
| `benchmarks/` | Versioned data, rolling backtests and reports |
| `theme/` and `docs/` | Static documentation and offline fallback |
| `netlify/edge-functions/` | Nonce CSP, rate limits and method enforcement |
