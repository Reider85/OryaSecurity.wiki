## 📁 Project Structure

```
OryaSecurity/
├── backend/                      # FastAPI scanner
│   ├── app/
│   │   ├── api/                  # /scan, /v1/chat/completions, /health, /metrics + middleware
│   │   │   ├── v1/               # dashboard API: metrics, charts, audit, decisions, rules, cache, auth
│   │   │   └── v2/               # streaming, embeddings, classify, ws/notifications
│   │   ├── core/
│   │   │   ├── pipeline/         # fast_path, slow_path, suspicion_tagger, orchestrator
│   │   │   ├── detectors/        # pii (+ presidio NER), secrets, vector_search, ml_classifier, toxicity, explainability
│   │   │   ├── streaming/        # inspector, sse, post_factum, types
│   │   │   ├── pdp/              # decision + opa_client
│   │   │   ├── redaction/        # vault_client, detokenizer, presidio_config, vault_ttl
│   │   │   ├── circuit_breakers/ # vector_db, ml_classifier, vault (+ base pybreaker)
│   │   │   ├── rules/            # pii, secrets, loader + schema.json
│   │   │   └── cache.py, cache_embedding.py, observability.py, proxy.py, auth.py, jwt.py ...
│   │   ├── ml/                   # train_classifier, export_onnx(_int8), batcher, triton_client, seed_qdrant, datasets
│   │   ├── db/                   # postgres, redis, qdrant clients + migrations
│   │   └── models/               # Pydantic schemas
│   ├── rules/                    # YAML: pii.yaml (24), secrets.yaml (5)
│   ├── sdk/python/               # llm-security-scanner SDK (sync + async)
│   ├── alembic/                  # DB migrations 001–004
│   ├── tests/                    # 89 files / 1 500+ tests: api, core, ml, integration, policies
│   └── scripts/                  # vault_init.sh, qdrant_backup.sh, build_opa_bundle.sh, gen_certs.sh, export_openapi.py
├── frontend/                     # Next.js 16 + shadcn/ui dashboard
│   ├── app/dashboard/            # metrics, audit, decisions, rules, test, cache, config
│   ├── components/               # ui (shadcn), metrics, audit, rules, test, cache
│   ├── lib/                      # api.ts, use-notifications.ts (WebSocket), auth
│   └── tests/e2e/                # Playwright mvp-flow.spec.ts
├── ml-models/                    # Triton model repo: embeddings/, classifier/, toxicity/
├── policies/                     # Rego: global/ (+ OWASP LLM Top 10), tenants/ (4 presets), manifest.json
├── observability/                # otel-collector, prometheus-rules, alertmanager, loki, envoy + grafana/dashboards
├── docs/                         # api-v2, openapi.yaml, ml-training, opa-bundles, vault-setup, qdrant-backup, envoy-setup, ...
├── analytics/                    # this README, MVP-PROMPTS, ALPHA-PROMPTS, ROADMAP, ARCHITECT, ADR, BACKLOG, GITHUB
├── scripts/                      # start.sh / stop.sh / restart.sh (+ .ps1) — run the stack; record-demo.mjs
├── assets/demo.gif               # 30-second demo recording
├── ENV.md                        # full environment-variable reference
├── docker-compose.yml            # MVP stack (profiles: ui, observability)
├── docker-compose.alpha.yml      # ALPHA stack (Triton, Qdrant×3, MinIO, OPA, Vault×3, OTel, Jaeger, Loki, Envoy)
└── prometheus.yml
```
