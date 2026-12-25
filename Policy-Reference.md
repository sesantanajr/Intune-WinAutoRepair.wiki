**English** · [Português (Brasil)](pt-BR-Referencia-de-Politicas)

# Policy reference

Every setting of the ten WinAutoRepair policies in one table. All values are written under `HKLM\SOFTWARE\Policies\WinAutoRepair`; the **Value** column gives the subkey and value name. For what each setting does, follow the link on the policy name.

## How values are read

- Checkboxes and the policy state are REG_DWORD `1` (on) or `0` (off). Drop-down lists and numbers are REG_DWORD. Text is REG_SZ.
- A number outside its range is clamped to the nearest limit. A value of the wrong type, or a missing value, falls back to the default.
- The service watches the policy key and applies a change about 10 seconds after Intune or Group Policy wrote the last value, so it never acts on a policy that is only half written. It also reads the key every 30 seconds.
- Policies whose state value is `Configured` behave the same when **Disabled** or **Not configured**: the defaults apply. The others are off unless **Enabled**.
- The settings marked **1.2** need version 1.2 or later of the agent and of the templates. An older agent ignores them, and agent 1.2 uses their defaults with older templates.

## Settings

| Policy | Setting | Value | Type | Range | Default |
|---|---|---|---|---|---|
| [Enable automatic maintenance](Policy-Enable-Automatic-Maintenance) | Policy state | `Enabled` | REG_DWORD | 0, 1 | 0 |
| | Operation mode: | `OperationMode` | REG_DWORD | 1 Full, 2 Repair only, 3 Disk cleanup only, 4 Audit only | 1 |
| | Verbose logging (troubleshooting) | `VerboseLogging` | REG_DWORD | 0, 1 | 0 |
| [Maintenance schedule](Policy-Maintenance-Schedule) | Policy state (state value `Configured`) | `Schedule\Configured` | REG_DWORD | 0, 1 | not set |
| | Frequency: | `Schedule\Frequency` | REG_DWORD | 1 Daily, 2 Weekly, 3 Every two weeks, 4 Monthly on a day, 5 Monthly on the Nth weekday, 6 Every N hours | 2 |
| | Hour (0-23, device local time): | `Schedule\Hour` | REG_DWORD | 0-23 | 2 |
| | Minute (0-59): | `Schedule\Minute` | REG_DWORD | 0-59 | 0 |
| | Sunday ... Saturday | `Schedule\Sunday` ... `Schedule\Saturday` | REG_DWORD | 0, 1 | Wednesday 1, others 0 |
| | Day of the month (Monthly; 29-31 run on the last day in shorter months): | `Schedule\DayOfMonth` | REG_DWORD | 1-31 | 15 |
| | Week of the month (Nth weekday): | `Schedule\MonthlyWeekOrdinal` | REG_DWORD | 1 First, 2 Second, 3 Third, 4 Fourth, 5 Last | 3 |
| | Interval in hours (Every N hours, 1-168): | `Schedule\IntervalHours` | REG_DWORD | 1-168 | 24 |
| | Random delay per device, in minutes (0-240, spreads the load): | `Schedule\RandomJitterMinutes` | REG_DWORD | 0-240 | 30 |
| | Run as soon as possible if the device was off or asleep at the scheduled time | `Schedule\CatchUpIfMissed` | REG_DWORD | 0, 1 | 1 |
| [Run maintenance now (on demand)](Policy-Run-Maintenance-Now) | Policy state | `OnDemand\Enabled` | REG_DWORD | 0, 1 | 0 |
| | Run token (change it to run again): | `OnDemand\RunToken` | REG_SZ | up to 128 characters | empty |
| | Scope: | `OnDemand\Scope` | REG_DWORD | 1 Full, 2 Repair only, 3 Disk cleanup only, 4 Audit only | 1 |
| | Ignore the conditions for this run (power, network, device in use) | `OnDemand\BypassSafeguards` | REG_DWORD | 0, 1 | 0 |
| [Power and network conditions](Policy-Power-and-Network-Conditions) | Policy state (state value `Configured`) | `Safeguards\Configured` | REG_DWORD | 0, 1 | not set |
| | Require AC power | `Safeguards\RequireAcPower` | REG_DWORD | 0, 1 | 0 |
| | Minimum battery charge on battery, % (0-100, 0 = no minimum): | `Safeguards\MinBatteryPercent` | REG_DWORD | 0-100 | 20 |
| | Pause while Battery Saver is on | `Safeguards\PauseOnBatterySaver` | REG_DWORD | 0, 1 | 0 |
| | Do not download repair files on metered networks | `Safeguards\SkipDismOnMeteredNetwork` | REG_DWORD | 0, 1 | 1 |
| | Keep the device awake during maintenance (on AC power) **1.2** | `Safeguards\KeepAwake` | REG_DWORD | 0, 1 | 1 |
| [Wait until nobody is using the device](Policy-Wait-for-the-User) **1.2** | Policy state | `UserActivity\Enabled` | REG_DWORD | 0, 1 | 0 |
| | Longest wait, in hours (0-168, 0 = no limit): | `UserActivity\MaxWaitHours` | REG_DWORD | 0-168 | 24 |
| [System repair (DISM and SFC)](Policy-System-Repair) | Policy state (state value `Configured`) | `Repair\Configured` | REG_DWORD | 0, 1 | not set |
| | Repair source (optional): | `Repair\RepairSource` | REG_SZ | up to 1024 characters, `;` between sources | empty |
| | Use only the repair source (never Windows Update) | `Repair\LimitAccess` | REG_DWORD | 0, 1 | 0 |
| | Check the file system first (chkdsk /scan on the system drive) **1.2** | `Repair\CheckFileSystem` | REG_DWORD | 0, 1 | 0 |
| [Disk cleanup](Policy-Disk-Cleanup) | Policy state (state value `Configured`) | `Cleanup\Configured` | REG_DWORD | 0, 1 | not set |
| | Temporary files | `Cleanup\TempFiles` | REG_DWORD | 0, 1 | 1 |
| | Browser caches | `Cleanup\BrowserCaches` | REG_DWORD | 0, 1 | 1 |
| | Windows Update files and component store cleanup | `Cleanup\WindowsUpdateFiles` | REG_DWORD | 0, 1 | 1 |
| | Error reports, crash dumps and setup logs | `Cleanup\ErrorReportsAndLogs` | REG_DWORD | 0, 1 | 1 |
| | System caches (thumbnails, shaders, Defender history) | `Cleanup\SystemCaches` | REG_DWORD | 0, 1 | 1 |
| | Recycle Bin | `Cleanup\RecycleBin` | REG_DWORD | 0, 1 | 1 |
| | Recycle Bin: remove items deleted more than N days ago (0-365, 0 = all): | `Cleanup\RecycleBinMinAgeDays` | REG_DWORD | 0-365 | 30 |
| | Previous Windows installation (Windows.old; removes rollback) | `Cleanup\PreviousWindowsInstallation` | REG_DWORD | 0, 1 | 0 |
| | Old driver packages | `Cleanup\DriverPackages` | REG_DWORD | 0, 1 | 0 |
| | Reset base of the component store (updates can no longer be uninstalled) | `Cleanup\ResetBase` | REG_DWORD | 0, 1 | 0 |
| | Keep temporary, cache and log files newer than N days (0-30): | `Cleanup\MinFileAgeDays` | REG_DWORD | 0-30 | 2 |
| | Never clean these folders or files (full paths separated by ;): **1.2** | `Cleanup\ExcludedPaths` | REG_SZ | up to 1024 characters, `;` between paths | empty |
| [Clean up when disk space is low](Policy-Low-Disk-Space) **1.2** | Policy state | `LowDiskSpace\Enabled` | REG_DWORD | 0, 1 | 0 |
| | Free space threshold on the system drive, in GB (1-500): | `LowDiskSpace\FreeSpaceThresholdGB` | REG_DWORD | 1-500 | 10 |
| | Minimum time between cleanups, in hours (1-720): | `LowDiskSpace\MinIntervalHours` | REG_DWORD | 1-720 | 24 |
| [Agent self-update](Policy-Agent-Self-Update) | Policy state | `SelfUpdate\Enabled` | REG_DWORD | 0, 1 | 0 |
| | Source (empty = official GitHub releases): | `SelfUpdate\Source` | REG_SZ | up to 1024 characters | empty |
| | Pin to version (empty = latest): | `SelfUpdate\TargetVersion` | REG_SZ | up to 32 characters | empty |
| | Signer certificate thumbprint (optional): | `SelfUpdate\SignerThumbprint` | REG_SZ | up to 128 characters | empty |
| | Frequency: | `SelfUpdate\Frequency` | REG_DWORD | 1-6, as in Maintenance schedule | 2 |
| | Hour (0-23, device local time): | `SelfUpdate\Hour` | REG_DWORD | 0-23 | 12 |
| | Minute (0-59): | `SelfUpdate\Minute` | REG_DWORD | 0-59 | 0 |
| | Sunday ... Saturday | `SelfUpdate\Sunday` ... `SelfUpdate\Saturday` | REG_DWORD | 0, 1 | Tuesday 1, others 0 |
| | Day of the month (Monthly; 29-31 run on the last day in shorter months): | `SelfUpdate\DayOfMonth` | REG_DWORD | 1-31 | 1 |
| | Week of the month (Nth weekday): | `SelfUpdate\MonthlyWeekOrdinal` | REG_DWORD | 1-5 | 2 |
| | Interval in hours (Every N hours, 1-168): | `SelfUpdate\IntervalHours` | REG_DWORD | 1-168 | 24 |
| | Random delay per device, in minutes (0-240, spreads the load): | `SelfUpdate\RandomJitterMinutes` | REG_DWORD | 0-240 | 120 |
| | Run as soon as possible if the device was off or asleep at the scheduled time | `SelfUpdate\CatchUpIfMissed` | REG_DWORD | 0, 1 | 1 |
| [Uninstall protection](Policy-Uninstall-Protection) | Policy state | `UninstallProtection\Enabled` | REG_DWORD | 0, 1 | 0 |
| | Uninstall password (or `sha256:<hex>`): | `UninstallProtection\Password` | REG_SZ | up to 128 characters | empty |

