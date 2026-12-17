## Technology stack

| Area | Technologies |
| --- | --- |
| Forecasting | Python, sktime, skpro, scikit-base, scikit-learn, statsmodels |
| Calendars and data | pandas, NumPy, holidays, hijridate, exchange-calendars |
| Reproducibility | uv, Hatchling, SHA-256, filelock |
| Testing | pytest, Hypothesis, Ruff, mypy, Node.js test runner |
| Documentation | MkDocs, semantic HTML, CSS, SVG, service worker |
| Delivery | GitHub Actions, Netlify edge functions |

The [locked dependency set](https://github.com/ahmershahdev/holicast/blob/main/uv.lock) makes local and CI environments reproducible. Package metadata and support ranges are in [pyproject.toml](https://github.com/ahmershahdev/holicast/blob/main/pyproject.toml).
