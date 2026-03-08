# Roadmap

> Planned features, enhancements, and integrations for `observability-dashboard`.

---

## Currently Implemented

| Feature | Status |
|---|---|
| Multi-source data aggregation | ✅ Complete |
| Telemetry transformation and health scoring | ✅ Complete |
| Uptime transformation and availability scoring | ✅ Complete |
| Incident severity breakdown and counting | ✅ Complete |
| Log intelligence health scoring | ✅ Complete |
| Ecosystem-wide health scoring | ✅ Complete |
| Terminal dashboard with health icons | ✅ Complete |
| JSON summary export | ✅ Complete |
| CSV flat export | ✅ Complete |
| Power BI JSON dataset export | ✅ Complete |
| Sample data fallback | ✅ Complete |
| Config-driven source registry | ✅ Complete |

---

## Near-Term

### Live Data Pipeline
Automate data collection from all four portfolio repos — eliminating the manual file copy step and enabling true real-time dashboard updates.
```
cloud-telemetry-agent    → auto-export → data/telemetry.json
synthetic-uptime-monitor → auto-export → data/uptime.json
incident-alert-pipeline  → auto-export → data/incidents.json
log-intelligence-engine  → auto-export → data/log_intelligence.json
```

---

### Historical Data Storage
Store each dashboard run as a timestamped snapshot — enabling trend analysis, health history, and before/after comparisons across time.
```
data/history/
├── snapshot-2026-03-05T060000Z.json
├── snapshot-2026-03-06T060000Z.json
└── snapshot-2026-03-07T060000Z.json
```

---

### Automated Scheduled Runs
Implement a native scheduler so the dashboard runs automatically at configurable intervals — no external Task Scheduler or cron required.

---

### Health Trend Scoring
Calculate rolling health scores across the last N snapshots — surfacing whether the ecosystem is improving, stable, or degrading over time rather than just point-in-time status.

---

## Mid-Term

### Power BI Desktop Dashboard
Build a full Power BI Desktop report connected to `exports/powerbi_dataset.json` with production-grade visualizations:

**Planned pages:**
- **Executive Summary** — Overall health, key KPIs, incident count
- **Infrastructure** — CPU, memory, disk gauges and trend lines
- **Uptime** — Target availability table, response time bars
- **Incidents** — Severity breakdown, open vs. closed, timeline
- **Log Intelligence** — Error rate trend, health status history

---

### REST API Endpoint
Expose a lightweight Flask API for real-time dashboard queries:
```
GET /api/health              # Current ecosystem health status
GET /api/summary             # Full dashboard summary
GET /api/metrics             # Key metrics snapshot
GET /api/incidents           # Current incident counts
GET /api/exports/csv         # Download latest CSV export
```

---

### Slack Health Notifications
Post ecosystem health summaries to a configured Slack channel after every dashboard run — keeping the entire team informed without requiring manual checks.

---

### Email Health Reports
Generate and deliver formatted HTML health report emails on a scheduled basis — daily or weekly ecosystem health summaries for stakeholders.

---

## Long-Term

### Full Power BI Service Integration
Publish the Power BI report to Power BI Service — enabling browser-based access, scheduled data refresh, and shareable dashboard links for stakeholders.

---

### Multi-Environment Dashboard
Support separate dashboard views per environment — production, staging, development — with environment-specific health thresholds and routing.

---

### Anomaly Detection
Implement baseline learning across historical snapshots — alert when metrics deviate significantly from established norms rather than just crossing static thresholds.

---

### Docker Containerization
Package the dashboard as a Docker container for portable, cloud-native deployment:
```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY . .
RUN pip install -r requirements.txt
CMD ["python", "main.py"]
```

---

### Unit Test Coverage
Full pytest test suite covering:
- Aggregation fallback logic
- Transformation accuracy per source
- Health scoring logic for all conditions
- Export file structure validation
- Config parsing edge cases

---

## Power BI Development Roadmap

The Power BI dashboard is the most visible deliverable in this roadmap — transforming raw JSON exports into executive-level visualizations that tell the full story of the CloudOps ecosystem at a glance.

### Phase 1 — Connect & Explore
- Import `powerbi_dataset.json`
- Explore all available fields
- Build basic cards and tables

### Phase 2 — Core Visualizations
- CPU, memory, disk gauges
- Uptime percentage KPI
- Incident severity bar chart
- Target status table

### Phase 3 — Executive Dashboard
- Overall health status card
- Ecosystem health grid
- Incident trend over time
- Response time trend line

### Phase 4 — Polish & Publish
- Apply consistent color theme
- Add conditional formatting — red/amber/green health indicators
- Publish to Power BI Service
- Share dashboard link

---

## Integration Roadmap

| Integration | Status |
|---|---|
| `cloud-telemetry-agent` live data | 🔲 Planned |
| `synthetic-uptime-monitor` live data | 🔲 Planned |
| `incident-alert-pipeline` live data | 🔲 Planned |
| `log-intelligence-engine` live data | 🔲 Planned |
| Power BI Desktop report | 🔲 In Progress |
| Power BI Service publish | 🔲 Planned |
| REST API | 🔲 Planned |
| Docker container | 🔲 Planned |

---

*`observability-dashboard` is the final destination of the entire Alex-CloudOps observability ecosystem. Every repository feeds into this dashboard. Every metric, every incident, every log analysis — unified into a single view that tells the complete story of infrastructure health.*

*This is where CloudOps engineering meets business intelligence. This is the dashboard that starts conversations in the boardroom.* 😤