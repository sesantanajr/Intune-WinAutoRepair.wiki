**English** · [Português (Brasil)](pt-BR-Politica-Autoatualizacao)

# Agent self-update

This policy lets the agent keep itself up to date. On its own schedule, the service downloads a newer `WinAutoRepair.msi` from the source you choose, verifies it and installs it silently. Without this policy the agent never updates itself, and you deploy newer builds with Intune or your own tooling.

## What the policy controls

- The **source**: the official releases on GitHub, another GitHub repository, your own HTTPS server or a file share.
- An optional **version pin**, to hold a ring on a validated build.
- An optional **signer certificate thumbprint**, for builds you sign yourself.
- The **schedule** of the update check, with the same fields as [Maintenance schedule](Policy-Maintenance-Schedule) and its own defaults.

## Where to find it

| Tool | Path |
|---|---|
| Intune | **Devices** > **Configuration** > your Imported Administrative templates profile > **Configuration settings** > **Computer Configuration** > **WinAutoRepair** > **Agent self-update** |
| Group Policy | **Computer Configuration** > **Policies** > **Administrative Templates** > **WinAutoRepair** > **Agent self-update** |

Registry key: `HKLM\SOFTWARE\Policies\WinAutoRepair\SelfUpdate`

## Settings

| Setting | Allowed values | Default | Registry value |
|---|---|---|---|
| Policy state | **Enabled**, **Disabled**, **Not configured** | Not configured | `Enabled` (REG_DWORD): `1` Enabled, `0` Disabled |
| Source (empty = official GitHub releases): | Text, up to 1024 characters. See [Sources](#sources) | empty | `Source` (REG_SZ) |
| Pin to version (empty = latest): | A version such as `1.2.1`, up to 32 characters; a leading `v` is ignored | empty | `TargetVersion` (REG_SZ) |
| Signer certificate thumbprint (optional): | The SHA-1 thumbprint of the code-signing certificate, 40 hexadecimal digits; spaces and colons are ignored | empty | `SignerThumbprint` (REG_SZ) |
| Frequency: | **Daily** (`1`), **Weekly (on the checked days)** (`2`), **Every two weeks (on the checked days)** (`3`), **Monthly, on a day of the month** (`4`), **Monthly, on the Nth checked weekday** (`5`), **Every N hours** (`6`) | Weekly (`2`) | `Frequency` (REG_DWORD) |
| Hour (0-23, device local time): | 0 to 23 | `12` | `Hour` (REG_DWORD) |
| Minute (0-59): | 0 to 59 | `0` | `Minute` (REG_DWORD) |
| Days (Weekly, Every two weeks and Nth weekday): **Sunday** ... **Saturday** | checked (`1`), unchecked (`0`), one box per day | Tuesday checked, the others unchecked | `Sunday` ... `Saturday` (REG_DWORD) |
| Day of the month (Monthly; 29-31 run on the last day in shorter months): | 1 to 31 | `1` | `DayOfMonth` (REG_DWORD) |
| Week of the month (Nth weekday): | **First** (`1`), **Second** (`2`), **Third** (`3`), **Fourth** (`4`), **Last** (`5`) | Second (`2`) | `MonthlyWeekOrdinal` (REG_DWORD) |
| Interval in hours (Every N hours, 1-168): | 1 to 168 | `24` | `IntervalHours` (REG_DWORD) |
| Random delay per device, in minutes (0-240, spreads the load): | 0 to 240 | `120` | `RandomJitterMinutes` (REG_DWORD) |
| Run as soon as possible if the device was off or asleep at the scheduled time | checked (`1`), unchecked (`0`) | checked | `CatchUpIfMissed` (REG_DWORD) |

The schedule fields work as in [Maintenance schedule](Policy-Maintenance-Schedule#how-the-frequencies-work), with two differences: a weekly or Nth-weekday schedule with no day checked uses Tuesday, and a check counts as on time for 60 minutes after its start time (the scheduled time plus the random delay). With **Every N hours** the random delay is capped at half the interval.

## Enabled, Disabled and Not configured

**Enabled**: the service checks the source on the schedule (default: weekly on Tuesday at 12:00, a random delay of up to 120 minutes, catch-up on). The first check is the next scheduled time, never an immediate one.

**Disabled** and **Not configured**: no automatic updates. An administrator can still run `WinAutoRepair.exe update --check` or `update --now` on a device; without the policy, those commands use the official GitHub source and the latest release.

## Sources

| Source value | What the agent reads |
|---|---|
| empty | `https://github.com/sesantanajr/Intune-WinAutoRepair/releases/latest/download/WinAutoRepair-update.json` |
| `owner/repository` or `https://github.com/owner/repository` | The same manifest in the latest release of that repository, for example your fork |
| `https://server/path/WinAutoRepair-update.json` | Your manifest |
| `https://server/path/WinAutoRepair.msi` | The MSI. Its hash comes from `SHA256SUMS.txt` or `WinAutoRepair.msi.sha256` in the same folder. |
| `\\server\share\WinAutoRepair` or `D:\Packages` | `WinAutoRepair.msi` in that folder (or the `.msi` path you give), with `SHA256SUMS.txt` or `WinAutoRepair.msi.sha256` next to it |

Any other text is not a source. The agent then updates from nowhere: it never falls back to the official releases when your own source has a typing error. `WinAutoRepair.exe policy` shows a warning, and the check ends with event 1033.

With a pinned version and a GitHub source, the agent reads the manifest of that release instead (`releases/download/v1.2.1/WinAutoRepair-update.json`). With the other sources, the package it finds must be the pinned version. GitHub sources use only release downloads, not the GitHub API, so a fleet behind one public IP address does not run into the API rate limit.

A manifest is a small JSON file. `url` may be relative to the manifest and must use HTTPS:

```json
{
  "version": "1.2.1",
  "url": "WinAutoRepair.msi",
  "sha256": "<64 hexadecimal characters>"
}
```

Downloads use HTTPS only, follow at most five redirects (all HTTPS) and stop after 5 minutes. The agent uses the device's WinHTTP proxy (`netsh winhttp set proxy`) with the computer account's credentials. Without a WinHTTP proxy, it uses the proxy settings of the SYSTEM account, which normally means automatic detection (WPAD). A file share is read as SYSTEM, which means the computer account on domain-joined and hybrid-joined devices.

## How a package is verified

Before `msiexec` runs, the package must pass every check below. The first one that fails stops the update.

1. **Download.** The MSI is saved to `C:\Program Files\WinAutoRepair\Updates`, a folder that only SYSTEM and Administrators can write to. A junction in its place is refused. Packages larger than 100 MB are refused.
2. **Integrity.** If the source publishes a SHA-256 for the package (in the manifest, in `SHA256SUMS.txt` or in a `.sha256` file), the file must match it. If it publishes none, the policy must pin a signer thumbprint. A package with neither is rejected: a valid signature alone is not enough, because anyone can sign an MSI.
3. **Signer.** When a thumbprint is set, the MSI must carry a valid Authenticode signature (the chain must be trusted on the device; revocation is not checked) from that exact certificate. This check applies in addition to the hash when both exist. A value that is not a thumbprint blocks every update until you correct or remove it.
4. **Identity.** The MSI's `UpgradeCode` must be `{7E6A94D8-4C3B-49A2-9E15-8D2B1F54C201}`, its `ProductName` must be `WinAutoRepair`, and its `ProductVersion` must equal the version the manifest announced.
5. **Version.** The package must be newer than the installed agent, and equal to the pinned version when there is one. A downgrade is never installed.

The service then runs `msiexec /i <package> /qn /norestart REBOOT=ReallySuppress MSIRESTARTMANAGERCONTROL=Disable` with a verbose log, `WinAutoRepair-SelfUpdate-msiexec.log`, in the logs folder. Windows Installer stops the service, upgrades it and starts it again. The new version confirms the update with event 1031 and deletes the downloaded package.

The official releases are not Authenticode-signed. With the default source, the evidence is the SHA-256 in the release's `WinAutoRepair-update.json`. Do not set a thumbprint with the official source: the official packages would be rejected.

## When a check runs, waits or retries

- A check waits while a maintenance cycle runs, and no cycle starts while `msiexec` runs.
- It follows the battery rules of [Power and network conditions](Policy-Power-and-Network-Conditions) and never downloads on a metered network, whatever that policy says.
- A network or server error is retried twice, 60 minutes apart. After the third failure the agent raises event 1033 and waits for the next scheduled time.
- A rejected package (hash, signer, identity) raises event 1034 and is not retried until the next scheduled time.
- When `msiexec` returns `1618` (another installation in progress), the update is retried after 30 minutes.
- A failed installation raises event 1033 and is retried after 60 minutes. A version that fails twice on a device is skipped until a newer one is published, or until an administrator runs `WinAutoRepair.exe update --now`.
- If the new version does not confirm within 45 minutes, not counting the time asleep, the update is marked as failed.

## How to configure it in Intune

1. Open your profile at **Configuration settings** and go to **Computer Configuration** > **WinAutoRepair** > **Agent self-update**.
2. Select **Enabled**.
3. Leave **Source (empty = official GitHub releases):** empty, or enter your source.
4. Enter a version in **Pin to version (empty = latest):** for rings that must stay on a validated build.
5. Enter **Signer certificate thumbprint (optional):** only for packages you sign yourself.
6. Set the schedule fields, then select **OK** and save the profile.

![Agent self-update, top of the form: source, version pin, signer thumbprint and frequency](images/intune/12-self-update-1.png)

![Agent self-update, bottom of the form: days, random delay and catch-up](images/intune/13-self-update-2.png)

The same form in the Group Policy editor:

![Agent self-update in the Group Policy editor](images/screens/gpedit-selfupdate.png)

## Recipes

### Pilot follows the latest build, production is pinned

| Setting | Pilot profile | Production profile |
|---|---|---|
| Source | empty | empty |
| Pin to version | empty | `1.2.0` (the build the pilot validated) |
| Frequency / Days | Weekly / Tuesday | Weekly / Thursday |
| Hour | 12 | 12 |

When the pilot has run a new build for a week or two without problems, change the production pin to that version. Production devices move to it at their next Thursday check.

### Internal HTTPS server

Devices that may not reach GitHub can update from a web server you control:

1. From the release, copy `WinAutoRepair.msi` and `WinAutoRepair-update.json` to `https://intranet.contoso.com/winautorepair/`.
2. Edit `url` in the manifest to `WinAutoRepair.msi`. Keep `version` and `sha256`; they describe the same file.
3. Set **Source** to `https://intranet.contoso.com/winautorepair/WinAutoRepair-update.json`.

The server certificate must be trusted by the devices.

### File share on an isolated network

1. Copy `WinAutoRepair.msi` and the release's `SHA256SUMS.txt` to `\\fileserver\Software\WinAutoRepair`.
2. Give **Domain Computers** read access on the share and the folder, and write access only to administrators.
3. Set **Source** to `\\fileserver\Software\WinAutoRepair`.

Replace both files together for each new build. Microsoft Entra joined devices cannot authenticate to the share as SYSTEM; use an HTTPS source for them.

### Your own signed build

If you build from a fork and sign the MSI with your organization's code-signing certificate, pin the certificate:

1. Publish the signed `WinAutoRepair.msi`, with or without a hash, on a source you control.
2. Read the thumbprint: `(Get-AuthenticodeSignature .\WinAutoRepair.msi).SignerCertificate.Thumbprint`.
3. Set **Source** and **Signer certificate thumbprint (optional):**.

The signing chain must be trusted on the devices.

## What you see on the device

`WinAutoRepair.exe status`:

```text
  Self-update             : Enabled
  Source                  : GitHub sesantanajr/Intune-WinAutoRepair (latest release)
  Update schedule         : Weekly (Tue) at 12:00, random delay up to 120 min
  Next check              : 2026-12-15 13:07
  Last check              : 2026-12-08 12:44:10 (UpToDate)
  Detail                  : Agent is already on the latest version (1.2.0).
```

Log lines (component `SelfUpdate`):

```text
Self-update schedule: Weekly (Tue) at 12:00, random delay up to 120 min (source GitHub sesantanajr/Intune-WinAutoRepair (latest release)).
Checking for agent update (reason: Scheduled, current version 1.2.0, source GitHub sesantanajr/Intune-WinAutoRepair (latest release)).
Installing 1.2.1 (GitHub sesantanajr/Intune-WinAutoRepair (v1.2.1); SHA-256 verified). The service will be restarted by Windows Installer.
Self-update completed: 1.2.0 -> 1.2.1.
Update package REJECTED: no integrity evidence: the source publishes no SHA-256 for the package (manifest, SHA256SUMS.txt or a .sha256 file) and the policy sets no signer thumbprint.
Self-update deferred: metered network (limited/cellular connection) — waiting for an unmetered network.
```

| Event ID | Level | Meaning |
|---|---|---|
| 1030 | Information | `update --check` found a newer version (nothing was installed). |
| 1031 | Information | Self-update completed, with the old and new versions. |
| 1032 | Information | Installation started, with the source and the integrity evidence. |
| 1033 | Warning or Error | The check, the download or the installation failed. |
| 1034 | Error | The package was rejected by a trust check. |

## Edge cases and limits

- A pinned version older than the installed one is never installed; the log says the source version is older and that downgrade is not supported.
- A pinned version equal to the installed one does nothing.
- Uninstall protection never blocks an update.
- If the Intune Win32 app detects the agent by MSI product code, Intune reports it as missing after a self-update. Use the version-based detection script; see [Deploy with Intune](Deploy-with-Intune#about-the-version-based-detection).
- `update --now` skips the schedule and the power and network checks, but waits while a maintenance cycle runs. A cycle that only waits for its conditions does not hold it back.
- An update replaces the agent, not the templates in Intune or in the central store. A new version works with the old templates; see [Update the templates](Deploy-with-Intune#update-the-templates).

## Related pages

- [Power and network conditions](Policy-Power-and-Network-Conditions)
- [Command line](Command-Line)
- [Security](Security)
- [How it works](How-It-Works#self-update-flow)
