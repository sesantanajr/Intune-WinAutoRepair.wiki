**English** · [Português (Brasil)](pt-BR-Inicio)

![WinAutoRepair: Windows repair and disk cleanup managed by Intune policy](images/cover.png)

# WinAutoRepair

WinAutoRepair is a maintenance agent for Windows 11 that you deploy and configure from Microsoft Intune or Group Policy. On a schedule you choose, it frees disk space in every user profile on the device, repairs the Windows component store with DISM and the protected system files with SFC, and writes what it did to a CMTrace log, a JSON summary and the Application event log.

The agent is a single Windows service, **WinAutoRepair Maintenance Agent**, that runs as LocalSystem. It never shows a window, never prompts the user and never restarts the device. When a repair leaves a restart pending, it raises event 1004 and leaves the restart to your own restart policy.

Everything the agent does is controlled by ten machine policies in one ADMX template. Without a policy the service stays installed and idle. With **Enable automatic maintenance** turned on, it runs on its schedule, waits for the power and network conditions you set and, if you want, until nobody is using the device, resumes a cycle that a restart interrupted, and can keep itself up to date from the release feed or from a source you host.

This wiki is the administrator's manual for version 1.2.0. Start with [Getting started](Getting-Started), then use the policy pages as the reference for each setting.

If you already run version 1.1.0, read [what changed](https://github.com/sesantanajr/Intune-WinAutoRepair/blob/main/CHANGELOG.md#120---2026-12-25) and [Update the templates](Deploy-with-Intune#update-the-templates). The agent updates on its own when [Agent self-update](Policy-Agent-Self-Update) is enabled, and it keeps working with the templates of version 1.1.

## Download (version 1.2.0)

| File | What it is for |
|---|---|
| [WinAutoRepair.msi](https://github.com/sesantanajr/Intune-WinAutoRepair/releases/latest/download/WinAutoRepair.msi) | The agent, as a 64-bit Windows Installer package. Use it with Group Policy, on a lab device or with your own deployment tool. |
| [WinAutoRepair.intunewin](https://github.com/sesantanajr/Intune-WinAutoRepair/releases/latest/download/WinAutoRepair.intunewin) | The Intune Win32 app. It contains `WinAutoRepair.msi` and `Uninstall-WinAutoRepair.ps1`. |
| [WinAutoRepair.admx](https://github.com/sesantanajr/Intune-WinAutoRepair/releases/latest/download/WinAutoRepair.admx) | Policy definitions. Import it in Intune or copy it to the Group Policy central store. |
| [WinAutoRepair.adml](https://github.com/sesantanajr/Intune-WinAutoRepair/releases/latest/download/WinAutoRepair.adml) | English (en-US) policy text. It goes with the ADMX. |
| [WinAutoRepair-ADMX.zip](https://github.com/sesantanajr/Intune-WinAutoRepair/releases/latest/download/WinAutoRepair-ADMX.zip) | Both template files in central store layout: `WinAutoRepair.admx` and `en-US\WinAutoRepair.adml`. |
| [WinAutoRepair-IntuneScripts.zip](https://github.com/sesantanajr/Intune-WinAutoRepair/releases/latest/download/WinAutoRepair-IntuneScripts.zip) | Win32 app detection and uninstall scripts, the Remediations pair and the custom compliance script with its rules file. |
| [SHA256SUMS.txt](https://github.com/sesantanajr/Intune-WinAutoRepair/releases/latest/download/SHA256SUMS.txt) | SHA-256 hash of every release file. |

The release also contains `WinAutoRepair-update.json`, the manifest that agents read when [Agent self-update](Policy-Agent-Self-Update) is enabled. You do not need to download it.

To check a download, compare its hash with the line for the same file in `SHA256SUMS.txt`:

```powershell
(Get-FileHash .\WinAutoRepair.intunewin -Algorithm SHA256).Hash.ToLower()
Select-String -Path .\SHA256SUMS.txt -Pattern 'WinAutoRepair.intunewin'
```

The release files also have a build provenance attestation. It proves that the release workflow of this repository built them from the tagged source. Check it with the [GitHub CLI](https://cli.github.com):

```powershell
gh attestation verify .\WinAutoRepair.intunewin --repo sesantanajr/Intune-WinAutoRepair
```

## Requirements

- Windows 11, version 24H2 (build 26100) or later, 64-bit (x64). The MSI refuses to install on an older build and returns error 1603.
- .NET Framework 4.8 or later. Windows 11 24H2 includes 4.8.1.
- Microsoft Intune (Win32 apps and Imported Administrative templates) or Active Directory Group Policy.

## How this wiki is organized

**Deploy**

- [Getting started](Getting-Started): install the agent on a test device, import the template and check a first audit run.
- [Deploy with Intune](Deploy-with-Intune): the Win32 app, the ADMX import, the configuration profile, assignments, Remediations and custom compliance.
- [Deploy with Group Policy](Deploy-with-Group-Policy): central store, GPO settings and MSI deployment.

**Configure** (one page per policy)

| Policy | What it controls |
|---|---|
| [Enable automatic maintenance](Policy-Enable-Automatic-Maintenance) | Turns scheduled maintenance on and selects the operation mode. |
| [Maintenance schedule](Policy-Maintenance-Schedule) | When scheduled maintenance runs, the random delay per device and catch-up. |
| [Run maintenance now (on demand)](Policy-Run-Maintenance-Now) | One run on the targeted devices for each new run token. |
| [Power and network conditions](Policy-Power-and-Network-Conditions) | AC power, battery level, Battery Saver, metered networks, and keeping the device awake. |
| [Wait until nobody is using the device](Policy-Wait-for-the-User) | Holds a run back while somebody is using the device. |
| [System repair (DISM and SFC)](Policy-System-Repair) | Where DISM gets repair files, and a file system check before the repair. |
| [Disk cleanup](Policy-Disk-Cleanup) | What cleanup removes, how old files must be, and the folders it leaves alone. |
| [Clean up when disk space is low](Policy-Low-Disk-Space) | A cleanup outside the schedule when the system drive runs out of space. |
| [Agent self-update](Policy-Agent-Self-Update) | Where the agent gets new versions, version pinning, signer and schedule. |
| [Uninstall protection](Policy-Uninstall-Protection) | A password to remove the agent. |

[Policy reference](Policy-Reference) lists every setting of the ten policies in one table.

**Operate**

- [Logs, events and monitoring](Logs-Events-and-Monitoring): log files, event IDs, the JSON summary, Remediations and compliance.
- [Command line](Command-Line): `WinAutoRepair.exe` commands and exit codes.
- [Troubleshooting](Troubleshooting): symptoms, causes and fixes, with the exact log and event text.
- [FAQ](FAQ)

**Understand**

- [How it works](How-It-Works): the service, the order of a cycle, checkpoints and resume, safety rules and the self-update flow.
- [Security](Security): what the agent trusts and how it protects itself.
- [Building from source](Building-from-Source)
