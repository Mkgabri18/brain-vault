---
title: "WSL — Installazione, Gestione e Comandi Principali"
aliases: ["WSL Start", "WSL Cheatsheet"]
tags: ["devops", "documentation", "external-resource"]
area: "development"
status: "consolidated"
created: 2026-11-29
updated: 2026-11-29
---

Open **PowerShell** or **Command Prompt (CMD)** as **Administrator**.

```bash
wsl --install
```


- After process finished restart device.
- Upon restarting, a Linux console window will open automatically for you to configure the **username** and **password** (this password is independent of Windows and will be used for `sudo` commands).

To install a specific distribution:

```bash
wsl --install -d <Distribution_Name> ## (Example: wsl --install -d Kali-Linux or wsl --install -d Debian).
```


#### Exploration:

```bash
wsl --list --online ##Listo official distros available in the cloud dor download (wsl -l -o).
wsl --list --verbose ##Shows locally installed distros along with their state (Running / Stopped) and WSL version (wsl -l -v).
```

#### State control

```bash
wsl --shutdown ##Shuts down the WSL 2 engine and all active distros. Releases RAM immediately.
wsl --terminale <Distro> ##Shows locally installed distros along with their state (Running / Stopped) and WSL version (wsl -t <Distro_Name>).
wsl --set-default <Distro> ##Defines which distro launches when running wsl without arguments.
```

#### Backup and Portability

```bash
wsl --export <Distro> <path.tar> ##Exports the full file system to a .tar file. Ideal for snapshots before major changes.
wsl --import <Name> <dest> <path.tar> ##Imports a .tar file as a new independent distro, defining where the .vhdx is stored.
wsl --import-in-place <Name> <path.vhdx> ##Registers an existing .vhdx as a distro without copying it. Useful for moving disks between PCs.
```

#### Diagnostics

```bash
wsl --status ##Displays kernel version, default distro, and global WSL version.
wsl --update ##Updates the WSL 2 kernel to the latest version available from Microsoft. 
wsl --debug-shell ##Opens a diagnostic shell at the kernel level. Useful for debugging severe boot failures.
```

#### Destruction

```bash
wsl --unregister <Distro> ##Removes the distro and permanently deletes all its internal files and the associated virtual disk.
```

#### Cross Execution

```bash
wsl ##Starts an interactive session in the default distro. The most common entry point.
wsl -d <Distro> ##Starts an interactive session in a specific distro without changing the default one.
wsl -d <Distro> -u <user> ##Opens a session in a specific distro with a specific user. Useful for direct access as root.
wsl <linux_command> ##Runs a Linux command from PowerShell or CMD without opening an interactive session. E.g., wsl ls -la /etc
wsl -e <binary> [args] ##Runs a Linux binary explicitly, ignoring the login shell. Cleaner for scripting from Windows.
```

### Interoperability - WSL

- **Accessing Windows files from Linux:** Windows automatically mounts drives under the `/mnt/` path. Drive `C:` is located at `/mnt/c/`.
- **Accessing Linux files from Windows:** Open Windows File Explorer and type `\\wsl$` in the address bar to view the directories of all your distributions.




#### More documentation

[wsl docs](https://learn.microsoft.com/en-us/windows/wsl/)

## Note Correlate

- [[WSL configuration]] — Configurazione risorse e rete in `.wslconfig`
- [[WSL-Incident-Analysis]] — Troubleshooting di rete e I/O in WSL2
- [[Start SSH service]] — Configurazione server SSH su WSL Ubuntu