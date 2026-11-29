---
title: "Orchestratore e Agenti Specializzati con Ollama"
aliases: ["Agenti Specializzati Ollama", "Modelfile Ollama"]
tags: ["local-ai", "ai-agents", "llm", "obsidian", "pkm"]
area: "ai-engineering"
status: "in-progress"
created: 2026-11-29
updated: 2026-11-29
---

# Orchestratore

Non è necessario far partire un processo diverso per ciascun sotto-agente

## Configurazione Agente

Possiamo create varianti dello stesso modello tramite un *Modelfile*. 
Creaimo in una cartella in Document/modelfiles

### **Agente specializzato allo sviluppo - Modelfile.dev**

```bash
FROM qwen3.5:0.8b

SYSTEM """
You are a senior software engineer.

Rules:

- output only technical answers

- write production-ready code

- explain tradeoffs

- avoid generic explanations

"""
```

#### **Creazione agente per sviluppo**

Apriamo PowerShell dalla cartella devo abbiamo creto il file Modelfile.dev e digitiamo

```bash
ollama create [agent-name] -f Modelfile.dev ## dev-agent
```

### **Agente specializzato alla review - Modelfiel.review**

```bash
FROM qwen3.5:0.8b

SYSTEM """
You are a code reviewer.
Focus on:
- bugs
- security
- maintainability
- performance
"""
```

#### **Creazione agento per la review**

```bash
ollama create review-agent -f Modelfile.review
```


## Progetto collector appunti obsidian

```bash
Articolo
   ↓
collector
   ↓
summarizer
   ↓
organizer
   ↓
obsidian
   ↓
nota .md pronta
```

## Note Correlate

- [[Init]] — Installazione Ollama e gestione modelli locali
- [[guida-mcp-antigravity-chrome]] — Integrazione agentica con Chrome DevTools MCP