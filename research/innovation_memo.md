# Innovation memo

## Real-world reframing

The original repo shape was technically strong but too framework-first. This refactor repositions the project around a concrete user and decision:

- User: Claims analytics and model monitoring teams
- Problem: Severity models drift quietly as repair costs, weather, and claim mix change, which can distort reserves and triage decisions.
- Decision: Escalate drift and recalibration actions before reserve accuracy degrades materially.
- KPI target: Reduce model drift surprises and protect reserve accuracy.

## What changed

- Reframed the title, summary, and domain around a real team and workflow
- Rewrote the UI copy and demo flow to support a real operational action
- Rewrote docs and social collateral to emphasize business value over tooling
