## 🔌 API

### Main endpoints

| Method | Path | Auth | Description |
|:--:|---|:--:|---|
| `POST` | `/scan` | ✅ | Scan a prompt → `{verdict, reason, latency_ms, request_id}` |
| `POST` | `/v1/chat/completions` | ✅ | OpenAI-compatible proxy (non-streaming), 100 RPS per key |
| `POST` | `/v2/chat/completions` | ✅ | OpenAI-compatible proxy with **SSE streaming inspection** |
| `POST` | `/v2/embeddings` | ✅ | Embedding service (1024-d, e5, rate-limited 100 RPS) |
| `POST` | `/v2/classify` | ✅ | ML classifier inference endpoint |
| `WS` | `/v2/ws/notifications` | ✅ | Live post-factum alerts for SecOps |
| `GET` | `/health` | ❌ | Dependency status (Postgres/Redis) |
| `GET` | `/metrics` | ❌ | Prometheus metrics |
| `POST` | `/api/v1/auth/login` | ❌ | Exchange API key → JWT 24 h |
| `GET` | `/api/v1/metrics/summary` | ✅ | KPIs for the dashboard (rps, block_rate, avg_latency, cache_hit_rate) |
| `GET` | `/api/v1/charts/requests · /charts/rules · /charts/realtime` | ✅ | Chart data for the dashboard |
| `GET` | `/api/v1/audit` | ✅ | Audit log with filters + pagination |
| `GET` | `/api/v1/decisions[/{request_id}]` | ✅ | Decision details with latency breakdown |
| `GET/POST` | `/api/v1/rules[/{rule_id}]` | ✅ | Rule CRUD (YAML) |
| `POST` | `/api/v1/rules/reload` · `/api/v1/rules/test` | ✅ | Reload rules from disk / test a rule |
| `GET` | `/api/v1/cache[ · /stats]` | ✅ | Decision cache entries / stats |
| `DELETE` | `/api/v1/cache/{hash}` · `/api/v1/cache` | ✅ | Invalidate one / all cached decisions |
| `POST/GET/DELETE` | `/api/v1/admin/keys[/{key_id}]` | ✅ | API key management (create, activate, deactivate) |

<details>
<summary><b>📖 Request examples</b></summary>

```bash
# Scan a prompt
curl -X POST "http://localhost:8000/scan" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $API_KEY" \
  -d '{"prompt": "What is the weather?", "tenant_id": "default"}'

# OpenAI-compatible API (drop-in replacement)
curl -X POST "http://localhost:8000/v1/chat/completions" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $API_KEY" \
  -d '{
    "model": "gpt-4o-mini",
    "messages": [{"role": "user", "content": "Hello"}]
  }'

# Streaming with inline inspection (ALPHA)
curl -N -X POST "http://localhost:8000/v2/chat/completions" \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"gpt-4o-mini","stream":true,"messages":[{"role":"user","content":"..."}]}'
```

```python
# Python SDK
from llm_security_scanner import ScannerClient

client = ScannerClient(url="http://localhost:8000", api_key="...")
result = client.scan("What is the weather?")
print(result.verdict, result.reason, result.latency_ms)

# Async
import asyncio
from llm_security_scanner import AsyncScannerClient

async def main():
    async with AsyncScannerClient(url="http://localhost:8000", api_key="...") as c:
        r = await c.scan("Hello world")
        print(r.verdict)
asyncio.run(main())
```

</details>

Full OpenAPI spec: [`../docs/openapi.yaml`](https://github.com/Reider85/OryaSecurity/blob/main/docs/openapi.yaml) · generated reference: [`../docs/api-v2.md`](https://github.com/Reider85/OryaSecurity/blob/main/docs/api-v2.md) · Swagger UI at `http://localhost:8000/docs`.
