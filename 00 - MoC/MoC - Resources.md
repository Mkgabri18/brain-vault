---
title: "MoC — Resources"
aliases: ["Resources MoC"]
tags: ["documentation", "productivity", "devops"]
area: "resources"
status: "consolidated"
created: 2026-11-29
updated: 2026-11-29
---

# MoC — Resources

Indice di guide di riferimento, cheatsheet di sistema operativo, strumenti da terminale e preparazione tecnica.

## Windows 11 & Terminale

- [[comandi_windows_terminal]] — Cheat sheet comparativo di 30 comandi principali tra CMD e PowerShell.
- [[Windows/windows 11/Terminal|Windows Terminal]] — Scorciatoie da tastiera per schede, pannelli, copia/incolla e zoom.
- [[Shortcut base]] — Scorciatoie da tastiera essenziali per la produttività su Windows 11.
- [[Comandi utili]] — Elenco di comandi rapidi di sistema (`Win + R`) su Windows 11.
- [[Virtual Desktop]] — Scorciatoie per creare e gestire desktop virtuali su Windows 11.

## Linux, Sistema & Virtualizzazione

- [[Basic Tools]] — Installazione di browser, NVM, Git ed editor su Linux.
- [[Grub recover]] — Procedura di ripristino di GRUB da `grub rescue`.
- [[Clear history]] — Rimozione selettiva di voci dalla cronologia Bash tramite `sed`.
- [[Inxi Hardware Analysis]] — Analisi dell'hardware e dei processi di sistema su Linux con `inxi`.
- [[Terminal/Qemu/Installation|QEMU Installation]] — Pacchetti per installare QEMU/KVM su Manjaro.
- [[Status&Use]] — Abilitazione di `libvirtd`, permessi utente e rete NAT per QEMU/KVM.

## Strumenti CLI & TUI

- [[Tools]] — Tabella di 33 strumenti CLI e TUI essenziali da terminale.
- [[TUI]] — Panoramica sul concetto di Text User Interface e sui principali tool TUI.
- [[CANIUSE]] — Installazione e uso di `caniuse-cli` da terminale.
- [[TREE Directory]] — Opzioni principali del comando `tree` per esplorare il filesystem.
- [[Weather]] — Previsioni meteo da terminale tramite `curl wttr.in` e `lolcat`.
- [[CMUS]] — Installazione, importazione musica e scorciatoie del player CMUS.
- [[Terminal/Lazygit/Installation|Lazygit Installation]] — Installazione di Lazygit su Ubuntu e Arch Linux.
- [[Terminal/Lazygit/Documentation|Lazygit Documentation]] — Riferimenti a repository, documentazione e tutorial di Lazygit.
- [[Terminal/Lazygit/Cheatsheet|Lazygit Cheatsheet]] — Nota bozza (vuota) per i comandi rapidi di Lazygit.
- [[Terminal/Ranger/Installation|Ranger Installation]] — Installazione del file manager da terminale Ranger.
- [[Terminal/Ranger/Cheatsheet|Ranger Cheatsheet]] — Riferimento esterno ai comandi di Ranger.
- [[Superfile start]] — Nota bozza (vuota) dedicata a Superfile.
- [[Terminal/Tuios/Installation|Tuios Installation]] — Script di installazione per Superfile (salvati nella cartella `Tuios`).
- [[Terminal/Tmux/Installation|Tmux Installation]] — Installazione di `tmux` su Linux.
- [[Terminal/Tmux/Cheatsheet|Tmux Cheatsheet]] — Comandi per sessioni, finestre, pannelli e `.tmux.conf`.

## Carriera & Colloqui

- [[Senior questions]] — 20 domande e risposte pratiche per colloqui Senior Frontend (JS, React, performance, architettura).

## Automatic Index (Dataview)

```dataview
TABLE status, tags, updated AS "Updated"
FROM "10 - Note"
WHERE area = "resources"
SORT updated DESC
```
