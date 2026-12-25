# observa-lab

Local Docker Compose observability lab using Prometheus, Node Exporter, Alertmanager, Grafana, and `http-echo`, bound to `127.0.0.1`.

## Quick Start
1. Copy `.env.example` to `.env` and set local Grafana credentials.
2. Run `docker compose up -d`.
3. Review incident notes and evidence in [POSTMORTEM.md](POSTMORTEM.md) and `docs/screenshots/`.
