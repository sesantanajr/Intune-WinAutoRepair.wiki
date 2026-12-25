**English** · [Português (Brasil)](pt-BR-Como-Funciona)

# How it works

This page describes what the agent does on a device, in the order it does it: the service and its loop, what starts a cycle, the steps of a cycle, how an interrupted cycle resumes, how the repair tools are run, and how the agent updates and removes itself. The per-policy pages describe the settings; this page describes the machinery behind them.

## Components

| Component | Where | Role |
|---|---|---|
| `WinAutoRepair.exe` | `C:\Program Files\WinAutoRepair` | The Windows service and the [command-line tool](Command-Line), in one .NET Framework 4.8 executable. |
| Service **WinAutoRepair Maintenance Agent** (`WinAutoRepair`) | Services | Runs as LocalSystem, starts automatically (delayed start), restarts 60 seconds after a crash. |
| Policies | `HKLM\SOFTWARE\Policies\WinAutoRepair` | Written by Intune (ADMX ingestion) or Group Policy. The agent only reads them. |
| State | `HKLM\SOFTWARE\WinAutoRepair` | Last run, schedule bookkeeping, checkpoints, self-update state. |
| Logs | `C:\ProgramData\Microsoft\IntuneManagementExtension\Logs` | See [Logs, events and monitoring](Logs-Events-and-Monitoring). |
| Templates | `C:\Program Files\WinAutoRepair\PolicyDefinitions` | A reference copy of `WinAutoRepair.admx` and `en-US\WinAutoRepair.adml`. |

The agent has no network listener and no user interface. It reaches the network only for DISM repair content (through Windows) and for [self-update](Policy-Agent-Self-Update).

## The service loop

The service works in a loop on one worker thread:

1. Read the policy. If [Uninstall protection](Policy-Uninstall-Protection) is enabled, restrict the permissions of its key.
2. If a self-update installation is running, check on it and do nothing else.
3. If the policy has just changed, wait until it has been the same for 10 seconds, and do nothing else until then.
4. Decide whether a cycle is due (next section). If one is, run it and go back to step 1.
5. Otherwise, decide whether a self-update check is due, and run it.
6. Wait 30 seconds, or less if something wakes the loop.

These wake the loop at once: a change under the policy key (a registry watcher), resume from sleep or hibernation, a power change such as plugging in the charger, and the control codes sent by `WinAutoRepair.exe trigger` and `update --now`.

Policy changes therefore apply about 10 seconds after Intune or Group Policy wrote the last value, without restarting the service. Both write a profile value by value, sometimes over several seconds. The pause keeps the agent from starting a run with half of the settings.

## What starts a cycle

On each pass the service checks, in this order, and starts the first match:

