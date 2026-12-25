# Post-Mortem: NodeExporterDown Lab Simulation

- **Date:** 2026-12-25
- **Impact:** Loss of host-level telemetry (`node_exporter` target down; alert `severity="critical"`)
- **Timeline:**
  - Failure injected (`docker compose stop node_exporter`): before `13:47:15 +07` (exact `T_fail` not logged)
  - Alertmanager received firing alert: `2026-12-25T06:47:15.723Z` (`13:47:15 +07`)
  - Service restored (`docker compose start node_exporter`): `2026-12-25 13:52:14 +07`
- **MTTD:** Approximate only (recover from Prometheus Graph using `up{job="node_exporter"}`: `13:47:15` minus first `0` sample; excludes up to ~5s pre-scrape gap; rule configured with `scrape_interval: 5s`, `for: 10s`, `group_wait: 5s`)
- **MTTR:** Time from alert to restore: 4m 59s (lower bound; actual total outage from failure injection is longer)
- **Root Cause:** Simulated container stop in local Docker Compose lab (`observa-lab`).
- **Evidence:**
  - `docs/screenshots/prometheus-alerts-firing.png`
  - `docs/screenshots/alertmanager-firing.png`
- **Action Items:** Pin verified image tags before pushing, keep `.env` out of Git, and keep Prometheus + Alertmanager evidence in `docs/screenshots/`.
