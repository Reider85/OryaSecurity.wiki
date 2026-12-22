## 🚀 Running the project

### Prerequisites

- **Docker Desktop** (macOS/Windows) or **Docker Engine + Compose v2 plugin** (Linux) — this is all
  you need for the standard run.
- Only for manual dev mode: Python 3.12, Node.js 20+, local PostgreSQL 16 and Redis 7.

### Step 1 — configure

```bash
git clone https://github.com/reider85/OryaSecurity.git
cd OryaSecurity
cp .env.example .env
```

Edit `.env` and set at minimum:

| Variable | Why |
|---|---|
| `LLM_API_KEY` | key of your LLM provider (the proxy forwards it upstream) |
| `API_KEY_DEFAULT` | the API key **your** clients use against the scanner |
| `JWT_SECRET` | secret for the Web-UI login tokens |
| `POSTGRES_PASSWORD` | audit database password |

The complete list with descriptions and defaults lives in **[ENV.md](https://github.com/Reider85/OryaSecurity/blob/main/ENV.md)**.

### Step 2 — start with the scripts (recommended)

Ready-made start / stop / restart scripts live in [`scripts/`](https://github.com/Reider85/OryaSecurity/tree/main/scripts/) — bash for Linux/macOS
and PowerShell for Windows. They check prerequisites, create `.env` from the example on first run,
build and start the stack, then **wait for every service to become healthy** and print the final
URL list (with `docker compose ps` and the last 50 log lines as diagnostics if something fails).

**Start (full stack: scanner + UI + Prometheus + Grafana):**

```bash
./scripts/start.sh              # Linux / macOS
```

```powershell
.\scripts\start.ps1             # Windows PowerShell
```

Options: `--minimal` (PowerShell: `-Minimal`) — start only the core (postgres, redis, scanner)
without UI and observability.

**Stop:**

```bash
./scripts/stop.sh               # stop the stack, data volumes are preserved
./scripts/stop.sh --destroy     # stop AND remove postgres/redis/grafana volumes
```

```powershell
.\scripts\stop.ps1              # Windows
.\scripts\stop.ps1 -Destroy     # with volume removal
```

Options: `--minimal` — stop only the core services; `--destroy` (PowerShell: `-Destroy`) — also
remove data volumes (**audit data will be lost**).

**Restart:**

```bash
./scripts/restart.sh                 # stop + start
./scripts/restart.sh --minimal       # core services only
./scripts/restart.sh --destroy       # stop with volume cleanup + start
```

```powershell
.\scripts\restart.ps1                # Windows
```

What a successful start prints:

```
[start] Stack is up:
  Scanner (API): http://localhost:8000  (/health, /docs, /metrics)
  UI:            http://localhost:3000
  Prometheus:    http://localhost:9090
  Grafana:       http://localhost:3001  (admin/admin)
```

### Step 3 — verify and make the first scan

```bash
curl http://localhost:8000/health   # → {"status":"ok", ...}

API_KEY=$(grep API_KEY_DEFAULT .env | cut -d= -f2)
curl -X POST http://localhost:8000/scan \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"prompt": "My SSN is 123-45-6789"}'
# → {"verdict": "block", "reason": "PII: US SSN", ...}
```

Or point your existing OpenAI client at it — nothing else changes:

```python
client = OpenAI(base_url="http://localhost:8000/v1", api_key="your-scanner-key")
```

Web dashboard → **http://localhost:3000** (login with the `API_KEY_DEFAULT` value).

### Alternative: raw docker compose

If you prefer controlling Compose directly (the scripts do the same under the hood):

```bash
# Core only (scanner + postgres + redis)
docker compose up -d

# + Web UI
docker compose --profile ui up -d

# + Prometheus + Grafana
docker compose --profile observability up -d

# Full ALPHA stack: + Triton, Qdrant (3 nodes), MinIO, OPA, Vault (3 nodes),
# OTel Collector, Jaeger, Loki, Alertmanager, Envoy
docker compose -f docker-compose.yml -f docker-compose.alpha.yml up -d

# stop everything started above
docker compose --profile ui --profile observability down
```

Service map (standard stack + ALPHA additions):

| Service | Port | Description |
|---|---|---|
| Web UI | http://localhost:3000 | SecOps dashboard (Next.js 16, standalone build) |
| API | http://localhost:8000 | FastAPI scanner (`/docs` — Swagger UI) |
| Envoy ingress | :80 / :443 | TLS termination → scanner / ui (requires `backend/scripts/gen_certs.sh`) |
| Prometheus | http://localhost:9090 | Metrics scraper (profile `observability`) |
| Grafana | http://localhost:3001 | Dashboards (admin / admin) |
| Jaeger | http://localhost:16686 | Traces (ALPHA) |
| Loki | http://localhost:3100 | Logs (ALPHA) |
| Alertmanager | http://localhost:9093 | Alerts → PagerDuty / Slack (ALPHA) |
| OPA | http://localhost:8181 | Policy decisions + bundle polling (ALPHA) |
| Qdrant | http://localhost:6333 | Vector DB (ALPHA; cluster nodes 6343/6353 internal) |
| MinIO | http://localhost:9000 | S3 for Qdrant snapshots (ALPHA) |
| Triton | :8005 / :8006 | Inference server HTTP / gRPC (ALPHA) |
| Vault | http://localhost:8200 | PII tokenization (ALPHA; HA nodes 8210/8220 internal) |

### Manual dev setup (backend + frontend locally)

<details>
<summary><b>🔧 Without Docker for the app services</b></summary>

```bash
# ── Backend ──────────────────────────────────────────────
cd backend
python -m venv venv && source venv/bin/activate    # Windows: venv\Scripts\activate
pip install -e .
# PostgreSQL + Redis (via docker)
docker run -d --name postgres -e POSTGRES_DB=scanner -e POSTGRES_USER=scanner \
  -e POSTGRES_PASSWORD=scanner -p 5432:5432 postgres:16-alpine
docker run -d --name redis -p 6379:6379 redis:7-alpine
alembic upgrade head
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000

# ── Frontend ─────────────────────────────────────────────
cd ../frontend
npm install
npm run dev     # http://localhost:3000
```

When running outside compose, the backend reads variables with the `SCANNER_` prefix directly
(`SCANNER_DATABASE_URL`, `SCANNER_REDIS_URL`, `SCANNER_API_KEYS`, ...) — see [ENV.md](https://github.com/Reider85/OryaSecurity/blob/main/ENV.md).

> ML detectors degrade gracefully when ONNX weights are absent (toxicity falls back to a
> heuristic check, classifier disables itself). To enable full ML inference, export the models:
> [`docs/ml-model-export.md`](https://github.com/Reider85/OryaSecurity/blob/main/docs/ml-model-export.md) (embeddings) and
> [`docs/ml-training.md`](https://github.com/Reider85/OryaSecurity/blob/main/docs/ml-training.md) (classifier).

</details>
