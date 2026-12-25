**English** · [Português (Brasil)](pt-BR-Perguntas-Frequentes)

# FAQ

Short answers to the questions that come up during evaluation and rollout. Each answer links to the page with the details.

## Does the agent restart devices or show anything to users?

No. It never restarts a device, never shows a window and never prompts. When a repair needs a restart, it reports it (event 1004, `Restart required : Yes` in `status`) and leaves the restart to your update rings or the user. See [How it works](How-It-Works#the-cycle).

## Which Windows versions are supported?

64-bit (x64) Windows 11, version 24H2 (build 26100) or later, with .NET Framework 4.8 or later, which is part of Windows 11. The MSI refuses older builds with exit code 1603. The automated tests run on Windows Server 2025, which has the same build number.

The agent is an x64 program, and x64 is the platform that the project is made for. On an Arm64 device, Windows 11 runs it with its x64 emulation. The end-to-end tests also run on Windows 11 on Arm, where the service needs about twice the memory.

## Do I need Intune?

No. The agent reads its settings from `HKLM\SOFTWARE\Policies\WinAutoRepair`, so Intune, Group Policy and local Group Policy all work. See [Deploy with Group Policy](Deploy-with-Group-Policy). The Intune scripts for Remediations and compliance are optional.

## What happens right after I install it?

Nothing visible. The service starts and waits in standby until [Enable automatic maintenance](Policy-Enable-Automatic-Maintenance) is enabled or an [on-demand token](Policy-Run-Maintenance-Now) arrives. Enabling the policy does not start a run at once; the first run is the next scheduled occurrence, Wednesday at 02:00 by default.

## How long does a cycle take?

It depends on the device and on what DISM finds. Cleanup usually takes a minute or two. DISM and SFC take the most time, often several minutes each and longer when DISM downloads repair content. The tools have time limits, and a whole cycle stops after 8 hours. The duration of every run is in the log, event 1000 to 1002 and `WinAutoRepair-Summary.json`.

## Will users notice a cycle?

DISM and SFC use disk and CPU, at below-normal priority. On a device that is in use, a cycle can make it slower for a while. Schedule maintenance outside working hours, or for laptops at a time they are on the charger, and keep the random delay so that devices on the same network do not download repair content together. If people work at the scheduled time, enable [Wait until nobody is using the device](Policy-Wait-for-the-User): the run then waits until they lock the device or leave.

## Does cleanup delete user files?

It deletes temporary files, caches, crash dumps, logs, and Recycle Bin items deleted more than 30 days ago (configurable). It does not touch documents, downloads, desktop files, browser cookies, passwords, history or bookmarks. The full list is in [Disk cleanup](Policy-Disk-Cleanup#what-each-group-removes), which can also [leave folders alone](Policy-Disk-Cleanup#keep-folders-out-of-the-cleanup).

## What happens when a device runs out of space between two runs?

Nothing by default. With [Clean up when disk space is low](Policy-Low-Disk-Space) enabled, the agent cleans the device as soon as the free space falls below your threshold, at most once per interval.

## Does it install Windows updates?

No. It repairs the component store and system files and cleans up after updates. Keep using Windows Update for Business or your update tool for updates.

## Can I run it on one device right now?

Yes. From an elevated prompt, `WinAutoRepair.exe trigger` starts a full SYSTEM run with the policy's operation mode. For a group of devices, use a [Run maintenance now](Policy-Run-Maintenance-Now) token. See [Command line](Command-Line).

## How do I see the results across the fleet?

Use the Remediations detection script, whose one-line output shows the version, the last result and the summary per device, and the custom compliance script for a pass/fail view. See [Logs, events and monitoring](Logs-Events-and-Monitoring#intune-remediations).

## Does it send data anywhere?

No. It has no telemetry. Its only outbound connections are the self-update downloads you enable, and DISM's own requests to Windows Update for repair content. See [Security](Security).

## How do I keep the agent up to date?

Either enable [Agent self-update](Policy-Agent-Self-Update), or upload each new release as a new Win32 app version and raise `$RequiredVersion` in the detection script. Do not mix both for the same devices without the version-based detection script; see [Deploy with Intune](Deploy-with-Intune#deploy-a-newer-build-with-intune).

## Do I need the new templates to use version 1.2?

No. Agent 1.2 works with the profiles and GPOs of version 1.1 and uses the defaults for the new settings. You need the new templates only to change those settings; see [Update the templates](Deploy-with-Intune#update-the-templates).

## Is the template available in other languages?

The ADML is English only. Intune and the Group Policy editor show the English labels on every display language.

## Why is the agent written in C# and not in Rust?

Almost all the time of a run is spent in DISM, SFC and Disk Cleanup, which are Windows programs, so another language would not make maintenance faster. The .NET Framework 4.8 that the agent needs is part of Windows 11, and C# already is a memory-safe language. A rewrite would replace tested code and gain a smaller memory footprint. The [decision record](https://github.com/sesantanajr/Intune-WinAutoRepair/blob/main/docs/decisions/0001-csharp-or-rust.md) has the measurements and says when to look at the question again.

## How do I remove it?

Assign the Win32 app as **Uninstall**. If [Uninstall protection](Policy-Uninstall-Protection) is on, pass the password to the uninstall script or disable the policy first. The logs stay on the device.

## Related pages

- [Getting started](Getting-Started)
- [Troubleshooting](Troubleshooting)
