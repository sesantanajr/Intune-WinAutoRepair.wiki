**English** · [Português (Brasil)](pt-BR-Politica-Energia-e-Rede)

# Power and network conditions

This policy sets the conditions a laptop or tablet must meet before maintenance or a scheduled self-update starts: AC power, a minimum battery charge, Battery Saver, and what the repair may download on a metered network. It also keeps the device awake while maintenance runs on AC power. Devices without a battery always meet the power conditions.

## What the policy controls

- Whether a run waits for the charger.
- The minimum battery charge for a run on battery.
- Whether a run waits while Battery Saver is on.
- Whether DISM may download repair content over a metered connection.
- Whether Windows may go to sleep by itself while maintenance runs on AC power.

The checks apply to every maintenance run that does not bypass them: scheduled runs, catch-up runs, [Run maintenance now](Policy-Run-Maintenance-Now) tokens, `WinAutoRepair.exe trigger`, a resumed cycle and a repair that waited for a restart. Only a token with **Ignore the conditions for this run** and `WinAutoRepair.exe run --force` skip them. To hold a run back while people work, see [Wait until nobody is using the device](Policy-Wait-for-the-User).

## Where to find it

| Tool | Path |
|---|---|
| Intune | **Devices** > **Configuration** > your Imported Administrative templates profile > **Configuration settings** > **Computer Configuration** > **WinAutoRepair** > **Power and network conditions** |
| Group Policy | **Computer Configuration** > **Policies** > **Administrative Templates** > **WinAutoRepair** > **Power and network conditions** |

Registry key: `HKLM\SOFTWARE\Policies\WinAutoRepair\Safeguards`

## Settings

| Setting | Allowed values | Default | Registry value |
|---|---|---|---|
| Policy state | **Enabled**, **Disabled**, **Not configured** | Not configured | `Configured` (REG_DWORD): `1` Enabled, `0` Disabled |
| Require AC power | checked (`1`), unchecked (`0`) | unchecked | `RequireAcPower` (REG_DWORD) |
| Minimum battery charge on battery, % (0-100, 0 = no minimum): | 0 to 100 | `20` | `MinBatteryPercent` (REG_DWORD) |
| Pause while Battery Saver is on | checked (`1`), unchecked (`0`) | unchecked | `PauseOnBatterySaver` (REG_DWORD) |
| Do not download repair files on metered networks | checked (`1`), unchecked (`0`) | checked | `SkipDismOnMeteredNetwork` (REG_DWORD) |
| Keep the device awake during maintenance (on AC power) | checked (`1`), unchecked (`0`) | checked | `KeepAwake` (REG_DWORD) |

**Keep the device awake during maintenance (on AC power)** needs version 1.2 or later of the agent and of the templates.

## Enabled, Disabled and Not configured

**Enabled**: the agent uses the values above.

**Disabled** and **Not configured**: the defaults apply. A device on battery runs when the charge is at least 20%, does not wait for Battery Saver, and on a metered network DISM only scans. While maintenance runs on AC power, the device stays awake.

### How the power checks work

The power checks run when a cycle is about to start, and only when the device has a battery and runs on it. On AC power, or on a device with no battery (most desktops and virtual machines), the cycle starts. When Windows reports the battery as unknown, the device is treated as having none.

On battery, the agent checks in this order and defers the run on the first condition that fails:

1. **Require AC power** checked: the run waits for the charger.
2. **Pause while Battery Saver is on** checked and Battery Saver (Energy Saver) on: the run waits.
3. The charge is below **Minimum battery charge**: the run waits. `0` disables this check.

A deferred run stays due. Plugging in the charger, or any other power change, wakes the service at once; otherwise it checks again every 30 seconds.

### How the metered network check works

Windows decides whether a connection is metered: cellular connections, and Wi-Fi or Ethernet networks the user or an administrator marked as metered. The agent reads the same connection cost that Windows Update uses. With **Do not download repair files on metered networks** checked, on such a connection:

- DISM runs `/ScanHealth` instead of `/RestoreHealth`, so it downloads nothing. If the scan finds repairable corruption, the step ends as a warning and the full repair happens at the next cycle on an unmetered network.
- Disk cleanup and SFC still run. SFC repairs from the local component store.
- A repair source set in [System repair](Policy-System-Repair) cancels the rule: DISM runs `/RestoreHealth` with that source.

### How the device is kept awake

A laptop that goes to sleep after 15 minutes without input would cut most nightly runs in the middle of DISM. With **Keep the device awake during maintenance (on AC power)** checked, the agent asks Windows not to go to sleep by itself while a run is in progress. `powercfg /requests` shows the request with the text *WinAutoRepair maintenance is running*.

- The request ends with the run, and within a minute after the charger is unplugged. On battery the device sleeps as usual.
- Closing the lid, the power button and **Sleep** in the Start menu always work.
- The display still turns off.
- A run that sleep interrupts continues when the device wakes up. The time limits of DISM and SFC do not count the time asleep.

### Self-update