## Notes on specific values

- `OperationMode` is read even when automatic maintenance is not enabled, because `WinAutoRepair.exe trigger` uses it.
- The `OnDemand`, `UserActivity`, `LowDiskSpace` and `SelfUpdate` values are read only when their policy is enabled.
- The templates of version 1.1 call `BypassSafeguards` *Ignore power and network conditions for this run*. The value is the same.
- `TargetVersion` ignores a leading `v`. `SignerThumbprint` ignores the spaces, colons and invisible marks that come with a copy from the certificate dialog. What remains must have 40 hexadecimal digits; with anything else, no update is accepted.
- `Source` accepts a GitHub repository, an `https://` address or a folder. With any other text, no update is accepted.
- `ExcludedPaths` accepts full local paths, `*` and `?` inside one name, and environment variables. See [Keep folders out of the cleanup](Policy-Disk-Cleanup#keep-folders-out-of-the-cleanup).
- `Password` is trimmed. A value that starts with `sha256:` is compared as a hash.

## Read the effective policy on a device

`WinAutoRepair.exe policy` prints the policy as the agent understands it, after defaults, clamping and fallbacks. `WinAutoRepair.exe policy --json` prints the same as JSON. Neither prints the uninstall password. Settings that have no effect, such as an on-demand policy without a token, are listed at the end as `WARNING:` lines.

To see the raw values Intune or Group Policy wrote:

```powershell
Get-ChildItem HKLM:\SOFTWARE\Policies\WinAutoRepair -Recurse | ForEach-Object { $_.Name; $_ | Get-ItemProperty | Format-List }
```

The `UninstallProtection` subkey is readable only by administrators while the policy is enabled.

## Related pages

- [Deploy with Intune](Deploy-with-Intune)
- [Deploy with Group Policy](Deploy-with-Group-Policy)
- [Command line](Command-Line)
