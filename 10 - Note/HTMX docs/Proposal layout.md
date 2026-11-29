---
title: "HTMX Server — Proposal Layout"
aliases: ["HTMX Proposal Layout", "core-htmx-serve layout"]
tags: ["nodejs", "typescript", "backend", "testing", "documentation"]
area: "architecture"
status: "draft"
created: 2026-11-29
updated: 2026-11-29
---

core-htmx-serve/
├── packages/
│   ├── core/
│   │   ├── src/
│   │   │   ├── application/       # Creazione, configurazione e lifecycle
│   │   │   ├── http/              # Contratti request, response, handler
│   │   │   ├── routing/           # Registrazione e validazione route
│   │   │   ├── middleware/        # Composizione della pipeline
│   │   │   ├── rendering/         # Contratto Renderer e risultati HTML
│   │   │   ├── plugins/           # Contratto e ordinamento delle estensioni
│   │   │   ├── errors/            # Errori tecnici e gestione centralizzata
│   │   │   ├── ports/             # Logger e contratti infrastrutturali minimi
│   │   │   └── index.ts           # API pubblica
│   │   ├── tests/
│   │   └── package.json
│   │
│   ├── adapter-express/
│   │   ├── src/
│   │   │   ├── adapter.ts         # Traduzione Express ↔ contratti core
│   │   │   ├── server.ts          # Listen, close e draining
│   │   │   └── index.ts
│   │   ├── tests/
│   │   └── package.json
│   │
│   ├── htmx/
│   │   ├── src/
│   │   │   ├── request.ts         # Lettura degli header HX-*
│   │   │   ├── response.ts        # Redirect, refresh, trigger, retarget
│   │   │   ├── rendering.ts       # Supporto a pagina/frammento
│   │   │   └── index.ts
│   │   ├── tests/
│   │   └── package.json
│   │
│   └── renderer-pug/
│       ├── src/
│       │   ├── renderer.ts        # Implementazione del contratto Renderer
│       │   └── index.ts
│       ├── tests/
│       └── package.json
│
├── examples/
│   ├── minimal/                  # Una pagina e una route
│   ├── htmx-fragments/            # Risposte full-page e partial
│   └── custom-plugin/             # Estensione senza logica di dominio
│
├── tests/
│   ├── contracts/                # Suite condivise per adapter e renderer
│   └── integration/              # Composizione dei package
│
├── docs/
│   ├── architecture/
│   ├── adr/
│   ├── guides/
│   └── security/
│
├── .spec/
│   ├── SPEC-CORE.md
│   ├── SPEC-HTTP.md
│   ├── SPEC-PLUGINS.md
│   ├── SPEC-RENDERING.md
│   ├── SPEC-HTMX.md
│   └── SPEC-SECURITY.md
│
├── .github/workflows/
├── package.json
├── pnpm-workspace.yaml
└── tsconfig.base.json

## Note Correlate

- [[Dependencies map]] — Grafo delle dipendenze tra i package
- [[02-ARCHITECTURE-DESIGN]] — Albero dei file e decisioni architetturali