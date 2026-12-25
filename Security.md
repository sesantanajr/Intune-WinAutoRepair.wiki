**English** · [Português (Brasil)](pt-BR-Seguranca)

# Security

The agent runs as LocalSystem on every managed device, deletes files in user profiles and can install MSI packages. This page describes what it trusts, how it limits what it does, and where its protection ends. To report a vulnerability, see [SECURITY.md](https://github.com/sesantanajr/Intune-WinAutoRepair/blob/main/SECURITY.md) in the repository; do not open a public issue.

## What runs, and as whom

| Part | Runs as | Started by |
|---|---|---|
| The service | LocalSystem | The Service Control Manager, at boot (delayed start). |
| DISM, SFC, `cleanmgr.exe`, `chkdsk.exe`, `taskkill.exe` | LocalSystem, child processes of the service | The service, from `%SystemRoot%\System32` by full path. |
| `msiexec.exe` for a self-update | LocalSystem | The service, after the package passed its checks. |
| `WinAutoRepair.exe` console commands | The administrator who runs them | An elevated prompt. `run`, `trigger` and `update` refuse to run without elevation. |
| `uninstall-check` and `cleanup-uninstall` | LocalSystem | Windows Installer, as deferred custom actions without impersonation. |

The agent opens no network port and has no user interface. It does not send telemetry. Its only outbound connections are the self-update downloads described below; DISM may also contact Windows Update for repair content, as Windows itself does.

## What the agent trusts

- **The policy key** `HKLM\SOFTWARE\Policies\WinAutoRepair`. Only SYSTEM and administrators can write there. Anyone who can write the policy key can already run code as SYSTEM, so the agent treats its values as trusted configuration, but still checks every range and type.
- **Its state key** `HKLM\SOFTWARE\WinAutoRepair`, writable only by SYSTEM and administrators under the default permissions of `HKLM\SOFTWARE`.
- **The update source you configure**, and only for packages that pass the integrity, identity and version checks. A source or a signer thumbprint with a typing error blocks updates; the agent never replaces it with the official source or skips the signer check.
- **Windows components** in `%SystemRoot%\System32`, always started by full path.

## Limits on what it does

**Cleanup stays inside its lists.** The native cleaner deletes only within the folders and file patterns listed in [Disk cleanup](Policy-Disk-Cleanup#what-each-group-removes). Because those folders belong to users, it assumes a user may try to redirect them:

- It never follows a junction or symbolic link. A cleanup folder that resolves somewhere else, through a link on the folder or on a parent, is skipped and logged.
- Each file is opened without following reparse points, checked through the open handle (not a link, a single hard link, its final path still inside the expected folder) and deleted through the same handle. A swap between the check and the delete does not redirect the delete.
- Files that are in use are skipped.
- Folders and files that the policy excludes are never opened for deletion. A Disk Cleanup handler that would clean inside an excluded folder does not run.

**The execution lock cannot be squatted.** The mutex `Global\WinAutoRepair.Execution` is created with access for SYSTEM and Administrators only. A mutex with the same name created by another account is ignored, so a standard user cannot block maintenance.

**Users cannot control the service.** The service's security descriptor keeps the default rights for interactive and service logons, minus the right to send custom control codes. Only SYSTEM and administrators can send the `trigger` and `update --now` codes. The requests behind those codes are stored in `HKLM`, which standard users cannot write.

**Child processes cannot outlive their purpose.** Every tool runs in a Job Object that ends all of its processes when the step ends, times out or is cancelled.

## Self-update trust chain

A package is installed only if all of these hold. The details are in [Agent self-update](Policy-Agent-Self-Update#how-a-package-is-verified).

1. It was downloaded over HTTPS (every redirect too), or copied from the share or folder you configured.
2. It matches the SHA-256 the source publishes, or, when the source publishes no hash, it has a valid Authenticode signature from the certificate whose thumbprint the policy pins. A signature alone, without a pinned thumbprint, is not accepted.
3. Its `UpgradeCode`, `ProductName` and `ProductVersion` identify it as the WinAutoRepair version that was announced.
4. It is newer than the installed version (or equal to the pinned one). Downgrades are refused.

The download folder `C:\Program Files\WinAutoRepair\Updates` is restricted to SYSTEM and Administrators, and a junction in its place is refused.

What this protects against: a tampered download, a compromised mirror that does not also control the hash, a redirect to plain HTTP, and an attempt to install an older, vulnerable build. What it does not protect against: an attacker who controls the source and its hash together, such as the GitHub account that publishes the releases or the share you configured. Pin a version for production rings, keep write access to internal sources limited, and sign your own builds if you rebuild the agent. The official releases are not Authenticode-signed; their integrity rests on the SHA-256 published in each release.

Each release also has a build provenance attestation, signed through GitHub, which proves that the release workflow of the repository built the files from the tagged source. Check it before you import a build into Intune or copy it to your own update source:

```powershell
gh attestation verify .\WinAutoRepair.msi --repo sesantanajr/Intune-WinAutoRepair
```

## Uninstall protection is not a boundary

[Uninstall protection](Policy-Uninstall-Protection) stops users and mistakes, not administrators. A local administrator can take ownership of the policy key, stop and disable the service, or remove the product with Windows Installer tools. Treat it as a guard against accidental removal and as an audit trail (events 1022 and 1023), not as tamper protection.

Store the password as a `sha256:` hash. A plain password is readable in the registry by administrators, in the Intune admin center by anyone who can read the profile, and, with Group Policy, in `Registry.pol` on SYSVOL by every authenticated user in the domain.

## Data on the device

- The logs contain the computer name, file system paths (including user profile folder names), Windows component names and the results of DISM and SFC. They contain no file contents and no user data.
- `WinAutoRepair-Summary.json` contains the computer name, the results of the last run and a one-line summary of the last 10 runs.
- With [Wait until nobody is using the device](Policy-Wait-for-the-User), the agent asks Windows whether a session is unlocked. It does not read or record who is signed in.
- `WinAutoRepair.exe policy` and the logs never print the uninstall password.
- Uninstalling the agent removes its state key but leaves the logs.

## Hardening checklist

- Pin **Pin to version (empty = latest):** in production rings and move the pin after validation.
- Use the `sha256:` form for the uninstall password.
- If you host your own update source, give the devices read access and nobody else write access.
- Limit who can edit the Intune profiles and the Win32 app; they control what runs as SYSTEM on every device.
- Watch events 1022 (blocked removal) and 1034 (rejected update package) in your SIEM.
- Read the `WARNING:` lines of `WinAutoRepair.exe policy` on a pilot device after each change of a profile.

## Related pages

- [How it works](How-It-Works)
- [Agent self-update](Policy-Agent-Self-Update)
- [Uninstall protection](Policy-Uninstall-Protection)
