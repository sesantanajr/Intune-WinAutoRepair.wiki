**English** · [Português (Brasil)](pt-BR-Primeiros-Passos)

# Getting started

This page takes one test device from nothing to a first maintenance run. You install the agent by hand, import the template in Intune, enable two policies and read the result on the device. Plan about 15 minutes, most of it spent waiting for the Intune sync and the two scans.

## Requirements

| Item | Requirement |
|---|---|
| Windows | Windows 11, version 24H2 (build 26100) or later, 64-bit (x64). Check with `winver` or `[Environment]::OSVersion.Version` in PowerShell. |
| .NET Framework | 4.8 or later. Windows 11 24H2 includes 4.8.1. |
| Management | An Intune role that can import ADMX files and create device configuration profiles. For Group Policy, see [Deploy with Group Policy](Deploy-with-Group-Policy). |
| Network | Nothing for disk cleanup. `DISM /RestoreHealth` downloads repair content from Windows Update unless you set a local repair source in [System repair](Policy-System-Repair). Self-update, when you enable it, needs HTTPS access to its source. |
| Test device | Enrolled in Intune, member of a device group you can target, and a local administrator account for the commands below. |

## Step 1: Download and verify the files

Download these files from the latest release:

- [WinAutoRepair.msi](https://github.com/sesantanajr/Intune-WinAutoRepair/releases/latest/download/WinAutoRepair.msi)
- [WinAutoRepair-ADMX.zip](https://github.com/sesantanajr/Intune-WinAutoRepair/releases/latest/download/WinAutoRepair-ADMX.zip)
- [SHA256SUMS.txt](https://github.com/sesantanajr/Intune-WinAutoRepair/releases/latest/download/SHA256SUMS.txt)

Compare the hashes before you use the files:

```powershell
Get-FileHash .\WinAutoRepair.msi, .\WinAutoRepair-ADMX.zip -Algorithm SHA256 |
    ForEach-Object { '{0}  {1}' -f $_.Hash.ToLower(), (Split-Path $_.Path -Leaf) }
Get-Content .\SHA256SUMS.txt
```

Each line you compute must appear in `SHA256SUMS.txt`. Extract the ZIP; it contains `WinAutoRepair.admx` and `en-US\WinAutoRepair.adml`.

## Step 2: Install the agent on the test device

Copy `WinAutoRepair.msi` to the test device and run this in an elevated PowerShell window:

```powershell
$msi = Start-Process msiexec.exe -Wait -PassThru -ArgumentList @(
    '/i', "`"$PWD\WinAutoRepair.msi`"", '/qn', '/norestart', '/l*v', "`"$env:TEMP\WinAutoRepair-install.log`"")
$msi.ExitCode
```

Exit code `0` means the agent is installed. The MSI copies the agent to `C:\Program Files\WinAutoRepair`, registers the **WinAutoRepair Maintenance Agent** service (LocalSystem, automatic delayed start, restart after 60 seconds on failure), registers the `WinAutoRepair` event source and starts the service. On a build older than 26100 the install stops with exit code `1603`, and the MSI log contains *WinAutoRepair requires 64-bit Windows 11, version 24H2 (build 26100) or later.*

![The WinAutoRepair Maintenance Agent service in the Services console and the WinAutoRepair entry in Programs and Features](images/screens/services-msi.png)

Check the service and the agent state:

```powershell
Get-Service WinAutoRepair
& "$env:ProgramFiles\WinAutoRepair\WinAutoRepair.exe" status
```

Until a policy arrives, `status` shows `Automatic maintenance   : Standby (policy not enabled)`. The service is running but does nothing on a schedule.

> [!NOTE]
> Installing by hand is only for this test. For the pilot and the fleet, deploy `WinAutoRepair.intunewin` as a Win32 app as described in [Deploy with Intune](Deploy-with-Intune). The app's detection script reports this test device as already installed.

## Step 3: Import the template in Intune

1. In the Intune admin center, go to **Devices** > **Configuration** > **Import ADMX** and select **Import**.
2. For **ADMX file**, select `WinAutoRepair.admx`. For **ADML file**, select `en-US\WinAutoRepair.adml`.
3. Select **Next**, then **Create**.
4. Select **Refresh** until the status of `WinAutoRepair.admx` is **Available**.

![Import ADMX page with WinAutoRepair.admx listed](images/intune/01-import-admx.png)

## Step 4: Create a test profile

The test profile runs one **Audit only** cycle. Audit only runs `DISM /ScanHealth`, `SFC /verifyonly` and an estimate of the space cleanup would free. It changes nothing on the device.

1. Go to **Devices** > **Configuration** > **Create** > **New policy**.
2. For **Platform**, select **Windows 10 and later**. For **Profile type**, select **Templates**, then **Imported Administrative templates**, and select **Create**.
3. On **Basics**, enter a name such as `WinAutoRepair - Test`, then select **Next**.
4. On **Configuration settings**, open **Computer Configuration** > **WinAutoRepair**.
5. Open **Enable automatic maintenance**, select **Enabled**, set **Operation mode** to **Audit only (report, change nothing)** and select **OK**.
6. Open **Run maintenance now (on demand)**, select **Enabled**, enter `test-01` in **Run token (change it to run again)**, set **Scope** to **Audit only (report, change nothing)** and select **OK**.
7. On **Assignments**, add the device group that contains the test device.
8. On **Review + create**, select **Create**.

The run token starts one run per device. The schedule itself stays on its default (Wednesday at 02:00) and the first scheduled run is the next Wednesday, never an immediate catch-up.

## Step 5: Check the result on the device

1. Sync the device: on the device open **Settings** > **Accounts** > **Access work or school**, select the work account, then **Info** > **Sync**. You can also select **Sync** on the device page in the Intune admin center.
2. Check that the policy arrived:

   ```powershell
   Get-ItemProperty HKLM:\SOFTWARE\Policies\WinAutoRepair, HKLM:\SOFTWARE\Policies\WinAutoRepair\OnDemand
   ```

   You see `Enabled : 1` and `OperationMode : 4` in the first key, and `RunToken : test-01` and `Scope : 4` in the second.

3. The service watches the policy key and applies a change about 10 seconds after the last value was written. Check `status` again:

   ```powershell
   & "$env:ProgramFiles\WinAutoRepair\WinAutoRepair.exe" status
   ```

   `Automatic maintenance` now says `Enabled`, `Operation mode` says `AuditOnly`, and while the run is in progress `State` shows `Running` with the current step, for example `Running (DISM_ScanHealth)`.

4. Follow the log. It is in CMTrace format; open it with CMTrace (`C:\Windows\CCM\CMTrace.exe` on devices with the Configuration Manager client) or read the raw lines in PowerShell:

   ```powershell
   Get-Content "$env:ProgramData\Microsoft\IntuneManagementExtension\Logs\WinAutoRepair.log" -Tail 30 -Wait
   ```

   The lines to look for:

   ```text
   Maintenance enabled. The first run is the next occurrence: Weekly (Wed) at 02:00, random delay up to 30 min.
   ==== WinAutoRepair 1.2.0 maintenance started | reason: OnDemand | mode: AuditOnly ====
   Disk cleanup estimate (all profiles): Would free ...
   Running: dism.exe /Online /Cleanup-Image /ScanHealth /English /LogPath:"..." /LogLevel:3 (timeout 150 min)
   Running: sfc.exe /verifyonly (timeout 120 min)
   ==== Maintenance finished: Success | duration ... ====
   ```

5. When the run ends, read the result:

   ```powershell
   & "$env:ProgramFiles\WinAutoRepair\WinAutoRepair.exe" history
   Get-Content "$env:ProgramData\Microsoft\IntuneManagementExtension\Logs\WinAutoRepair-Summary.json"
   Get-WinEvent -FilterHashtable @{ LogName = 'Application'; ProviderName = 'WinAutoRepair' } -MaxEvents 5 |
       Format-List TimeCreated, Id, Message
   ```

   `history` lists the last 10 runs, newest first. Event 1010 marks the start and event 1000 (success), 1001 (warning) or 1002 (failure) the end. An audit that finds corruption ends with a warning: `DISM ScanHealth` reports `Repairable` or `SFC /verifyonly` reports integrity violations. That is the result you are looking for on a device that needs a repair.

![WinAutoRepair.exe status on a configured device](images/screens/console-status.png)

## Next steps

1. Change **Operation mode** to **Full: disk cleanup, then repair (DISM + SFC)** and set **Run maintenance now (on demand)** back to **Not configured**. See [Enable automatic maintenance](Policy-Enable-Automatic-Maintenance) and [Run maintenance now](Policy-Run-Maintenance-Now).
2. Choose a schedule that fits your devices: [Maintenance schedule](Policy-Maintenance-Schedule).
3. Deploy the Win32 app and the profile to a pilot ring: [Deploy with Intune](Deploy-with-Intune).
4. Add health reporting with Remediations or custom compliance: [Logs, events and monitoring](Logs-Events-and-Monitoring).
