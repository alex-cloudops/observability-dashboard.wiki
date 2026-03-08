# Setup & Configuration

## Prerequisites

| Requirement | Version | Notes |
|---|---|---|
| Python | 3.8+ | [Download](https://www.python.org/downloads/) |
| AWS CLI | Latest | [Download](https://aws.amazon.com/cli/) |
| AWS Account | Free Tier | [Create](https://aws.amazon.com) |
| Git | Latest | [Download](https://git-scm.com) |
| Power BI Desktop | Latest | [Download](https://powerbi.microsoft.com) — optional |

---

## Installation

### 1. Clone the Repository
```bash
git clone https://github.com/Alex-CloudOps/observability-dashboard.git
cd observability-dashboard
```

### 2. Create Virtual Environment
```bash
python -m venv venv
```

### 3. Activate Virtual Environment

**Windows:**
```bash
venv\Scripts\activate
```

**macOS/Linux:**
```bash
source venv/bin/activate
```

### 4. Install Dependencies
```bash
pip install -r requirements.txt
```

---

## AWS Setup

### Step 1 — Configure AWS CLI
```bash
aws configure
```

Enter when prompted:
- **AWS Access Key ID**
- **AWS Secret Access Key**
- **Default region** — `us-east-2`
- **Default output format** — `json`

### Step 2 — Verify Authentication
```bash
aws sts get-caller-identity
```

> The dashboard uses AWS credentials for future CloudWatch and S3 integrations. Current version runs locally without active AWS calls.

---

## Configuration Reference

### `config/config.ini`
```ini
[dashboard]
name = Alex-CloudOps Observability Dashboard
version = 1.0.0
environment = production

[sources]
sources_file = config/sources.json
telemetry_report = data/telemetry.json
uptime_report = data/uptime.json
incidents_report = data/incidents.json
log_report = data/log_intelligence.json

[exports]
output_dir = exports
summary_file = exports/dashboard_summary.json
csv_file = exports/dashboard_export.csv
powerbi_file = exports/powerbi_dataset.json

[aws]
region = us-east-2
sns_topic_arn = arn:aws:sns:us-east-2:YOUR_ACCOUNT_ID:cloud-telemetry-alerts

[logging]
log_level = INFO
log_file = logs/dashboard.log
```

#### `[sources]`
| Key | Description | Default |
|---|---|---|
| `sources_file` | Source registry path | `config/sources.json` |
| `telemetry_report` | Telemetry data file path | `data/telemetry.json` |
| `uptime_report` | Uptime data file path | `data/uptime.json` |
| `incidents_report` | Incidents data file path | `data/incidents.json` |
| `log_report` | Log intelligence data file path | `data/log_intelligence.json` |

#### `[exports]`
| Key | Description | Default |
|---|---|---|
| `summary_file` | JSON summary export path | `exports/dashboard_summary.json` |
| `csv_file` | CSV export path | `exports/dashboard_export.csv` |
| `powerbi_file` | Power BI dataset export path | `exports/powerbi_dataset.json` |

---

## Source Registry

### `config/sources.json`

Defines all data sources and their properties. Add, remove, or disable sources here without touching any pipeline code.
```json
{
    "sources": [
        {
            "name": "Cloud Telemetry Agent",
            "repo": "cloud-telemetry-agent",
            "type": "telemetry",
            "data_file": "data/telemetry.json",
            "enabled": true,
            "description": "System metrics — CPU, memory, disk"
        },
        {
            "name": "Synthetic Uptime Monitor",
            "repo": "synthetic-uptime-monitor",
            "type": "uptime",
            "data_file": "data/uptime.json",
            "enabled": true,
            "description": "Endpoint availability and response times"
        },
        {
            "name": "Incident Alert Pipeline",
            "repo": "incident-alert-pipeline",
            "type": "incidents",
            "data_file": "data/incidents.json",
            "enabled": true,
            "description": "Incident records and severity distribution"
        },
        {
            "name": "Log Intelligence Engine",
            "repo": "log-intelligence-engine",
            "type": "log_intelligence",
            "data_file": "data/log_intelligence.json",
            "enabled": true,
            "description": "Log health status and error rate analysis"
        }
    ]
}
```

---

## Using Live Data

To run the dashboard against real data from your portfolio repos:

### Step 1 — Export data from each repo

**From `cloud-telemetry-agent`:**
Modify `main.py` to save telemetry output to a JSON file and copy to `observability-dashboard/data/telemetry.json`

**From `synthetic-uptime-monitor`:**
Copy `logs/report.json` to `observability-dashboard/data/uptime.json`

**From `incident-alert-pipeline`:**
Copy `data/incidents.json` to `observability-dashboard/data/incidents.json`

**From `log-intelligence-engine`:**
Copy `logs/output/report.json` to `observability-dashboard/data/log_intelligence.json`

### Step 2 — Run the dashboard
```bash
python main.py
```

The aggregator will load your live data files instead of sample data.

---

## Power BI Setup

### Installing Power BI Desktop

1. Download Power BI Desktop — [https://powerbi.microsoft.com](https://powerbi.microsoft.com)
2. Install and launch
3. Sign in with a Microsoft account (free)

### Connecting to the Dashboard Export

1. Open Power BI Desktop
2. Click **Get Data** → **JSON**
3. Navigate to `exports/powerbi_dataset.json`
4. Click **Open** → **Load**
5. Begin building visualizations from the pre-structured dataset

> Full Power BI dashboard development guide is on the roadmap.

---

## Dependencies

| Package | Version | Purpose |
|---|---|---|
| `boto3` | 1.34.69 | AWS SDK |
| `botocore` | 1.34.69 | AWS SDK core |
| `requests` | 2.31.0 | HTTP connectivity |