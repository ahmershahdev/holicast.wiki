<div align="center">
  <img src="https://raw.githubusercontent.com/ahmershahdev/holicast/main/docs/assets/mark.svg" width="100" height="100" alt="HoliCast logo">
  <h1>HoliCast</h1>
  <p><strong>Forecast the dates that move.</strong></p>
  <p>Calendar-aware forecasting research for moving holidays and uncertain dates.</p>
  <p><a href="https://github.com/ahmershahdev/holicast">Repository</a> · <a href="https://holicast.ahmershah.dev/">Documentation</a> · <a href="Getting-Started">Getting started</a></p>
  <img src="https://raw.githubusercontent.com/ahmershahdev/holicast/main/docs/assets/desktop-preview.png" width="820" alt="HoliCast documentation homepage">
</div>

## Project handbook

| Page | Contents |
| --- | --- |
| [Getting Started](Getting-Started) | Install from source, API examples, and first forecast features |
| [Architecture](Architecture) | Component flow, scenario sequence, and logical ER diagram |
| [Technology Stack](Technology-Stack) | Python, forecasting, reproducibility, documentation, testing |
| [Benchmarks and Data](Benchmarks-and-Data) | Evaluation workflow, results, data licences and limitations |
| [Development Workflow](Development-Workflow) | Local checks, pull requests, CI and trusted publishing |
| [Documentation and Security](Documentation-and-Security) | Desktop and mobile screens, offline fallback, CSP and cache policy |
| [Roadmap](Roadmap) | Milestones, release status and citation |

## Overview

HoliCast adds reusable, sktime-compatible holiday features to existing forecasting models. Ramadan changes demand over a month, Eid can shift with local moon sightings, and market holidays can close an exchange for several consecutive days. Forecasting around these events requires features for periods and the information available at each forecast origin.

This open-source research project supports the European Summer of Code portfolio. It includes point-in-time calendar observations, stable feature columns, uncertainty scenarios and reproducible evaluation. The library is in development preview and can be installed from source.

## Features

| Component | Purpose |
| --- | --- |
| `HolidayDistance` | Distance to previous and upcoming holidays with a bounded window. |
| `BridgeDays` | Working days between holidays and weekends. |
| `RamadanPhase` | Features for the start, middle, last ten days and Eid. |
| `MarketClosure` | Exchange closures, shortened sessions and reopening days. |
| `UncertainHoliday` | Candidate dates and probabilities from historical revisions known at the forecast cutoff. |
| `ScenarioForecaster` | Weighted skpro mixture of scenario-conditional forecasts. |
| `partial_pool` | Shrink sparse holiday effects toward a shared group mean. |

Feature columns stay fixed across fit and transform. Historical evaluation accepts dated calendar records to prevent future confirmations from leaking into features.

Maintained by [Ahmer Shah](https://ahmershah.dev) · [support@ahmershah.dev](mailto:support@ahmershah.dev).
