---
title: "Bash — Rimozione Selettiva della Cronologia"
aliases: ["Bash Clear History", "sed bash_history"]
tags: ["devops", "productivity", "documentation"]
area: "resources"
status: "evergreen"
created: 2026-11-29
updated: 2026-11-29
---

## 1. Modifica il file con `sed`

Puoi usare il comando `sed` per rimuovere tutte le righe contenenti una specifica parola chiave:

```bash
sed -i '/run deploy/d' ~/.bash_history

```

## 2. Aggiorna la cronologia della sessione bash

Dopo aver modificato il file, è necessario aggiornare la cronologia attiva della sessione corrente. Puoi farlo eseguendo:

```bash
history -c ## Cancella la cronologia attualmente caricata in memoria
history -r ## Ricarica la cronologia dal file `~/.bash_history`

```

## 3. Verifica

Puoi controllare se le righe sono state rimosse cercandole di nuovo:

```bash
history | grep 'run deploy'
```

Se non ottieni alcun output, significa che le righe sono state cancellate correttamente.