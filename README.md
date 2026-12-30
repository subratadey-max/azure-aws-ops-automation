# Azure & AWS Cloud Operations Automation Toolkit

A collection of production-oriented automation examples for cloud operations engineers, focused on Azure, AWS, monitoring, compliance reporting, and safe remediation patterns.

## What is included

- `python/azure_inventory.py` — Azure Resource Graph inventory collector with retry handling, structured logging, and CSV export.
- `python/patching_compliance_report.py` — Monthly patch compliance reconciliation with anomaly detection and multi-sheet Excel report generation.
- `python/alert_router.py` — LogicMonitor / ServiceNow alert classification and routing engine with host-down suppression and deduplication.
- `powershell/azure_baseline_check.ps1` — Azure VM baseline validation (tags, environment classification, backup status) with `-Demo` mode.
- `terraform/` — Example Azure infrastructure as code (Resource Group, VNet, NSG, tags).
- `tests/` — Unit tests for alert routing and compliance logic.

## Design principles

- **Fail fast on permanent errors**, retry with backoff on transient errors (429, 5xx, timeouts).
- **Idempotent operations** — safe to rerun without duplicate side effects.
- **Structured logging** — timestamp, severity, correlation/run ID, resource context.
- **No hardcoded secrets** — credentials come from managed identity, OIDC, or environment variables.
- **Minimal dependencies** — core logic uses standard library; `openpyxl` and `requests` only where needed.

## Quick start

```bash
python3 -m venv .venv
# Windows:
.venv\Scripts\activate
# Linux/macOS:
source .venv/bin/activate

pip install -r requirements.txt
pytest