**English** · [Português (Brasil)](pt-BR-Politica-Esperar-o-Usuario)

# Wait until nobody is using the device

This policy holds maintenance back while somebody is using the device, so that DISM, SFC and disk cleanup do not slow them down. It needs version 1.2 or later of the agent and of the templates.

## What the policy controls

- Whether a run that is due waits while a user is signed in with an unlocked session.
- How long it may wait before it starts anyway.

| Applies to | Does not apply to |
|---|---|
| Scheduled and catch-up runs | A [Run maintenance now](Policy-Run-Maintenance-Now) token with **Ignore the conditions for this run** |
| [Run maintenance now](Policy-Run-Maintenance-Now) tokens | `WinAutoRepair.exe run` in a console |
| `WinAutoRepair.exe trigger` | [Agent self-update](Policy-Agent-Self-Update) |
| Runs that resume after a restart, and repairs that waited for one | |
| [Clean up when disk space is low](Policy-Low-Disk-Space) | |

## Where to find it

| Tool | Path |
|---|---|
| Intune | **Devices** > **Configuration** > your Imported Administrative templates profile > **Configuration settings** > **Computer Configuration** > **WinAutoRepair** > **Wait until nobody is using the device** |
| Group Policy | **Computer Configuration** > **Policies** > **Administrative Templates** > **WinAutoRepair** > **Wait until nobody is using the device** |

Registry key: `HKLM\SOFTWARE\Policies\WinAutoRepair\UserActivity`

If the policy is missing from the list, the console still has the templates of version 1.1. See [Update the templates](Deploy-with-Intune#update-the-templates) for Intune or [Add the templates to the central store](Deploy-with-Group-Policy#add-the-templates-to-the-central-store) for Group Policy.

## Settings

| Setting | Allowed values | Default | Registry value |
|---|---|---|---|
| Policy state | **Enabled**, **Disabled**, **Not configured** | Not configured | `Enabled` (REG_DWORD): `1` Enabled, `0` Disabled |
| Longest wait, in hours (0-168, 0 = no limit): | 0 to 168 | `24` | `MaxWaitHours` (REG_DWORD) |

## Enabled, Disabled and Not configured

**Enabled**: a run that is due waits while the device is in use. It starts when the device has not been in use for 5 minutes, or when the longest wait is over.

**Disabled** and **Not configured**: a run starts when it is due, also while somebody is using the device. Version 1.1 always worked this way.

### What counts as in use

| Session | In use |
|---|---|
| Signed in at the device and unlocked | Yes, even when nobody touches the keyboard or the mouse |
| Signed in through Remote Desktop, connected and unlocked | Yes |
| Locked | No |
| Disconnected, for example after the Remote Desktop window was closed | No |
| The sign-in screen, with nobody signed in | No |

The agent looks at the lock, not at the keyboard, because somebody who watches a presentation or a training video is using the device. A session that nobody ever locks therefore counts as in use until the longest wait is over. Combine this policy with an automatic lock, such as the Windows policy *Interactive logon: Machine inactivity limit*.

### How the longest wait works

The wait starts when the run is held back for the first time, and it goes on across restarts of the service. When the longest wait is over, the run starts even if the device is still in use. A value of `0` removes the limit: a device that is never left alone then never gets its maintenance, and `status` keeps showing **Deferred**.

A run that has started continues when somebody comes back. DISM and SFC run at below-normal priority, and ending them in the middle would only make the next run longer.

## How to configure it in Intune

1. Open your profile at **Configuration settings** and go to **Computer Configuration** > **WinAutoRepair** > **Wait until nobody is using the device**.
2. Select **Enabled**.
3. Set **Longest wait, in hours (0-168, 0 = no limit):**.
4. Select **OK**, then save the profile.

The same form in the Group Policy editor:

![Wait until nobody is using the device in the Group Policy editor](images/screens/gpedit-useractivity.png)

## Recipes

### Office laptops: during lunch or after hours, never in a meeting

The laptops are on and docked during the day, so the slot is at lunch time. Whoever works through lunch is left alone, and the run starts when the user locks the device.

| Policy | Value |
|---|---|
| [Maintenance schedule](Policy-Maintenance-Schedule) | Weekly, Wednesday, 12:30, catch-up on |
| Wait until nobody is using the device | Enabled, longest wait `48` |
| [Power and network conditions](Policy-Power-and-Network-Conditions) | **Require AC power** checked |

### Kiosks and digital signage

A kiosk is signed in and unlocked all day, so it always counts as in use. Leave this policy **Not configured** for those devices and choose a time at night, or set the longest wait to a few hours.

### Shared devices at a front desk

People come and go all day, and the desk closes at night. Set the schedule to 19:00 and the longest wait to `10`: the run starts when the last person has locked the device or signed out, and at about 05:00 at the latest, before the desk opens.

## What you see on the device

A run that waits is logged once (component `Safeguards`) and raises event 1003:

```text
Maintenance deferred: somebody is using the device. It starts when the device has been left alone for 5 minutes, or on 2026-12-17 02:17 at the latest.
```

When the longest wait is over:

```text
The device is still in use after 24 hours, the longest wait of the policy. Maintenance starts anyway.
```

| Event ID | Level | Message |
|---|---|---|
| 1003 | Warning | `WinAutoRepair: maintenance deferred - somebody is using the device.` |

`WinAutoRepair.exe status` shows the reason with its time:

```text
  Deferred                : 2026-12-16 02:17 - somebody is using the device
```

## Edge cases and limits

- A scheduled run that waits for the user is not a missed run. It keeps the reason `Scheduled`, and it starts even when catch-up is off in [Maintenance schedule](Policy-Maintenance-Schedule).
- The power conditions come first. A laptop on battery below its minimum shows the battery reason, and the longest wait does not start until the power conditions allow the run.
- One unlocked session is enough. On a device with several signed-in users, all of them have to be locked or disconnected.
- After the 5 minutes, the run starts at the next check of the service, within 30 seconds.
- The log and the event never say who is using the device. The agent asks Windows for the state of the sessions and does not record names.

## Related pages

- [Maintenance schedule](Policy-Maintenance-Schedule)
- [Power and network conditions](Policy-Power-and-Network-Conditions)
- [Run maintenance now](Policy-Run-Maintenance-Now)
- [Troubleshooting](Troubleshooting)
