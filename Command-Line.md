**English** · [Português (Brasil)](pt-BR-Linha-de-Comando)

# Command line

`WinAutoRepair.exe` is the service and its own console tool. Use it on a device to check the agent, read the effective policy, start a run or check for an update. It is installed in `C:\Program Files\WinAutoRepair` and is not on the `PATH`, so call it with the full path or from that folder.

Open an elevated prompt (PowerShell or Command Prompt as administrator). `run`, `trigger` and `update` refuse to work without elevation and return exit code 5.

## Commands

| Command | What it does |
|---|---|
| `status [--json]` | Service state, schedule, next run, last run, free space, self-update state and log paths. Running `WinAutoRepair.exe` with no command in a console does the same. |
| `history [--json]` | The last 10 runs with their results. |
| `policy [--json]` | The effective policy read from `HKLM\SOFTWARE\Policies\WinAutoRepair`, after defaults and range checks, and warnings about settings that have no effect. The uninstall password is never printed. |
| `trigger` | Asks the service to start a cycle now, as SYSTEM. |
| `run [--force] [--audit \| --repair-only \| --cleanup-only] [--verbose]` | Runs a cycle in this console. |
| `update [--check] [--json]` | Checks the update source, downloads and validates the package, and never installs it. |
| `update --now` | Asks the service to check, download, validate and install now. `--install` is accepted as a synonym. |
| `version` | Prints the installed version, for example `1.2.0`. |
| `help` | Prints the list of commands. |

Flags accept `--name`, `-name` or `/name`. Two more commands, `uninstall-check` and `cleanup-uninstall`, are called by the MSI during removal and are not meant to be run by hand.

## status

```powershell
& 'C:\Program Files\WinAutoRepair\WinAutoRepair.exe' status
```

```text
WinAutoRepair Maintenance Agent v1.2.0
------------------------------------------------------------------------
  Service                 : WinAutoRepair (Running)
  Automatic maintenance   : Enabled
  Operation mode          : Full
  Schedule                : Weekly (Wed) at 02:00, random delay up to 30 min
  Next run                : 2026-12-16 02:19
  State                   : Idle
  Last run                : 2026-12-09 02:11:37 -> 2026-12-09 02:32:44
  Last reason             : Scheduled
  Last result             : Success
  Last summary            : Disk cleanup (all profiles)=Success (1.42 GB) | Windows Disk Cleanup handlers=Success (87.9 MB) | DISM RestoreHealth=Success/Healthy | SFC /scannow=Success/NoViolations
  Space freed             : 1.51 GB
  Restart required        : No
  Last success            : 2026-12-09 02:32:44
  Last covered occurrence : 2026-12-09 02:00:00
  Last policy sync        : 2026-12-11 09:14:05
  Deferred                : -
  Pending OS restart      : None
  Free space              : 86.32 GB
  Low disk space cleanup  : Below 10 GB free, at most every 24 h
  Last cleanup            : 2026-12-09 02:11:37
  Uninstall protection    : On
  Log (CMTrace)           : C:\ProgramData\Microsoft\IntuneManagementExtension\Logs\WinAutoRepair.log
  JSON summary            : C:\ProgramData\Microsoft\IntuneManagementExtension\Logs\WinAutoRepair-Summary.json
------------------------------------------------------------------------
  Self-update             : Disabled
  Last check              : - (-)
  Detail                  : -
```

What the lines mean:

