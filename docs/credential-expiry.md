# Credential-expiry monitor

A daily check of every app registration's client secrets and certificates. Anything that expires within the warning period is reported before it breaks a login.

The snippets below are written for this page.

## Flow

```mermaid
flowchart LR
  SCH["Daily schedule"] --> RB["Azure Automation runbook<br/>(PowerShell)"]
  RB -- "managed identity token" --> GR["Microsoft Graph<br/>/applications"]
  GR --> RB
  RB --> C{"Days left?"}
  C -- "≤ 0" --> E["EXPIRED"]
  C -- "≤ 7" --> CR["CRITICAL"]
  C -- "≤ 14" --> WA["WARNING"]
  E & CR & WA --> REP["One report, sorted by days left"]
  REP --> TEAMS["Teams message (optional)"]
  REP --> MAIL["Email (optional)"]
```

## How it is set up

| Piece | What it is |
|---|---|
| ARM template | Automation account with a system-assigned managed identity, the runbook, the PowerShell modules it needs, a daily schedule and the job link between schedule and runbook |
| Setup script | Deploys the template, uploads and publishes the runbook, and grants the managed identity the Graph application permission `Application.Read.All` |
| Runbook | Authenticates with the managed identity, pages through all app registrations, classifies credentials, sends the report |

No secret is stored for the monitor itself: the managed identity is the credential, so the tool that watches for expiring secrets has none of its own to expire.

## Core of the runbook

```powershell
# Illustrative sketch, not the real runbook.
Connect-AzAccount -Identity | Out-Null
$token = (Get-AzAccessToken -ResourceUrl 'https://graph.microsoft.com').Token
$uri   = 'https://graph.microsoft.com/v1.0/applications?$select=displayName,passwordCredentials,keyCredentials'

$apps = do {
    $page = Invoke-RestMethod -Uri $uri -Headers @{ Authorization = "Bearer $token" }
    $page.value
    $uri = $page.'@odata.nextLink'
} while ($uri)

foreach ($app in $apps) {
    foreach ($cred in @($app.passwordCredentials) + @($app.keyCredentials)) {
        $daysLeft = ([datetime]$cred.endDateTime - (Get-Date)).Days
        if ($daysLeft -le $WarningDays) { <# add to report with severity #> }
    }
}
```

## Decisions

- **Thresholds are parameters.** Warning at 14 days and critical at 7 by default; teams with slower change processes can raise them.
- **One report, not one alert per credential.** A single message sorted by days left is easier to act on than a stream of alerts.
- **Read-only permission.** The identity can read app registrations and nothing else. Renewing a secret stays a human task.
- **Notification channels are optional.** If neither a webhook nor a mail relay is configured, the report is still written to the job output, so the run history in Azure Automation is itself a record.