1. **Resume.** A cycle that was interrupted by a shutdown, restart or power loss. See [Checkpoints and resume](#checkpoints-and-resume).
2. **Repair after restart.** A cycle deferred its repair because a restart was pending, and the device has restarted since. A repair-only cycle runs with reason `DeferredReboot`.
3. **On-demand token.** A [Run maintenance now](Policy-Run-Maintenance-Now) token this device has not run. Reason `OnDemand`, with the policy's scope.
4. **Trigger.** A request from `WinAutoRepair.exe trigger`. Reason `ServiceTrigger`, with the operation mode of [Enable automatic maintenance](Policy-Enable-Automatic-Maintenance).
5. **Schedule.** Only when **Enable automatic maintenance** is enabled: a scheduled occurrence that is due (`Scheduled`) or was missed (`CatchUp`). See [Maintenance schedule](Policy-Maintenance-Schedule).
6. **Low disk space.** Only when [Clean up when disk space is low](Policy-Low-Disk-Space) is enabled and the system drive is below its threshold. A cleanup runs with reason `LowDiskSpace`.

Only item 5 needs **Enable automatic maintenance**. If a console `run` holds the execution lock, the service waits and checks again on the next pass.

## The cycle

A cycle runs these steps. The operation mode decides which ones:

| Step | Full | Repair only | Disk cleanup only | Audit only |
|---|---|---|---|---|
| Power conditions, then [the user](Policy-Wait-for-the-User) | Yes | Yes | Yes | Yes |
| Native disk cleaner | Yes | | Yes | Estimate only |
| Windows Disk Cleanup handlers (`cleanmgr /sagerun:4242`) | Yes | | Yes | |
| Pending restart and free space checks | Yes | Yes | | |
| `chkdsk /scan`, if [System repair](Policy-System-Repair) asks for it | Yes | Yes | | |
| `DISM /RestoreHealth` | Yes | Yes | | `/ScanHealth` |
| `SFC /scannow`, second pass if needed | Yes | Yes | | `/verifyonly` |
| Component store cleanup (every 7 days at most) | Yes | | Yes | |

Cleanup goes first so that DISM has room to work. The file system check goes before DISM because a repair on a damaged file system does not last. DISM goes before SFC because SFC takes its good copies from the component store that DISM repairs. Component store cleanup goes last and never runs with a restart pending.

The result of the cycle is the worst step result: `Failed` if any step failed, `Warning` if any step warned or was deferred, otherwise `Success`. The agent then raises event 1000, 1001 or 1002 (plus 1004 if a restart is needed), writes the summary JSON and sets the state back to `Idle`.

While a cycle runs on AC power, the agent asks Windows not to go to sleep by itself. It checks the power source every minute and withdraws the request on battery. [Power and network conditions](Policy-Power-and-Network-Conditions#how-the-device-is-kept-awake) has the setting.

The agent never restarts the device. When the repair needs a restart, it says so in the log, the event, `status` and the summary, and the repair continues at the next cycle after your restart policy or the user restarts.

## Checkpoints and resume

Before each step, the agent records the step in the registry; when the step ends without failing, it records it as done, with its result. When Windows shuts down or the service stops during a cycle, the agent ends the running tool, marks the cycle as `Interrupted` and raises event 1011:

```text
Shutdown or restart during 'DISM_RestoreHealth'. Checkpoint saved (2 step(s) done); the cycle resumes after the next boot.
```

After the next boot, and 5 minutes after the device starts or resumes, the service resumes the cycle with the same mode and the same power and network bypass:

```text
==== WinAutoRepair 1.2.0 maintenance started | reason: Resume | mode: Full | resume attempt 1/3 ====
Step 'FileCleanup' finished before the interruption; not repeated.
Step 'Cleanmgr' finished before the interruption; not repeated.
```

Steps that were done are not repeated. Their results, and the space they freed, are part of the final result. A step that failed or was interrupted runs again.

A power loss gives the service no chance to mark the cycle. After the boot, the agent sees a cycle still marked `Running` from an earlier boot and treats it the same way. It recognizes a restart by a registry key that Windows discards at shutdown, so a changed clock or fast startup does not mislead it.

Two cases are given up, to avoid a loop, with event 1002:

- The cycle was interrupted by restarts three times. The result is `Interrupted`.
- The cycle was left `Running` without a restart in between, which means the service process ended unexpectedly. The result is `Failed`. When an error of the agent itself ended the process, event 1024 names the error.

A cycle cancelled with Ctrl+C in a console `run` is recorded as `Cancelled` and never resumed. A cleanup for low disk space is not resumed either: another one starts if the space is still low.

## One cycle at a time

A cycle holds the system-wide mutex `Global\WinAutoRepair.Execution`, so the service and a console `run` never run at the same time. The mutex is created with access for SYSTEM and Administrators only. A mutex with that name created by another account is ignored, so a standard user cannot block maintenance by creating it first.

A self-update check waits while a cycle runs, and no cycle starts while a self-update installation runs.

## How the tools run

DISM, SFC, `cleanmgr.exe` and `chkdsk.exe` run as child processes with no window, at below-normal priority, inside a Windows Job Object that ends every process of the tool when the job closes. That happens when a tool reaches its time limit, when the cycle is cancelled or interrupted, and if the agent itself ends. If the job cannot be ended, the agent falls back to `taskkill /T /F`.

DISM runs with `/English`, so its output can be read the same way on every display language, and writes its own log to the logs folder. The agent decides the DISM result from the corruption totals DISM writes to `CBS.log` during the run, and the SFC result from the message `sfc.exe` prints and the `[SR]` lines of `CBS.log`. It compares that message with the texts in the language files of Windows itself, so SFC results are right in every display language.

Each tool has a time limit, and the whole cycle stops after 8 hours with a failed `Cycle time limit` step. Time asleep does not count. See [Timeouts and fixed values](#timeouts-and-fixed-values).

## Self-update flow

1. On its schedule, the service reads the source of the [Agent self-update](Policy-Agent-Self-Update) policy and finds the newest version (or the pinned one).
2. If the version is newer than the installed one, it downloads the MSI to `C:\Program Files\WinAutoRepair\Updates`.
3. It checks the SHA-256 or the signer, the product identity and the version. A failure here deletes the file and raises event 1034.
4. It starts `msiexec` silently, without a restart, and raises event 1032.
5. Windows Installer stops the service, replaces the files and starts the service again.
6. The new service confirms its version, raises event 1031 and deletes the downloaded file.

If the service comes back on the old version, Windows Installer rolled back: the agent raises event 1033 and tries again 60 minutes later, at most twice per version. If nothing confirms within 45 minutes awake, the installation is marked as failed.

## Uninstall flow

1. Windows Installer runs `WinAutoRepair.exe uninstall-check` as SYSTEM before anything is removed. With [Uninstall protection](Policy-Uninstall-Protection) active and no valid password, it returns an error, the removal rolls back and event 1022 is raised. Upgrades skip this check.
2. After the service stops, `WinAutoRepair.exe cleanup-uninstall` raises event 1021, removes the `StateFlags4242` values of the Disk Cleanup handlers, deletes `HKLM\SOFTWARE\WinAutoRepair` and the downloaded update packages.
3. Windows Installer removes the program files, the service and the event source registration.

The logs in `C:\ProgramData\Microsoft\IntuneManagementExtension\Logs` are kept. The policy values under `HKLM\SOFTWARE\Policies\WinAutoRepair` belong to Intune or Group Policy and stay until those remove them.

## Timeouts and fixed values

These values are built into the agent and are not configurable.

| Item | Value |
|---|---|
| Service loop heartbeat | 30 seconds |
| Time without a further change before a changed policy counts | 10 seconds |
| Wait after boot or resume before a catch-up, a resume or a cleanup for low disk space | 5 minutes |
| Time a device must be left alone to count as not in use | 5 minutes |
| On-time window of a scheduled maintenance run | 20 minutes after the scheduled time plus the random delay |
| On-time window of a scheduled self-update check | 60 minutes after the scheduled time plus the random delay |
| Oldest missed occurrence that still catches up | 30 days |
| Uptime with the corrected clock before a wrong date in the state is given up | 2 hours |
| Resume attempts of an interrupted cycle | 3 |
| Maximum cycle duration | 480 minutes |
| `DISM /RestoreHealth` and `/ScanHealth` | 150 minutes |
| Each `SFC` pass | 120 minutes |
| Windows Disk Cleanup handlers | 60 minutes |
| `chkdsk /scan` | 60 minutes |
| Component store cleanup | 120 minutes, at most once every 7 days |
| Free space needed on the system drive for a repair | 1024 MB |
| Minimum age of files in `SoftwareDistribution\Download` | 3 days |
| Minimum age of `CbsPersist_*` logs | 7 days |
| Main log size before rotation | 5 MB, 4 archives kept |
| Runs kept in the history | 10 |
| DISM and SFC log size before rotation | 10 MB |
| Self-update download | HTTPS only, 5 redirects, 5-minute timeout, 100 MB maximum |
| Self-update retries after a network error | 2, 60 minutes apart |
| Self-update retry when another installation runs (`1618`) | 30 minutes |
| Self-update retry after a failed installation | 60 minutes, at most 2 failures per version |
| Self-update installation watchdog | 45 minutes |
| Service restart after a crash | 60 seconds, for the first three failures; the count resets after 1 day |

## Related pages

- [Security](Security)
- [Logs, events and monitoring](Logs-Events-and-Monitoring)
- [Policy reference](Policy-Reference)
