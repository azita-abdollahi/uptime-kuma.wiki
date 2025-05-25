03-Prometheus-&-Alert-Rules
prometheus.yml
```yaml
scrape_configs:
  - job_name: 'uptime-kuma'
    static_configs:
      - targets: ['uptime-kuma:3001']
```
alert.rules.yml
```yaml
- alert: UptimeKumaDown
  expr: up{job="uptime-kuma"} == 0
  for: 5m
  labels:
    severity: critical
  annotations:
    summary: "Uptime Kuma is down"
    description: "The Uptime Kuma instance is unreachable for more than 5 minutes."
```
