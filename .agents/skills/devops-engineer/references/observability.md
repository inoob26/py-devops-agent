# Observability & Monitoring

Observability is shipped as code: dashboards, alerts, and scrape configs live in the repo, not clicked into a UI.

## The Three Pillars

| Pillar | Tool | Captures |
|--------|------|----------|
| Metrics | Prometheus | Numeric time series (rates, gauges, histograms) |
| Logs | Loki / ELK | Structured event records |
| Traces | Tempo / Jaeger (OpenTelemetry) | Request flow across services |

## Prometheus Scrape Config

```yaml
# prometheus.yml
global:
  scrape_interval: 15s
  evaluation_interval: 15s
rule_files:
  - /etc/prometheus/rules/*.yml
scrape_configs:
  - job_name: app
    kubernetes_sd_configs:
      - role: pod
    relabel_configs:
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
        action: keep
        regex: "true"
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_port]
        action: replace
        target_label: __address__
```

Annotate pods so Prometheus discovers them:

```yaml
metadata:
  annotations:
    prometheus.io/scrape: "true"
    prometheus.io/port: "9090"
    prometheus.io/path: "/metrics"
```

## Alerting Rules

```yaml
# rules/app.yml
groups:
  - name: app
    rules:
      - alert: HighErrorRate
        expr: |
          sum(rate(http_requests_total{status=~"5.."}[5m]))
            / sum(rate(http_requests_total[5m])) > 0.05
        for: 10m
        labels:
          severity: critical
        annotations:
          summary: "5xx error rate above 5% for 10m"
          runbook: "https://runbooks.example.com/high-error-rate"
      - alert: PodCrashLooping
        expr: rate(kube_pod_container_status_restarts_total[15m]) > 0
        for: 15m
        labels:
          severity: warning
```

## RED & USE Methods

- **RED** (request-driven services): Rate, Errors, Duration.
- **USE** (resources): Utilization, Saturation, Errors.

Alert on symptoms (SLO burn), not causes (CPU at 80%).

## SLO / Error Budget Burn Alert

```yaml
- alert: ErrorBudgetBurnFast
  expr: |
    sum(rate(http_requests_total{status=~"5.."}[1h])) / sum(rate(http_requests_total[1h])) > (14.4 * 0.001)
  for: 2m
  labels: { severity: page }
```

## OpenTelemetry Collector

```yaml
# otel-collector.yaml
receivers:
  otlp:
    protocols:
      grpc: { endpoint: 0.0.0.0:4317 }
      http: { endpoint: 0.0.0.0:4318 }
processors:
  batch: {}
  memory_limiter: { check_interval: 1s, limit_percentage: 80 }
exporters:
  prometheus: { endpoint: 0.0.0.0:8889 }
  otlphttp/tempo: { endpoint: http://tempo:4318 }
  loki: { endpoint: http://loki:3100/loki/api/v1/push }
service:
  pipelines:
    metrics: { receivers: [otlp], processors: [batch], exporters: [prometheus] }
    traces:  { receivers: [otlp], processors: [batch], exporters: [otlphttp/tempo] }
    logs:    { receivers: [otlp], processors: [batch], exporters: [loki] }
```

## Grafana Dashboards as Code

Provision dashboards from JSON committed to git; never edit only in the UI.

```yaml
# grafana provisioning/dashboards.yaml
apiVersion: 1
providers:
  - name: dashboards
    folder: Services
    type: file
    options:
      path: /var/lib/grafana/dashboards
```

## Checklist

- Every service exposes `/metrics` and structured JSON logs with a trace/correlation ID.
- Alerts page on user-facing symptoms and link to a runbook.
- Dashboards, alert rules, and scrape configs are version-controlled.
- Retention and cardinality limits set to control cost.
- Synthetic/black-box probes cover critical user journeys.
