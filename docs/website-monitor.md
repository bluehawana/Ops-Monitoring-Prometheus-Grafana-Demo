# Website uptime monitor

A black-box check from the user's side: can someone load the start page right now, yes or no — and if not, why. It does not read logs, so it catches the outage that never writes an error line.

The snippets below are written for this page. Hostnames are placeholders.

## Flow

```mermaid
flowchart LR
  BB["blackbox exporter<br/>module: strict 200"] -- "GET, no redirects" --> SITE["Start page<br/>(.NET on IIS, primary + standby)"]
  P["Prometheus"] -- "scrape /probe every 30 s" --> BB
  P -- "rules" --> AM["Alertmanager"]
  AM -- "webhook" --> LA["Azure Logic App"]
  LA -- "Office 365 connector" --> MAIL["Email to the support group"]
  P --> G["Grafana: uptime dashboard"]
```

The application is hybrid: a primary on-premises Windows host and a standby VM in Azure used during failover. "Down" means a user cannot load the page, whichever side should be serving.

## The strict probe

Only HTTP 200 is healthy, and redirects are not followed. Every other outcome makes `probe_success` 0 and leaves the real status code in `probe_http_status_code`.

```yaml
# Illustrative blackbox module
modules:
  http_strict_200:
    prober: http
    timeout: 10s
    http:
      method: GET
      valid_status_codes: [200]
      follow_redirects: false
      fail_if_not_ssl: true
      preferred_ip_protocol: ip4
      tls_config:
        insecure_skip_verify: true   # reachability check, not a certificate audit
```

```yaml
# Illustrative scrape job: each target gets its own alert series
- job_name: website
  metrics_path: /probe
  params: { module: [http_strict_200] }
  static_configs:
    - targets: ["https://app.example.test/start"]
  relabel_configs:
    - source_labels: [__address__]
      target_label: __param_target
    - source_labels: [__param_target]
      target_label: instance
    - target_label: __address__
      replacement: blackbox:9115
```

## Alerts by cause

| Situation | Signal | Severity |
|---|---|---|
| Cannot open the page at all (DNS, refused, TLS, timeout) | `probe_success == 0` and status code `0` | critical |
| Server error | status code `>= 500` | critical |
| Client error (404, 401, 403) | status code `400–499` | warning |
| Unexpected redirect (301, 302) | status code `300–399` | warning |
| Loads, but slowly | `probe_duration_seconds > 5` | warning |
| The monitor itself has no data | `absent(probe_success)` | critical |

```yaml
# Illustrative rule
- alert: WebsiteUnreachable
  expr: probe_success{job="website"} == 0 and probe_http_status_code{job="website"} == 0
  for: 1m
  labels: { severity: critical }
  annotations:
    summary: "Website will not open ({{ $labels.instance }})"
```

The last alert matters: if the exporter or the scrape breaks, every other alert goes quiet. `absent()` turns that silence into an alert.

## Getting the email out

```mermaid
sequenceDiagram
  participant AM as Alertmanager
  participant LA as Logic App (Bicep)
  participant O as Office 365 connection
  AM->>LA: POST alert group (JSON)
  LA->>LA: build subject and body from labels and annotations
  LA->>O: Send email to recipients parameter
  O-->>LA: 200
```

- The first choice, Power Automate or a Teams webhook, was blocked by the organisation's data-loss-prevention policy. A premium licence did not help, because the policy is checked before licensing.
- Direct SMTP from Alertmanager needs an internal relay; Alertmanager supports only PLAIN, LOGIN and CRAM-MD5 authentication, so an app-registration-based mail permission would not work either.
- A Logic App with an HTTP trigger works within the rules. It is defined in Bicep, recipients are a Bicep parameter, and the trigger URL (which carries a signature) is read by Alertmanager from a file that is not in Git.
- The Office 365 connection must be authorised once in the portal after deployment. It is authorised as a user, so it is listed as a risk until it moves to a service account.

## Running it

- Locally: `docker compose up -d` starts blackbox exporter, Prometheus, Alertmanager and Grafana on shifted ports, so it can run beside the main metrics stack.
- Later: the blackbox module, the scrape job, the rules and the Alertmanager route are plain files and can be dropped into the cluster's Prometheus. Only one Prometheus should run the probe, or every alert arrives twice.
- Whatever runs the probe needs network access to the site. A laptop on VPN has it; a cluster may need an egress rule.
- Before trusting it, push a fake alert into Alertmanager and check that the email arrives.
