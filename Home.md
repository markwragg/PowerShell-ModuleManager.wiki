# ModuleManager

<img src="https://raw.githubusercontent.com/markwragg/PowerShell-ModuleManager/main/modulemanager-logo.png" align="right" width="100">

ModuleManager is a PowerShell module for understanding and managing your other PowerShell modules. Use it to:

- see which modules you have installed, and every version of each
- compare installed versions with the latest in the gallery, and see whether each update is major, minor or a patch
- find where each version is installed, in which scope, and how much disk space it uses
- update modules, uninstall them, and clean up old versions without breaking the modules that depend on them
- do all of the above from an interactive terminal UI, on this computer, on a remote one, or for the other PowerShell edition

It works with **PSResourceGet** and falls back to **PowerShellGet**, in Windows PowerShell 5.1 and PowerShell 7.

## Install

```powershell
Install-Module ModuleManager
```

or

```powershell
Install-PSResource ModuleManager
```

## Get started

Open the terminal UI (alias `modman`):

```powershell
Show-ModuleManager
```

![The ModuleManager terminal UI](https://raw.githubusercontent.com/markwragg/PowerShell-ModuleManager/main/Media/Show-ModuleManager.png)

Or work from the command line:

```powershell
Get-ManagedModuleUpdate -Outdated                     # what can be updated
Update-ManagedModule * -NoMajor -RemoveOldVersions    # update within each major version, then tidy up
Uninstall-ManagedModule Az, Az.* -OldVersions -WhatIf # see what removing old Az versions would free
Get-ManagedModuleLocation -Summary -IncludeSize       # where your modules are, and how big
Test-ManagedModule                                    # find broken or incomplete installs
```

## Cmdlet reference

Each page below has full help for one cmdlet, generated from the module's own help on every release.

### See what's installed

| Cmdlet | What it does |
| --- | --- |
| [[Get-ManagedModule]] | One row per installed module, or each version with `-AllVersions`. `-IncludeSize` adds how much space removing old versions would free. |
| [[Get-ManagedModuleLocation]] | Where every version is installed. `-Summary` gives counts per module path. |
| [[Get-ManagedModuleUpdate]] | Compares installed versions with the repository: update available (major, minor or patch), up to date, held, unlisted and more. |
| [[Test-ManagedModule]] | Finds missing dependencies, versions with no manifest, folders left by stopped operations, and modules stored in OneDrive. |

### Change what's installed

| Cmdlet | What it does |
| --- | --- |
| [[Update-ManagedModule]] | Installs the latest version into the same scope, dependencies first. `-NoMajor` stays within the installed major version. |
| [[Uninstall-ManagedModule]] | Removes modules or versions however they were installed. `-OldVersions` keeps the newest and removes the rest. |
| [[Move-ManagedModule]] | Moves modules between the `CurrentUser` and `AllUsers` scopes. |

### Hold modules back from updates

| Cmdlet | What it does |
| --- | --- |
| [[Set-ManagedModuleHold]] | Holds a module back altogether, or within a version range such as `5.*`, with an optional reason. |
| [[Get-ManagedModuleHold]] | Lists the holds. |
| [[Remove-ManagedModuleHold]] | Removes holds. |

### Copy your modules to another computer

| Cmdlet | What it does |
| --- | --- |
| [[Export-ManagedModule]] | Saves a list of your installed modules to a JSON file. |
| [[Restore-ManagedModule]] | Installs the modules in that list that aren't installed. |

### Terminal UI

| Cmdlet | What it does |
| --- | --- |
| [[Show-ModuleManager]] | The interactive UI. Browse, filter and sort modules, read release notes, and update, uninstall or move them. Supports `-ComputerName`, `-Session` and `-Edition`. |

All the cmdlets accept wildcards and pipeline input, and the ones that change modules support `-WhatIf`.

## Safe by default

- Modules that ship with PowerShell or Windows are never removed.
- Versions that another installed module depends on are kept, so removing old versions of a family like Az won't break it.
- Modules loaded in your session are skipped unless you ask for them to be unloaded first.
- In the terminal UI, every action asks for confirmation first. On Windows, actions on `AllUsers` modules ask for administrator rights when they need them, so you don't have to start PowerShell as administrator.

## More information

- [README](https://github.com/markwragg/PowerShell-ModuleManager#readme): the terminal UI's keys and mouse controls, managing remote computers and the other PowerShell edition, and how dependencies are handled
- [Change log](https://github.com/markwragg/PowerShell-ModuleManager/blob/main/CHANGELOG.md)
- [PowerShell Gallery](https://www.powershellgallery.com/packages/ModuleManager)
- [Report a problem or suggest a feature](https://github.com/markwragg/PowerShell-ModuleManager/issues)
