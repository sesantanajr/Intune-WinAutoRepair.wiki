**English** · [Português (Brasil)](pt-BR-Politica-Pouco-Espaco-em-Disco)

# Clean up when disk space is low

This policy starts a disk cleanup outside the schedule when the system drive runs out of space. A device that fills up on a Thursday does not have to wait for the maintenance of the next Wednesday. It needs version 1.2 or later of the agent and of the templates.

## What the policy controls

- The free space on the system drive below which a cleanup starts.
- The minimum time between two cleanups, so that a drive that stays full is not cleaned over and over.

The cleanup removes the groups that are checked in [Disk cleanup](Policy-Disk-Cleanup), or its defaults. It never runs DISM or SFC repairs. The policy works even when [Enable automatic maintenance](Policy-Enable-Automatic-Maintenance) is not enabled.

## Where to find it

| Tool | Path |
|---|---|
| Intune | **Devices** > **Configuration** > your Imported Administrative templates profile > **Configuration settings** > **Computer Configuration** > **WinAutoRepair** > **Clean up when disk space is low** |
| Group Policy | **Computer Configuration** > **Policies** > **Administrative Templates** > **WinAutoRepair** > **Clean up when disk space is low** |

Registry key: `HKLM\SOFTWARE\Policies\WinAutoRepair\LowDiskSpace`

If the policy is missing from the list, the console still has the templates of version 1.1. See [Update the templates](Deploy-with-Intune#update-the-templates) for Intune or [Add the templates to the central store](Deploy-with-Group-Policy#add-the-templates-to-the-central-store) for Group Policy.

## Settings

| Setting | Allowed values | Default | Registry value |
|---|---|---|---|
| Policy state | **Enabled**, **Disabled**, **Not configured** | Not configured | `Enabled` (REG_DWORD): `1` Enabled, `0` Disabled |
| Free space threshold on the system drive, in GB (1-500): | 1 to 500 | `10` | `FreeSpaceThresholdGB` (REG_DWORD) |
| Minimum time between cleanups, in hours (1-720): | 1 to 720 | `24` | `MinIntervalHours` (REG_DWORD) |

## Enabled, Disabled and Not configured

**Enabled**: the service looks at the free space about every 30 seconds. A cleanup starts when all of these are true:

1. The free space is below the threshold.
2. The minimum time has passed since the last cleanup of any kind, including the one of a maintenance run. Another cleanup right after it would find nothing.
3. The device started or woke up at least 5 minutes ago.
4. [Power and network conditions](Policy-Power-and-Network-Conditions) and [Wait until nobody is using the device](Policy-Wait-for-the-User) allow a run.

A cycle that is due by the schedule, an on-demand token or `trigger` goes first.

**Disabled** and **Not configured**: disk cleanup runs only as part of maintenance.

The policy does nothing while the operation mode is **Audit only**, and nothing when every group is unchecked in **Disk cleanup**. The agent says so in the log and in `WinAutoRepair.exe policy`.

### What runs

The cleanup has the same three parts as in a **Disk cleanup only** run: the native cleaner, the Windows Disk Cleanup handlers and, at most once every 7 days, the component store cleanup. At the end the agent measures the free space again. If it is still below the threshold, something else is using the space: the run ends as a warning with event 1001, once per cleanup.

### What the Intune scripts see

This cleanup does not count as maintenance. It never changes the last result, the last success or `WinAutoRepair-Summary.json`, so it cannot hide a failed repair from the Remediations and compliance scripts. You see it in the log, in the event log and with `WinAutoRepair.exe history`.

## How to configure it in Intune

1. Open your profile at **Configuration settings** and go to **Computer Configuration** > **WinAutoRepair** > **Clean up when disk space is low**.
2. Select **Enabled**.
3. Set **Free space threshold on the system drive, in GB (1-500):** and **Minimum time between cleanups, in hours (1-720):**.
4. Select **OK**, then save the profile.

The same form in the Group Policy editor:

![Clean up when disk space is low in the Group Policy editor](images/screens/gpedit-lowdiskspace.png)

## Recipes

### Room for the next feature update

Feature updates need free space, and they fail on devices that are nearly full. Keep a reserve on the whole fleet:

| Setting | Value |
|---|---|
| Free space threshold on the system drive, in GB | `20` |
| Minimum time between cleanups, in hours | `24` |

### Laptops with 128 GB drives

These drives are close to full most of the time. A high threshold would start a cleanup every day without a result, so use a low one and a longer interval:

| Setting | Value |
|---|---|
| Free space threshold on the system drive, in GB | `5` |
| Minimum time between cleanups, in hours | `72` |

Shorten the retention in [Disk cleanup](Policy-Disk-Cleanup) for the same devices: Recycle Bin `7` days, minimum file age `1` day.

### Find the devices that cleanup cannot help

A device that raises event 1001 with the reason `LowDiskSpace` again and again has a full drive for another reason: large user files, a virtual machine, a database. Collect that event in your monitoring and look at those devices with the user.

## What you see on the device

The log of a cleanup that was not enough:

```text
==== WinAutoRepair 1.2.0 maintenance started | reason: LowDiskSpace | mode: CleanupOnly ====
Disk cleanup (all profiles): Freed 1.42 GB in 9184 files across 3 profile(s) (...); 41 in use/skipped. (52s)
Windows Disk Cleanup handlers: Success - Freed 87.9 MB (14 handlers). (1m48s)
Free space on the system drive: 8.00 GB free after the cleanup; the threshold is 10 GB. Something else is using the space.
==== Maintenance finished: Warning | duration 2m44s ====
```

`WinAutoRepair.exe status`:

```text
  Free space              : 8.00 GB
  Low disk space cleanup  : Below 10 GB free, at most every 24 h
  Last cleanup            : 2026-12-10 15:02:11
```

| Event ID | Level | Meaning |
|---|---|---|
| 1010 | Information | The cleanup started, with the reason `LowDiskSpace`. |
| 1000 | Information | The cleanup finished, and the free space is above the threshold. |
| 1001 | Warning | The free space is still below the threshold, or a step ended with a warning. |
| 1002 | Error | A step of the cleanup failed. |

## Edge cases and limits

- Only the system drive counts. The Recycle Bins of the other fixed drives are cleaned too, as in every cleanup.
- A cleanup that a shutdown or a service stop cuts is not resumed like a maintenance run. It starts again when the space is still low.
- If the device goes down during the cleanup without a proper shutdown, the next cleanup waits for the minimum time, so that it can never bring the device down again and again.
- **Previous Windows installation** and **Old driver packages** are removed only when they are checked in [Disk cleanup](Policy-Disk-Cleanup). Low disk space never turns them on.
- The user's own files are never removed, however full the drive is.

## Related pages

- [Disk cleanup](Policy-Disk-Cleanup)
- [Wait until nobody is using the device](Policy-Wait-for-the-User)
- [Logs, events and monitoring](Logs-Events-and-Monitoring)
- [Command line](Command-Line#history)
