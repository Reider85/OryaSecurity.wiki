## 🤝 Contributing

Contributions are welcome! Please read [`../CONTRIBUTING.md`](https://github.com/Reider85/OryaSecurity/blob/main/CONTRIBUTING.md) before starting work.

In short:

- Fork the repo, create a `feature/<name>` or `fix/<name>` branch
- Every change ships with tests, ≥ 90% coverage for new code
- PII in logs is always masked (regex before log)
- Rego policy changes go through the policy CI (opa check/test/fmt, signed commits)
- A PR needs 2 approvers and green CI
