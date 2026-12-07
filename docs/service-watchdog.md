# Service watchdog for the maintenance window

Starts stopped Windows services and IIS app pools during the weekly maintenance window, so the application is back before users arrive instead of when someone notices.

The snippets below are written for this page; service names are placeholders.

## When it runs

```mermaid
flowchart TD
  T["Scheduled task<br/>every 15 min, runs as SYSTEM"] --> W{"Inside the<br/>maintenance window?"}
  W -- no --> X0["Exit 0: nothing to do"]
  W -- yes --> DC{"Domain controller<br/>reachable?"}
  DC -- no --> X1["Exit 0: service logon would fail,<br/>try again next run"]
  DC -- yes --> S["For each service in the config"]
  S --> R{"Running?"}
  R -- yes --> OK["Log OK, leave it alone"]
  R -- "stopped" --> ST["Start it, wait up to 60 s for Running"]
  S --> IIS["IIS service, then each app pool"]
  IIS --> P{"Pool started?"}
  P -- no --> SP["Start the pool"]
  ST --> F{"Anything failed<br/>or not found?"}
  SP --> F
  F -- yes --> X2["Exit 1, name what could not be recovered"]
  F -- no --> X3["Exit 0"]
```

## Configuration per server

Each server gets a JSON file that lists only what that server runs. Edits take effect on the next run, without reinstalling.

```json
{
  "window": { "dayOfWeek": "Sunday", "startHour": 17, "endHour": 21 },
  "domain": "corp.example.test",
  "windowsServices": [ "App Backend Host", "App Messaging Host" ],
  "iis": { "service": "W3SVC", "appPools": [ "App Pool" ] }
}
```

| Field | Notes |
|---|---|
| `window` | `startHour` inclusive, `endHour` exclusive, in server local time |
| `domain` | `null` skips the domain controller check |
| `windowsServices` | The service *name*, not the display name |
| `iis` | Remove the block on servers without IIS |

## Core of the script

```powershell
# Illustrative sketch, not the real script.
function Start-IfStopped([string]$Name) {
    $svc = Get-Service -Name $Name -ErrorAction SilentlyContinue
    if (-not $svc)                 { Write-Log "NOT FOUND $Name"; $failed.Add($Name); return }
    if ($svc.Status -eq 'Running') { Write-Log "OK        $Name"; return }

    if ($PSCmdlet.ShouldProcess($Name, 'Start-Service')) {
        Start-Service -Name $Name
        $svc.WaitForStatus('Running', [TimeSpan]::FromSeconds(60))
    }
}
```

`-WhatIf` gives a dry run that reports what it would start, and `-IgnoreWindow` lets it be tested outside the window. An installer script registers or removes the scheduled task.

## Decisions

- **Only stopped services are started.** A service that is running but unresponsive is not restarted. An unattended job should never bounce something that might be healthy.
- **Domain controller check first.** During patching the domain controller can be unreachable, and starting a service that logs on with a domain account then fails. Waiting one run is better than recording a false failure.
- **Not found is a failure.** A service listed in the config that does not exist is reported every run. That is why the config must be trimmed per server: a decommissioned service would bury real failures.
- **Names checked on the server.** .NET Framework service installers accept a different service name at install time, and a newer .NET service took its name from the assembly. The names in the config are confirmed with `Get-Service` on each server, not taken from source code.
- **Scheduled task, not a pipeline.** A CI/CD deployment job could do the same with central logs, but it needs a deployment agent on every production server, and there are none. The pipeline version exists but is not used. Running both is not allowed.
- **Not a container.** A Windows container has its own Service Control Manager and its own IIS; it cannot start services on the host.
