**English** · [Português (Brasil)](pt-BR-Politica-Manutencao-Automatica)

# Enable automatic maintenance

This policy turns scheduled maintenance on and selects what each cycle does. It is the main switch of the agent: until it is enabled, the service stays installed but runs nothing on a schedule.

## What the policy controls

- Whether the agent runs maintenance on the schedule set in [Maintenance schedule](Policy-Maintenance-Schedule), including catch-up runs after the device was off.
- The **operation mode** of scheduled runs, catch-up runs and runs started with `WinAutoRepair.exe trigger`.
- Verbose logging, for troubleshooting.

| Operation mode | What a cycle does |
|---|---|
| **Full** | Disk cleanup first, so the repair has room to work, then `DISM /Online /Cleanup-Image /RestoreHealth`, `SFC /scannow` (and a second SFC pass when needed), then component store cleanup at most every 7 days. |
| **Repair only** | DISM and SFC. No disk cleanup and no component store cleanup. |
| **Disk cleanup only** | Disk cleanup and component store cleanup. No DISM or SFC repair. |
| **Audit only** | An estimate of what cleanup would free, `DISM /ScanHealth` and `SFC /verifyonly`. Nothing on the device changes. |

**Full** and **Repair only** also check the file system before DISM when [System repair](Policy-System-Repair) asks for it.

## Where to find it

| Tool | Path |
|---|---|
| Intune | **Devices** > **Configuration** > your Imported Administrative templates profile > **Configuration settings** > **Computer Configuration** > **WinAutoRepair** > **Enable automatic maintenance** |
| Group Policy | **Computer Configuration** > **Policies** > **Administrative Templates** > **WinAutoRepair** > **Enable automatic maintenance** |

Registry key: `HKLM\SOFTWARE\Policies\WinAutoRepair`

## Settings

| Setting | Allowed values | Default | Registry value |
|---|---|---|---|
| Policy state | **Enabled**, **Disabled**, **Not configured** | Not configured | `Enabled` (REG_DWORD): `1` Enabled, `0` Disabled, absent when Not configured |
| Operation mode: | **Full: disk cleanup, then repair (DISM + SFC)** (`1`)<br>**Repair only (DISM + SFC)** (`2`)<br>**Disk cleanup only** (`3`)<br>**Audit only (report, change nothing)** (`4`) | Full (`1`) | `OperationMode` (REG_DWORD) |
| Verbose logging (troubleshooting) | checked (`1`), unchecked (`0`) | unchecked | `VerboseLogging` (REG_DWORD) |

## Enabled, Disabled and Not configured

**Enabled**: the agent runs on the schedule from [Maintenance schedule](Policy-Maintenance-Schedule). With that policy not configured, it runs weekly on Wednesday at 02:00 device time, with a random delay of up to 30 minutes per device, and catches up after the device was off or asleep. The first run is always the next occurrence after the policy arrives: enabling the policy on a Thursday never starts a catch-up for the Wednesday that has passed.

**Disabled** and **Not configured** have the same effect: no scheduled runs and no catch-up runs. The service keeps working for everything else:

- a new token in [Run maintenance now](Policy-Run-Maintenance-Now);
- a cleanup by [Clean up when disk space is low](Policy-Low-Disk-Space);
- `WinAutoRepair.exe trigger`, which then runs in **Full** mode, because the operation mode value is removed with the policy;
- the resume of a cycle interrupted by a restart, and a repair that waits for a pending restart;
- [Agent self-update](Policy-Agent-Self-Update) and [Uninstall protection](Policy-Uninstall-Protection).

## How to configure it in Intune

1. Open your profile and select **Configuration settings** (or **Properties** > **Configuration settings** > **Edit** on an existing profile).
2. Go to **Computer Configuration** > **WinAutoRepair** and open **Enable automatic maintenance**.
3. Select **Enabled**.
4. In **Operation mode**, select the mode. **Full** is the right choice for production.
5. Leave **Verbose logging (troubleshooting)** unchecked unless you are investigating a problem.
6. Select **OK**, then save the profile.

![Enable automatic maintenance set to Enabled with Operation mode Full](images/intune/04-maintenance.png)

![The Operation mode list: Full, Repair only, Disk cleanup only and Audit only](images/intune/05-maintenance-modes.png)

## Recipes

### Audit the pilot before the first repair

