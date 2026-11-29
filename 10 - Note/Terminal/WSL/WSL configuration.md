---
title: "Configurazione WSL (.wslconfig)"
aliases: ["WSL Configuration", ".wslconfig"]
tags: ["devops", "documentation"]
area: "development"
status: "evergreen"
created: 2026-11-29
updated: 2026-11-29
---

## Set .wslconfig

In `C:user\user\<user_name>` , if not exist , create it file `.wslconfig`

```bash
[wsl2]
# --- SYSTEM RESOURCES ---
memory=3GB
processors=6

# --- NETWORK & CONNECTIVITY ---
localhostForwarding=true
networkingMode=mirrored

# --- OPTIMIZATION
autoMemoryReclaim=gradual
vmIdleTimeout=60000
```

After saver must run `wsl --shutdown` to apply changes.

## Note Correlate

- [[WSL start]] — Installazione, comandi e diagnostica WSL
- [[WSL-Incident-Analysis]] — Analisi incidente su configurazione WSL2
- [[Start SSH service]] — Avvio servizio OpenSSH su WSL Ubuntu
