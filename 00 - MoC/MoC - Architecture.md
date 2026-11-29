---
title: "MoC — Architecture"
aliases: ["Architecture MoC"]
tags: ["documentation", "backend", "typescript"]
area: "architecture"
status: "consolidated"
created: 2026-11-29
updated: 2026-11-29
---

# MoC — Architecture

Indice tematico delle specifiche architetturali, dei contratti core e delle note di design.

## Specifica & Design `@htmx-server/core`

- [[01-CORE-SPEC]] — Specifica normativa v2.0.0-draft.8 dei contratti core, sicurezza e PostgreSQL RLS.
- [[02-ARCHITECTURE-DESIGN]] — Decisioni architetturali (ADR), confini tra moduli e flusso delle richieste.
- [[SPEC-SECURITY]] — Specifiche di sicurezza per autenticazione, CSRF, rate limiting, XSS e audit logging.
- [[Dependencies map]] — Grafo delle dipendenze tra i package del progetto HTMX Server.
- [[Proposal layout]] — Struttura di directory proposta per il monorepo `core-htmx-serve`.
- [[framework-spec]] — Bozza architetturale iniziale per il framework HTMX-Core.

## Metodologia & Processi

- [[SDD]] — Panoramica sui tre livelli di Spec-Driven Development (`Spec-first`, `Spec-anchored`, `Spec-as-source`).
- [[Collector-process]] — Appunti su toolchain Node.js/TypeScript, validazione, logging strutturato e gestione processi.

## Automatic Index (Dataview)

```dataview
TABLE status, tags, updated AS "Updated"
FROM "10 - Note"
WHERE area = "architecture"
SORT updated DESC
```
