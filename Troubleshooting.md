**English** · [Português (Brasil)](pt-BR-Solucao-de-Problemas)

# Troubleshooting

Each entry starts with what you see, then the cause and the fix. Most problems are found with four commands on the device, run from an elevated prompt:

```powershell
$war = 'C:\Program Files\WinAutoRepair\WinAutoRepair.exe'
& $war status
& $war history
& $war policy
Get-WinEvent -FilterHashtable @{ LogName = 'Application'; ProviderName = 'WinAutoRepair' } -MaxEvents 10 | Format-List TimeCreated, Id, Message
```

The full log is `C:\ProgramData\Microsoft\IntuneManagementExtension\Logs\WinAutoRepair.log`; open it with CMTrace. Turn on [verbose logging](Policy-Enable-Automatic-Maintenance) for the device group while you investigate.

## Installation

### The installation fails with exit code 1603 on some devices

The MSI log (`msiexec /i WinAutoRepair.msi /l*v install.log`) or the Intune app status shows one of these:

```text
WinAutoRepair requires 64-bit Windows 11, version 24H2 (build 26100) or later.
WinAutoRepair requires .NET Framework 4.8 or later (included in Windows 11).
```

The device runs an older or 32-bit Windows. Update it to Windows 11 24H2 or later, and set the minimum operating system of the Win32 app to **Windows 11 24H2** so Intune does not target such devices. See [Deploy with Intune](Deploy-with-Intune#create-the-win32-app).

### The installation fails with "A newer version of WinAutoRepair is already installed on this device."

The device already has a newer build, usually because [Agent self-update](Policy-Agent-Self-Update) moved it ahead of the Win32 app. The MSI never downgrades. Nothing needs fixing on the device; make sure the app uses the version-based detection script so Intune sees the newer build as installed ([Deploy with Intune](Deploy-with-Intune#about-the-version-based-detection)).

### The Intune app shows "Failed" or "Not installed" after a self-update

The detection rule uses the MSI product code, which changes with every build. Switch the app to `Detect-WinAutoRepair.ps1` from `WinAutoRepair-IntuneScripts.zip`.

## Policies

### `status` shows "Automatic maintenance : Standby (policy not enabled)"

[Enable automatic maintenance](Policy-Enable-Automatic-Maintenance) has not reached the device. Check in this order:

1. The value exists: `Get-ItemProperty HKLM:\SOFTWARE\Policies\WinAutoRepair` shows `Enabled : 1`.
2. If it does not, check the profile in Intune: **Devices** > **Configuration** > your profile > **Device and user check-in status**. A profile in **Error** or **Conflict** did not apply.
3. Check that the ADMX template is imported and its status is **Available** under **Devices** > **Configuration** > **Import ADMX**.
4. Sync the device (**Settings** > **Accounts** > **Access work or school** > your account > **Info** > **Sync**) and check again.

The service applies the value about 10 seconds after it was written; no restart is needed.

### Intune refuses the new `WinAutoRepair.admx`

Intune does not replace an imported ADMX with a changed file: the profiles that use the old one and the old one itself have to be deleted first. Follow the order in [Update the templates](Deploy-with-Intune#update-the-templates). You do not have to hurry: agent 1.2 works with the templates of version 1.1.

### `WinAutoRepair.exe policy` ends with `WARNING:` lines

The policy has a setting that does nothing, or one that blocks something until you correct it. The agent writes the same lines to the log when the policy changes.

| Warning about | What it means |
|---|---|
| **Run maintenance now** without a run token | Nothing starts until the policy has a token. |
| **System repair** that blocks Windows Update without a repair source | DISM can use only the files that are on the device. Enter a source, or clear **Use only the repair source**. |
| **Disk cleanup** with an entry that is not a full local path | That entry protects nothing. See [Keep folders out of the cleanup](Policy-Disk-Cleanup#keep-folders-out-of-the-cleanup). |
| **Clean up when disk space is low** that does nothing | The operation mode is **Audit only**, or every cleanup group is off. |
| **Agent self-update** with an invalid source, version or thumbprint | No update is found or accepted until it is corrected. |
| **Uninstall protection** with an empty password | The agent is not protected. |
| **Uninstall protection** with an incomplete `sha256:` value | No password is accepted, so nobody can uninstall the agent until it is corrected. |

### A setting has a different value on the device than in the profile

`WinAutoRepair.exe policy` shows the value after the agent's checks. A number outside its range is clamped (for example, a random delay of `500` becomes `240`), and an invalid value falls back to the default. Also check for a second profile or a GPO that configures the same policy: the device applies one value, and Intune reports the conflict.

## Scheduled maintenance

### Maintenance never runs at the scheduled time

Read the `Next run`, `Last covered occurrence` and `Deferred` lines of `status`.

- `Next run` is in the future and later than you expect: the random delay is added per device. See [Maintenance schedule](Policy-Maintenance-Schedule#random-delay).
- The device is off or asleep at that time: with catch-up on, the run starts 5 minutes after the next boot or resume, with reason `CatchUp`. With catch-up off, the log shows `Occurrence 2026-12-16 02:00 was missed and catch-up is off. Waiting for the next one.`
- `Deferred` shows a reason: the power conditions were not met, or somebody is using the device. See the next two entries.
- You changed the schedule after the last occurrence: a new schedule never runs an occurrence that is already in the past.

### The log shows "Maintenance deferred: battery below the 20% minimum (battery at 14%)."

[Power and network conditions](Policy-Power-and-Network-Conditions) hold the cycle until the condition clears. It starts by itself when the device is plugged in or the charge rises. If devices stay on battery all day, lower **Minimum battery charge** or turn off **Require AC power** for that group.

### The log shows "Maintenance deferred: somebody is using the device."

[Wait until nobody is using the device](Policy-Wait-for-the-User) is enabled, and at least one session is unlocked. The run starts when every session has been locked or disconnected for 5 minutes, or when the longest wait ends. A session that nobody locks counts as in use, so check that the device locks itself. With a longest wait of `0` the run can wait forever.

### The log shows "The device clock was ahead when the last run was recorded"

The device had a date in the future when it recorded a run, often after a flat motherboard battery. The agent noticed it once the clock was right and goes on with the schedule. Nothing needs fixing, unless it repeats: then check the time synchronization and the battery of the device.

### The log shows "A maintenance cycle is already running on this device."

A cycle from the service or another console `run` holds the execution lock. Wait for it to finish; `status` shows the current step on the `State` line.

### The log shows "Ignoring Global\WinAutoRepair.Execution: it was created by an account other than SYSTEM or Administrators."

Another account created an object with the agent's lock name, possibly to block maintenance. The agent ignores it and runs. Find the process that created it if this repeats.

### The log shows "The previous cycle was interrupted by restarts 3 times. Marking it as failed to avoid a loop."

The device restarted three times during the same cycle, often because users restart during long DISM runs or an update restarts the device. The result is `Interrupted` and event 1002 is raised. The next scheduled occurrence starts a new cycle. If it keeps happening, move the schedule to a time when the device is left alone, or run a **Repair only** token at a quiet time.

### The log shows "The previous cycle ended unexpectedly without a system restart."

The service process ended during a cycle without a shutdown, for example because it was killed or crashed. The cycle is marked `Failed`. When an error of the agent itself ended the service, event 1024 and the line `The service ends because of an unexpected error` in the log name the error and the place in the code. Open an issue with that text if it repeats.

## Repair

### DISM fails with 0x800F081F, 0x800F0906, 0x800F0907 or 0x800F0954

DISM could not get repair files. The step detail gives a hint for each code; the full list is in [System repair (DISM and SFC)](Policy-System-Repair#what-you-see-on-the-device). The fix is either access to Windows Update for repair content (on WSUS, the Windows policy *Specify settings for optional component installation and component repair*) or a repair source of the same build.

### The repair always shows "Deferred until after the pending restart (CBS)."

Windows has a servicing operation waiting for a restart, and the agent does not repair on top of it. The repair runs about 5 minutes after the next restart, with reason `DeferredReboot`. If users never restart, enforce a restart with your update ring deadlines or ask them to restart.

### The repair fails with "Not enough free space on the system drive for a repair (812.4 MB free; 1024 MB needed)."

Run a **Disk cleanup only** token on the device ([Run maintenance now](Policy-Run-Maintenance-Now)), or set the operation mode to **Full** so cleanup runs first. With **Full**, the free space is measured after cleanup.

### DISM on a metered connection only reports "Component store corruption detected (repairable)."

On a metered network the agent runs `/ScanHealth` instead of a repair, so it downloads nothing. The repair runs at the next cycle on an unmetered network. To change this, see [Power and network conditions](Policy-Power-and-Network-Conditions#how-the-metered-network-check-works).

### SFC reports "Corrupt files that could not be repaired. See WinAutoRepair-SFC.log."

SFC could not fix some files, usually because the component store is damaged too. Check the DISM step of the same cycle. If DISM also failed, fix its repair source first. `WinAutoRepair-SFC.log` lists the files.

### DISM fails with 0x800F0831, 0x800F0982 to 0x800F0991, 0x80073712 or 0x800736CC

Parts of an installed update are missing or damaged in the component store. Windows Update often cannot replace them. The step says which of the two ways out fits:

- A repair source with an image of the exact build, including the update revision. See [System repair](Policy-System-Repair#networks-without-internet-access).
- A reinstallation of this version of Windows in place, which keeps files, apps and settings: **Settings** > **System** > **Recovery** > **Fix problems using Windows Update** > **Reinstall now**.

### The log shows "SFC finished (exit code ...), but its result was not recognized."

`sfc.exe` printed a message that the agent does not know. The step is a warning, because the agent never reports an unknown result as a clean system. Read `WinAutoRepair-SFC.log`, and open an issue with that message if it repeats.

### The file system check shows "The file system of C: needs attention"

`chkdsk /scan` found something that it cannot repair while Windows runs. Run `chkdsk C: /spotfix` from an elevated prompt and restart the device: the short offline repair runs during the restart. If the message returns, check the health of the disk: `Get-PhysicalDisk | Get-StorageReliabilityCounter`.

## Cleanup

### A console run shows "Disk Cleanup handlers run only in the SYSTEM service (use 'WinAutoRepair.exe trigger')."

Expected. `cleanmgr.exe` runs only in the service. Use `WinAutoRepair.exe trigger` for a complete run. Previous Windows installation and old driver packages are removed only by the handlers.

### The log shows "Cleanup folder skipped: C:\Users\anna\AppData\Local\Temp (it is a junction or symbolic link); links are never followed."

The folder, or one of its parents, is a link. The agent does not clean through links. If the redirection is intended (for example, a profile management tool), clean that location with the tool that owns it.

### Less space is freed than expected

Look at the cleanup step in `WinAutoRepair-Summary.json` or the log. Files newer than **Keep temporary, cache and log files newer than N days** and Recycle Bin items newer than the Recycle Bin limit are kept, and files in use are counted as `in use/skipped`. The Windows Update download cache is skipped while Windows Update is installing or a restart is pending. Folders in **Never clean these folders or files** are kept too, and the Disk Cleanup handlers that work in them are skipped.

### The cleanup ends with "Something else is using the space."

[Clean up when disk space is low](Policy-Low-Disk-Space) ran, and the system drive is still below the threshold. The space is used by something that cleanup does not touch, such as user files, a virtual machine or a database. Look at **Settings** > **System** > **Storage** on the device. If many devices show it, the threshold is too high for their drives.

## Self-update

### `status` shows "Update package REJECTED: no integrity evidence: ..."

The source publishes no SHA-256 for the package and the policy pins no signer thumbprint. Publish `SHA256SUMS.txt` or a `.sha256` file next to the MSI, use a manifest with a `sha256` field, or set **Signer certificate thumbprint (optional):** for a signed package. Other rejections:

| Message after `Update package REJECTED:` | Fix |
|---|---|
| `the signer thumbprint in the policy is not one (40 hexadecimal digits). ...` | Correct **Signer certificate thumbprint (optional):** or clear it. |
| `SHA-256 mismatch (expected ..., got ...).` | The file and the hash do not belong together. Replace both from the same release. |
| `Authenticode signature invalid or missing: ...` | A thumbprint is pinned but the package is unsigned, or its chain is not trusted on the device. |
| `signer certificate (...) does not match the required thumbprint.` | The package was signed with another certificate. Update the pinned thumbprint. |
| `the package is not WinAutoRepair (...)` | The source serves a different MSI. Check the URL or folder. |
| `MSI ProductVersion (...) differs from the advertised version (...).` | The manifest `version` does not match the MSI. Fix the manifest. |

### `status` shows "Update deferred: 2026-12-15 13:07 - metered network (limited/cellular connection) — waiting for an unmetered network"

Scheduled self-updates never download on a metered connection. The update runs when the device is on an unmetered network. To update now, run `WinAutoRepair.exe update --now`.

### The log shows "Version 1.2.1 failed 2 times on this device; skipped until a newer version is released (or run 'WinAutoRepair.exe update --now')."

Windows Installer failed twice for that version. Read `WinAutoRepair-SelfUpdate-msiexec.log` in the logs folder (search for `return value 3`), fix the cause, then run `WinAutoRepair.exe update --now`.

### `update --check` fails with "Failed to check/download the update: ..."

The device cannot reach the source. Test the same URL from the device with `Invoke-WebRequest`, check the WinHTTP proxy (`netsh winhttp show proxy`), and for a share, check that the computer account can read it.

If `Source` shows `'...' (not a valid source)`, the text in **Source (empty = official GitHub releases):** is not a GitHub repository, an `https://` address or a folder. The agent does not guess: correct it in the policy.

## Uninstall

### The uninstall fails with exit code 1603 and event 1022

[Uninstall protection](Policy-Uninstall-Protection) blocked it. The event says whether no password was supplied or the password was wrong. Pass the password with `-Password` to `Uninstall-WinAutoRepair.ps1`, or set the policy to **Disabled** for the device first.

### The uninstall script exits with 87

The password contains a double quote, which cannot be passed safely to `msiexec`. Change the password in the policy.

## Related pages

- [Logs, events and monitoring](Logs-Events-and-Monitoring)
- [Command line](Command-Line)
- [FAQ](FAQ)
