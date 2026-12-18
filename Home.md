<div align="center">
  <img src="https://raw.githubusercontent.com/ahmershahdev/holicast/main/docs/assets/mark.svg" width="100" height="100" alt="HoliCast logo">
  <h1>HoliCast</h1>
  <p><strong>Forecast the dates that move.</strong></p>
  <p>Calendar-aware forecasting research for moving holidays and uncertain dates.</p>
  <p><a href="https://github.com/ahmershahdev/holicast">Repository</a> · <a href="https://holicast.ahmershah.dev/">Documentation</a> · <a href="Getting-Started">Getting started</a> · <a href="https://github.com/ahmershahdev/holicast/releases/tag/v0.1.0">v0.1.0 preview</a></p>
</div>

## Screenshots

<table align="center">
  <tr>
    <td align="center" width="50%"><img src="https://raw.githubusercontent.com/ahmershahdev/holicast/main/docs/assets/desktop-preview.png" alt="Desktop documentation homepage" width="420"><br><strong>Desktop</strong></td>
    <td align="center" width="50%"><img src="https://raw.githubusercontent.com/ahmershahdev/holicast/main/docs/assets/mobile-preview.png" alt="Mobile documentation homepage" width="150"><br><strong>Mobile</strong></td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="https://raw.githubusercontent.com/ahmershahdev/holicast/main/docs/assets/404-preview.png" alt="Custom page not found screen" width="420"><br><strong>404 recovery</strong></td>
    <td align="center" width="50%"><img src="https://raw.githubusercontent.com/ahmershahdev/holicast/main/docs/assets/offline-preview.png" alt="Offline connection recovery screen" width="420"><br><strong>Offline recovery</strong></td>
  </tr>
</table>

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

## Source mirrors

[GitLab](https://gitlab.com/ahmershahdev/holicast) · [Bitbucket](https://bitbucket.org/ahmershahdev/holicast) · [Codeberg](https://codeberg.org/ahmershahdev/holicast)

GitHub is the canonical source and release archive. The mirrors preserve the final source history and v0.1.0 tag.

## Portfolio

[Project page](https://ahmershah.dev/projects/holicast) · [Narrated walkthrough (1:16)](https://ahmershah.dev/projects/holicast/walkthrough-720.mp4) · [Case study](https://ahmershah.dev/blogs/holicast-case-study-calendar-aware-forecasting) · [Technical article](https://ahmershah.dev/blogs/a-holiday-date-is-not-enough-for-a-forecast)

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