A scheduled [Agent self-update](Policy-Agent-Self-Update) check follows the same power checks with the values of this policy, and never downloads on a metered network, whatever the metered checkbox says. The administrator commands `WinAutoRepair.exe update --now` and `update --check` skip both.

## How to configure it in Intune

1. Open your profile at **Configuration settings** and go to **Computer Configuration** > **WinAutoRepair** > **Power and network conditions**.
2. Select **Enabled**.
3. Set **Require AC power**, **Minimum battery charge on battery, % (0-100, 0 = no minimum):** and **Pause while Battery Saver is on**.
4. Keep **Do not download repair files on metered networks** checked unless your devices have unlimited data plans.
5. Keep **Keep the device awake during maintenance (on AC power)** checked.
6. Select **OK**, then save the profile.

![Power and network conditions with the default values, with the templates of version 1.1](images/intune/08-safeguards.png)

The same form in the Group Policy editor, with the option that version 1.2 adds:

![Power and network conditions in the Group Policy editor](images/screens/gpedit-safeguards.png)

## Recipes

### Laptops: repair only on the charger

DISM and SFC take minutes to an hour and keep the disk busy. On laptops, run them only when the charger is in:

| Setting | Value |
|---|---|
| Require AC power | checked |
| Minimum battery charge | `20` (not used while AC power is required) |
| Pause while Battery Saver is on | unchecked |
| Do not download repair files on metered networks | checked |

Combine it with a daytime slot in [Maintenance schedule](Policy-Maintenance-Schedule) and keep catch-up on: a laptop that was unplugged at the scheduled time runs as soon as it is plugged in.

### Kiosks on metered LTE

Kiosks and digital signage that only have a cellular connection are metered all the time. They usually have no battery, so the power checks do not matter.

| Setting | Value |
|---|---|
| Do not download repair files on metered networks | checked |
| Other settings | defaults |

Cleanup and SFC run as usual, and DISM only scans. Because a scheduled self-update never downloads on a metered network, set [Agent self-update](Policy-Agent-Self-Update) to **Not configured** for these devices and deploy newer builds with the Intune Win32 app instead. When a kiosk does need a full DISM repair, send a [Run maintenance now](Policy-Run-Maintenance-Now) token with **Ignore the conditions for this run** and accept the data use.

### Field laptops that rarely see a charger

Technicians' laptops spend whole days on battery. Waiting for AC power would mean no maintenance at all, so set a higher floor instead:

| Setting | Value |
|---|---|
| Require AC power | unchecked |
| Minimum battery charge | `50` |
| Pause while Battery Saver is on | checked |

## What you see on the device

A deferred run is logged once per reason (component `Safeguards`), with the charge at that moment, and raises event 1003:

```text
Maintenance deferred: battery below the 50% minimum (battery at 38%). It starts automatically when the condition clears.
Maintenance deferred: waiting for AC power (Require AC power is enabled) (battery at 71%). It starts automatically when the condition clears.
Maintenance deferred: Battery Saver is on (battery at 18%). It starts automatically when the condition clears.
```

With catch-up off, the last sentence of a scheduled run is `It starts if the condition clears within 20 minutes of the start time (catch-up is off).`

| Event ID | Level | Message |
|---|---|---|
| 1003 | Warning | `WinAutoRepair: maintenance deferred - battery below the 50% minimum.` |

`WinAutoRepair.exe status` shows the last deferral with its time:

```text
  Deferred                : 2026-12-16 02:17 - waiting for AC power (Require AC power is enabled)
```

On a metered network, the repair step logs (component `DISM`):

```text
Metered network: running DISM /ScanHealth only (no repair download).
DISM ScanHealth: Warning - Component store corruption detected (repairable). (3m12s)
```

When the scan finds repairable corruption, the step detail in event 1001 and in `WinAutoRepair-Summary.json` ends with `The repair download waits for a non-metered network.`

A scheduled self-update that waits logs `Self-update deferred: metered network (limited/cellular connection) — waiting for an unmetered network.` and `status` shows it on the `Update deferred` line.

## Edge cases and limits

- The conditions are checked when a cycle starts. Unplugging the charger during a cycle does not stop it.
- With catch-up turned off in [Maintenance schedule](Policy-Maintenance-Schedule), a deferral that lasts more than 20 minutes past the start time (scheduled time plus random delay) skips that occurrence.
- A repair source without **Use only the repair source (never Windows Update)** still lets DISM fall back to Windows Update, also on a metered network. Check that option if the connection must never be used for repair content.
- Two more safeguards belong to the repair and are not part of this policy: a pending restart defers DISM and SFC to the next boot, and the repair needs 1 GB free on the system drive. See [System repair](Policy-System-Repair).
- Cleanup runs on a metered network as usual; it downloads nothing.

## Related pages

- [Maintenance schedule](Policy-Maintenance-Schedule)
- [Wait until nobody is using the device](Policy-Wait-for-the-User)
- [System repair (DISM and SFC)](Policy-System-Repair)
- [Run maintenance now](Policy-Run-Maintenance-Now)
- [Agent self-update](Policy-Agent-Self-Update)
