# observa-lab

Local Docker Compose observability lab using Prometheus, Node Exporter, Alertmanager, Grafana, and `http-echo`, bound to `127.0.0.1`.

## Stack & Local Endpoints
- Prometheus: `http://127.0.0.1:9090`
- Node Exporter: `http://127.0.0.1:9100`
- Alertmanager: `http://127.0.0.1:9093`
- Grafana: `http://127.0.0.1:3000`
- `http-echo`: `http://127.0.0.1:8080`

## Quick Start
1. Copy `.env.example` to `.env` and set local Grafana credentials (`.env` is gitignored).
2. Run `docker compose up -d`.
3. Review the incident timeline and lower-bound MTTR (`4m 59s` alert-to-restore) in [POSTMORTEM.md](POSTMORTEM.md).

## Evidence
- Alertmanager firing state:

  ![Alertmanager Firing](docs/screenshots/alertmanager-firing.png)

- Grafana / Node Exporter capture:

  ![Grafana Node Exporter](docs/screenshots/grafana-node-exporter.png)
