## 🗺️ Status & Roadmap

| Phase | Scope | Status |
|---|---|:--:|
| **MVP** | Reverse proxy, rule engine, decision cache, audit, PDP, Web UI | 🟡 ~85% |
| **ALPHA** | Streaming inspection, ML classifier, vector DB, OPA, Vault, circuit breakers, observability | 🟢 52/53 |
| **BETA** | Multi-tenancy, HA, LLM-as-judge (async post-factum), advanced policies | ⏳ planned |
| **GA** | Production hardening, performance validation (100 RPS, p99 < 10 ms), compliance | ⏳ planned |

The project is built with AI assistants; the verified prompt-by-prompt implementation tables are
kept out of this document and live in:

- [`MVP-PROMPTS.md`](https://github.com/Reider85/OryaSecurity/blob/main/analytics/MVP-PROMPTS.md) — 34 MVP prompts (29 implemented, 3 partial)
- [`ALPHA-PROMPTS.md`](https://github.com/Reider85/OryaSecurity/blob/main/analytics/ALPHA-PROMPTS.md) — 53 ALPHA prompts (52 implemented)
- [`IMPLEMENTATION_STATUS.md`](https://github.com/Reider85/OryaSecurity/blob/main/IMPLEMENTATION_STATUS.md) — progress log
- [`ROADMAP.md`](https://github.com/Reider85/OryaSecurity/blob/main/analytics/ROADMAP.md) / [`BACKLOG.md`](https://github.com/Reider85/OryaSecurity/blob/main/analytics/BACKLOG.md) — phases, exit criteria, backlog

### Known technical debt

- Test coverage ≈ 48% vs the 90% gate — full-suite runs need infra; coverage work in progress
- ML classifier: smoke-quality baseline only; F1 macro > 0.85 requires the rebalanced dataset ([`ML-BALANCING-STRATEGY.md`](https://github.com/Reider85/OryaSecurity/blob/main/analytics/ML-BALANCING-STRATEGY.md))
- ONNX weights (embeddings / classifier / toxicity) are not committed — export via `docs/ml-model-export.md` / `docs/ml-training.md`; until then detectors degrade gracefully
- Phone number and RU passport regex rules need refinement (false positives)
- Dashboard config page has no backend `GET/POST /api/v1/config` endpoint yet — settings via env vars ([ENV.md](https://github.com/Reider85/OryaSecurity/blob/main/ENV.md))
- Playwright E2E suites (MVP + ALPHA) are authored but not wired into CI
