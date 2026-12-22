## 📊 Monitoring

Metrics at `http://localhost:8000/metrics` (no auth, scraped by Prometheus every 15 s):

```
scanner_requests_total{verdict="allow", tenant_id="default"} 1234
scanner_request_duration_seconds_bucket{le="0.01"} 456
scanner_cache_hits_total{type="decision"} 789
scanner_cache_misses_total{type="decision"} 234
scanner_rules_matched_total{rule_id="pii_ssn_us"} 12
scanner_path_distribution{path="fast"} 1100
scanner_path_distribution{path="slow"} 134
scanner_circuit_breaker_state{component="vault"} 0
scanner_embedding_batcher_batches_total 45
```

Grafana: `http://localhost:3001` (admin / admin) — dashboards in
[`../observability/grafana/dashboards/`](https://github.com/Reider85/OryaSecurity/tree/main/observability/grafana/dashboards/):
`scanner_operational` (6 panels), `scanner`, `circuit_breakers`.
