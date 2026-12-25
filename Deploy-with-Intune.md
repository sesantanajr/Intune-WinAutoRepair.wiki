**English** · [Português (Brasil)](pt-BR-Implantar-com-Intune)

# Deploy with Intune

This page covers a production deployment with Microsoft Intune: the Win32 app that installs the agent, the imported ADMX template, the configuration profile that holds your settings, and the optional Remediations and custom compliance scripts. Do the steps in this order the first time; after that, the app and the profile are independent.

| Building block | What it does | Where in Intune |
|---|---|---|
| Win32 app | Installs `WinAutoRepair.msi` | **Apps** > **Windows** |
| Imported ADMX | Adds the ten WinAutoRepair policies to Intune | **Devices** > **Configuration** > **Import ADMX** |
| Configuration profile | Delivers your policy values to `HKLM\SOFTWARE\Policies\WinAutoRepair` | **Devices** > **Configuration** |
| Remediations and custom compliance (optional) | Report agent health and restart the service when needed | **Devices** > **Scripts and remediations**, **Devices** > **Compliance** |

The agent is installed in standby. It does nothing on a schedule until the profile turns on [Enable automatic maintenance](Policy-Enable-Automatic-Maintenance), so the order in which the app and the profile reach a device does not matter. Assign both to the same device groups: all ten policies are computer policies.

The pictures of the Intune admin center in this wiki were taken with the templates of version 1.1, so they show eight policies. Version 1.2 adds **Wait until nobody is using the device** and **Clean up when disk space is low** to the list, and one new option to three of the other policies. The steps are the same.

## Before you start

