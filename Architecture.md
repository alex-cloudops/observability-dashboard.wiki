# Architecture

## Overview

`observability-dashboard` is built on a four-stage aggregation and transformation pipeline. Data from four independent repositories flows through a single path — aggregate, transform, summarize, export. The result is a unified ecosystem health view with multiple output formats ready for human operators and business intelligence tools alike.

---

## System Diagram
```
┌─────────────────────────────────────────────────────────────────────┐
│                      observability-dashboard                         │
│                                                                       │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │                    Data Sources                               │   │
│  │                                                               │   │
│  │  cloud-telemetry-agent    → CPU, memory, disk metrics        │   │
│  │  synthetic-uptime-monitor → Uptime, response times           │   │
│  │  incident-alert-pipeline  → Incident records, severity       │   │
│  │  log-intelligence-engine  → Error rates, health status       │   │
│  └──────────────────────────────────────────────────────────────┘   │
│                              │                                        │
│                              ▼                                        │
│                    ┌──────────────────┐                              │
│                    │  aggregator.py   │  Load & merge all sources    │
│                    └──────────────────┘                              │
│                              │                                        │
│                              ▼                                        │
│                    ┌──────────────────┐                              │
│                    │ transformer.py   │  Normalize & score           │
│                    └──────────────────┘                              │
│                              │                                        │
│                              ▼                                        │
│                    ┌──────────────────┐                              │
│                    │   summary.py     │  Ecosystem health scoring    │
│                    └──────────────────┘                              │
│                              │                                        │
│                              ▼                                        │
│                    ┌──────────────────┐                              │
│                    │   exporter.py    │  Multi-format exports        │
│                    └──────────────────┘                              │
│                              │                                        │
│              ┌───────────────┼───────────────┐                      │
│              ▼               ▼               ▼                       │
│   dashboard_summary.json  export.csv  powerbi_dataset.json          │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Component Breakdown

### `aggregator.py`
The data ingestion layer. Loads data from all four portfolio repositories — either from live data files placed in `data/` or from built-in sample data that mirrors real portfolio output.

**Loads:**
- `data/telemetry.json` — from `cloud-telemetry-agent`
- `data/uptime.json` — from `synthetic-uptime-monitor`
- `data/incidents.json` — from `incident-alert-pipeline`
- `data/log_intelligence.json` — from `log-intelligence-engine`

**Key behavior:** Falls back to realistic sample data if live files are not present — enabling the dashboard to run standalone without requiring all four repos to be active.

---

### `transformer.py`
The normalization layer. Converts raw repository data into a consistent, dashboard-ready format. Each source has a dedicated transformation function.

**Transforms:**
- Telemetry → flat metric values + health status score
- Uptime → availability percentages + target-level status
- Incidents → severity counts + open/closed breakdown
- Log Intelligence → error rates + health status

**Health scoring per component:**
| Status | Condition |
|---|---|
| `HEALTHY` | All metrics within normal parameters |
| `DEGRADED` | One or more metrics above warning threshold |
| `CRITICAL` | One or more metrics above critical threshold |

---

### `summary.py`
The intelligence layer. Evaluates all transformed component health scores and calculates an overall ecosystem health status — the single most important number in the dashboard.

**Ecosystem health logic:**
- Any CRITICAL component → ecosystem is CRITICAL
- Any DEGRADED component → ecosystem is DEGRADED
- Any open CRITICAL incidents → ecosystem is CRITICAL
- All components HEALTHY + no critical incidents → ecosystem is HEALTHY

**Also generates:**
- Consolidated key metrics view
- Incident summary with severity breakdown
- Component health grid

---

### `exporter.py`
The output layer. Takes the final summary and transformed data and exports three artifacts on every run.

**Exports:**

**`dashboard_summary.json`**
Full structured JSON summary — overall health, component scores, key metrics, incident counts. Ideal for programmatic consumption or API integration.

**`dashboard_export.csv`**
Flat CSV with one row per metric — timestamp, source, metric name, value, unit, status. Ideal for spreadsheet analysis and quick data exploration.

**`powerbi_dataset.json`**
Structured JSON dataset designed for direct import into Power BI Desktop. Pre-organized by data domain — telemetry, uptime, incidents, log intelligence — for immediate visualization without additional transformation.

---

### `config/sources.json`
The source registry. Defines all data sources and their file paths — enabling sources to be added, removed, or disabled without touching any code.

---

### `config/config.ini`
Single source of truth for all dashboard behavior — source file paths, export paths, AWS configuration, logging settings.

---

## Data Flow
```
1. main.py initializes the pipeline
2. aggregator.py loads data from all four source files
3. Falls back to sample data for any missing source
4. transformer.py normalizes each source into dashboard format
5. summary.py scores each component and calculates ecosystem health
6. exporter.py writes JSON summary, CSV, and Power BI dataset
7. Terminal dashboard printed with health icons and key metrics
8. All exports available in exports/ directory
```

---

## Health Scoring Model
```
Component Scores:
  telemetry_health   = HEALTHY | DEGRADED | CRITICAL
  uptime_health      = HEALTHY | DEGRADED | CRITICAL
  log_health         = HEALTHY | DEGRADED | CRITICAL
  critical_incidents = count of open CRITICAL incidents

Ecosystem Score:
  if ANY component = CRITICAL → CRITICAL
  if ANY component = DEGRADED → DEGRADED
  if critical_incidents > 0   → CRITICAL
  else                        → HEALTHY
```

---

## Design Principles

- **Single Pane of Glass** — One view across the entire ecosystem
- **Source Agnostic** — Any data source can be added via config
- **Graceful Degradation** — Runs standalone with sample data
- **Power BI Ready** — Exports structured for immediate BI consumption
- **Config-Driven** — All sources and paths controlled via config files
- **Extensible** — New data sources added without touching pipeline code