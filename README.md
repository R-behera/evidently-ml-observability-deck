# Claims Severity Drift Watch

![Demo Screenshot](demo/screenshot.png)

## Overview

Monitor claim severity models for drift, calibration changes, and segment-level degradation before business impact spreads.

## Real-world problem

- User: Claims analytics and model monitoring teams
- Problem: Severity models drift quietly as repair costs, weather, and claim mix change, which can distort reserves and triage decisions.
- Decision improved: Escalate drift and recalibration actions before reserve accuracy degrades materially.
- KPI target: Reduce model drift surprises and protect reserve accuracy.

## Why this matters

This repo is positioned as a real product for a real team, not a framework-only demo. The goal is to show how research-backed AI, analytics, or graph systems become deployable workflows with docs, UI, screenshots, and business-facing outputs.

## Project profile

- Domain: Insurance Model Monitoring
- Project type: `ml`
- Tags: insurance, monitoring, drift, claims

## Workflow

1. Ingest the operational context for the user and case.
2. Score risk, quality, or opportunity using the project API.
3. Compare current signals against a business baseline.
4. Generate a recommendation or operator brief for the next step.

## Quick start

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python scripts/bootstrap_data.py
uvicorn src.app.main:app --host 0.0.0.0 --port 8000 --reload
```

Open `http://localhost:8000/` to use the interactive application.

## Key endpoints

- `GET /`
- `GET /health`
- `GET /bootstrap`
- `GET /project`
- `POST /score`
- `POST /analyze`
- `POST /query`
- `POST /recommend`

## Documentation

- [Architecture](docs/architecture.md)
- [Evaluation](docs/evaluation.md)
- [Runbook](docs/runbook.md)
- [Innovation memo](research/innovation_memo.md)
- [Upstream audit](research/upstream_audit.md)
