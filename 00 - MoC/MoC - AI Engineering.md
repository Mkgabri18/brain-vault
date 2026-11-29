---
title: "MoC — AI Engineering"
aliases: ["AI Engineering MoC"]
tags: ["ai-engineering", "local-ai", "mcp", "prompt-engineering", "documentation"]
area: "ai-engineering"
status: "consolidated"
created: 2026-11-29
updated: 2026-11-29
---

# MoC — AI Engineering

Indice delle guide su modelli locali, agenti specializzati, server MCP e prompt engineering.

## Modelli Locali & Agenti (Ollama)

- [[Init]] — Installazione di Ollama su Windows, gestione modelli locali, shortcut e integrazioni CLI.
- [[Agenti specializzati]] — Configurazione di agenti specializzati tramite `Modelfile` e pipeline collector per Obsidian.

## MCP & Strumenti Agentici

- [[guida-mcp-antigravity-chrome]] — Collegamento tra Antigravity MCP e Chrome DevTools per debugging, network, a11y e performance.

## Prompt Engineering

- [[Videos Prompt example]] — Esempio strutturato di prompt cinematografico multi-scena per generazione video.

## Automatic Index (Dataview)

```dataview
TABLE status, tags, updated AS "Updated"
FROM "10 - Note"
WHERE area = "ai-engineering"
SORT updated DESC
```
