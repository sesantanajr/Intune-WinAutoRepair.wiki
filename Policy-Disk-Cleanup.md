**English** · [Português (Brasil)](pt-BR-Politica-Limpeza-de-Disco)

# Disk cleanup

This policy selects what disk cleanup removes and how old a file must be before it goes. Cleanup runs in **Full** and **Disk cleanup only** cycles, covers every user profile on the device, and deletes only from the fixed list of temporary, cache, dump and log locations described on this page.

## What the policy controls

- Which of the cleanup groups run: temporary files, browser caches, Windows Update files, error reports and dumps, system caches and the Recycle Bin are on by default; the previous Windows installation, old driver packages and the component store reset base are off.
- How long items stay in the Recycle Bin.
- The minimum age of temporary, cache and log files.
- Folders and files that cleanup leaves alone.

Cleanup has three parts:

1. **The native cleaner** walks the folders of each group in every user profile listed in the registry (local, domain and Microsoft Entra ID accounts, signed in or not), the Windows and service-account temp folders, and the Recycle Bin of every fixed drive.
2. **The Windows Disk Cleanup handlers** of the selected groups run through `cleanmgr.exe /sagerun:4242`, only inside the SYSTEM service.
3. **Component store cleanup**, `DISM /Online /Cleanup-Image /StartComponentCleanup`, runs after the repair at most once every 7 days.

## Where to find it

| Tool | Path |
|---|---|
| Intune | **Devices** > **Configuration** > your Imported Administrative templates profile > **Configuration settings** > **Computer Configuration** > **WinAutoRepair** > **Disk cleanup** |
| Group Policy | **Computer Configuration** > **Policies** > **Administrative Templates** > **WinAutoRepair** > **Disk cleanup** |

Registry key: `HKLM\SOFTWARE\Policies\WinAutoRepair\Cleanup`

## Settings

