# 🛡️ OryaSecurity — Full Documentation

> This is the **complete project documentation** (LLM Security Scanner). A short "title page" version lives at [`../README.md`](https://github.com/Reider85/OryaSecurity/blob/main/README.md).

**LLM Security Scanner — a protective inline proxy between your AI app and the LLM provider**

Inspects incoming prompts for PII / secrets / prompt-injection, outgoing generations for leaks,
returns an `allow` / `block` decision and a full report for SecOps.

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=next.js&logoColor=white)](https://nextjs.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Redis](https://img.shields.io/badge/Redis-7-DC382D?logo=redis&logoColor=white)](https://redis.io/)
[![Qdrant](https://img.shields.io/badge/Qdrant-1.12-DC382D)](https://qdrant.tech/)
[![OPA](https://img.shields.io/badge/OPA-0.68-7D9199)](https://www.openpolicyagent.org/)
[![Vault](https://img.shields.io/badge/Vault-1.18-FFD814?logo=hashicorp&logoColor=black)](https://www.vaultproject.io/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![License](https://img.shields.io/badge/License-Apache--2.0-blue)](https://github.com/Reider85/OryaSecurity/blob/main/LICENSE.md)

**30-second demo** — scanning SSN / prompt-injection / email / benign prompts from the Test page
(recorded with [`scripts/record-demo.mjs`](https://github.com/Reider85/OryaSecurity/blob/main/scripts/record-demo.mjs)):

![OryaSecurity demo — Test page scanning prompts](https://raw.githubusercontent.com/Reider85/OryaSecurity/main/assets/demo.gif)

## 📖 Contents

- [About](About) — what OryaSecurity is and what problem it solves
- [Features](Features) — what you get out of the box
- [Architecture](Architecture) — how it works inside
- [Running the project](Running-the-project) — **start, stop, restart, profiles, dev mode**
- [API](API) — endpoints and examples
- [Configuration](Configuration) — environment variables → [ENV.md](https://github.com/Reider85/OryaSecurity/blob/main/ENV.md)
- [Testing](Testing) · [Monitoring](Monitoring) · [Project structure](Project-Structure)
- [Status & Roadmap](Status-and-Roadmap) · [Documentation index](Documentation-Index)
- [Contributing](Contributing) · [License](License) · [Support](Support)

---

**OryaSecurity** — protect your AI applications from data leaks and prompt-injection attacks.
