**English** · [Português (Brasil)](pt-BR-Politica-Protecao-de-Desinstalacao)

# Uninstall protection

This policy blocks removal of the agent unless the uninstall password is supplied. It stops users and technicians from removing the agent by accident through **Settings** > **Apps** or `msiexec /x`, while upgrades and self-updates keep working.

## What the policy controls

- Whether removal needs a password.
- The password, stored as a SHA-256 hash or as plain text.

The check runs inside the MSI as SYSTEM, before Windows Installer changes anything. A blocked removal rolls back, the agent stays installed and the Application log gets event 1022.

## Where to find it

| Tool | Path |
|---|---|
| Intune | **Devices** > **Configuration** > your Imported Administrative templates profile > **Configuration settings** > **Computer Configuration** > **WinAutoRepair** > **Uninstall protection** |
| Group Policy | **Computer Configuration** > **Policies** > **Administrative Templates** > **WinAutoRepair** > **Uninstall protection** |

Registry key: `HKLM\SOFTWARE\Policies\WinAutoRepair\UninstallProtection`

## Settings

| Setting | Allowed values | Default | Registry value |
|---|---|---|---|
| Policy state | **Enabled**, **Disabled**, **Not configured** | Not configured | `Enabled` (REG_DWORD): `1` Enabled, `0` Disabled |
| Uninstall password (or `sha256:<hex>`): | Text, up to 128 characters: `sha256:` followed by 64 hexadecimal characters, or the plain password. Required. | empty | `Password` (REG_SZ) |

## Enabled, Disabled and Not configured

**Enabled** with a password: `msiexec /x`, **Settings** > **Apps** > **Installed apps** and **Programs and Features** fail unless the password is passed in the `UNINSTALL_PASSWORD` property. An upgrade to a newer MSI, from Intune or from [Agent self-update](Policy-Agent-Self-Update), is never blocked.

**Enabled** with an empty password: no protection. `status` shows `Uninstall protection : Off`, and `WinAutoRepair.exe policy` shows a warning. The templates of version 1.2 no longer let you save the policy without a password; a profile made with the older ones may still have none.

**Enabled** with `sha256:` and anything but 64 hexadecimal characters after it: no password is accepted until you correct the value. `WinAutoRepair.exe policy` shows a warning.

**Disabled** and **Not configured**: the agent can be removed normally.

While the policy is enabled, the service restricts the `UninstallProtection` key every 30 seconds: SYSTEM keeps full control and Administrators can only read it. Standard users cannot read the password, and an administrator must take ownership of the key before changing it. Intune and Group Policy write as SYSTEM and are not affected.

## How to configure it in Intune

1. Compute the hash of the password in PowerShell, on your own workstation:

   ```powershell
   'sha256:' + (-join ([Security.Cryptography.SHA256]::Create().ComputeHash([Text.Encoding]::UTF8.GetBytes('your password')) | ForEach-Object { $_.ToString('x2') }))
   ```

2. Open your profile at **Configuration settings** and go to **Computer Configuration** > **WinAutoRepair** > **Uninstall protection**.
3. Select **Enabled**.
4. Paste the result of step 1, starting with `sha256:`, into the field **Uninstall password (or** `sha256:<hex>`**):**.
5. Select **OK**, then save the profile.
6. Store the plain password in your password vault and put it in the uninstall command of the Win32 app (see the recipes).

![Uninstall protection with a SHA-256 hash as the password](images/intune/14-uninstall-protection.png)

The plain password also works, but then it is stored as is in the registry of every device and, with Group Policy, in `Registry.pol` on SYSVOL. Use the hash.

## Recipes

### Remove the agent from Intune with the password

Set the uninstall command of the Win32 app to the script that ships with the release:

```text
powershell.exe -ExecutionPolicy Bypass -File Uninstall-WinAutoRepair.ps1 -Password "your password"
```

The script finds every installed WinAutoRepair product and runs `msiexec /x` with the password. A wrong or missing password ends with exit code 1603 and this output, which you see in the Intune app status:

```text
msiexec returned 1603: uninstall protection blocked the removal (wrong or missing -Password) or setup failed. See event 1022 in the Application log.
```

The password is visible to anyone who can read the Win32 app in Intune. Limit that role, or use the next recipe.

### Remove the agent without sharing the password

1. Assign a profile with **Uninstall protection** set to **Disabled** to the devices you want to clean up.
2. Wait until `WinAutoRepair.exe status` on a sample device shows `Uninstall protection : Off`, or until the profile reports success.
3. Assign the Win32 app as **Uninstall** to the same group. The uninstall command can run without `-Password`.

### Remove the agent by hand on one device

In an elevated command prompt:

```text
msiexec /x {ProductCode} UNINSTALL_PASSWORD="your password" /qn
```

Find the product code in the registry:

```powershell
Get-ItemProperty HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\* |
    Where-Object DisplayName -eq 'WinAutoRepair' | Select-Object PSChildName, DisplayVersion
```

A removal from **Settings** > **Apps** cannot pass the password and is always blocked while protection is on.

## What you see on the device

`WinAutoRepair.exe status`:

```text
  Uninstall protection    : On
```

Without elevation the line reads `Unknown (open an elevated prompt to see it)`, because standard users cannot read the key.

`WinAutoRepair.exe policy` never prints the password.

A blocked removal (component `Uninstall`):

```text
Uninstall blocked: the password is wrong. Pass UNINSTALL_PASSWORD="..." to msiexec, or disable the 'Uninstall protection' policy first.
```

An authorized removal:

```text
Uninstall password accepted; removal allowed.
```

| Event ID | Level | Message |
|---|---|---|
| 1022 | Warning | `WinAutoRepair: uninstall blocked by the 'Uninstall protection' policy (no password was supplied).` or `(the password is wrong).` |
| 1023 | Information | `WinAutoRepair: uninstall authorized with the policy password.` |
| 1021 | Information | `WinAutoRepair 1.2.0 uninstalled (MSI).` |

`msiexec` returns 1603 for a blocked removal. In a verbose `msiexec` log (`/l*v`), the action that failed is `CA_UninstallCheck`.

## Edge cases and limits

- This is protection against users and mistakes, not a security boundary against local administrators. An administrator can take ownership of the policy key, stop the service or edit the Windows Installer database. See [Security](Security).
- Do not use double quotes in the password. The uninstall script refuses such a password with exit code 87.
- Leading and trailing spaces of the policy value are removed. Do not start or end a plain password with a space.
- The comparison is exact: the plain password is case-sensitive, and a hash is compared with the hash of exactly what you typed.
- Setting the policy to **Disabled** turns the protection off as soon as the device applies it. The key keeps its restricted permissions, which does not affect Intune or Group Policy.
- Uninstalling the agent keeps the log files. See [Logs, events and monitoring](Logs-Events-and-Monitoring).

## Related pages

- [Deploy with Intune](Deploy-with-Intune#remove-the-agent)
- [Deploy with Group Policy](Deploy-with-Group-Policy#protect-the-uninstall-password)
- [Security](Security)
- [Troubleshooting](Troubleshooting)
