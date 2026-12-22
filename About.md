## 📖 About

**OryaSecurity** (internal name — *LLM Security Scanner*) is a security reverse-proxy that sits
between a client AI application and an OpenAI-compatible LLM provider. The scanner inspects traffic
in both directions — incoming prompts and outgoing generations — blocking PII / secret leaks and
prompt-injection attacks, caching decisions, and writing a complete audit log.

**What this gives you in practice:**

- **Your app keeps working as-is.** Point your OpenAI client at the scanner (`base_url` change
  only) or call `POST /scan` directly — the proxy speaks the OpenAI Chat Completions format.
- **Data never leaves uncontrolled.** SSNs, RU passports, e-mails, AWS keys, JWTs and credit cards
  are caught before they reach the provider; LLM answers are checked for the same leaks on the way back.
- **Prompt injection and jailbreaks are blocked** by a three-layer defense: regex patterns, an ML
  classifier and a vector search over 10K known attacks.
- **SecOps sees everything.** Every decision is written to PostgreSQL with PII redacted, plus live
  dashboards (Grafana + Web UI), traces (Jaeger) and alerts (PagerDuty/Slack).
- **The scanner never takes your AI app down.** If Qdrant, ML or Vault are unavailable, per-upstream
  circuit breakers degrade to rules-only scanning instead of failing your traffic.

> **Design principles:** stateless scanner with external state in Redis/PostgreSQL, decision cache keyed by
> SHA256(prompt), two-tier pipeline (fast path — regex + cache, slow path — embedding + vector + ML),
> streaming-first inspection, per-upstream circuit breakers, fail-closed PII redaction.
