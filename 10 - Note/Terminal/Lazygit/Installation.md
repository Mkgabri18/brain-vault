---
title: "Lazygit — Installazione su Linux"
aliases: ["Lazygit Installation"]
tags: ["git", "devops", "documentation"]
area: "resources"
status: "consolidated"
created: 2026-11-29
updated: 2026-11-29
---

# Install on linux OS

## Ubuntu 

```bash
LAZYGIT_VERSION=$(curl -s "https://api.github.com/repos/jesseduffield/lazygit/releases/latest" | \grep -Po '"tag_name": *"v\K[^"]*')
curl -Lo lazygit.tar.gz "https://github.com/jesseduffield/lazygit/releases/download/v${LAZYGIT_VERSION}/lazygit_${LAZYGIT_VERSION}_Linux_x86_64.tar.gz"
tar xf lazygit.tar.gz lazygit
sudo install lazygit -D -t /usr/local/bin/
```

## Archlinux

```bash
sudo pacman -S lazygit
```

## Note Correlate

- [[Terminal/Lazygit/Documentation|Lazygit Documentation]] — Risorse ufficiali e tutorial video
- [[Base & Cheatsheet]] — Comandi Git di base sottostanti
- [[TUI]] — Panoramica sulle interfacce TUI in terminale