**English** · [Português (Brasil)](pt-BR-Logs-Eventos-e-Monitoramento)

# Logs, events and monitoring

The agent reports in four places: a CMTrace log next to the Intune Management Extension logs, the Windows Application event log, a JSON summary of the last runs, and a few values in the registry. Intune Remediations and custom compliance read the registry, so you can watch the fleet without collecting files.

## Log files

All files are in `C:\ProgramData\Microsoft\IntuneManagementExtension\Logs`. That folder is included when you collect diagnostics from a device in Intune (**Devices** > select the device > **Collect diagnostics**), so the WinAutoRepair logs come with it.

| File | Content |
|---|---|
| `WinAutoRepair.log` | The main log, in CMTrace format. Every run, policy change, deferral and self-update check. |
| `WinAutoRepair-YYYYMMDD-HHMMSS.log` | Archives of the main log. The log rotates at 5 MB and the four most recent archives are kept. |
| `WinAutoRepair-DISM.log` | DISM's own log for the last runs (`/LogLevel:3`). Rotated to `WinAutoRepair-DISM.lo_` at 10 MB. |
| `WinAutoRepair-SFC.log` | The `[SR]` lines SFC wrote to `CBS.log` during the last run. Rotated to `WinAutoRepair-SFC.lo_` at 10 MB. |
| `WinAutoRepair-Summary.json` | The result of the last completed run, and the last 10 runs. See [Summary JSON](#summary-json). |
| `WinAutoRepair-SelfUpdate-msiexec.log` | The verbose Windows Installer log of the last self-update. |

The logs stay on the device when the agent is uninstalled.

## Read the log with CMTrace

Open `WinAutoRepair.log` with CMTrace (`CMTrace.exe` from the Configuration Manager client tools) or the **Support Center Log File Viewer**. Each line has a time, a component, the context `SYSTEM` and a severity that CMTrace colors: warnings in yellow, errors in red.

| Component | Lines about |
|---|---|
| `Service` | Service start and stop, power events, wake-ups. |
| `Policy` | Policy changes the service picked up, and warnings about settings that have no effect. |
| `Engine` | Start and end of each cycle, the step summary, the plan. |
| `Schedule` | Missed occurrences, catch-up and its waiting time, a device clock that was wrong. |
| `Resilience`, `Checkpoint` | Interrupted cycles, resume, checkpoints. |
| `Safeguards` | Deferrals for power conditions and for the user of the device. |
| `Cleanup`, `Cleanmgr` | The native cleaner and the Disk Cleanup handlers. |
| `ChkDsk`, `DISM`, `SFC` | The repair tools: command line, result, duration. |
| `SelfUpdate` | Update checks, downloads, verification and installation. |
| `Uninstall` | Uninstall protection checks and key hardening. |

A complete cycle looks like this (one line per entry, CMTrace columns removed):

```text
==== WinAutoRepair 1.2.0 maintenance started | reason: Scheduled | mode: Full ====
Scheduled occurrence: 2026-12-09 02:00
Disk cleanup (all profiles): Freed 1.42 GB in 9184 files across 3 profile(s) (TempFiles 611.7 MB; BrowserCaches 488.3 MB; ErrorReportsAndLogs 196.4 MB; SystemCaches 84.6 MB; RecycleBin 71.4 MB); 41 in use/skipped. (52s)
Windows Disk Cleanup handlers: Success - Freed 87.9 MB (14 handlers). (1m48s)
Running: dism.exe /Online /Cleanup-Image /RestoreHealth /NoRestart /English /LogPath:"C:\ProgramData\Microsoft\IntuneManagementExtension\Logs\WinAutoRepair-DISM.log" /LogLevel:3 (timeout 150 min)
DISM RestoreHealth: Success - No component store corruption detected. (11m26s)
Running: sfc.exe /scannow (timeout 120 min)
SFC: Success - No integrity violations found. (7m58s)
Summary: Disk cleanup (all profiles)=Success (1.42 GB) | Windows Disk Cleanup handlers=Success (87.9 MB) | DISM RestoreHealth=Success/Healthy | SFC /scannow=Success/NoViolations
Total space freed: 1.51 GB
==== Maintenance finished: Success | duration 21m07s ====
```

With [verbose logging](Policy-Enable-Automatic-Maintenance) on, the log also has the output of DISM and SFC, one line per folder cleaned and the service's wake-ups.

## Events

The agent writes to the **Application** log with the source **WinAutoRepair**.

| ID | Level | When | Message starts with |
|---|---|---|---|
| 1000 | Information | A cycle finished with `Success`. | `WinAutoRepair 1.2.0: maintenance finished - Success (reason: ...` followed by one line per step, the space freed and the log path. |
| 1001 | Warning | A cycle finished with `Warning`, for example a cleanup after which the [disk space is still low](Policy-Low-Disk-Space). | `... maintenance finished - Warning ...` |
| 1002 | Error | A cycle finished with `Failed`, or a previous cycle could not complete and was marked as failed. | `... maintenance finished - Failed ...` or `WinAutoRepair: the previous maintenance cycle was interrupted by restarts 3 times.` / `ended unexpectedly without a system restart.` |
| 1003 | Warning | A cycle waits for power conditions or [for the user](Policy-Wait-for-the-User). Raised once per new reason. | `WinAutoRepair: maintenance deferred - <reason>.` |
| 1004 | Warning | A cycle left a restart pending. | `WinAutoRepair: a restart is required to finish the repair. The agent never restarts the device; use your Intune restart policy or ask the user.` |
| 1010 | Information | A cycle started. | `WinAutoRepair 1.2.0: maintenance started (reason: Scheduled, mode: Full).` |
| 1011 | Warning | A shutdown or service stop interrupted a cycle. | `WinAutoRepair: Shutdown or restart during '<step>'. Checkpoint saved (N step(s) done); the cycle resumes after the next boot.` |
| 1020 | Information | The service started. | `WinAutoRepair 1.2.0 service started (SYSTEM).` |
| 1021 | Information | The agent was uninstalled. | `WinAutoRepair 1.2.0 uninstalled (MSI).` |
| 1022 | Warning | Uninstall protection blocked a removal. | `WinAutoRepair: uninstall blocked by the 'Uninstall protection' policy (<why>).` |
| 1023 | Information | A removal was authorized with the password. | `WinAutoRepair: uninstall authorized with the policy password.` |
| 1024 | Error | An unexpected error ended the service. Windows starts it again after 60 seconds. | `WinAutoRepair 1.2.0: the service ended because of an unexpected error.` followed by the error and the place in the code. |
| 1030 | Information | `update --check` found a newer version. | `WinAutoRepair: Update available: 1.2.0 -> <version> (...).` |
| 1031 | Information | A self-update completed. | `WinAutoRepair: Self-update completed: 1.2.0 -> <version>.` |
| 1032 | Information | A self-update installation started. | `WinAutoRepair: Installing <version> (...; SHA-256 verified). The service will be restarted by Windows Installer.` |
| 1033 | Warning or Error | An update check or download failed after its retries (Warning), also because the source in the policy is not valid; or the installation failed (Error). | `WinAutoRepair: Failed to check/download the update: ...` or `WinAutoRepair: Self-update to <version> failed (...)` |
| 1034 | Error | A package was rejected by a trust check. | `WinAutoRepair: Update package REJECTED: ...` |

Filter them in PowerShell:

```powershell
Get-WinEvent -FilterHashtable @{ LogName = 'Application'; ProviderName = 'WinAutoRepair' } -MaxEvents 20 |
    Format-Table TimeCreated, Id, LevelDisplayName, Message -Wrap
```

## Summary JSON

`WinAutoRepair-Summary.json` is rewritten at the end of every completed run. Scripts and log collectors can read it instead of parsing the log.

```json
{
  "schemaVersion": "1.1",
  "generatedUtc": "2026-12-09T05:32:44.5173291Z",
  "computerName": "PC-0142",
  "osVersion": "10.0.26100.2894",
  "agentVersion": "1.2.0",
  "lastRun": {
    "startedUtc": "2026-12-09T05:11:37.0412688Z",
    "endedUtc": "2026-12-09T05:32:44.5173291Z",
    "durationSec": 1267,
    "durationFormatted": "21m07s",
    "reason": "Scheduled",
    "operationMode": "Full",
    "result": "Success",
    "summary": "Disk cleanup (all profiles)=Success (1.42 GB) | ...",
    "freedBytes": 1621350000,
    "freedFormatted": "1.51 GB",
    "rebootRequired": false,
    "steps": [
      {
        "stepId": "DISM_RestoreHealth",
        "name": "DISM RestoreHealth",
        "status": "Success",
        "exitCode": 0,
        "healthCode": "Healthy",
        "freedBytes": 0,
        "freedFormatted": "0 bytes",
        "rebootRequired": false,
        "durationSec": 686,
        "detail": "No component store corruption detected."
      }
    ]
  },
  "history": [ { "...": "the last 10 runs, newest first, with the same fields as history --json" } ],
  "status": { "...": "the same fields as status --json" }
}
```

| Field | Values |
|---|---|
| `lastRun.reason` | `Scheduled`, `CatchUp`, `OnDemand`, `ServiceTrigger`, `Manual`, `Resume`, `DeferredReboot` |
| `lastRun.operationMode` | `Full`, `RepairOnly`, `CleanupOnly`, `AuditOnly` |
| `lastRun.result` | `Success`, `Warning`, `Failed` |
| `steps[].stepId` | `FileCleanup`, `FileCleanup_Estimate`, `Cleanmgr`, `DISM_RestoreHealth`, `DISM_ScanHealth`, `SFC_Pass1`, `SFC_Pass2`, `SFC_VerifyOnly`, `CheckDisk`, `ComponentCleanup`, `RepairDeferred`, `DiskSpaceCheck`, `CycleTimeout` |
| `steps[].status` | `Success`, `Warning`, `Failed`, `Deferred`, `Skipped`, `Interrupted` |
| `steps[].healthCode` | DISM: `Healthy`, `Repaired`, `Unrepaired`, `Completed`, `Repairable`, `NonRepairable`. SFC: `NoViolations`, `Repaired`, `Unrepaired`, `CorruptionFound`, `StoreCorrupt`, `Busy`, `PendingReboot`, `Failed`, `Unknown`. chkdsk: `Healthy`, `Repaired`, `NeedsAttention`. Empty for other steps. |
| `history[]` | `startedUtc`, `endedUtc`, `reason`, `mode`, `result`, `freedBytes`, `restartRequired`, `summary`. Here `reason` can also be `LowDiskSpace`, and `result` can be `Interrupted` or `Cancelled`. |

Times ending in `Z` are UTC. `osVersion` is the Windows version with the update build revision (major.minor.build.UBR), read from `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion`. The `status` block holds the same fields as `WinAutoRepair.exe status`, including the self-update state at the time the file was written.

A cycle that is cancelled, interrupted or waiting does not rewrite the file, and neither does a cleanup for [low disk space](Policy-Low-Disk-Space): `lastRun` is always the last maintenance. The registry has the latest state in every case.

## Registry state

The agent keeps its state under `HKLM\SOFTWARE\WinAutoRepair`. These values are useful in scripts and are what the Intune scripts read:

| Value | Content |
|---|---|
| `Version` | The agent version. |
| `RunState` | `Idle`, `Running` or `Interrupted`. |
| `LastRunResult` | `Success`, `Warning`, `Failed`, `Interrupted`, `Cancelled`. Missing before the first run. |
| `LastRunSummary` | The one-line step summary. |
| `LastRunStartUtc`, `LastRunEndUtc`, `LastSuccessUtc` | Times in UTC. |
| `LastRunRebootRequired` | `1` when the last run left a restart pending. |
| `FirstStartUtc` | When the service first started on this device. |
| `LastProcessedToken` | The last [on-demand token](Policy-Run-Maintenance-Now) this device ran. |
| `LastCleanupUtc` | The last disk cleanup of any kind, in UTC. |
| `RunHistory` | The last 10 runs as JSON, the same data as `history --json`. |

Treat the rest of the key as internal. Do not write to it.

## Intune Remediations

The release ships a detection and a remediation script in `WinAutoRepair-IntuneScripts.zip`. Set them up as described in [Deploy with Intune](Deploy-with-Intune#add-remediations-optional).

`Detect-WinAutoRepairHealth.ps1` writes one line that you see in the **Pre-remediation detection output** column of the device status report:

```text
OK | v1.2.0 | Service=Running | Policy=On | State=Idle | Last=2026-12-09 02:11 Success | Disk cleanup (all profiles)=Success (1.42 GB) | ...
```

The device is reported as **With issues** (exit code 1) when the line starts with:

| Prefix | Cause |
|---|---|
| `NOT INSTALLED` | The program or the service is missing. |
| `SERVICE STOPPED` (or another state) | The service is not running. |
| `LAST RUN FAILED`, `LAST RUN INTERRUPTED` | The last cycle failed, or was marked as interrupted after three restarts. |
| `NO SUCCESS IN 35 DAYS` | Automatic maintenance is enabled and there was no successful run for 35 days. Before the first success, the days count from when the service first started. |
| `ERROR` | The script itself failed; the message follows. |

`Remediate-WinAutoRepairHealth.ps1` sets the service to start automatically, starts it, and, when automatic maintenance is enabled, runs `WinAutoRepair.exe trigger` so a new cycle starts. It does not reinstall a missing agent; that is the Win32 app's job.

## Custom compliance

`Discover-WinAutoRepairCompliance.ps1` and `WinAutoRepair-ComplianceRules.json` add a custom compliance check. The script returns:

| Setting | Type | Compliant when |
|---|---|---|
| `AgentInstalled` | Boolean | `True`: `WinAutoRepair.exe` exists. |
| `ServiceRunning` | Boolean | `True`: the service is running. |
| `LastRunHealthy` | Boolean | `True`: the last result is not `Failed` or `Interrupted`. |
| `DaysSinceLastSuccess` | Int64 | 35 or less. Before the first success it counts from the first service start; `999` when neither is known. |

The rules file has user-facing remediation text in English and Brazilian Portuguese. Assign the compliance policy only to devices that have automatic maintenance enabled, or `DaysSinceLastSuccess` will make standby devices non-compliant after 35 days.

## Related pages

- [Command line](Command-Line)
- [Troubleshooting](Troubleshooting)
- [Deploy with Intune](Deploy-with-Intune)
