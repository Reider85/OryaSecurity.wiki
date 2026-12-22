## ✨ Features

| | Feature | What it means for you |
|---|---|---|
| 🔍 | **PII Detection** | US SSN, RU passports, emails, phones + Presidio NER (optional) — 24 editable YAML rules with hot-reload |
| 🔑 | **Secret Detection** | AWS Access Keys, JWT, credit cards (Visa/MC/Amex with Luhn) — 5 YAML rules |
| 🛡️ | **Prompt Injection Protection** | Regex patterns + ML classifier (DeBERTa-v3-small, 4 classes) + vector similarity over known attacks |
| 🌊 | **SSE Streaming Inspection** | Chunked inspection of N=8 tokens with cross-boundary overlap, terminate-on-block, async post-factum analysis |
| 🎯 | **Two-tier Pipeline** | Fast path < 1 ms (cache + rules + suspicion tagger), slow path p99 < 50 ms (embedding → vector → ML) |
| 🧠 | **ML Pipeline** | multilingual-e5-large embeddings (1024-d, ONNX int8) + DeBERTa classifier + SHAP explainability |
| 🗄️ | **Vector DB (Qdrant)** | 10K seed attacks, 3-node cluster, HNSW, scalar int8 quantization, snapshots to S3 |
| 🎯 | **Decision Cache** | SHA256(prompt) → verdict, TTL 5 min, fallback-to-scan when Redis is down |
| 📊 | **Audit Log** | PostgreSQL, PII-redacted, policy_version + explainability columns, indexed by tenant/verdict/hash |
| 📜 | **OPA Policy Decision Point** | Rego policies (global + 4 tenant presets), versioned cosign-signed bundles, OWASP LLM Top 10 mapping |
| 🗝️ | **Vault Redaction** | HashiCorp Vault HA (Raft) + Presidio NER, PII tokenization with detokenization, TTL 5 min |
| 🔌 | **Circuit Breakers** | Per-upstream (vector_db / ml_classifier / vault): fail-closed / fail-open / degrade |
| 🎨 | **Web Dashboard** | Next.js 16 + shadcn/ui: live metrics, audit, decisions, YAML rules editor, test page, cache, config |
| ⚡ | **Hardening** | DoS protection, ML input sanitization, log redaction layer, ML rate limits, API-key auth (bcrypt) |
| 📈 | **Observability** | OTel (OTLP, tail sampling) → Jaeger + Prometheus + Loki + Grafana + Alertmanager (PagerDuty/Slack) |