| Line | Meaning |
|---|---|
| Automatic maintenance | `Enabled`, or `Standby (policy not enabled)`. In standby the service still runs on-demand tokens, `trigger` requests and self-updates. |
| Next run | The next scheduled start on this device, with its random delay added. `-` in standby. |
| State | `Idle`, `Running` (with the current step), or `Interrupted` while a cycle waits to resume after a restart. |
| Last reason | `Scheduled`, `CatchUp`, `OnDemand`, `ServiceTrigger`, `Manual` (a console `run`), `Resume` or `DeferredReboot`. A cleanup for low disk space is not shown here; see [history](#history). |
| Last result | `Success`, `Warning`, `Failed`, `Interrupted`, `Cancelled`, or `NeverRun`. |
| Last summary | One entry per step: status, plus the DISM or SFC result or the space freed. |
| Last covered occurrence | The most recent scheduled occurrence the agent considers done or skipped. |
| Deferred | The time and the reason of a cycle that waits for power conditions or [for the user](Policy-Wait-for-the-User). `-` when nothing waits. |
| Pending OS restart | `CBS` and `WindowsUpdate` when Windows has a restart pending. |
| Free space | Free space on the system drive. |
| Low disk space cleanup | The threshold and the interval of [Clean up when disk space is low](Policy-Low-Disk-Space), or `Off`. |
| Last cleanup | The last disk cleanup of any kind. |
| Uninstall protection | `On`, `Off`, or `Unknown (open an elevated prompt to see it)` without elevation. |

With self-update enabled, the second block also shows the source, the update schedule, the next check, the available version and any reason the update is waiting. See [Agent self-update](Policy-Agent-Self-Update#what-you-see-on-the-device).

`status --json` prints the same data as JSON with camelCase names (`agentEnabled`, `nextScheduledRun`, `lastRunResult`, `systemDriveFree`, `selfUpdateLastCheck` and so on), for scripts.

## history

```powershell
& 'C:\Program Files\WinAutoRepair\WinAutoRepair.exe' history
```

```text
WinAutoRepair - last runs on this device, newest first (3)
------------------------------------------------------------------------
  2026-12-09 02:11  Success     21m07s    Scheduled, Full, 1.51 GB freed
      Disk cleanup (all profiles)=Success (1.42 GB) | Windows Disk Cleanup handlers=Success (87.9 MB) | DISM RestoreHealth=Success/Healthy | SFC /scannow=Success/NoViolations
  2026-12-04 15:02  Success     3m12s     LowDiskSpace, CleanupOnly, 14.20 GB freed
      Disk cleanup (all profiles)=Success (13.10 GB) | Windows Disk Cleanup handlers=Success (1.10 GB) | Free space on the system drive=Success/Enough
  2026-12-02 02:24  Success     38m16s    Scheduled, Full, 640.1 MB freed, restart required
      Disk cleanup (all profiles)=Success (611.7 MB) | Windows Disk Cleanup handlers=Success (28.4 MB) | DISM RestoreHealth=Success/Repaired | SFC /scannow=Success/Repaired
```

Each run has its start, result, duration, reason, operation mode and the space it freed, then the step summary. `, restart required` follows when a restart has to finish the repair. The list keeps the last 10 runs, also the ones that a restart or Ctrl+C ended and the cleanups for low disk space. A summary longer than 300 characters is cut.

`history` does not need elevation. `history --json` prints the fields `startedUtc`, `endedUtc`, `reason`, `mode`, `result`, `freedBytes`, `restartRequired` and `summary` for scripts.

## policy

```powershell
& 'C:\Program Files\WinAutoRepair\WinAutoRepair.exe' policy
```

The output starts with `Effective policy - HKLM\SOFTWARE\Policies\WinAutoRepair` and lists every setting as the agent applies it, including defaults for the policies that are not configured. Compare it with the profile when a device does not behave as you expect. For uninstall protection it shows whether protection is on, never the password.

Settings that have no effect are listed at the end, and the same lines go to the log (component `Policy`) when the policy changes:

```text
WARNING: "Run maintenance now" is enabled, but its run token is empty: nothing starts until it has one.
WARNING: "Disk cleanup": 'ScanJobs' is not a full local path, so it protects nothing.
```

With `--json` they are in the field `warnings`.

## trigger

```powershell
& 'C:\Program Files\WinAutoRepair\WinAutoRepair.exe' trigger
```

```text
Maintenance cycle requested from the WinAutoRepair service (SYSTEM).
```

The service starts a cycle with the operation mode of [Enable automatic maintenance](Policy-Enable-Automatic-Maintenance) (**Full** when that policy is not configured), within a few seconds. The run is a normal SYSTEM run: power and network conditions apply, it [waits for the user](Policy-Wait-for-the-User) when that policy is enabled, the Disk Cleanup handlers run, and the run resumes after a restart. The reason is `ServiceTrigger`. If the service is stopped, `trigger` starts it. The request survives a service restart, because it is stored in the registry before the service is signalled.

Use `trigger` from your own scripts and remote tools. The [remediation script](Deploy-with-Intune#add-remediations-optional) uses it too.

| Exit code | Meaning |
|---|---|
| 0 | The request was stored and the service was signalled. |
| 1 | The service could not be signalled (the message gives the reason). |
| 5 | Not elevated. |

## run

```powershell
& 'C:\Program Files\WinAutoRepair\WinAutoRepair.exe' run --audit --force
```

`run` executes the cycle in the console and shows the log as it goes, one line per entry (`[02:11:40] [DISM] Running: dism.exe ...`). Warnings are yellow and errors red.

| Option | Effect |
|---|---|
| (none) | Runs with the policy's operation mode. Refuses to start when [Enable automatic maintenance](Policy-Enable-Automatic-Maintenance) is not enabled: `The 'Enable automatic maintenance' policy is not enabled. Add --force to run anyway.` |
| `--force` | Runs even when that policy is not enabled, and ignores power and network conditions, the pending-restart deferral and the free-space check. Without it, a run that the power conditions hold back ends with `Maintenance not started: <reason>. Add --force to run anyway.` |
| `--audit` | **Audit only**: DISM `/ScanHealth`, SFC `/verifyonly` and a cleanup estimate. Changes nothing. |
| `--repair-only` | DISM and SFC only, with the file system check when [System repair](Policy-System-Repair) asks for it. |
| `--cleanup-only` | Disk cleanup only. |
| `--verbose` | Verbose logging for this run. |

Only one mode flag is used; `--audit` wins over `--cleanup-only`, which wins over `--repair-only`.

A console run under an administrator account skips the Windows Disk Cleanup handlers (`cleanmgr.exe`), which run only as SYSTEM. To get a complete run, use `trigger` instead. Press Ctrl+C to stop a console run: the current tool is ended, the cycle is recorded as `Cancelled` and it is not resumed later.

If a cycle is already running, `run` logs `A maintenance cycle is already running on this device.` and returns 0.

| Exit code | Meaning |
|---|---|
| 0 | The cycle ended with `Success` or `Warning`, waited for power conditions, or another cycle was running. |
| 1 | The cycle ended with `Failed`, or the policy is not enabled and `--force` was not given. |
| 5 | Not elevated. |
| 1223 | Cancelled with Ctrl+C. |

## update

```powershell
& 'C:\Program Files\WinAutoRepair\WinAutoRepair.exe' update --check
```

```text
Installed version : 1.2.0
Source            : GitHub sesantanajr/Intune-WinAutoRepair (latest release)
Result            : UpToDate
Detail            : Agent is already on the latest version (1.2.0).
```

`update` and `update --check` read the source of the [Agent self-update](Policy-Agent-Self-Update) policy (the official GitHub releases when the policy is not enabled), download the package when there is a newer one, run every integrity and identity check, and stop there. They do not install, and they do not wait for the update schedule, power conditions or an unmetered network. Use them to test a source or a pin before you assign the policy.

| Exit code | Meaning |
|---|---|
| 0 | Up to date. |
| 10 | A newer version is available and passed the checks. Event 1030 is raised. |
| 1 | The check failed or the package was rejected. `Detail` says why. |
| 5 | Not elevated. |

`update --json` prints the result as JSON.

`update --now` asks the service to run the full update right away, as SYSTEM: it skips the schedule and the power and network checks, waits while a maintenance cycle runs, and installs the package if it passes. A cycle that only waits for its conditions does not hold it back. It also clears the "skipped" state of a version that failed twice. Follow it with `status` and the log.

```text
Immediate update requested from the WinAutoRepair service. Follow it with 'WinAutoRepair.exe status' and the CMTrace log.
```

## Run it remotely

The commands work over PowerShell remoting:

```powershell
Invoke-Command -ComputerName PC-0142 -ScriptBlock {
    & 'C:\Program Files\WinAutoRepair\WinAutoRepair.exe' status --json | ConvertFrom-Json |
        Select-Object lastRunResult, lastRunEnd, lastRunSummary
}
```

Prefer `trigger` to `run` remotely, so the cycle does not depend on the remote session.

## Related pages

- [Logs, events and monitoring](Logs-Events-and-Monitoring)
- [Troubleshooting](Troubleshooting)
- [Policy reference](Policy-Reference)
