# Usage Guide

## Running the Dashboard

Ensure your virtual environment is active before running.
```bash
python main.py
```

---

## Understanding the Output

The dashboard prints a real-time pipeline progress summary followed by the full ecosystem health view.

### Sample Output — Full Run
```
============================================================
  OBSERVABILITY DASHBOARD
============================================================

📥 Aggregating data sources...
  Aggregating data sources...
    ✅ Telemetry data loaded
    ✅ Uptime data loaded
    ✅ Incidents data loaded
    ✅ Log intelligence data loaded

⚙️  Transforming data...
  Transforming data...
    ✅ All sources transformed

📊 Generating ecosystem summary...

📤 Exporting outputs...
  Exporting outputs...
    ✅ Summary exported → exports/dashboard_summary.json
    ✅ CSV exported → exports/dashboard_export.csv
    ✅ Power BI dataset exported → exports/powerbi_dataset.json

============================================================
  🚨 ECOSYSTEM HEALTH: CRITICAL
============================================================

  📊 Component Health:
    Telemetry    : ✅ HEALTHY
    Uptime       : ⚠️ DEGRADED
    Log Intel    : ✅ HEALTHY

  📈 Key Metrics:
    CPU          : 8.5%
    Memory       : 87.0%
    Disk         : 17.9%
    Uptime       : 80.0%
    Avg Response : 353.9ms
    Log Errors   : 0.17%

  🚨 Incidents:
    Open         : 5
    Critical     : 3
    High         : 1
    Medium       : 1
    Total        : 5

============================================================
  Exports available in /exports:
    → dashboard_summary.json  — Full JSON summary
    → dashboard_export.csv    — Power BI ready CSV
    → powerbi_dataset.json    — Power BI JSON dataset
============================================================
```

---

## Understanding Ecosystem Health

### Health Status Icons

| Icon | Status | Meaning |
|---|---|---|
| ✅ | HEALTHY | All metrics within normal parameters |
| ⚠️ | DEGRADED | One or more metrics above warning threshold |
| 🚨 | CRITICAL | Immediate attention required |

### What Drives CRITICAL Status

The ecosystem health is CRITICAL when ANY of the following are true:
- A component health score is CRITICAL
- One or more CRITICAL severity incidents are open
- Disk usage exceeds 95%
- An endpoint is completely unreachable

### What Drives DEGRADED Status

The ecosystem health is DEGRADED when ANY of the following are true:
- A component health score is DEGRADED
- Uptime drops below 100%
- Memory or CPU exceeds warning threshold
- Log error rate exceeds warning threshold

---

## Reading the Export Files

### `exports/dashboard_summary.json`

Full structured JSON summary of the entire ecosystem:
```json
{
    "generated_at": "2026-03-08T20:00:00+00:00",
    "overall_health": "CRITICAL",
    "ecosystem": {
        "telemetry_health": "HEALTHY",
        "uptime_health": "DEGRADED",
        "log_health": "HEALTHY",
        "open_incidents": 5,
        "critical_incidents": 3
    },
    "metrics": {
        "cpu_percent": 8.5,
        "memory_percent": 87.0,
        "disk_percent": 17.9,
        "uptime_percent": 80.0,
        "avg_response_time_ms": 353.9,
        "log_error_rate": 0.17
    },
    "incidents": {
        "total": 5,
        "open": 5,
        "closed": 0,
        "by_severity": {
            "CRITICAL": 3,
            "HIGH": 1,
            "MEDIUM": 1,
            "LOW": 0
        }
    }
}
```

---

### `exports/dashboard_export.csv`

Flat CSV with one row per metric — ideal for spreadsheet analysis:
```
timestamp,source,metric,value,unit,status
2026-03-08T20:00:00+00:00,cloud-telemetry-agent,cpu_percent,8.5,Percent,HEALTHY
2026-03-08T20:00:00+00:00,cloud-telemetry-agent,memory_percent,87.0,Percent,HEALTHY
2026-03-08T20:00:00+00:00,synthetic-uptime-monitor,Google,210.5,Milliseconds,UP
2026-03-08T20:00:00+00:00,synthetic-uptime-monitor,HTTPBin Simulated Failure,0,Milliseconds,DOWN
2026-03-08T20:00:00+00:00,incident-alert-pipeline,open_incidents,5,Count,OPEN
2026-03-08T20:00:00+00:00,log-intelligence-engine,error_rate,0.17,Percent,HEALTHY
```

---

### `exports/powerbi_dataset.json`

Pre-structured JSON dataset for direct Power BI import:
```json
{
    "dataset_name": "CloudOps Observability Dashboard",
    "generated_at": "2026-03-08T20:00:00+00:00",
    "overall_health": "CRITICAL",
    "telemetry": { ... },
    "uptime": { ... },
    "incidents": { ... },
    "log_intelligence": { ... }
}
```

---

## Importing into Power BI

1. Open **Power BI Desktop**
2. Click **Get Data** → **JSON**
3. Select `exports/powerbi_dataset.json`
4. Click **Open** → **Load**
5. In the **Fields** pane you will see four data domains:
   - `telemetry`
   - `uptime`
   - `incidents`
   - `log_intelligence`
6. Build visualizations using pre-structured fields

### Recommended Visualizations

| Visualization | Data Source | Fields |
|---|---|---|
| Gauge — CPU | telemetry | `cpu_percent` |
| Gauge — Memory | telemetry | `memory_percent` |
| Gauge — Disk | telemetry | `disk_percent` |
| KPI — Uptime % | uptime | `uptime_percent` |
| KPI — Avg Response | uptime | `avg_response_time_ms` |
| Bar Chart — Incidents by Severity | incidents | `critical`, `high`, `medium`, `low` |
| Card — Open Incidents | incidents | `open` |
| Card — Overall Health | summary | `overall_health` |
| Table — Target Status | uptime | `targets` |

---

## Running with Live Data

To populate the dashboard with real data from your portfolio:

1. Run `cloud-telemetry-agent` and save output to `data/telemetry.json`
2. Copy `synthetic-uptime-monitor/logs/report.json` → `data/uptime.json`
3. Copy `incident-alert-pipeline/data/incidents.json` → `data/incidents.json`
4. Copy `log-intelligence-engine/logs/output/report.json` → `data/log_intelligence.json`
5. Run the dashboard:
```bash
   python main.py
```

The aggregator automatically uses live files when present.