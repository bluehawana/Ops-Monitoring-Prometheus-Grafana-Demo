# Ops Monitoring Toolkit — Prometheus, Grafana and Windows server automation

**Four small tools that answer four operational questions for an enterprise .NET web application:** Is delivery healthy? Can a user load the site right now? Did the Windows services come back after maintenance? Is a credential about to expire?

The application is a long-lived .NET / IIS system on Windows servers, with newer services on Kubernetes and Azure databases around it. Visibility used to be mostly Splunk log searches. This toolkit moves day-to-day monitoring to Prometheus and Grafana, adds checks that logs cannot give, and automates two routine operations jobs.

**In a hurry?** [Architecture](#architecture) · [The four tools](#the-four-tools) · [How it's built](#how-its-built) · [About the source code](#about-the-source-code)

> This is the demo repository: a description of how the system works, with diagrams and small illustrative fragments. The source code is private and **can be reviewed on request** — see [About the source code](#about-the-source-code). This project belongs to Harvad Li — see [Ownership and use](#ownership-and-use).

| | |
|---|---|
| **What it is** | An observability and operations toolkit: a metrics stack, a black-box uptime monitor, a service watchdog and a credential-expiry monitor |
| **Stack** | Prometheus · Alertmanager · Grafana · blackbox exporter · Python exporters · Docker Compose · Kubernetes / OpenShift (Kustomize, Argo CD, Grafana Operator) · Azure Bicep and ARM · Azure Logic Apps · Azure Automation · PowerShell |
| **Watches** | Pipelines and pull requests, Argo CD sync and health, Azure SQL / Cosmos DB / Redis, Splunk log volumes, website uptime, Windows services and IIS app pools, app registration secrets and certificates |
| **Runs on** | Docker Compose on a VM or laptop; the same configuration on Kubernetes through GitOps; PowerShell scheduled tasks on Windows servers; an Azure Automation runbook |

## Why this project

- **Logs miss the silent outage.** Splunk already alerted on FATAL log lines. A site that hangs or returns 503 often writes no FATAL line at all, so nobody was told. Only a probe from the outside sees it.
- **Splunk dashboards were not where the team looked.** Delivery data (builds, pull requests, deployments) and platform data (databases, cluster) lived in different tools. One Grafana rotation puts them on one screen.
- **Maintenance windows leave services stopped.** After the weekly patch window, Windows services and IIS app pools sometimes stayed down until someone noticed on Monday morning.
- **Expired secrets cause outages that look like bugs.** An app registration secret that expires breaks authentication with no warning.

## The four tools

| Tool | Question it answers | How |
|---|---|---|
| **Metrics stack** | Is delivery healthy, and is the platform under it healthy? | Prometheus scrapes off-the-shelf and custom exporters; recording rules compute delivery indices and DORA-style metrics; Grafana shows a rotating set of dashboards; Alertmanager routes alerts. Details: [docs/metrics-stack.md](docs/metrics-stack.md) |
| **Website uptime monitor** | Can a user load the page right now — and if not, why? | The blackbox exporter requests the start page; only HTTP 200 counts as up and redirects are not followed, so the status code names the cause. Alerts go through Alertmanager to an Azure Logic App that sends the email. Details: [docs/website-monitor.md](docs/website-monitor.md) |
| **Service watchdog** | Did every Windows service and IIS app pool come back after the maintenance window? | A PowerShell script, run by a scheduled task every 15 minutes during the window, starts anything that is stopped and leaves running services alone. Details: [docs/service-watchdog.md](docs/service-watchdog.md) |
| **Credential-expiry monitor** | Which app registration secrets and certificates expire soon? | A daily Azure Automation runbook reads app registrations from Microsoft Graph with a managed identity and posts a warning / critical / expired report. Details: [docs/credential-expiry.md](docs/credential-expiry.md) |

## Architecture

```mermaid
flowchart LR
  subgraph Sources["What is measured"]
    CICD["CI/CD: pipelines,<br/>pull requests, work items"]
    ARGO["Argo CD<br/>apps: sync + health"]
    AZM["Azure Monitor<br/>SQL · Cosmos DB · Redis"]
    SPL["Splunk<br/>log volumes + alerts"]
    WEB["Public web page<br/>(.NET / IIS)"]
  end

  subgraph Stack["Metrics stack · Docker Compose or Kubernetes"]
    EX1["azure-devops-exporter"]
    EX2["azure-metrics-exporter"]
    EX3["Argo CD exporter (Python)"]
    EX4["Splunk log exporter (Python)"]
    BB["blackbox exporter"]
    P[("Prometheus<br/>recording + alert rules")]
    G["Grafana<br/>dashboard rotation"]
    AM["Alertmanager"]
  end

  CICD --> EX1 --> P
  AZM --> EX2 --> P
  ARGO --> EX3 --> P
  SPL --> EX4 --> P
  BB -- "probe" --> WEB
  BB --> P
  P --> G
  P --> AM --> LA["Azure Logic App<br/>sends the email"]

  subgraph Windows["Windows servers"]
    WD["Scheduled task:<br/>service watchdog"] --> SVC["Windows services<br/>IIS + app pools"]
  end

  subgraph Automation["Azure Automation"]
    RB["Daily runbook<br/>(managed identity)"] --> GR["Microsoft Graph<br/>app registrations"]
    RB --> N["Teams / email report"]
  end
```

The metrics stack and the website monitor share one design: exporters turn every source into Prometheus metrics, rules live in Prometheus, alerting lives in Alertmanager, and Grafana is only for looking. That keeps alerting working even where Grafana is not adopted. The watchdog and the credential monitor are deliberately not part of the stack — they act on things (start a service, read a directory) that a scraper should not.

### Tech summary

| Layer | What is used |
|---|---|
| **Collection** | Prometheus 3 · webdevops azure-devops-exporter and azure-metrics-exporter (one instance per Azure environment) · blackbox exporter · two custom Python exporters (Argo CD REST API, Splunk search API) |
| **Rules** | Recording rules for delivery health, DORA-style metrics, database and cluster utilisation · alert rules for deployments, databases, website uptime |
| **Dashboards** | Grafana with Prometheus, Splunk search and Splunk Observability datasources, provisioned from files (Compose) or Grafana Operator CRDs (Kubernetes) · a playlist that rotates the pages on a team screen, re-created by a job if it goes missing |
| **Alert delivery** | Alertmanager → webhook → Azure Logic App (Bicep) → Office 365 email |
| **Deployment** | Docker Compose for local and VM · Kustomize base + OpenShift overlay · Argo CD application · secrets from an external secret store · CI pipeline builds exporter images with immutable tags and commits the tag back for GitOps |
| **Windows automation** | PowerShell 5.1 · Windows Task Scheduler running as SYSTEM · WebAdministration module for IIS app pools |
| **Azure automation** | Azure Automation account (ARM template) · system-assigned managed identity with Graph `Application.Read.All` · daily schedule |

## How it's built

| Part | What it does |
|---|---|
| **Off-the-shelf exporters first** | Pipelines, pull requests and Azure database metrics come from maintained exporters. Custom code is only written where no exporter exists. |
| **Argo CD exporter** | A small Python service that polls the Argo CD API and exposes per-application sync status, health and deployed image as metrics. It caches the result for one poll interval, so Argo CD is queried at most once per interval however often Prometheus scrapes. |
| **Splunk log exporter** | Runs a fixed set of Splunk searches on a timer and turns the counts into metrics, so log volumes and Splunk alerts appear next to everything else in Grafana instead of in a separate tool. |
| **Delivery Health Index** | A recording rule that combines deploy success rate, number of out-of-sync apps and number of unhealthy apps into one 0–100 score, with the three drivers shown beside it so a drop can be explained. |
| **DORA-style metrics** | Deployment frequency and change failure rate from Argo CD sync results; build success rate and pipeline duration from CI. Pipeline duration is used as a stand-in for lead time, and the dashboard says so. |
| **Dashboard rotation** | Pipelines and PRs, Argo CD, databases, developer activity, CI tasks, Splunk logs, Splunk alerts, cluster and namespace health — rotated as a playlist on a team screen. |
| **Black-box probe** | Strict module: only 200 is healthy, redirects are not followed, TLS is required. Six alerts split the failure by cause, including one for "the monitor itself has no data". |
| **Alert email without Power Automate** | Alertmanager posts to a Logic App defined in Bicep; the Logic App sends the email. Recipients live in the Bicep parameters, and the trigger URL with its signature is kept as a file outside Git. |
| **Service watchdog** | A JSON file lists the services, app pools and window per server. The script checks the window, checks that a domain controller answers, then starts only what is stopped. |
| **Credential monitor** | Pages through all app registrations, classifies each secret and certificate as warning (≤14 days), critical (≤7 days) or expired, and sends one report. |

### Problems solved along the way

- **Silent outages** — a log-based alert cannot fire on a page that never logs an error. A strict black-box probe, with redirects not followed, turns "the site is down" into a specific status code: 0 for can't connect, 3xx, 4xx or 5xx.
- **Blocked notification route** — the obvious low-code path (Power Automate and Teams webhooks) was blocked by the organisation's data-loss-prevention policy, and a premium licence did not change that. Alertmanager → Logic App → email works within the rules.
- **Watchdog vs. domain outages** — during patching the domain controller is sometimes unreachable, and starting a service then fails with a logon error. The watchdog checks for a domain controller first and simply waits for the next run.
- **Never bounce a healthy service** — the watchdog only starts services that are stopped. A running but slow service is left for a person to decide.
- **Why not a container for the watchdog** — a Windows container has its own Service Control Manager and its own IIS, so it cannot start services on the host. A scheduled task can.
- **Service names are defaults, not facts** — .NET Framework service installers accept a different name at install time, so the configuration is checked against `Get-Service` on each server instead of trusted from source.
- **No double alerting** — the uptime probe runs in exactly one Prometheus. Running it in two would send every alert twice.
- **Corporate TLS inspection** — the Docker host behind an inspecting proxy needed the organisation's CA in its trust store to pull images, and containers that call internal APIs get a combined CA bundle mounted read-only; the website probe skips certificate verification on purpose because it checks reachability, not certificates.

## Status

- [x] Metrics stack running in Docker Compose with Prometheus, Alertmanager, Grafana and all exporters
- [x] Kubernetes / OpenShift deployment through Kustomize and Argo CD, with Grafana Operator dashboards
- [x] Delivery Health Index, DORA-style recording rules and database alert rules
- [x] Black-box website monitor with six cause-specific alerts
- [x] Logic App email delivery defined in Bicep
- [x] Service watchdog with dry-run mode and scheduled-task installer
- [x] Credential-expiry runbook with ARM template and setup script
- [ ] Move the email connection from a user account to a service account
- [ ] Deliver the watchdog through the CI/CD pipeline instead of a manual install (needs a deployment agent on each server)
- [ ] Real lead-time metric (commit to production) instead of the pipeline-duration stand-in

## About the source code

**The code can be reviewed on request.** It lives in private repositories and is not published here: it was written for a production system, and the configuration describes that system's environment. This repository describes the design only; the snippets in `docs/` are written for this page and are illustrative, not copied from the implementation.

If you are evaluating this work — for example in an interview process — ask, and I will walk you through the real code, the decisions behind it and a live run.

## Ownership and use

**© 2026 Harvad Li.** The text and diagrams in this repository are the owner's; the implementation is private and not licensed.

To ask about the work, or to request a code review, contact the owner through [GitHub](https://github.com/bluehawana) or [bluehawana.com](https://bluehawana.com/pages/contact.html).
