---
title: "Avvio Servizio SSH su WSL (Ubuntu)"
aliases: ["WSL Start SSH", "OpenSSH WSL"]
tags: ["devops", "documentation"]
area: "development"
status: "consolidated"
created: 2026-11-29
updated: 2026-11-29
---

Per **WSL** con ditribuzione Ubuntu usare OpenSSH

```bash
sudo apt update
sudo apt install openssh-server
```

## Verificare l'installazione

```bash
ss -tlnp | frep :22
```

Nel caso non si veda nulla, forzare lo start del servizio:
```bash
sudo service ssh start

# or
sudo /etc/init.d/ssh start
```


## Check status del servizio

```bash
sudo service ssh status
```

## Note Correlate

- [[WSL start]] — Comandi di gestione delle distribuzioni WSL
- [[WSL configuration]] — Configurazione rete e risorse WSL2

