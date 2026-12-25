**English** · [Português (Brasil)](pt-BR-Politica-Agendamento)

# Maintenance schedule

This policy sets when scheduled maintenance runs: the frequency, the time of day, a random delay that spreads the start across the fleet, and whether a device catches up on a run it missed. It applies only while [Enable automatic maintenance](Policy-Enable-Automatic-Maintenance) is enabled.

## What the policy controls

- The occurrences: daily, weekly, every two weeks, monthly on a date, monthly on the Nth weekday, or every N hours.
- The start time, in the device's local time.
- A random delay per device, so that a fleet does not start DISM and SFC in the same minute.
- Catch-up: whether a device that was off or asleep at the scheduled time runs as soon as it is back.

## Where to find it

| Tool | Path |
|---|---|
| Intune | **Devices** > **Configuration** > your Imported Administrative templates profile > **Configuration settings** > **Computer Configuration** > **WinAutoRepair** > **Maintenance schedule** |
| Group Policy | **Computer Configuration** > **Policies** > **Administrative Templates** > **WinAutoRepair** > **Maintenance schedule** |

Registry key: `HKLM\SOFTWARE\Policies\WinAutoRepair\Schedule`

## Settings

| Setting | Allowed values | Default | Registry value |
|---|---|---|---|
| Policy state | **Enabled**, **Disabled**, **Not configured** | Not configured | `Configured` (REG_DWORD): `1` Enabled, `0` Disabled |
| Frequency: | **Daily** (`1`)<br>**Weekly (on the checked days)** (`2`)<br>**Every two weeks (on the checked days)** (`3`)<br>**Monthly, on a day of the month** (`4`)<br>**Monthly, on the Nth checked weekday** (`5`)<br>**Every N hours** (`6`) | Weekly (`2`) | `Frequency` (REG_DWORD) |
| Hour (0-23, device local time): | 0 to 23 | `2` | `Hour` (REG_DWORD) |
| Minute (0-59): | 0 to 59 | `0` | `Minute` (REG_DWORD) |
| Days (Weekly, Every two weeks and Nth weekday): **Sunday**, **Monday**, **Tuesday**, **Wednesday**, **Thursday**, **Friday**, **Saturday** | checked (`1`), unchecked (`0`), one box per day | Wednesday checked, the others unchecked | `Sunday` ... `Saturday` (REG_DWORD, one value per day) |
| Day of the month (Monthly; 29-31 run on the last day in shorter months): | 1 to 31 | `15` | `DayOfMonth` (REG_DWORD) |
| Week of the month (Nth weekday): | **First** (`1`), **Second** (`2`), **Third** (`3`), **Fourth** (`4`), **Last** (`5`) | Third (`3`) | `MonthlyWeekOrdinal` (REG_DWORD) |
| Interval in hours (Every N hours, 1-168): | 1 to 168 | `24` | `IntervalHours` (REG_DWORD) |
| Random delay per device, in minutes (0-240, spreads the load): | 0 to 240 | `30` | `RandomJitterMinutes` (REG_DWORD) |
| Run as soon as possible if the device was off or asleep at the scheduled time | checked (`1`), unchecked (`0`) | checked | `CatchUpIfMissed` (REG_DWORD) |

A number outside its range is clamped to the nearest limit. Only the fields that belong to the selected frequency are used; the others are ignored.

## Enabled, Disabled and Not configured

**Enabled**: the agent uses the values above.

**Disabled** and **Not configured**: the agent uses the defaults, which are weekly on Wednesday at 02:00, a random delay of up to 30 minutes and catch-up on.

In every state, a new or changed schedule never starts a run for an occurrence that is already in the past. The agent takes the most recent past occurrence of the new schedule as already covered, and the first run is the next occurrence.

## How the frequencies work