You want to know how many devices have component store corruption, and how much space cleanup would free, before anything changes.

1. In the pilot profile, set **Operation mode** to **Audit only (report, change nothing)**.
2. Let one scheduled run happen, or start one with a [Run maintenance now](Policy-Run-Maintenance-Now) token.
3. Read `WinAutoRepair-Summary.json` or the Remediations output: `DISM ScanHealth` with `Repairable`, `SFC /verifyonly` with `CorruptionFound`, and the `Disk cleanup estimate (all profiles)` step with the space that would be freed.
4. Switch the profile to **Full**.

### Verbose logging for a few devices

Verbose logging writes every line of DISM and SFC output, every cleaned folder, power events and service wake-ups to the log. Turn it on for a handful of devices, not the fleet.

1. Create a group `WinAutoRepair - Troubleshooting` with the affected devices.
2. Duplicate your production profile, check **Verbose logging (troubleshooting)** in the copy and assign the copy to the new group.
3. Add the new group to **Excluded groups** of the production profile, so the devices do not receive two conflicting values.
4. When you are done, remove the devices from the group.

### Cleanup only on reimaged lab devices

Classroom and lab devices that are reimaged every term gain little from a repair, but their disks fill with profiles and caches. Set **Operation mode** to **Disk cleanup only** in a profile for those devices, and pair it with a daily schedule in [Maintenance schedule](Policy-Maintenance-Schedule).

## What you see on the device

`WinAutoRepair.exe status` shows the switch and the mode:

```text
  Automatic maintenance   : Enabled
  Operation mode          : Full
  Schedule                : Weekly (Wed) at 02:00, random delay up to 30 min
  Next run                : 2026-12-16 02:17
```

Without the policy, the first line reads `Standby (policy not enabled)`.

When the policy arrives or changes, the log (component `Policy`) records it:

```text
Maintenance enabled. The first run is the next occurrence: Weekly (Wed) at 02:00, random delay up to 30 min.
Policy applied (maintenance enabled, mode Full, schedule Weekly (Wed) at 02:00, random delay up to 30 min, cleanup [TempFiles, BrowserCaches, WindowsUpdateFiles, ErrorReportsAndLogs, SystemCaches, RecycleBin], wait for the user off, low disk space cleanup off, self-update off, uninstall protection off).
```

Each cycle starts and ends with these lines (component `Engine`):

```text
==== WinAutoRepair 1.2.0 maintenance started | reason: Scheduled | mode: Full ====
==== Maintenance finished: Success | duration 21m07s ====
```

| Event ID | Level | Meaning |
|---|---|---|
| 1010 | Information | Maintenance started, with the reason and the mode. |
| 1000 | Information | Maintenance finished with `Success`. The message lists every step, the space freed and the log path. |
| 1001 | Warning | Maintenance finished with `Warning`: a step needs attention or was deferred. |
| 1002 | Error | Maintenance finished with `Failed`, or a previous cycle could not complete. |
| 1004 | Warning | A restart is required to finish the repair. The agent does not restart the device. |

Verbose logging adds lines that start with `  > ` (tool output, up to 350 lines per tool) and per-folder cleanup lines such as `C:\Users\anna\AppData\Local\Temp\*: 1240 files, 312.4 MB, 3 in use/skipped`.

## Edge cases and limits

- One cycle runs at a time on a device. A cycle that starts while another is running logs `A maintenance cycle is already running on this device.` and ends.
- Changing the mode does not affect a cycle in progress. A cycle resumed after a restart keeps the mode it started with.
- Disabling the policy does not stop a cycle that has already started; it prevents the next one.
- **Audit only** also turns off [Clean up when disk space is low](Policy-Low-Disk-Space), because nothing may change on the device.
- `WinAutoRepair.exe run` in an elevated console refuses to start while this policy is not enabled, unless you add `--force`. See [Command line](Command-Line).
- A cycle has a hard limit of 480 minutes. Each tool has its own timeout; see [How it works](How-It-Works#timeouts-and-fixed-values).
- The log rotates at 5 MB and keeps four archives. Verbose logging on a whole fleet fills that space quickly.

## Related pages

- [Maintenance schedule](Policy-Maintenance-Schedule)
- [Run maintenance now](Policy-Run-Maintenance-Now)
- [How it works](How-It-Works)
- [Logs, events and monitoring](Logs-Events-and-Monitoring)
