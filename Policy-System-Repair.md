**English** · [Português (Brasil)](pt-BR-Politica-Reparo-do-Sistema)

# System repair (DISM and SFC)

This policy sets where DISM gets the files it needs to repair the Windows component store, and whether it may contact Windows Update. The repair itself runs in every cycle whose mode includes it (**Full** and **Repair only**), with or without this policy.

## What the policy controls

- An optional repair source: a Windows image or a folder that DISM uses instead of, or before, Windows Update.
- Whether DISM is limited to that source.

Every repair runs these steps in this order:

1. If a restart is pending, the repair is deferred and runs by itself about 5 minutes after the next boot.
2. If the system drive has less than 1 GB (1024 MB) free, the repair stops with a failed **Free space check** step.
3. `DISM /Online /Cleanup-Image /RestoreHealth` repairs the component store (WinSxS). On a metered network without a repair source it runs `/ScanHealth` instead; see [Power and network conditions](Policy-Power-and-Network-Conditions).
4. `SFC /scannow` repairs protected system files from the component store.
5. A second `SFC /scannow` pass runs when the first one repaired files or could not repair all of them.

DISM runs first because SFC takes its good copies from the component store. In **Full** mode, disk cleanup runs before step 1 so that DISM has room to work.

## Where to find it

| Tool | Path |
|---|---|
| Intune | **Devices** > **Configuration** > your Imported Administrative templates profile > **Configuration settings** > **Computer Configuration** > **WinAutoRepair** > **System repair (DISM and SFC)** |
| Group Policy | **Computer Configuration** > **Policies** > **Administrative Templates** > **WinAutoRepair** > **System repair (DISM and SFC)** |

Registry key: `HKLM\SOFTWARE\Policies\WinAutoRepair\Repair`

## Settings

| Setting | Allowed values | Default | Registry value |
|---|---|---|---|
| Policy state | **Enabled**, **Disabled**, **Not configured** | Not configured | `Configured` (REG_DWORD): `1` Enabled, `0` Disabled |
| Repair source (optional): | Text, up to 1024 characters. One or more sources separated by `;` | empty | `RepairSource` (REG_SZ) |
| Use only the repair source (never Windows Update) | checked (`1`), unchecked (`0`) | unchecked | `LimitAccess` (REG_DWORD) |

Each source becomes a `/Source:"..."` argument of DISM, and the checkbox adds `/LimitAccess`. Accepted formats:

| Format | Example |
|---|---|
| WIM file and image index | `WIM:\\fileserver\images\24H2\install.wim:3` |
| ESD file and image index | `ESD:\\fileserver\images\24H2\install.esd:6` |
| Windows folder of a mounted or extracted image | `\\fileserver\images\24H2\mount\Windows` |

The image must be the same Windows build and edition as the devices. List the indexes of an image with `Get-WindowsImage -ImagePath \\fileserver\images\24H2\install.wim`.

## Enabled, Disabled and Not configured

**Enabled**: DISM uses the repair source. Without **Use only the repair source (never Windows Update)**, it can still fall back to Windows Update when the source lacks a file.

**Disabled** and **Not configured**: DISM gets repair content from Windows Update, or from WSUS or the source set by the Windows policy *Specify settings for optional component installation and component repair* (**Computer Configuration** > **Administrative Templates** > **System**).

## How to configure it in Intune

1. Open your profile at **Configuration settings** and go to **Computer Configuration** > **WinAutoRepair** > **System repair (DISM and SFC)**.
2. Select **Enabled**.
3. In **Repair source (optional):**, enter the source, for example `WIM:\\fileserver\images\24H2\install.wim:3`.
4. Check **Use only the repair source (never Windows Update)** when the devices have no internet access or must not use it for repairs.
5. Select **OK**, then save the profile.

![System repair with a WIM repair source on a file share](images/intune/10-repair.png)

## Recipes

### Networks without internet access

The devices reach a file server but not Windows Update.

