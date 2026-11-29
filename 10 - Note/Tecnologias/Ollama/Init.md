---
title: "Ollama — Installazione e Comandi Base"
aliases: ["Ollama Init", "Ollama CLI"]
tags: ["local-ai", "llm", "ai-engineering", "documentation"]
area: "ai-engineering"
status: "consolidated"
created: 2026-11-29
updated: 2026-11-29
---

# Installazione

## **Tramite script ufficiale.** 

Esegui da PowerShell:
```bash
irm https://ollama.com/install.ps1 | iex
``` 

## **Tramite Winget.** 

Esegui da PowerShell
```bash
winget install --id Ollama.Ollama
```

## **Verificare versione**

```bash
ollama -v
```

## Lista dei modelli in locale
```bash
ollama list
```
# Scaricare un modello

Da PowerShell
```bash
ollama pull [model] ## qwen3.5:0.8B / gemma4:12B / qwen3.5:9B
```

Usage:
```bash
ollama [flags]
ollama [command]
```
 
Available Commands:
  serve        Start Ollama
  create       Create a model
  show         Show information for a model
  run          Run a model
  stop         Stop a running model
  pull         Pull a model from a registry
  push         Push a model to a registry
  signin       Sign in to ollama.com
  signout      Sign out from ollama.com
  list         List models
  ps           List running models
  cp           Copy a model
  rm           Remove a model
  launch       Launch the Ollama menu or an integration
  help         Help about any command

## Help

Per descrizione o uso di uno specifico commando
```bash
ollama [command] --help
```

---

## Start Model

Tra la lista dei modelli
```bash
ollama run [model] ## qwen3.5:9B 
```


### Comandi disponibili

  /set            Set session variables
  /show           Show model information
  /load [model]   Load a session or model
  /save [model]   Save your current session
  /clear          Clear session context
  /bye            Exit
  /?, /help       Help for a command
  /? shortcuts    Help for keyboard shortcuts

> /help :  dentro il **run** di ollama per vedere i comandi

### Shorcut

  Ctrl + a            Move to the beginning of the line (Home)
  Ctrl + e            Move to the end of the line (End)
   Alt + b            Move back (left) one word
   Alt + f            Move forward (right) one word
  Ctrl + k            Delete the sentence after the cursor
  Ctrl + u            Delete the sentence before the cursor
  Ctrl + w            Delete the word before the cursor

  Ctrl + l            Clear the screen
  Ctrl + g            Open default editor to compose a prompt
  Ctrl + c            Stop the model from responding
  Ctrl + d            Exit ollama (/bye)

---
## Integrazioni

Posso lanciare i modelli in locale di Ollama per farli girare su integrazioni customizate o app agentiche.

```bash
ollama launch [integration] ## opencode / claude
```

oppure:
```bash
ollama launch
```

per aprire il menu dei interattivo dove selezionare la interazione.

## Note Correlate

- [[Agenti specializzati]] — Creazione di Modelfile e agenti specializzati Ollama