| Setting | Allowed values | Default | Registry value |
|---|---|---|---|
| Policy state | **Enabled**, **Disabled**, **Not configured** | Not configured | `Configured` (REG_DWORD): `1` Enabled, `0` Disabled |
| Temporary files | checked (`1`), unchecked (`0`) | checked | `TempFiles` (REG_DWORD) |
| Browser caches | checked, unchecked | checked | `BrowserCaches` (REG_DWORD) |
| Windows Update files and component store cleanup | checked, unchecked | checked | `WindowsUpdateFiles` (REG_DWORD) |
| Error reports, crash dumps and setup logs | checked, unchecked | checked | `ErrorReportsAndLogs` (REG_DWORD) |
| System caches (thumbnails, shaders, Defender history) | checked, unchecked | checked | `SystemCaches` (REG_DWORD) |
| Recycle Bin | checked, unchecked | checked | `RecycleBin` (REG_DWORD) |
| Recycle Bin: remove items deleted more than N days ago (0-365, 0 = all): | 0 to 365 | `30` | `RecycleBinMinAgeDays` (REG_DWORD) |
| Previous Windows installation (Windows.old; removes rollback) | checked, unchecked | unchecked | `PreviousWindowsInstallation` (REG_DWORD) |
| Old driver packages | checked, unchecked | unchecked | `DriverPackages` (REG_DWORD) |
| Reset base of the component store (updates can no longer be uninstalled) | checked, unchecked | unchecked | `ResetBase` (REG_DWORD) |
| Keep temporary, cache and log files newer than N days (0-30): | 0 to 30 | `2` | `MinFileAgeDays` (REG_DWORD) |
| Never clean these folders or files (full paths separated by ;): | Text, up to 1024 characters. See [Keep folders out of the cleanup](#keep-folders-out-of-the-cleanup). | empty | `ExcludedPaths` (REG_SZ) |

## Enabled, Disabled and Not configured

**Enabled**: cleanup uses the checkboxes and values above. With every group unchecked, the native cleaner and the handlers do nothing.

**Disabled** and **Not configured**: every group is on except **Previous Windows installation**, **Old driver packages** and **Reset base**. Recycle Bin items go after 30 days and other files after 2 days. No folder is excluded.

## What each group removes

`%SystemRoot%` is usually `C:\Windows`. *Each profile* means every folder under the profile path of each account in `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ProfileList`.

| Group | Native cleaner | Disk Cleanup handlers |
|---|---|---|
| Temporary files | `%SystemRoot%\Temp`, `%SystemRoot%\SystemTemp`, the Temp folders of the SYSTEM, LocalService and NetworkService profiles, and `AppData\Local\Temp` of each profile | Temporary Files, Temporary Setup Files, Active Setup Temp Folders, Old ChkDsk Files, Temporary Sync Files, Downloaded Program Files |
| Browser caches | In each profile: `Cache`, `Code Cache`, `GPUCache` and the Dawn caches of every Microsoft Edge, Google Chrome and Brave profile, their `ShaderCache`, `GrShaderCache` and `GraphiteDawnCache`; the same folders of the new Microsoft Teams and the new Outlook; Firefox `cache2`; `AppData\Local\Microsoft\Windows\INetCache` | Internet Cache Files, Offline Pages Files |
| Windows Update files and component store cleanup | `%SystemRoot%\SoftwareDistribution\Download`, only while Windows Update is not installing and no restart is pending, and only files at least 3 days old | Delivery Optimization Files, BranchCache. Also enables component store cleanup. |
| Error reports, crash dumps and setup logs | Windows Error Reporting `ReportArchive`, `ReportQueue` and `Temp` under `%ProgramData%\Microsoft\Windows\WER`, `ReportArchive` and `ReportQueue` of each profile, `AppData\Local\CrashDumps` of each profile, `%SystemRoot%\Minidump`, `*.dmp` in `%SystemRoot%\LiveKernelReports`, `%SystemRoot%\MEMORY.DMP`, and `CbsPersist_*` logs at least 7 days old in `%SystemRoot%\Logs\CBS` | Windows Error Reporting Files, System error memory dump files, System error minidump files, Setup Log Files, Windows Upgrade Log Files, Feedback Hub Archive log files, Diagnostic Data Viewer database files |
| System caches | In each profile: `thumbcache_*.db` and `iconcache_*.db` (any age; Windows rebuilds them), `D3DSCache`, and the NVIDIA, AMD and Intel shader caches under `AppData\Local` | D3D Shader Cache, Windows Defender, RetailDemo Offline Content |
| Recycle Bin | `$Recycle.Bin` of every user on every fixed drive: items deleted more than N days ago, by deletion date | None |
| Previous Windows installation | None | Previous Installations, Upgrade Discarded Files, Windows ESD installation files |
| Old driver packages | None | Device Driver Packages |
| Reset base | Adds `/ResetBase` to component store cleanup | None |

Browser cleanup removes cache folders only. Cookies, saved passwords, history, bookmarks and extensions live elsewhere in the browser profile and are never touched.

The minimum file age applies to the native cleaner. A file is old enough when both its creation time and its last write time are older than the limit. The Disk Cleanup handlers apply their own Windows rules. An empty folder is removed only when it is older than the limit too, so a folder that an installer has just created stays.

## Keep folders out of the cleanup

Some applications keep working files in a temporary folder and expect to find them days later. List those folders or files in **Never clean these folders or files (full paths separated by ;):**. The setting needs version 1.2 or later of the agent and of the templates.

| Entry | What it protects |
|---|---|
| `C:\Windows\Temp\Contoso` | The folder and everything inside it |
| `%LOCALAPPDATA%\Temp\ContosoApp` | That folder in every user profile |
| `C:\Windows\Temp\*.trace` | The files with that extension directly in `C:\Windows\Temp` |
| `C:\Users\kiosk*` | The profiles whose folder name starts with `kiosk` |

- Every entry is a full local path that starts with a drive letter. `*` and `?` match inside one name, never across a `\`.
- `%USERPROFILE%`, `%LOCALAPPDATA%`, `%APPDATA%`, `%USERNAME%` and `%TEMP%` stand for the folders of every user, because the agent runs as SYSTEM. `%TEMP%` also covers `C:\Windows\Temp`. Machine variables such as `%SystemRoot%` and `%ProgramData%` work as usual.
- An entry that is not a full local path protects nothing. The agent says so in the log and in `WinAutoRepair.exe policy`.
- The Windows Disk Cleanup handlers cannot skip one folder. When an excluded path is inside a folder that a handler cleans, the whole handler is skipped, and the native cleaner does the part that it can.
- Component store cleanup is not affected.

## Safety rules

The agent runs as SYSTEM while most of these folders belong to users, so the native cleaner follows strict rules:

- It deletes only inside the folders and file patterns above. It removes emptied subfolders but never the folder it was asked to clean.
- It never follows a symbolic link or a junction. A link inside a cleanup folder is not entered. The link itself is removed when it is old enough, and its target is never touched.
- Every file is opened, checked and deleted through the same handle. A file that is a reparse point, or that has more than one hard link, is skipped.
- A cleanup folder that is itself redirected, by a junction on the folder or on a parent such as `AppData`, is skipped with a warning in the log.
- Files in use or locked are skipped and counted as `in use/skipped`.
- In **Audit only** mode it measures what it would delete and deletes nothing.

## Where each part runs

| Part | Scheduled, on-demand and `trigger` runs (SYSTEM service) | `WinAutoRepair.exe run` in an elevated console |
|---|---|---|
| Native cleaner | Yes | Yes |
| Disk Cleanup handlers | Yes, up to 60 minutes | Skipped |
| Component store cleanup | Yes | Yes |

`cleanmgr.exe` is built for an interactive session and can hang on a hidden window outside the SYSTEM service, so a console run skips it. **Previous Windows installation** and **Old driver packages** exist only as handlers: they take effect only in runs of the service.

Component store cleanup runs after the repair, in **Full** and **Disk cleanup only** cycles, when **Windows Update files and component store cleanup** or **Reset base** is checked. It runs at most once every 7 days, never while a restart is pending, and may take up to 120 minutes.

## How to configure it in Intune

1. Open your profile at **Configuration settings** and go to **Computer Configuration** > **WinAutoRepair** > **Disk cleanup**.
2. Select **Enabled**.
3. Check the groups you want. The form opens with the defaults.
4. Set **Recycle Bin: remove items deleted more than N days ago (0-365, 0 = all):** and **Keep temporary, cache and log files newer than N days (0-30):**.
5. Check **Previous Windows installation**, **Old driver packages** or **Reset base** only after reading the recipes below.
6. If an application needs it, enter its folder in **Never clean these folders or files (full paths separated by ;):**.
7. Select **OK**, then save the profile.

![Disk cleanup with the default groups and values, with the templates of version 1.1](images/intune/09-cleanup.png)

The same form in the Group Policy editor, with the setting that version 1.2 adds:

![Disk cleanup in the Group Policy editor](images/screens/gpedit-cleanup.png)

## Recipes

### Laptops with small SSDs

Keep the defaults and shorten the retention:

| Setting | Value |
|---|---|
| Recycle Bin: remove items deleted more than N days ago | `7` |
| Keep temporary, cache and log files newer than N days | `1` |

### Reclaim Windows.old after a feature update

`Windows.old` can take several gigabytes and is the only way back to the previous Windows version. Once the update is validated in a ring:

1. Create a group with the devices of that ring.
2. In a profile for that group, enable **Disk cleanup** with the defaults plus **Previous Windows installation (Windows.old; removes rollback)**.
3. After one cycle, check the `Windows Disk Cleanup handlers` step in the summary, then set the profile back.

After this, **Settings** > **System** > **Recovery** > **Go back** is no longer available on those devices.

### An application that keeps its work in a temporary folder

A scanning application stores unfinished jobs in `AppData\Local\Temp\ScanJobs` of each user, and the default cleanup removes them after two days. Exclude that folder instead of turning off **Temporary files** for everybody:

| Setting | Value |
|---|---|
| Never clean these folders or files | `%LOCALAPPDATA%\Temp\ScanJobs` |

### Developers who rely on browser caches

Developers who run local web apps may not want their caches cleared every week. Uncheck **Browser caches** in a profile for their devices and keep the other groups.

## What you see on the device

A cleanup in the log (components `Cleanup`, `Cleanmgr` and `DISM`):

```text
Disk cleanup (all profiles): Freed 1.42 GB in 9184 files across 3 profile(s) (TempFiles 611.7 MB; BrowserCaches 488.3 MB; ErrorReportsAndLogs 196.4 MB; SystemCaches 84.6 MB; RecycleBin 71.4 MB); 41 in use/skipped. (52s)
Handlers (14): Active Setup Temp Folders; BranchCache; D3D Shader Cache; ...
Windows Disk Cleanup handlers: Success - Freed 87.9 MB (14 handlers). (1m48s)
Component store cleanup (WinSxS): Success - Superseded components removed (431.6 MB freed). (6m05s)
Total space freed: 1.93 GB
```

Other lines you may see:

```text
Windows Update download cache skipped: servicing is busy or a restart is pending.
Cleanup folder skipped: C:\Users\anna\AppData\Local\Temp (it is a junction or symbolic link); links are never followed.
Disk Cleanup handlers run only in the SYSTEM service (use 'WinAutoRepair.exe trigger').
Handlers skipped because they work in an excluded folder: Temporary Files
```

In **Audit only** mode the step is `Disk cleanup estimate (all profiles)` and its detail starts with `Would free`. With verbose logging, each folder gets its own line with the number of files, the size and the files skipped.

![A console run of WinAutoRepair.exe run --cleanup-only --force](images/screens/console-run.png)

## Edge cases and limits

- The audit estimate covers the native cleaner only. The handlers and component store cleanup are measured as the change in free space on the system drive while they run, so other disk activity at the same time affects their numbers.
- Files with a path longer than 260 characters are cleaned like any other.
- Recycle Bins on removable drives are not cleaned. Only fixed drives are.
- **Reset base** cannot be undone: the updates installed at that time can no longer be uninstalled.
- The handlers stop after 60 minutes; the step then ends as a warning with the space freed until then.
- `cleanmgr.exe` is missing on some editions. The step is then skipped with `cleanmgr.exe is not present on this edition.`
- The agent marks its handlers with the `StateFlags4242` value under `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\VolumeCaches`. Uninstalling the agent removes those values.

## Related pages

- [Enable automatic maintenance](Policy-Enable-Automatic-Maintenance)
- [Clean up when disk space is low](Policy-Low-Disk-Space)
- [System repair (DISM and SFC)](Policy-System-Repair)
- [How it works](How-It-Works)
- [Troubleshooting](Troubleshooting)