| Frequency | Runs on | Uses |
|---|---|---|
| Daily | Every day at the set time. | Hour, Minute |
| Weekly (on the checked days) | Each checked day. | Hour, Minute, Days |
| Every two weeks (on the checked days) | Each checked day, in alternate weeks. | Hour, Minute, Days |
| Monthly, on a day of the month | The set day. Days 29 to 31 run on the last day of shorter months. | Hour, Minute, Day of the month |
| Monthly, on the Nth checked weekday | The Nth occurrence of each checked day, for example the third Wednesday. **Last** is the last one in the month. With two days checked, both run: the second Monday and the second Thursday. | Hour, Minute, Days, Week of the month |
| Every N hours | Every N hours from an anchor at the set hour and minute. | Hour, Minute, Interval in hours |

Details that matter in practice:

- **No day checked.** A weekly, every-two-weeks or Nth-weekday schedule with no day checked uses Wednesday.
- **Alternate weeks are the same on every device.** Weeks start on Monday and the active weeks are counted from Monday 1 January 2024. For example, the week that starts on Monday 14 December 2026 is an active week and the week of 7 December is not.
- **Every N hours** is anchored at the set hour and minute on 1 January 2024, device time. With 8 hours and 02:00 the runs are at 02:00, 10:00 and 18:00 every day. An interval that does not divide 24 moves the start time from day to day.

## Random delay

Each device adds a delay between 0 and the set number of minutes to every occurrence. The delay comes from the device name and the occurrence time, so devices spread across the window and the same device does not always start at the same minute. `WinAutoRepair.exe status` shows **Next run** with the delay already added.

With **Every N hours**, the delay is capped at half the interval, so each run still starts before the next one is due. A 2-hour interval with a 240-minute delay uses at most 60 minutes.

## Catch-up

