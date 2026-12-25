**English** · [Português (Brasil)](pt-BR-Implantar-com-GPO)

# Deploy with Group Policy

This page covers domain-joined devices managed with Active Directory Group Policy: the templates in the central store, a GPO with the WinAutoRepair settings, and the installation of `WinAutoRepair.msi`. The agent reads the same registry values whether they come from Group Policy or from Intune, so every policy page in this wiki applies.

## Add the templates to the central store

The Group Policy Management Editor reads templates from the central store, `\\<domain>\SYSVOL\<domain>\Policies\PolicyDefinitions`. Copy the two files from `WinAutoRepair-ADMX.zip` there:

```powershell
$store = "\\$env:USERDNSDOMAIN\SYSVOL\$env:USERDNSDOMAIN\Policies\PolicyDefinitions"
Expand-Archive .\WinAutoRepair-ADMX.zip -DestinationPath .\WinAutoRepair-ADMX -Force
Copy-Item .\WinAutoRepair-ADMX\WinAutoRepair.admx $store
Copy-Item .\WinAutoRepair-ADMX\en-US\WinAutoRepair.adml (Join-Path $store 'en-US')
```

The template needs no other ADMX file. Only the en-US ADML is shipped; the editor falls back to it on workstations with another display language. If your domain has no central store, the editor reads `C:\Windows\PolicyDefinitions` on the computer where you run it, and you must copy the files there instead.

To update the templates, copy the two files of the new version over the old ones. Existing GPOs keep their settings, and the new policies and options appear the next time the editor opens.

## Configure the policies in a GPO

1. In **Group Policy Management**, create a GPO such as `WinAutoRepair - Pilot` and link it to the OU that holds the pilot computer accounts.
2. Edit the GPO and go to **Computer Configuration** > **Policies** > **Administrative Templates** > **WinAutoRepair**.
3. Open each policy you need, select **Enabled**, set the options and select **OK**.

![Group Policy editor with the WinAutoRepair category and its ten policies](images/screens/gpedit-tree.png)

The options, defaults and help text are the same as in Intune. The policy pages show the editor dialog of most policies.

When the GPO reaches a computer (at the next background refresh, or after `gpupdate /target:computer`), Group Policy writes the values to `HKLM\SOFTWARE\Policies\WinAutoRepair`. The agent watches that key and applies a change about 10 seconds after the last value was written, so it never acts on a policy that is only half written. It needs no restart of the device or of the service.

## Install the MSI

`WinAutoRepair.msi` is a per-machine, 64-bit package that installs silently:

```bat
msiexec /i "\\fileserver\Software\WinAutoRepair\WinAutoRepair.msi" /qn /norestart /l*v "C:\Windows\Temp\WinAutoRepair-install.log"
```

| Property | Value | Effect |
|---|---|---|
| `INSTALL_LOCAL_ADMX` | `1` | Also copies `WinAutoRepair.admx` and `en-US\WinAutoRepair.adml` to `C:\Windows\PolicyDefinitions`, so `gpedit.msc` on the device shows the policies. The choice is stored in `HKLM\SOFTWARE\WinAutoRepair\InstallLocalAdmx` and reused by later builds, including self-updates; a value on the command line takes precedence. |
| `UNINSTALL_PASSWORD` | The plain password | Required to remove the agent while [Uninstall protection](Policy-Uninstall-Protection) is active. The property is hidden from the MSI log. |

The MSI always keeps a reference copy of the templates in `C:\Program Files\WinAutoRepair\PolicyDefinitions`. It refuses to install on builds older than 26100 (exit code `1603`) and never restarts the device.

### Install with a computer startup script

A startup script runs as SYSTEM and reaches the share with the computer account, so grant **Domain Computers** read access on the share and the folder. This PowerShell startup script installs the agent when it is missing or older than the version you set:

```powershell
$source  = '\\fileserver\Software\WinAutoRepair\WinAutoRepair.msi'
$minimum = [version]'1.2.0.0'
$exe = Join-Path $env:ProgramFiles 'WinAutoRepair\WinAutoRepair.exe'
$installed = if (Test-Path -LiteralPath $exe) { [version](Get-Item -LiteralPath $exe).VersionInfo.FileVersion } else { $null }
if (-not $installed -or $installed -lt $minimum) {
    $log = Join-Path $env:windir 'Temp\WinAutoRepair-install.log'
    Start-Process msiexec.exe -Wait -ArgumentList "/i `"$source`" /qn /norestart /l*v `"$log`""
}
```

Add it under **Computer Configuration** > **Policies** > **Windows Settings** > **Scripts (Startup/Shutdown)** > **Startup** > **PowerShell Scripts** in the same GPO, or in a separate one. Configuration Manager or any other tool that installs MSI packages as SYSTEM works the same way.

> [!IMPORTANT]
> Group Policy Software Installation tracks a package by its product code, and every build of `WinAutoRepair.msi` has a new one. After a device moves to a newer build through [Agent self-update](Policy-Agent-Self-Update), the assignment no longer recognizes it and can try to install the original package again, which Windows Installer refuses as a downgrade. If you enable self-update, install the MSI with a version check like the script above.

## Test on one computer with local Group Policy

For a lab device without a domain:

1. Install the MSI with `INSTALL_LOCAL_ADMX=1`.
2. Open `gpedit.msc` and go to **Computer Configuration** > **Administrative Templates** > **WinAutoRepair**.
3. Configure the policies. Local Group Policy writes them to the same registry key.

## Check that the policies apply

Run these in an elevated prompt on a target computer:

```powershell
gpupdate /target:computer /force
gpresult /scope computer /h "$env:TEMP\gpresult.html"
Get-ItemProperty HKLM:\SOFTWARE\Policies\WinAutoRepair
& "$env:ProgramFiles\WinAutoRepair\WinAutoRepair.exe" policy
```

The GPO must appear under **Applied GPOs** in the report. `policy` prints the values the agent uses after defaults and range checks; the uninstall password is never printed.

![HKLM\SOFTWARE\Policies\WinAutoRepair in Registry Editor](images/screens/regedit.png)

## Protect the uninstall password

Group Policy stores every policy value in the GPO's `Registry.pol` file in SYSVOL, which authenticated users can read with the default GPO permissions. Write the uninstall password as its SHA-256 hash (`sha256:<64 hex characters>`) so that the plain password is not stored there. [Uninstall protection](Policy-Uninstall-Protection) shows how to compute it.

## Related pages

- [Policy reference](Policy-Reference)
- [Deploy with Intune](Deploy-with-Intune)
- [Command line](Command-Line)
- [Troubleshooting](Troubleshooting)
