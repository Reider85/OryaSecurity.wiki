## 🏗️ Architecture

### System overview

```mermaid
flowchart LR
    APP["AI App / Python SDK"]

    subgraph SCANNER["OryaSecurity — FastAPI scanner"]
        direction TB
        IN["Reverse Proxy<br/>POST /scan<br/>POST /v1/chat/completions<br/>POST /v2/chat/completions (SSE)"]
        PIPE["Two-tier Pipeline<br/>fast path / slow path"]
        DET["Detectors<br/>PII · secrets · injection<br/>toxicity · vector · ML"]
        PDP["PDP<br/>hardcoded rules + OPA Rego"]
        CB["Circuit Breakers<br/>vector_db / ml / vault"]
        CACHE[("Decision Cache<br/>Redis")]
        AUD[("Audit log<br/>PostgreSQL")]
    end

    LLM["LLM Provider<br/>(OpenAI-compatible)"]
    SEC["Security services<br/>OPA :8181 · Vault :8200<br/>Qdrant :6333 · Triton"]
    OBS["Observability<br/>OTel → Jaeger · Prometheus<br/>Loki · Grafana · Alertmanager"]

    APP -- "prompt / generation" --> IN
    IN --> PIPE --> DET
    DET -- "RuleMatch[] + ML findings" --> PDP
    PDP -- "allow" --> LLM
    PDP -- "block → 403 / scanner_blocked" --> APP
    PIPE <-.-> CACHE
    PDP --> AUD
    DET --- CB
    CB --- SEC
    SCANNER -.-> OBS
```

### Two-tier pipeline

```mermaid
flowchart TB
    REQ["request"] --> FAST

    subgraph FAST["FAST PATH — target < 1 ms"]
        direction LR
        F1["Decision Cache<br/>SHA256(prompt), TTL 5 min"] -->
        F2["Rule Engine<br/>regex PII / secrets"] -->
        F3["Suspicion Tagger<br/>length · base64 · patterns"]
    end

    FAST -- "benign / cache hit" --> ALLOW["ALLOW — no slow path"]
    FAST -- "suspicious" --> SLOW

    subgraph SLOW["SLOW PATH — p99 < 50 ms"]
        direction LR
        S1["Embedding<br/>multilingual-e5-large<br/>1024-d, ONNX int8"] -->
        S2["Vector Search<br/>Qdrant, top-K = 10"] -->
        S3["ML Classifier<br/>DeBERTa-v3-small, 4 classes"] -->
        S4["Aggregate + OPA PDP"]
    end

    SLOW --> VERDICT["verdict → audit (policy_version, explainability)"]
    SLOW -.- CBR["circuit breakers per upstream:<br/>vector_db → degrade · ml → degrade/strict-fail-closed · vault → always fail-closed"]
```

### Streaming inspection (v2)

```mermaid
sequenceDiagram
    participant A as AI App
    participant S as Scanner
    participant L as LLM Provider
    A->>S: POST /v2/chat/completions (stream: true)
    S->>L: forwarded streaming request
    loop every chunk (N = 8 tokens, prev-tail overlap 20 chars)
        L-->>S: SSE data
        S->>S: StreamingInspector — regex PII/secrets + int8 toxicity on buffer
        alt verdict = block
            S-->>A: {"type":"scanner_blocked", reason, position} + [DONE]
        else allow
            S-->>A: SSE data (unchanged)
        end
    end
    S->>S: finalize() → async post-factum deep analysis (embedding + vector + ML)
    S--)A: WebSocket /v2/ws/notifications alert if a threat is found
```

### Tech stack

| Layer | Technology |
|---|---|
| Backend | Python 3.12 · FastAPI 0.115 · asyncio · uvicorn · Pydantic v2 · structlog · pybreaker |
| Frontend | Next.js 16 (App Router, standalone) · React 19 · TypeScript 5 · Tailwind CSS 4 · shadcn/ui · TanStack Query/Table · recharts · CodeMirror |
| Database | PostgreSQL 16 (audit, Alembic) · Redis 7 (decision + embedding cache) |
| ML | Triton Inference Server 24.01 · ONNX Runtime (int8) · Transformers · multilingual-e5-large · DeBERTa-v3-small |
| Vector DB | Qdrant 1.12 (3-node, HNSW, scalar int8 quantization) + MinIO (S3 snapshots) |
| Policy | Open Policy Agent 0.68 + Rego (global + tenant presets, cosign-signed bundles) |
| Secrets | HashiCorp Vault 1.18 (HA Raft) · Microsoft Presidio (NER, optional extra) |
| Ingress | Envoy 1.31 (TLS termination, 100 RPS/IP rate limit, access logs → Loki) |
| Observability | OpenTelemetry Collector (tail sampling) · Jaeger 1.60 · Prometheus · Loki 3.2 · Grafana 11 · Alertmanager 0.27 |
| Tests | pytest (asyncio, testcontainers, fakeredis) · Playwright E2E · CI F1-regression gate |