A run counts as on time for 20 minutes after its start time (the scheduled time plus the device's random delay). When the agent sees the occurrence later than that, because the device was off, asleep or hibernating, it is a catch-up:

- With **Run as soon as possible if the device was off or asleep at the scheduled time** checked, the run starts 5 minutes after the device boots or resumes. Only the most recent missed occurrence runs, once. An occurrence older than 30 days is skipped.
- Unchecked, the missed occurrence is skipped and the device waits for the next one.

A run that [waits for the user](Policy-Wait-for-the-User) was not missed. It starts when the device is free, also with catch-up off, and keeps the reason `Scheduled`. The same goes for a run that came due while the agent was busy with another one: the 20 minutes count from the end of that work.

## How to configure it in Intune

1. Open your profile at **Configuration settings** and go to **Computer Configuration** > **WinAutoRepair** > **Maintenance schedule**.
2. Select **Enabled**.
3. Select the **Frequency**, then set **Hour (0-23, device local time):** and **Minute (0-59):**.
4. For Weekly, Every two weeks or Nth weekday, check the days.
5. Set the field of your frequency: **Day of the month**, **Week of the month (Nth weekday):** or **Interval in hours**.
6. Set **Random delay per device, in minutes (0-240, spreads the load):** and the catch-up checkbox.
7. Select **OK**, then save the profile.

![Maintenance schedule, top of the form: frequency, hour, minute and days](images/intune/06-schedule-1.png)

![Maintenance schedule, bottom of the form: day of the month, week of the month, interval, random delay and catch-up](images/intune/07-schedule-2.png)

In the Group Policy editor the same form looks like this:

![Maintenance schedule in the Group Policy editor](images/screens/gpedit-schedule.png)

## Recipes

### The week after Patch Tuesday

Run maintenance after the monthly updates are installed, when cleanup has update leftovers to remove and the repair works on the new component store.

| Setting | Value |
|---|---|
| Frequency | Monthly, on the Nth checked weekday |
| Week of the month | Third |
| Days | Wednesday only |
| Hour / Minute | 2 / 0 |
| Random delay | 60 |
| Catch-up | checked |

The third Wednesday always falls after the second Tuesday: 16 December 2026, 20 January 2027, 17 February 2027.

### Laptops that are off at night

Laptops that go home in a bag miss a 02:00 slot every time and only run as catch-ups, 5 minutes after the first boot of the day. Move the slot to a time when they are on and docked:

| Setting | Value |
|---|---|
| Frequency | Weekly (on the checked days) |
| Days | Tuesday and Thursday |
| Hour / Minute | 12 / 30 |
| Random delay | 30 |
| Catch-up | checked |

DISM and SFC run hidden at below-normal priority, but they use disk and CPU. Pair this with **Require AC power** in [Power and network conditions](Policy-Power-and-Network-Conditions) so they run while the laptop is plugged in, and with [Wait until nobody is using the device](Policy-Wait-for-the-User) so they start when the user leaves.

### Shared devices every night, never during the day

Shared or front-desk devices stay on at night, and you do not want a catch-up to start while a customer is at the desk.

| Setting | Value |
|---|---|
| Frequency | Daily |
| Hour / Minute | 1 / 0 |
| Random delay | 240 |
| Catch-up | unchecked |

The devices start between 01:00 and 05:00. A night the device was off is skipped, and it runs the next night.

## What you see on the device

`WinAutoRepair.exe status` describes the schedule in one line and shows the next run with this device's delay:

```text
  Schedule                : Monthly (3rd Wed) at 02:00, random delay up to 60 min
  Next run                : 2026-12-16 02:41
  Last covered occurrence : 2026-11-18 02:00:00
```

The other descriptions follow the same pattern: `Daily at 01:00`, `Weekly (Tue, Thu) at 12:30`, `Every two weeks (Mon) at 01:00`, `Monthly (day 31 or the last day of the month) at 02:00`, `Monthly (last Fri) at 02:00`, `Every 8 h (anchor 02:00)`.

Log lines (components `Policy`, `Schedule` and `Engine`):

```text
Schedule changed: Monthly (3rd Wed) at 02:00, random delay up to 60 min.
==== WinAutoRepair 1.2.0 maintenance started | reason: CatchUp | mode: Full ====
Scheduled occurrence: 2026-12-16 02:00
Occurrence 2026-12-16 02:00 was missed and catch-up is off. Waiting for the next one.
Occurrence 2026-10-21 02:00 is older than 30 days. Skipped.
```

The reason is `Scheduled` for an on-time run and `CatchUp` for a run after the device was off. With verbose logging, a catch-up that waits for the boot delay logs `Catch-up of 2026-12-16 02:00 waits for the post-boot delay (3m40s left).`

## Edge cases and limits

- The schedule is ignored while **Enable automatic maintenance** is not enabled. [Run maintenance now](Policy-Run-Maintenance-Now) and `WinAutoRepair.exe trigger` do not depend on it.
- A run deferred by [Power and network conditions](Policy-Power-and-Network-Conditions) stays due. With catch-up unchecked, a deferral that lasts more than 20 minutes past that start time skips the occurrence.
- Changing only the catch-up checkbox does not reset the schedule. Changing any other field does, and the first run is the next occurrence.
- Times follow the device clock and time zone. A device that moves to another time zone runs at the set time in the new zone, and an occurrence that already ran does not run again there.
- When daylight saving skips the set time, the run starts at the moved time: 02:30 becomes 03:30. When daylight saving repeats the set time, the run starts once, the second time.
- If the device clock was ahead when a run was recorded, the schedule goes on from the corrected clock after the device has been up with it for two hours. The log then shows `The device clock was ahead when the last run was recorded (2027-03-14). The schedule goes on from the current clock.`
- A cycle interrupted by a restart resumes after the next boot; it does not wait for the next occurrence. See [How it works](How-It-Works#checkpoints-and-resume).

## Related pages

- [Enable automatic maintenance](Policy-Enable-Automatic-Maintenance)
- [Power and network conditions](Policy-Power-and-Network-Conditions)
- [Agent self-update](Policy-Agent-Self-Update), which has its own schedule with the same fields
- [Policy reference](Policy-Reference)
