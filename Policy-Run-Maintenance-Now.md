**English** · [Português (Brasil)](pt-BR-Politica-Executar-Agora)

# Run maintenance now (on demand)

This policy starts one maintenance run on the targeted devices as soon as they receive it, without waiting for the schedule. Use it for incidents: a group of devices with a broken component store, a set of disks that are almost full, or a one-off audit.

## What the policy controls

- A **run token**: each new value starts exactly one run on each device that receives it.
- The **scope** of that run, with the same four modes as the operation mode.
- Whether the run ignores the conditions: power, network, and [somebody using the device](Policy-Wait-for-the-User).

The policy works even when [Enable automatic maintenance](Policy-Enable-Automatic-Maintenance) is not enabled. The run uses the current [Disk cleanup](Policy-Disk-Cleanup) and [System repair](Policy-System-Repair) settings.

## Where to find it

| Tool | Path |
|---|---|
| Intune | **Devices** > **Configuration** > your Imported Administrative templates profile > **Configuration settings** > **Computer Configuration** > **WinAutoRepair** > **Run maintenance now (on demand)** |
| Group Policy | **Computer Configuration** > **Policies** > **Administrative Templates** > **WinAutoRepair** > **Run maintenance now (on demand)** |

Registry key: `HKLM\SOFTWARE\Policies\WinAutoRepair\OnDemand`

## Settings

| Setting | Allowed values | Default | Registry value |
|---|---|---|---|
| Policy state | **Enabled**, **Disabled**, **Not configured** | Not configured | `Enabled` (REG_DWORD): `1` Enabled, `0` Disabled |
| Run token (change it to run again): | Text, up to 128 characters. Required. | empty | `RunToken` (REG_SZ) |
| Scope: | **Full: disk cleanup, then repair (DISM + SFC)** (`1`)<br>**Repair only (DISM + SFC)** (`2`)<br>**Disk cleanup only** (`3`)<br>**Audit only (report, change nothing)** (`4`) | Full (`1`) | `Scope` (REG_DWORD) |
| Ignore the conditions for this run (power, network, device in use) | checked (`1`), unchecked (`0`) | unchecked | `BypassSafeguards` (REG_DWORD) |

The templates of version 1.1 call the last option **Ignore power and network conditions for this run**. It is the same value.

## Enabled, Disabled and Not configured

**Enabled**: when the token in the policy differs from the last token the device ran, the service starts a run with the selected scope. The device records the token in `HKLM\SOFTWARE\WinAutoRepair\LastProcessedToken` when the run starts, so the same token does not run again on that device, even after a restart or after the policy is removed and assigned again. An empty token starts nothing, and `WinAutoRepair.exe policy` warns about it.

**Disabled** and **Not configured**: no on-demand runs.

With **Ignore the conditions for this run** checked, the run starts and continues even:

- on battery below the minimum charge, with **Require AC power** set, or with Battery Saver on;
- on a metered network, where DISM would otherwise only scan;
- while somebody is using the device, with [Wait until nobody is using the device](Policy-Wait-for-the-User) enabled;
- with a restart pending, where the repair would otherwise wait for the next boot;
- with less than 1 GB (1024 MB) free on the system drive, where the repair would otherwise fail its free-space check.

If such a run is interrupted by a shutdown or a service stop, it resumes after the restart with the same bypass.

## How to configure it in Intune

1. Create a device group with the affected devices, or use an existing one.
2. In a profile assigned to that group, go to **Computer Configuration** > **WinAutoRepair** > **Run maintenance now (on demand)**.
3. Select **Enabled**.
4. In **Run token (change it to run again):** enter a value you have not used before, such as the incident number.
5. Select the **Scope**.
6. Check **Ignore the conditions for this run (power, network, device in use)** only if the run cannot wait (see the recipes).
7. Select **OK**, save the profile and, to speed it up, sync the devices.

![Run maintenance now with a run token and scope Full](images/intune/11-on-demand.png)

Use a separate profile for on-demand runs, so the incident group can change without touching the production profile.

## Recipes

### Repair the devices of an incident tonight

Users of a line-of-business app report `0x800F081F` errors after an update, and you want DISM and SFC to run on their devices without waiting for Wednesday.

| Setting | Value |
|---|---|
| Group | `INC-4711 affected devices` |
| Run token | `INC-4711` |
| Scope | Repair only (DISM + SFC) |
| Ignore the conditions for this run | unchecked |

Devices that are on run within a minute of the policy sync; the others run when they come back. A device added to the group later runs the token once when it receives the policy. Read the result in the Remediations output or in `WinAutoRepair-Summary.json`.

### Free space on devices that are almost full

Feature updates fail on devices with too little free space. Assign a token with **Scope** set to **Disk cleanup only** to a dynamic group of those devices. Cleanup needs no free space and no network, so leave the bypass unchecked. If you also want `Windows.old` and old driver packages removed, enable those groups in [Disk cleanup](Policy-Disk-Cleanup) for the same devices first.

### Run the same scope again

A token runs once. To run again on the same group, change the token, for example from `INC-4711` to `INC-4711-2`. Devices compare the token exactly as typed, so `INC-4711` and `inc-4711` are different tokens; leading and trailing spaces are ignored.

### Repair now, whatever the conditions

For a security incident where the repair must not wait for a charger, an unmetered network or a restart, check **Ignore the conditions for this run**. Know what you accept: the repair runs while people work and on battery, DISM downloads repair content over a metered connection, and a repair with a restart pending can fail (for example DISM error `0x800F082F`) or remain incomplete until the device restarts.

## What you see on the device

The run starts with reason `OnDemand` and the scope as its mode:

```text
==== WinAutoRepair 1.2.0 maintenance started | reason: OnDemand | mode: RepairOnly ====
```

Event 1010 carries the same reason and mode, and the end of the run raises event 1000, 1001 or 1002. After the run, `status` shows `Last reason : OnDemand`, and `WinAutoRepair-Summary.json` has `"reason": "OnDemand"` in `lastRun`. The token the device processed last is in the registry:

```powershell
Get-ItemPropertyValue HKLM:\SOFTWARE\WinAutoRepair -Name LastProcessedToken
```

When conditions defer the run, the log shows `Maintenance deferred: ...` and event 1003. The token is not recorded until the run starts, so the run starts by itself when the condition clears.

## Edge cases and limits

- One cycle runs at a time. A token that arrives during a scheduled cycle starts right after that cycle ends.
- An interrupted cycle that must resume, and a repair waiting for a pending restart, go before a new token.
- A device that is off keeps the token until it starts. There is no expiry.
- The token is the only trigger. Changing the scope or the bypass with the same token starts nothing.
- The device remembers only the last token it ran. Going back to an earlier token (`A`, then `B`, then `A` again) starts a new run, so use a new value every time.
- **Audit only** never changes anything, with or without the bypass.
- To start a run on one device without Intune, use `WinAutoRepair.exe trigger` (operation mode of [Enable automatic maintenance](Policy-Enable-Automatic-Maintenance), normal conditions). See [Command line](Command-Line).

## Related pages

- [Enable automatic maintenance](Policy-Enable-Automatic-Maintenance)
- [Power and network conditions](Policy-Power-and-Network-Conditions)
- [Wait until nobody is using the device](Policy-Wait-for-the-User)
- [Logs, events and monitoring](Logs-Events-and-Monitoring)
- [Troubleshooting](Troubleshooting)