Download from the [latest release](https://github.com/sesantanajr/Intune-WinAutoRepair/releases/latest) and check the files against `SHA256SUMS.txt` (see [Getting started](Getting-Started#step-1-download-and-verify-the-files)):

| File | Contents |
|---|---|
| `WinAutoRepair.intunewin` | `WinAutoRepair.msi` and `Uninstall-WinAutoRepair.ps1` |
| `WinAutoRepair-ADMX.zip` | `WinAutoRepair.admx` and `en-US\WinAutoRepair.adml` |
| `WinAutoRepair-IntuneScripts.zip` | `Win32App\Detect-WinAutoRepair.ps1`, `Win32App\Uninstall-WinAutoRepair.ps1`, the `Remediation` folder and the `Compliance` folder |

Create Microsoft Entra device groups for the rollout, for example:

- `WinAutoRepair - Pilot`: a few IT devices, with at least one laptop.
- `WinAutoRepair - Production`: the rest of the fleet, added after the pilot.
- `WinAutoRepair - Exclusions` (optional): devices that must never run maintenance.

Devices older than Windows 11, version 24H2 (build 26100) cannot run the agent. The app requirement below keeps Intune from trying.

## Create the Win32 app

1. Go to **Apps** > **Windows** > **Create**. For **App type**, select **Windows app (Win32)** and select **Select**.
2. Select **Select app package file**, upload `WinAutoRepair.intunewin` and select **OK**.
3. On **App information**, enter a name (`WinAutoRepair`), a description and a publisher, then select **Next**.
4. On **Program**, replace the commands that Intune filled in from the MSI with these values:

   | Setting | Value |
   |---|---|
   | **Install command** | `msiexec /i "WinAutoRepair.msi" /qn /norestart` |
   | **Uninstall command** | `powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Uninstall-WinAutoRepair.ps1` |
   | **Installation time required (mins)** | `60` |
   | **Allow available uninstall** | **No** |
   | **Install behavior** | **System** |
   | **Device restart behavior** | **No specific action** |

   When [Uninstall protection](Policy-Uninstall-Protection) is enabled, append `-Password "<password>"` to the uninstall command. Add `INSTALL_LOCAL_ADMX=1` to the install command only if administrators open `gpedit.msc` on the devices; Intune does not need it.

5. Keep the default **Return codes** (`0` success, `1707` success, `3010` soft reboot, `1641` hard reboot, `1618` retry) and select **Next**.
6. On **Requirements**, set **Operating system architecture** to 64-bit (x64) and **Minimum operating system** to **Windows 11 24H2**. Select **Next**.
7. On **Detection rules**, set **Rules format** to **Use a custom detection script** and upload `Win32App\Detect-WinAutoRepair.ps1` from the scripts ZIP. Set **Run script as 32-bit process on 64-bit clients** to **No** and **Enforce script signature check and run script silently** to **No**. Select **Next**.
8. Skip **Dependencies** and **Supersedence**.
9. On **Assignments**, add `WinAutoRepair - Pilot` under **Required**. Select **Next**, then **Create**.

### About the uninstall command

Every build of `WinAutoRepair.msi` has its own ProductCode, and a newer build replaces the older one as a major upgrade. A command such as `msiexec /x {ProductCode}` stops matching as soon as a device moves to a newer build, whether through [Agent self-update](Policy-Agent-Self-Update) or a newer app package. `Uninstall-WinAutoRepair.ps1` finds every installed WinAutoRepair product through the fixed UpgradeCode `{7E6A94D8-4C3B-49A2-9E15-8D2B1F54C201}` and removes it silently.

| Exit code | Meaning |
|---|---|
| `0` | Removed, or not installed. |
| `3010` | Removed; a restart is required (also returned when `msiexec` reported `1641`). |
| `1603` | Uninstall protection blocked the removal (wrong or missing `-Password`), or setup failed. The device logs event 1022 when the password was the cause. |
| `87` | The password contains a double quote. |
| `1` | The script itself failed. The message is written to standard output. |
| Other | The `msiexec` error code. |

Add `-LogDirectory C:\Windows\Temp\WinAutoRepair` to keep a verbose `msiexec` log per product (`WinAutoRepair-Uninstall-<ProductCode>.log`).

### About the version-based detection

An MSI product code rule detects one exact build. After the agent updates itself, that product code is gone: Intune would report the app as missing and try to install the older package, which the MSI refuses as a downgrade. `Detect-WinAutoRepair.ps1` reports the app as installed when both of these are true:

- `C:\Program Files\WinAutoRepair\WinAutoRepair.exe` exists and its file version is `1.2.0.0` or later (`$RequiredVersion` at the top of the script).
- The `WinAutoRepair` service is registered.

It then writes one line such as `WinAutoRepair 1.2.0.0 installed (Service: Running)` and exits `0`. Raise `$RequiredVersion` only when you want Intune, rather than self-update, to bring devices to a newer build. A line-of-business (MSI) app is not suitable: it always detects by product code and cannot run the uninstall script.

## Import the ADMX template

1. Go to **Devices** > **Configuration** > **Import ADMX** and select **Import**.
2. For **ADMX file**, select `WinAutoRepair.admx`. For **ADML file**, select `en-US\WinAutoRepair.adml`.
3. Select **Next**, then **Create**.
4. Select **Refresh** until `WinAutoRepair.admx` shows **Available**.

![Import ADMX page with WinAutoRepair.admx listed](images/intune/01-import-admx.png)

The template is self-contained and needs no other ADMX file. Only an English ADML is shipped, so the policy and option names in Intune are in English.

## Create the configuration profile

1. Go to **Devices** > **Configuration** > **Create** > **New policy**.
2. For **Platform**, select **Windows 10 and later**. For **Profile type**, select **Templates**, select **Imported Administrative templates** and select **Create**.

   ![Create a profile: Windows 10 and later, Templates, Imported Administrative templates](images/intune/02-create-profile.png)

3. On **Basics**, name the profile after the ring it serves, for example `WinAutoRepair - Pilot`, and select **Next**.
4. On **Configuration settings**, open **Computer Configuration** > **WinAutoRepair**. The ten settings start as **Not configured**.

   ![The settings of the WinAutoRepair category, with the templates of version 1.1](images/intune/03-settings-list.png)

5. Open each setting you need, select **Enabled**, set the options and select **OK**. The policy pages explain every option:

   | Setting | Typical production choice | Page |
   |---|---|---|
   | Enable automatic maintenance | Enabled, **Full** | [Enable automatic maintenance](Policy-Enable-Automatic-Maintenance) |
   | Maintenance schedule | Enabled, with a time that suits the devices | [Maintenance schedule](Policy-Maintenance-Schedule) |
   | Run maintenance now (on demand) | Not configured; enable it only for an incident | [Run maintenance now](Policy-Run-Maintenance-Now) |
   | Power and network conditions | Not configured unless the defaults do not fit | [Power and network conditions](Policy-Power-and-Network-Conditions) |
   | Wait until nobody is using the device | Enabled for the devices that people use during the scheduled time | [Wait until nobody is using the device](Policy-Wait-for-the-User) |
   | System repair (DISM and SFC) | Enabled only with a local repair source | [System repair](Policy-System-Repair) |
   | Disk cleanup | Not configured unless you change a group or exclude a folder | [Disk cleanup](Policy-Disk-Cleanup) |
   | Clean up when disk space is low | Enabled, 10 to 20 GB | [Clean up when disk space is low](Policy-Low-Disk-Space) |
   | Agent self-update | Enabled, or Not configured if Intune deploys every new build | [Agent self-update](Policy-Agent-Self-Update) |
   | Uninstall protection | Enabled with a `sha256:` value | [Uninstall protection](Policy-Uninstall-Protection) |

   ![The settings of version 1.1 set to Enabled](images/intune/15-settings-enabled.png)

6. Select **Next**. Skip **Scope tags** unless you use them.
7. On **Assignments**, select **Add groups** under **Included groups** and add `WinAutoRepair - Pilot`. Add `WinAutoRepair - Exclusions` under **Excluded groups** if you created it.

   ![Assignments with included and excluded groups](images/intune/16-assignments.png)

8. On **Review + create**, check the summary and select **Create**.

   ![Review + create summary of the profile](images/intune/17-review-create.png)

### Rings and conflicts

Use one profile per ring when the rings need different values, for example a pinned self-update version in production. A device that receives the same setting from two profiles with different values shows a conflict in Intune, and you cannot predict which value the device keeps. Keep the rings apart with group membership or with **Excluded groups**, not by stacking profiles.

## Check the pilot

1. Sync a pilot device and open the profile in Intune: **Device status** must show **Succeeded** for it.
2. On the device, in an elevated prompt:

   ```powershell
   $war = "$env:ProgramFiles\WinAutoRepair\WinAutoRepair.exe"
   & $war policy    # effective values after defaults and range checks
   & $war status    # Automatic maintenance: Enabled, and the next run with its random delay
   ```

3. Before you switch the pilot to **Full**, run one **Audit only** cycle with a [Run maintenance now](Policy-Run-Maintenance-Now) token and read `WinAutoRepair-Summary.json`. See [Logs, events and monitoring](Logs-Events-and-Monitoring).
4. When the pilot is clean, add `WinAutoRepair - Production` to the app and to the profile (or to a production profile).

## Add Remediations (optional)

The Remediations pair reports the health of the agent in Intune and restarts the service when it is stopped.

1. Go to **Devices** > **Scripts and remediations** > **Remediations** and select **Create**.
2. On **Basics**, enter a name such as `WinAutoRepair health`.
3. On **Settings**, upload `Remediation\Detect-WinAutoRepairHealth.ps1` as **Detection script file** and `Remediation\Remediate-WinAutoRepairHealth.ps1` as **Remediation script file**. Set **Run this script using the logged-on credentials** to **No**, **Enforce script signature check** to **No** and **Run script in 64-bit PowerShell** to **Yes**.
4. On **Assignments**, add the device groups and set the schedule to **Daily**.
5. Select **Create**.

| Script | What it does |
|---|---|
| Detection | Exits `1` (remediate) when `WinAutoRepair.exe` or the service is missing, when the service is not running, when the last cycle ended as `Failed` or `Interrupted`, or when automatic maintenance is enabled and no cycle succeeded in the last 35 days. Before the first successful cycle, the 35 days count from the first start of the service on the device. Otherwise it exits `0`. |
| Remediation | Sets the service to automatic start and starts it. When automatic maintenance is enabled, it runs `WinAutoRepair.exe trigger` so the service starts a cycle. Exits `1` when the agent is not installed. |

The detection script writes one line that Intune shows in the **Pre-remediation detection output** column:

```text
OK | v1.2.0 | Service=Running | Policy=On | State=Idle | Last=2026-12-16 02:19 Success | Disk cleanup (all profiles)=Success (1.42 GB) | ...
LAST RUN FAILED | v1.2.0 | Service=Running | Policy=On | State=Idle | Last=2026-12-16 02:19 Failed | ...
NO SUCCESS IN 35 DAYS | v1.2.0 | Service=Running | Policy=On | State=Idle | Last=- NeverRun | 
```

The other prefixes are `SERVICE STOPPED` (or another service state), `LAST RUN INTERRUPTED`, `NOT INSTALLED` and `ERROR`.

## Add custom compliance (optional)

1. Go to **Devices** > **Compliance** > **Scripts** and select **Add** > **Windows 10 and later**.
2. Name it `WinAutoRepair`, paste the content of `Compliance\Discover-WinAutoRepairCompliance.ps1`, set **Run this script using the logged on credentials** to **No**, **Enforce script signature check** to **No** and **Run script in 64 bit PowerShell Host** to **Yes**, then select **Create**.
3. Create or edit a Windows compliance policy. Under **Custom Compliance**, set **Require** to **Require**, select the `WinAutoRepair` discovery script and upload `Compliance\WinAutoRepair-ComplianceRules.json`.

| Setting | Rule | Source on the device |
|---|---|---|
| `AgentInstalled` | equals `true` | `C:\Program Files\WinAutoRepair\WinAutoRepair.exe` exists |
| `ServiceRunning` | equals `true` | The `WinAutoRepair` service is running |
| `LastRunHealthy` | equals `true` | `LastRunResult` is not `Failed` or `Interrupted` |
| `DaysSinceLastSuccess` | less than or equal to `35` | Days since `LastSuccessUtc`, or since `FirstStartUtc` before the first success; `999` when neither exists |

A noncompliant device shows the English or Brazilian Portuguese remediation text from the JSON file in Company Portal.

## Deploy a newer build with Intune

If you do not use self-update, or you want Intune to set the minimum build for a ring:

1. Open the app, go to **Properties** > **App information** > **Edit**, select the new `WinAutoRepair.intunewin` and save.
2. Edit **Detection rules** and upload `Detect-WinAutoRepair.ps1` with `$RequiredVersion` set to the new version, for example `[version]'1.2.1.0'`. The script of each release already has the version of that release.

Devices below that version run the new MSI, which upgrades the agent in place and keeps its state. Devices that are already newer stay as they are. You can combine this with self-update: Intune enforces the floor, self-update moves devices above it.

## Update the templates

The agent and the templates do not have to change at the same time. Agent 1.2 works with a profile that was made with the templates of version 1.1, and it uses the defaults for the settings that this profile does not have. You need the new templates only to change one of the new settings:

| New in version 1.2 | Default without the new templates |
|---|---|
| [Wait until nobody is using the device](Policy-Wait-for-the-User) | Off |
| [Clean up when disk space is low](Policy-Low-Disk-Space) | Off |
| **Keep the device awake during maintenance (on AC power)** in [Power and network conditions](Policy-Power-and-Network-Conditions) | On |
| **Check the file system first** in [System repair](Policy-System-Repair) | Off |
| **Never clean these folders or files** in [Disk cleanup](Policy-Disk-Cleanup) | Empty |

Intune does not replace an imported ADMX. It refuses a changed file with the same namespace, so the old template has to be deleted first, and the profiles that use it before that. The Microsoft documentation describes this under [Import custom ADMX and ADML administrative templates](https://learn.microsoft.com/intune/device-configuration/settings-catalog/import-custom-admx-templates). So the update is a short sequence:

1. Write down the values and the assignments of your WinAutoRepair profiles. `WinAutoRepair.exe policy --json` on a device of each ring prints every value except the uninstall password.
2. Delete the profiles that use the template.
3. Go to **Devices** > **Configuration** > **Import ADMX** and delete `WinAutoRepair.admx`. Select **Refresh** until it is gone from the list.
4. Import `WinAutoRepair.admx` and `en-US\WinAutoRepair.adml` of the new version, as in [Import the ADMX template](#import-the-admx-template).
5. Create the profiles again with the same values and assignments, and set the new options.

A device that syncs between steps 2 and 5 loses the policy values for a while. It waits in standby: no scheduled run, no self-update and no uninstall protection. When the new profile arrives, the schedule goes on with its next occurrence. No missed run starts, and a run token that the device already processed does not run again.

With Group Policy there is no such sequence: copy the new files over the old ones. See [Deploy with Group Policy](Deploy-with-Group-Policy#add-the-templates-to-the-central-store).

## Remove the agent

Assign the app as **Uninstall** to the device group. If [Uninstall protection](Policy-Uninstall-Protection) is enabled, the uninstall command must include `-Password "<password>"`; otherwise the uninstall ends with `1603` and event 1022. Another way is to set **Uninstall protection** to **Disabled** for the group, wait for the policy to apply, then uninstall.

The uninstall removes the program, the service, the agent state in `HKLM\SOFTWARE\WinAutoRepair` and any self-update package left in `C:\Program Files\WinAutoRepair\Updates`. The logs in the Intune Management Extension logs folder stay, and so do the policy values, which belong to Intune.

## Related pages

- [Getting started](Getting-Started)
- [Policy reference](Policy-Reference)
- [Logs, events and monitoring](Logs-Events-and-Monitoring)
- [Troubleshooting](Troubleshooting)
