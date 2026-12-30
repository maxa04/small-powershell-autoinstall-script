<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset=".github/logo-light.svg">
    <img alt="autoinstall" src=".github/logo-light.svg" width="440">
  </picture>

  <h1>Small PowerShell Auto-Install Script</h1>
  <p>Set up a fresh Windows PC without clicking through installers one by one.</p>
</div>

<div align="center">

[![Platform: Windows][platform-shield]][platform-url]
[![PowerShell][powershell-shield]][powershell-url]
[![Chocolatey][choco-shield]][choco-url]

</div>

<div align="center">
  <a href="#quick-start">Quick Start</a> &middot;
  <a href="#choose-your-software">Choose Software</a> &middot;
  <a href="#troubleshooting">Troubleshooting</a>
</div>

---

## Why

Setting up a PC means visiting one download page after another and repeating the same installer dialogs. If you do this for more than one machine, or after every reinstall, keep your software list in a script and run it instead.

## Features

- **One run, all your software.** List the packages once and they are installed without prompts.
- **Ready-made IT toolbox.** `autoinstall-it-tools.ps1` comes with a categorized set of tools for diagnostics, disks, recovery, security and remote access.
- **No preparation of the package manager.** [Chocolatey](https://chocolatey.org) is installed if it is missing.
- **Clear results.** Each package is reported as installed (green) or failed (red), and a failure does not stop the rest.

## When to Use

| Script | Use it when |
|--------|-------------|
| [`autoinstall-custom.ps1`](autoinstall-custom.ps1) | You want to pick the software yourself. |
| [`autoinstall-it-tools.ps1`](autoinstall-it-tools.ps1) | You want a technician's toolbox on a support or admin PC. |

This is not a configuration management system: there is no uninstall, version pinning or remote rollout.

## Quick Start

You need Windows, administrator rights and an internet connection. Open PowerShell **as administrator**:

```powershell
Invoke-WebRequest https://raw.githubusercontent.com/maxa04/small-powershell-autoinstall-script/main/autoinstall-custom.ps1 -OutFile autoinstall-custom.ps1
notepad .\autoinstall-custom.ps1   # enter your packages, then save and close
powershell -ExecutionPolicy Bypass -File .\autoinstall-custom.ps1
```

> [!IMPORTANT]
> Both scripts permanently set the execution policy of the current user to `RemoteSigned`. If Chocolatey is missing, they also download and run its installer from `chocolatey.org`. Read a script before you run it as administrator.

## Choose Your Software

Replace the placeholders in the `$packages` array of `autoinstall-custom.ps1`:

```powershell
$packages = @(
    "crystaldiskinfo",
    "cpu-z",
    "gpu-z",
    "hwinfo",
    "winscp",
    "putty"
)
```

Every name must be a Chocolatey package ID. Look it up in the [community package list](https://community.chocolatey.org/packages).

## IT Tools Set

To use the ready-made set, download `autoinstall-it-tools.ps1` in the same way and remove what you do not need.

```powershell
Invoke-WebRequest https://raw.githubusercontent.com/maxa04/small-powershell-autoinstall-script/main/autoinstall-it-tools.ps1 -OutFile autoinstall-it-tools.ps1
powershell -ExecutionPolicy Bypass -File .\autoinstall-it-tools.ps1
```

| Category | Examples |
|----------|----------|
| System tools | `cpu-z`, `gpu-z`, `hwinfo` |
| Disks and files | `crystaldiskinfo`, `victoria`, `diskgenius` |
| Recovery and backup | `recuva`, `backupper-standard` |
| Security and privacy | `veracrypt`, `wireshark`, `keepass` |
| Editors | `notepadplusplus`, `vscode`, `winmerge` |
| Media, storage and ISO | `vlc`, `irfanview`, `rufus` |
| Development and admin | `git`, `sysinternals`, `powershell-core` |
| File managers and browsers | `totalcommander`, `firefox`, `brave` |
| Remote access | `putty`, `winscp`, `mobaxterm` |

The set is large, so expect the run to take a while.

## Troubleshooting

### Running scripts is disabled

> *...cannot be loaded because running scripts is disabled on this system. For more information, see about_Execution_Policies*

The PowerShell execution policy blocks the script. Start it with `-ExecutionPolicy Bypass` as shown in [Quick Start](#quick-start), or allow local scripts:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

If you downloaded the file with a browser, `RemoteSigned` still blocks it until you unblock it:

```powershell
Unblock-File .\autoinstall-custom.ps1
```

### "Please run this script as Administrator."

Close PowerShell and open it again with **Run as administrator**.

### A package shows an error

Check the Chocolatey output above the red line. Common causes are a wrong or removed package ID. An installer that only asks for a reboot can also be reported as an error.

---

<sub>Crafted with [Readme Craft](https://github.com/motiful/readme-craft)</sub>

[platform-shield]: https://img.shields.io/badge/platform-Windows-0078D6
[platform-url]: #quick-start
[powershell-shield]: https://img.shields.io/badge/PowerShell-script-5391FE
[powershell-url]: https://learn.microsoft.com/powershell/
[choco-shield]: https://img.shields.io/badge/packages-Chocolatey-80B5E3
[choco-url]: https://community.chocolatey.org/packages