1. Copy `install.wim` from the Windows 11 media of the build your devices run to `\\fileserver\images\24H2\`.
2. Give **Domain Computers** read access on the share and the folder. The agent runs as SYSTEM and reaches the share with the computer account.
3. Set **Repair source (optional):** to `WIM:\\fileserver\images\24H2\install.wim:3`, using the index of your edition.
4. Check **Use only the repair source (never Windows Update)**.

Microsoft Entra joined devices have no computer account in Active Directory, so they cannot authenticate to the share as SYSTEM. For them, use Windows Update, or a source on a local drive such as `WIM:D:\Sources\install.wim:3`.

### Devices that get updates from WSUS

On devices that get updates from WSUS, DISM often fails with `0x800F0954` or `0x800F0907`, because WSUS does not serve repair content. Choose one:

- Enable the Windows policy *Specify settings for optional component installation and component repair* with *Download repair content and optional features directly from Windows Update instead of Windows Server Update Services (WSUS)*.
- Configure a repair source here, as in the previous recipe.

### Two Windows builds in the fleet

A repair source only helps devices of the same build. Create one profile per build, each with its own source, and assign them to dynamic device groups such as:

```text
(device.deviceOSVersion -startsWith "10.0.26100")
```

Devices of a build without a matching source keep using Windows Update.

## What you see on the device

A repair in the log (components `DISM` and `SFC`):

```text
Running: dism.exe /Online /Cleanup-Image /RestoreHealth /Source:"WIM:\\fileserver\images\24H2\install.wim:3" /LimitAccess /NoRestart /English /LogPath:"C:\ProgramData\Microsoft\IntuneManagementExtension\Logs\WinAutoRepair-DISM.log" /LogLevel:3 (timeout 150 min)
DISM RestoreHealth: Success - Component store corruption found and repaired (see CBS.log). (14m51s)
Running: sfc.exe /scannow (timeout 120 min)
SFC: Success - Corrupt system files were found and repaired. (9m03s)
First pass result: Repaired. Running a verification pass.
Running: sfc.exe /scannow (timeout 120 min)
SFC: Success - No integrity violations found. (8m40s)
```

The DISM result comes from the corruption totals that DISM writes to `C:\Windows\Logs\CBS\CBS.log` during the run, because DISM prints the same success line whether or not it found anything:

| DISM result | Step status | Meaning |
|---|---|---|
| `Healthy` | Success | No component store corruption detected. |
| `Repaired` | Success | Corruption found and repaired. |
| `Unrepaired` | Warning | Corruption found; DISM did not repair all of it. |
| `Completed` | Success | DISM succeeded but CBS.log had no corruption totals. |
| `NonRepairable` | Failed | The component store cannot be repaired. |

SFC results come from the `[SR]` lines of CBS.log, which the agent also copies to `WinAutoRepair-SFC.log`:

| SFC result | Step status | Meaning |
|---|---|---|
| `NoViolations` | Success | No integrity violations found. |
| `Repaired` | Success | Corrupt files found and repaired. A second pass follows. |
| `Unrepaired` | Failed | Some files could not be repaired. A second pass follows; if it succeeds, the first pass becomes a warning with `Fixed by the second pass.` |
| `PendingReboot` | Warning | A system repair is pending and needs a restart. |
| `Failed` | Failed | SFC could not perform the requested operation. |

A DISM exit code other than 0 fails the step with the code and, for known codes, a hint:

| Code | Hint in the log |
|---|---|
| `0x800F081F` | Repair source files not found: configure 'Repair source' (WIM/ESD of the same build) or allow Windows Update. |
| `0x800F0906` | Repair content could not be downloaded: check access to Windows Update or configure a local repair source. |
| `0x800F0907` | Download blocked by Group Policy/WSUS: enable 'Specify settings for optional component installation and component repair' or use a local repair source. |
| `0x800F0950` | Repair source unavailable for this feature/build. |
| `0x800F0954` | WSUS blocked the download: allow repair content from Windows Update or use a local repair source. |
| `0x800F082F` | A restart is pending (CBS_E_SOURCE_MISSING_FROM_PSF). Restart and run again. |
| `0x800F0831` | A required package is missing from the store: use a repair source of the exact build. |
| `0x80070005` | Access denied: the tool must run as SYSTEM or an elevated administrator. |
| `0x80070057` | Invalid parameter: check the repair source format (WIM:path:index or ESD:path:index). |

DISM exit code `3010` (or `0xBC2`) is not a failure: the step ends as a warning, `Completed; a restart is required to finish.`

When a restart is pending at the start of the repair:

```text
A restart is pending (CBS, WindowsUpdate). DISM and SFC will run automatically after the next boot.
==== WinAutoRepair 1.1.0 maintenance started | reason: DeferredReboot | mode: RepairOnly ====
```

The first line belongs to the original cycle, which ends as a warning with the step `System repair (DISM/SFC)` deferred. The second is the repair-only cycle about 5 minutes after the next boot. A restart counts as pending when one of these keys exists: `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Component Based Servicing\RebootPending` (`CBS`) or `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\WindowsUpdate\Auto Update\RebootRequired` (`WindowsUpdate`).

When the repair leaves a restart pending, the cycle raises event 1004, `status` shows `Restart required : Yes` and the summary has `"rebootRequired": true`. The agent never restarts the device; use your own restart policy or ask the user.

DISM's own log is `WinAutoRepair-DISM.log` (log level 3) in the same folder as the main log.

## Edge cases and limits

- The repair source and **Use only the repair source** apply to `DISM /RestoreHealth` only. `/ScanHealth` in **Audit only** mode or on a metered network never uses them.
- DISM may run for up to 150 minutes and each SFC pass for up to 120 minutes. When a limit is reached, the whole tool process tree is ended and the step fails with `Timed out after 150 minutes; process tree ended.`
- DISM and SFC run hidden, at below-normal priority, inside a Job Object. A shutdown during the repair ends them cleanly; the cycle resumes after the boot and runs the unfinished step again. See [How it works](How-It-Works#checkpoints-and-resume).
- A [Run maintenance now](Policy-Run-Maintenance-Now) token with **Ignore power and network conditions for this run** skips the pending-restart deferral and the free-space check.
- In **Disk cleanup only** mode there is no repair and this policy has no effect.

## Related pages

- [Enable automatic maintenance](Policy-Enable-Automatic-Maintenance)
- [Power and network conditions](Policy-Power-and-Network-Conditions)
- [Disk cleanup](Policy-Disk-Cleanup)
- [Troubleshooting](Troubleshooting)
