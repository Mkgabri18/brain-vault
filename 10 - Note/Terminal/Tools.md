---
title: "Strumenti CLI e TUI Essenziali per Terminale"
aliases: ["Terminal Tools", "CLI Tools"]
tags: ["devops", "productivity", "git", "documentation"]
area: "resources"
status: "evergreen"
created: 2026-11-29
updated: 2026-11-29
---

| #   | Strumento         | Categoria            | Descrizione                                                        | Esempio                                    |        |
| --- | ----------------- | -------------------- | ------------------------------------------------------------------ | ------------------------------------------ | ------ |
| 1   | `rg` (ripgrep)    | Ricerca testo        | Versione veloce e moderna di `grep` per cercare testo nei progetti | `rg -w off`                                |        |
| 2   | `tree`            | File system          | Mostra la struttura delle cartelle ad albero                       | `tree -L 3`                                |        |
| 3   | `fd`              | File system          | Alternativa semplice a `find` per cercare file per nome            | `fd go.mod`                                |        |
| 4   | `fzf`             | Ricerca interattiva  | Filtro interattivo per liste nel terminale                         | `fd \\                                     | fzf`   |
| 5   | `bat`             | Visualizzazione file | Versione migliorata di `cat` con syntax highlighting               | `bat main.go`                              |        |
| 6   | `curl`            | HTTP/API             | Client HTTP da terminale per testare API e richieste web           | `curl -s https://api.github.com`           |        |
| 7   | `jq`              | JSON                 | Lettura e filtraggio di dati JSON                                  | `curl ... \\                               | jq`    |
| 8   | `docker compose`  | Container            | Gestione di stack Docker multi-servizio                            | `docker compose up -d`                     |        |
| 9   | `lazydocker`      | Container            | TUI per gestire container Docker                                   | `lazydocker`                               |        |
| 10  | `systemctl`       | Sistema              | Gestione servizi Linux                                             | `systemctl status nginx`                   |        |
| 11  | `lsof`            | Diagnostica          | Mostra processi che usano porte o file                             | `lsof -i :8099`                            |        |
| 12  | `ss`              | Rete                 | Visualizza socket e porte aperte                                   | `ss -ltn`                                  |        |
| 13  | `ps` / `procs`    | Processi             | Visualizzazione processi attivi                                    | `procs`                                    |        |
| 14  | `watch`           | Monitoraggio         | Riesegue un comando a intervalli regolari                          | `watch ss -ltn`                            |        |
| 15  | `ip`              | Rete                 | Gestione interfacce e routing                                      | `ip a`                                     |        |
| 16  | `dig`             | DNS                  | Verifica record DNS e risoluzione nomi                             | `dig +short github.com`                    |        |
| 17  | `mtr`             | Rete                 | Combina `ping` e `traceroute`                                      | `mtr github.com`                           |        |
| 18  | `ncdu`            | Disco                | Analizzatore interattivo dello spazio disco                        | `ncdu`                                     |        |
| 19  | `tldr`            | Documentazione       | Versione semplificata delle man page                               | `tldr tar`                                 |        |
| 20  | `shellcheck`      | Qualità codice       | Linter per script Bash                                             | `shellcheck deploy.sh`                     |        |
| 21  | `perf`            | Performance          | Profiling e analisi performance CPU                                | `perf stat ./app`                          |        |
| 22  | `git grep`        | Git                  | Ricerca nei file tracciati da Git                                  | `git grep health`                          |        |
| 23  | `git worktree`    | Git                  | Più branch aperti contemporaneamente                               | `git worktree add ../hotfix hotfix-branch` |        |
| 24  | `git bisect`      | Git                  | Ricerca automatica del commit che ha introdotto un bug             | `git bisect start`                         |        |
| 25  | `delta`           | Git                  | Visualizzazione migliorata dei diff Git                            | `git diff \\                               | delta` |
| 26  | `lazygit`         | Git                  | TUI per gestione repository Git                                    | `lazygit`                                  |        |
| 27  | `gh` (GitHub CLI) | GitHub               | Gestione issue, PR e review da terminale                           | `gh pr list`                               |        |
| 28  | `OpenVPN`         | VPN                  | Connessioni sicure verso reti private                              | `openvpn config.ovpn`                      |        |
| 29  | `mosh`            | Accesso remoto       | Alternativa a SSH resiliente a connessioni instabili               | `mosh user@server`                         |        |
| 30  | `tmux`            | Terminale            | Multiplexer con sessioni persistenti e pannelli multipli           | `tmux`                                     |        |
| 31  | `zoxide`          | Navigazione          | Navigazione intelligente tra directory frequenti                   | `z project`                                |        |
| 32  | `eza`             | File system          | Alternativa moderna a `ls`                                         | `eza --tree -L 3`                          |        |
| 33  | `fastfetch`       | Sistema              | Informazioni di sistema rapide e leggibili                         | `fastfetch`                                |        |

## Note Correlate

- [[TUI]] — Panoramica sulle Text User Interface moderne
- [[Terminal/Lazygit/Installation|Lazygit Installation]] — Installazione del client Git TUI
- [[Terminal/Tmux/Cheatsheet|Tmux Cheatsheet]] — Comandi e configurazione multiplexer tmux
- [[TREE Directory]] — Visualizzazione ad albero del filesystem