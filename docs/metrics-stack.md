# Metrics stack: from Splunk searches to Prometheus and Grafana

The metrics stack collects delivery and platform data into Prometheus, computes a small set of team-level indicators with recording rules, and shows them on a rotating Grafana screen. Alerting stays in Alertmanager.

The snippets below are written for this page to show the shape of the configuration. They are not the production files.

## Two deployment shapes, one configuration

```mermaid
flowchart TB
  subgraph Compose["Docker Compose (laptop or VM)"]
    C1["prometheus.yml + rules/"]
    C2["Grafana provisioning<br/>(datasources + dashboard JSON)"]
    C3["alertmanager.yml"]
  end

  subgraph K8s["Kubernetes / OpenShift (GitOps)"]
    GIT["Git repository<br/>Kustomize base + overlay"] --> ARGO["Argo CD Application"]
    ARGO --> DEP["Deployments, Services, PVCs, Routes"]
    ARGO --> GOP["Grafana Operator CRDs<br/>(Grafana, datasources, dashboards)"]
    ARGO --> ES["ExternalSecret<br/>(tokens from a secret store)"]
    ARGO --> JOB["Init job: creates the<br/>dashboard playlist"]
    ARGO --> PX["Small proxy so an external<br/>observability UI can be embedded"]
  end

  CI["CI pipeline"] -- "build exporter images,<br/>immutable tag" --> REG[("Container registry")]
  CI -- "commit new tag to overlay<br/>[skip ci]" --> GIT
  REG --> DEP
```

The same Prometheus rules and dashboards are used in both shapes. Compose is the fast loop for trying a new rule; Kubernetes is where the team screen runs. The CI pipeline never deploys directly: it pushes an image with an immutable tag and commits that tag to the overlay, and Argo CD does the rest.

## Sources and exporters

| Source | Exporter | What becomes a metric |
|---|---|---|
| CI/CD (pipelines, pull requests, work items) | `azure-devops-exporter` (off the shelf) | Build result and duration per pipeline, open pull requests per branch, work items |
| Azure SQL, Cosmos DB, Redis | `azure-metrics-exporter` (off the shelf, one instance per Azure environment) | DTU / CPU / storage, availability, RU consumption, memory and server load |
| Argo CD | Custom Python exporter | Per-application sync status, health, deployed image, sync operations |
| Splunk | Custom Python exporter | Counts from a fixed set of saved searches: log volume by level, triggered Splunk alerts |
| Kubernetes cluster | No exporter: Grafana queries the existing observability service directly as a second datasource | Nodes ready, pods failed, restarts per namespace, unavailable deployments |

### Shape of a custom exporter

Both custom exporters follow the same pattern: no framework, a single HTTP handler, and a cache that limits how often the upstream API is called.

```python
# Illustrative sketch, not the real exporter.
CACHE = {"body": "", "ts": 0}

def collect():
    lines = ["# TYPE app_health_status gauge"]
    for app in fetch_apps():                      # one call to the upstream REST API
        healthy = 1 if app.health == "Healthy" else 0
        lines.append(f'app_health_status{{app="{app.name}"}} {healthy}')
    return "\n".join(lines) + "\n"

def handle_metrics():
    if time.time() - CACHE["ts"] > POLL_INTERVAL:
        CACHE["body"], CACHE["ts"] = collect(), time.time()
    return CACHE["body"]
```

Tokens are read from environment variables or a mounted file, never from the image.

## Recording rules

Dashboards query recording rules, not raw series. That keeps the dashboards fast and means a metric definition lives in one place.

| Rule group | Examples |
|---|---|
| Delivery overview | deploy success / failure rate (5 min), out-of-sync apps, unhealthy apps, **Delivery Health Index** |
| DORA-style | deployment frequency (1 day), change failure rate (7 days), build success rate, pipeline duration |
| Platform | build success by pipeline, active pull requests by target branch, apps healthy / synced, cluster CPU and memory, restarts by namespace |
| Databases | SQL DTU / CPU / storage %, failed connections, deadlocks, Cosmos DB availability and RU %, Redis memory and hit ratio |

### Delivery Health Index

One number for the team review, with the reasons next to it.

```yaml
# Illustrative: the idea, simplified.
- record: delivery:health_index:score
  expr: |
    100
      * clamp_max(delivery:deploy_success_rate:ratio5m, 1)
      - 5  * clamp_max(delivery:outofsync_apps:count, 10)
      - 10 * clamp_max(delivery:unhealthy_apps:count, 5)
- record: delivery:improvement_pressure:score
  expr: 100 - delivery:health_index:score
```

How the team uses it:

1. Look at the trend of the index first.
2. If it drops, look at which driver moved: failed deploys, out-of-sync apps or unhealthy apps.
3. Failed deploys → read the failing sync events. Out of sync → look for configuration drift or manual changes. Unhealthy → look at readiness probes and pod events.
4. Check whether the index recovers within one or two deployment cycles.

### Honest proxies

Some DORA metrics cannot be measured exactly from the data available. The rules say what they use instead:

- **Deployment frequency** — successful Argo CD syncs per day.
- **Change failure rate** — failed syncs as a share of all syncs over 7 days.
- **Lead time** — average pipeline duration. This is not commit-to-production time, and the dashboard labels it as a stand-in.

## Alert rules

| Area | Alerts |
|---|---|
| Deployments | deploy success rate low, app out of sync, app unhealthy, sync failing |
| Databases | SQL unavailable, high DTU, deadlocks, Cosmos DB low availability, high RU, Redis high memory, Service Bus dead-letter queue growing |

Routing is grouped by alert name and team. Grafana does not send alerts.

## Dashboard rotation

```mermaid
flowchart LR
  D1["Pipelines and PRs"] --> D2["Argo CD (cluster)"] --> D3["Databases"] --> D4["Argo CD (apps)"]
  D4 --> D5["Developer activity"] --> D6["CI tasks"] --> D7["Splunk logs"] --> D8["Splunk alerts"]
  D8 --> D9["Cluster health"] --> D10["Namespace health"] --> D1
```

A Grafana playlist rotates these on a team screen. Grafana does not provision playlists from files, so a small job creates the playlist through the Grafana HTTP API after each deploy, and re-creates it if someone deletes it.

## Moving off Splunk, step by step

1. List the Splunk dashboards and alerts that people actually open or act on.
2. For each one, decide: replace with a native Prometheus metric, keep the search but export its count (Splunk log exporter), or drop it.
3. Prefer instrumenting the service or using an existing exporter over translating SPL.
4. Add the alert to Prometheus rules only once the metric is stable, and route it through Alertmanager.
5. Keep log search in Splunk for investigation. Metrics are for "is something wrong", logs are for "why".
