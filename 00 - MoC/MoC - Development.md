---
title: "MoC — Development"
aliases: ["Development MoC", "MoC - Sviluppo"]
tags: ["documentation", "backend", "git", "devops"]
area: "development"
status: "consolidated"
created: 2026-11-29
updated: 2026-11-29
---

# MoC — Development

Indice delle note su linguaggi, framework, workflow Git, ambienti WSL e stack web locali.

## Python & Django

- [[Uso UV]] — Guida operativa completa a `uv` come toolchain moderna per Python e Django.
- [[Uso pipenv]] — Gestione di ambienti virtuali e dipendenze Python con Pipenv.
- [[Crear environment]] — Creazione e attivazione di ambienti virtuali Python con `venv` e `requirements.txt`.
- [[Django start]] — Inizializzazione rapida di un progetto Django.

## Git & Workflow

- [[Base & Cheatsheet]] — Comandi fondamentali Git, tag, stash, reset, log e gestione branch.
- [[Branching strategy]] — Strategia di branching del team (`main`, `devtest-vX.Y.*`, `LMA-*`, hotfix).
- [[Migrar Repo]] — Comandi per verificare e sostituire il repository remoto `origin`.

## WSL & Troubleshooting

- [[WSL start]] — Installazione, gestione distribuzioni, backup e interoperabilità in WSL.
- [[WSL configuration]] — Configurazione risorse e rete tramite file `.wslconfig`.
- [[Start SSH service]] — Installazione e avvio del servizio OpenSSH su WSL Ubuntu.
- [[WSL-Incident-Analysis]] — Post-mortem di un incidente WSL2 legato a paging, DNS e `networkingMode=mirrored`.

## Web Stack, API & Publishing

- [[Guida e Configurazione API Mock Server con Bruno]] — Configurazione del Mock Server di Bruno con esempi, regole e simulazione latenza.
- [[Public package]] — Procedura passo-passo per preparare e pubblicare una libreria su npm.
- [[Wordpress]] — Guida pratica a WordPress Playground nel browser per creare e esportare un sito portfolio.
- [[Lamp install]] — Installazione e configurazione manuale dello stack LAMP + WordPress su Linux.
- [[XAMPP on manjaro]] — Installazione e gestione di XAMPP come servizio systemd su Manjaro.

## Automatic Index (Dataview)

```dataview
TABLE status, tags, updated AS "Updated"
FROM "10 - Note"
WHERE area = "development"
SORT updated DESC
```
