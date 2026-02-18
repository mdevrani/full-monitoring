# Full-Stack Observability Stack

> **Template : The "Full-Stack Observability" Stack**
> Stack: **Prometheus + Grafana + Alertmanager + Datadog Agent** on GCP/GKE

---

## Overview

A centralized monitoring hub that gives you metrics, alerts, and dashboards — all version-controlled. Run it locally for dev testing or deploy it as a sidecar stack in production.

| Layer | Tool | Purpose |
|-------|------|---------|
| Metrics storage | Prometheus | Scrape and store all metrics (15-day retention) |
| Alerting | Alertmanager | Route alerts → Slack, PagerDuty, email |
| Visualization | Grafana | Pre-built dashboards for infra + app SLOs |
| Host metrics | Node Exporter | CPU, memory, disk, network per node |
| Container metrics | cAdvisor | Container-level resource usage (dev) |
| Cloud-native APM | Datadog Agent | DaemonSet for logs, traces, K8s events (prod) |

---

## Folder Structure

```
.
├── docker-compose.yml              # Spin up everything locally in one command
├── prometheus/
│   ├── prometheus.yml              # Scrape configs + K8s SD (commented for prod)
│   ├── alertmanager.yml            # Routes alerts to Slack / PagerDuty
│   └── alerts/
│       ├── infrastructure.yml      # CPU, memory, disk, target-down rules
│       └── application.yml         # Error rate, latency, pod crash, SLO rules
├── grafana/
│   ├── dashboards/
│   │   ├── infra-overview.json     # Host metrics + container health dashboard
│   │   └── app-slos.json           # Error budget, latency, availability dashboard
│   └── provisioning/
│       ├── datasources/
│       │   └── prometheus.yaml     # Auto-configures Prometheus datasource
│       └── dashboards/
│           └── default.yaml        # Auto-loads all JSON files in dashboards/
├── datadog/
│   └── datadog-agent.yaml          # DaemonSet — logs, APM, K8s events, processes
└── README.md
```

---

## Local Quickstart

```bash
# Start the full stack (Prometheus + Grafana + Alertmanager + Node Exporter + cAdvisor)
docker compose up -d

# Check everything is healthy
docker compose ps

# Tail logs
docker compose logs -f grafana
```

| Service | URL | Credentials |
|---------|-----|-------------|
| Grafana | http://localhost:3001 | admin / admin |
| Prometheus | http://localhost:9090 | — |
| Alertmanager | http://localhost:9093 | — |
| Node Exporter | http://localhost:9100/metrics | — |
| cAdvisor | http://localhost:8080 | — |

---

## Dashboards — The "Magic" Bit

Grafana dashboards live as JSON files in `grafana/dashboards/`. They're auto-loaded by the provisioning config on startup.

```
grafana/dashboards/
├── infra-overview.json    # CPU gauge, memory gauge, CPU trend, container metrics
└── app-slos.json          # Availability %, P99 latency, error rate, throughput
```

**The golden rule:** Export dashboards from the Grafana UI → save as JSON to this folder → commit to git. No more "I accidentally deleted the dashboard" disasters.

```bash
# Export a dashboard via Grafana API
curl -s "http://admin:admin@localhost:3001/api/dashboards/uid/infra-overview" \
  | jq '.dashboard' > grafana/dashboards/infra-overview.json
```

**To add a new dashboard:**
1. Build it in the Grafana UI
2. Click Share → Export → Save to file
3. Move the JSON to `grafana/dashboards/`
4. Commit: `git add grafana/dashboards/ && git commit -m "feat: add payments-service dashboard"`

---

## Alert Rules Included

### Infrastructure Alerts (`prometheus/alerts/infrastructure.yml`)

| Alert | Threshold | Severity |
|-------|-----------|----------|
| HighCPUUsage | CPU > 85% for 5m | Warning |
| CriticalCPUUsage | CPU > 95% for 2m | Critical |
| HighMemoryUsage | Memory > 85% for 5m | Warning |
| DiskSpaceLow | Disk > 80% for 10m | Warning |
| DiskSpaceCritical | Disk > 95% for 5m | Critical |
| PrometheusTargetDown | Any target down 1m | Critical |

### Application SLO Alerts (`prometheus/alerts/application.yml`)

| Alert | Threshold | Severity |
|-------|-----------|----------|
| HighErrorRate | HTTP 5xx > 5% for 2m | Warning |
| CriticalErrorRate | HTTP 5xx > 10% for 1m | Critical |
| HighLatencyP99 | P99 > 2s for 5m | Warning |
| PodCrashLooping | >3 restarts in 15m | Critical |
| ContainerCPUThrottling | >25% throttled for 10m | Warning |
| ContainerMemoryNearLimit | >85% of limit for 5m | Warning |

---

## Deploying to Production GKE

### Step 1: Deploy the Datadog Agent DaemonSet

```bash
# Create the monitoring namespace
kubectl create namespace monitoring

# Store your Datadog API key as a K8s secret
kubectl create secret generic datadog-secret \
  --from-literal=api-key=YOUR_DD_API_KEY \
  --from-literal=app-key=YOUR_DD_APP_KEY \
  -n monitoring

# Deploy the DaemonSet
kubectl apply -f datadog/datadog-agent.yaml
```

### Step 2: Enable K8s Service Discovery in Prometheus

Uncomment the `kubernetes-pods` scrape config in `prometheus/prometheus.yml`. It automatically discovers any pod with the annotation:

```yaml
annotations:
  prometheus.io/scrape: "true"
  prometheus.io/port:   "3000"
  prometheus.io/path:   "/metrics"
```

### Step 3: Connect Alertmanager to Slack

Edit `prometheus/alertmanager.yml`:
```yaml
global:
  slack_api_url: "https://hooks.slack.com/services/YOUR/ACTUAL/WEBHOOK"
```

---

## Prometheus Hot-Reload

After changing `prometheus.yml` or alert rules, reload without restarting:

```bash
# Docker Compose
curl -X POST http://localhost:9090/-/reload

# In-cluster
kubectl exec -n monitoring deploy/prometheus -- \
  curl -X POST http://localhost:9090/-/reload
```

---

## Pro Tips

**1. Add a service to Prometheus scraping:**
```yaml
# In prometheus/prometheus.yml, add under scrape_configs:
- job_name: "payment-service"
  static_configs:
    - targets: ["payment-service:3000"]
  metrics_path: "/metrics"
```

**2. Tune alert thresholds per environment:**
Create environment-specific overrides:
```bash
# Override alertmanager route for dev (less noise)
docker compose -f docker-compose.yml \
  -f docker-compose.dev-overrides.yml up -d
```

**3. Long-term storage:** Prometheus's 15-day retention is fine for local/dev. For production, consider [Thanos](https://thanos.io/) or [VictoriaMetrics](https://victoriametrics.com/) to push metrics to GCS for long-term storage.

**4. Correlate with Datadog:** The Datadog agent and Prometheus can run side by side. Use Datadog for APM/tracing, Prometheus/Grafana for infrastructure dashboards — they complement each other.
