## 🧪 Testing

```bash
# Backend — pytest with a 90% coverage gate
cd backend
python -m pytest --cov=app --cov-report=term-missing --cov-fail-under=90

# Individual ML modules (without the global coverage gate)
uv run pytest tests/ml/test_batcher.py tests/ml/test_classifier_onnx.py -v --no-cov

# Integration (requires Docker: PostgreSQL + Redis, optionally Qdrant/Vault)
uv run pytest tests/integration/ -v

# Frontend E2E (Playwright)
cd ../frontend
npx playwright test
```

| Level | Status |
|---|---|
| Unit (rules, cache, pdp, redaction, pipeline, streaming) | 89 test files / 1 500+ tests; coverage ≈ **48%** of the 90% gate |
| Integration (testcontainers: PostgreSQL, Redis, Qdrant, Vault) | critical paths covered |
| ML (train/export/validate, batcher, quantization) | smoke + integration markers, CI F1-regression gate |
| E2E (Playwright) | MVP flow spec ready, execution pending |
