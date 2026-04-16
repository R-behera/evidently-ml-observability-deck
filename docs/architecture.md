# Architecture

## Problem framing

- User: Claims analytics and model monitoring teams
- Problem: Severity models drift quietly as repair costs, weather, and claim mix change, which can distort reserves and triage decisions.
- Decision: Escalate drift and recalibration actions before reserve accuracy degrades materially.

## System flow

1. A user submits case context, business signals, or a search question.
2. The API exposes scoring, analysis, and recommendation endpoints.
3. The web application turns those outputs into an operator-facing workflow.
4. Observability, docs, and runbooks make the project easier to evaluate and extend.

## Production posture

- Separate app, docs, demo, and data folders
- Container-ready packaging
- API endpoints for health and workflow actions
- Screenshot-ready demo surface
- Research and upstream audit artifacts included in-repo
