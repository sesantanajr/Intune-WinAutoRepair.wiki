**English** · [Português (Brasil)](pt-BR-Compilar-o-Codigo)

# Building from source

This page is for contributors and for organizations that build and sign their own copy of the agent. It covers the tools you need, the build script, the tests and how a release is published.

## Requirements

- Windows 10 or 11, or Windows Server, with Windows PowerShell 5.1.
- The [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0). The .NET Framework 4.8 reference assemblies and the WiX Toolset v5 SDK come from NuGet during the build; you do not install them separately.
- Internet access for the first build, to restore NuGet packages and download `IntuneWinAppUtil.exe`.

The unit tests also run on Linux and macOS with the same SDK, on .NET 10 only.

## Repository layout

| Folder | Content |
|---|---|
| `src/WinAutoRepair.Core` | The engine: policy model, scheduler, cleanup, repair, self-update, logging. Targets .NET Framework 4.8 and .NET 10, the second one only for the tests. |
| `src/WinAutoRepair.Agent` | `WinAutoRepair.exe`: the Windows service and the command line (.NET Framework 4.8, x64). |
| `installer` | The WiX v5 project that builds `WinAutoRepair.msi`. |
| `ADMX` | `WinAutoRepair.admx` and `en-US\WinAutoRepair.adml`. |
| `Intune` | Detection, uninstall, Remediations and compliance scripts. |
| `tests` | xUnit tests (`WinAutoRepair.Core.Tests`) and the Pester end-to-end tests (`Integration.Windows.Tests.ps1`). |
| `tools` | `Build-Release.ps1`, `New-ReleaseNotes.ps1`, `New-PolicyReference.py` and the screenshot tooling. |
| `docs` | Architecture, policy reference and, in `docs/decisions`, the reasons behind the larger decisions. |

The product version is set once, in `WarVersion` in `Directory.Build.props`. The executable, the DLL and the MSI take it from there.

## Build

```powershell
git clone https://github.com/sesantanajr/Intune-WinAutoRepair.git
cd Intune-WinAutoRepair
.\tools\Build-Release.ps1
```

The script runs four steps:

1. Builds `WinAutoRepair.Agent` (Release, net48, x64).
2. Builds `WinAutoRepair.msi` with WiX v5.
3. Downloads `IntuneWinAppUtil.exe` version 1.8.7 from Microsoft's repository, checks it against a pinned hash, and packages the MSI and `Uninstall-WinAutoRepair.ps1` into `WinAutoRepair.intunewin`.
4. Writes `WinAutoRepair-update.json`, `WinAutoRepair-ADMX.zip`, `WinAutoRepair-IntuneScripts.zip` and `SHA256SUMS.txt`.

The files go to `.\dist`, which the script empties first.

| Parameter | Use |
|---|---|
| `-OutputDirectory <path>` | Another output folder. |
| `-SkipIntuneWin` | Skips step 3, for faster MSI-only builds. |
| `-Repository <owner/name>` | The repository written into the download URL of `WinAutoRepair-update.json`. Defaults to `GITHUB_REPOSITORY` in GitHub Actions, otherwise `sesantanajr/Intune-WinAutoRepair`. |
| `-Version <x.y.z>` | Builds a different version without editing `Directory.Build.props`, for example a test package for self-update. |

## Test

```powershell
dotnet test WinAutoRepair.sln -c Release
```

On Windows the tests run twice: on .NET Framework 4.8, the runtime of the agent, and on .NET 10. They cover the policy model and the ADMX, the scheduler and the device clock, cleanup and uninstall protection, the results of DISM, SFC and chkdsk in several languages, self-update, and the power and user checks. They do not change the machine.

`tests\Integration.Windows.Tests.ps1` installs the MSI, applies policies, runs real DISM and SFC repairs, interrupts and resumes a cycle, updates the published version 1.1.0 to the new build, updates the new build from a local source and tests uninstall protection. It changes the machine it runs on and must run as SYSTEM. Run it only on a disposable virtual machine. The CI pipeline runs it on fresh GitHub-hosted runners: Windows Server 2025, which has the build number of Windows 11 24H2, and Windows 11 on Arm, where Windows emulates the x64 agent.

PowerShell scripts must pass PSScriptAnalyzer with the repository settings:

```powershell
Invoke-ScriptAnalyzer -Path . -Recurse -Settings .\PSScriptAnalyzerSettings.psd1
```

## Build and sign your own copy

To ship a build signed by your organization:

1. Change `-Repository` to your fork, or host the files on your own source.
2. Run `Build-Release.ps1 -SkipIntuneWin`.
3. Sign `WinAutoRepair.msi` with your code-signing certificate, for example with `signtool sign /fd SHA256 /tr <timestamp URL> /td SHA256`.
4. Recompute the hashes after signing: the signature changes the file, so the `sha256` in `WinAutoRepair-update.json` and the line in `SHA256SUMS.txt` must be updated.
5. Build the `.intunewin` from the signed MSI with `IntuneWinAppUtil.exe`.
6. Set **Signer certificate thumbprint (optional):** in [Agent self-update](Policy-Agent-Self-Update) for the devices that use your source.

Keep the `UpgradeCode` in `installer\Package.wxs` unchanged. The agent's self-update and the Intune uninstall script identify the product by it.

## Release

Releases are built by GitHub Actions. Pushing a tag `v<version>` that matches `WarVersion` runs the tests, builds the files, attests their provenance and publishes them as a GitHub release, including `WinAutoRepair-update.json` for self-update. The release notes come from the section of that version in `CHANGELOG.md` and `CHANGELOG.pt-BR.md`. A tag that does not match `WarVersion`, or a version without a section in both files, fails the workflow.

## Related pages

- [How it works](How-It-Works)
- [Contributing](https://github.com/sesantanajr/Intune-WinAutoRepair/blob/main/CONTRIBUTING.md)
