---
title: "Tuios — Installation Scripts (Superfile)"
aliases: ["Tuios Installation", "Superfile Installation"]
tags: ["productivity", "devops", "documentation", "external-resource"]
area: "resources"
status: "consolidated"
created: 2026-11-29
updated: 2026-11-29
---

## Installation Scripts

Copy and paste the following one-line command into your machine’s terminal.
### Linux / macOS

With `curl`:

```bash
bash -c "$(curl -sLo- https://superfile.dev/install.sh)"
```

Or with `wget`:

```bash
bash -c "$(wget -qO- https://superfile.dev/install.sh)"
```

Use `SPF_INSTALL_VERSION` to specify a version :

```bash
SPF_INSTALL_VERSION=1.2.1 bash -c "$(curl -sLo- https://superfile.dev/install.sh)"
```

### Windows

With `powershell`:

```powershell
powershell -ExecutionPolicy Bypass -Command "Invoke-Expression ((New-Object System.Net.WebClient).DownloadString('https://superfile.dev/install.ps1'))"
```

> **Note**:  To uninstall, run the above `powershell` command with the modified URL:  `https://superfile.dev/uninstall.ps1` . This does not remove your config and data folder. Delete `%LOCALAPPDATA%\superfile` manually if you want it gone.

Use `SPF_INSTALL_VERSION` to specify a version :

```powershell
powershell -ExecutionPolicy Bypass -Command "$env:SPF_INSTALL_VERSION=1.2.1; Invoke-Expression ((New-Object System.Net.WebClient).DownloadString('https://superfile.dev/install.ps1'))"
```

With [Winget](https://winget.run/):

```bash
winget install --id yorukot.superfile
```

With [Scoop](https://scoop.sh/):

```bash
scoop install superfile
```

### Arch

###### Builds package from sources

```
sudo pacman -S superfile
```

###### Builds most recent version from GitHub

```
yay -S superfile-git
```

### Homebrew

Install [Homebrew](https://brew.sh/) and then run the following command:

```
brew install superfile
```