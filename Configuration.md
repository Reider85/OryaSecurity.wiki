## ⚙️ Configuration

All configuration is done through environment variables in `.env`:

- the **complete reference with descriptions and defaults lives in [`ENV.md`](https://github.com/Reider85/OryaSecurity/blob/main/ENV.md)** —
  covering the database, LLM provider, auth, pipeline/PDP, audit, UI, observability, Qdrant,
  MinIO/S3 snapshots, Vault, Presidio, alerting, OpenTelemetry and DoS protection;
- variables consumed by `docker-compose.yml` use plain names (`API_KEY_DEFAULT`, `JWT_SECRET`,
  `LLM_API_KEY`, ...) and are mapped to `SCANNER_`-prefixed settings inside the container;
- the backend itself (`backend/app/config.py`) reads `SCANNER_`-prefixed variables directly —
  this matters when running `uvicorn` locally without Compose.

Minimal “change-before-exposing” set: `POSTGRES_PASSWORD`, `API_KEY_DEFAULT`, `JWT_SECRET`,
`LLM_API_KEY` (dev defaults are shipped in `.env.example` — do not use them outside localhost).

Production configuration (SSL, Nginx, K8s, network policies, backups): [`../PRODUCTION.md`](https://github.com/Reider85/OryaSecurity/blob/main/PRODUCTION.md).
