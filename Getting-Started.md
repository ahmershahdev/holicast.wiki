## Getting started

```bash
git clone https://github.com/ahmershahdev/holicast.git
cd holicast
uv sync --locked --extra dev
```

Alternatively, install from the checkout with `python -m pip install -e ".[dev]"`.

```python
import pandas as pd
from holicast import HolidayDistance, RamadanPhase

X = pd.DataFrame(
    {"load": 0.0},
    index=pd.date_range("2025-03-01", periods=45, freq="D"),
)
distances = HolidayDistance(country="PK", window=7).fit_transform(X)
phases = RamadanPhase().fit_transform(X)
```

Use a datetime or period index, with a local timezone for hourly data. For historical runs, supply calendar observations and a forecast cutoff. See the [getting-started guide](https://github.com/ahmershahdev/holicast/blob/main/docs/guide.md) and [API reference](https://github.com/ahmershahdev/holicast/blob/main/docs/api.md).

## Additional examples

- [Calendar features and forecasting pipelines](https://github.com/ahmershahdev/holicast/blob/main/docs/guide.md)
- [Estimator parameters and output columns](https://github.com/ahmershahdev/holicast/blob/main/docs/api.md)
- [Scenario weights and cutoff behavior](https://github.com/ahmershahdev/holicast/blob/main/holicast/uncertainty.py)
