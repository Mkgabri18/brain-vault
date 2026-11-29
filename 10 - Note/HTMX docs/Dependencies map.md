---
title: "HTMX Server — Dependencies Map"
aliases: ["HTMX Dependencies Map"]
tags: ["nodejs", "typescript", "backend", "documentation"]
area: "architecture"
status: "draft"
created: 2026-11-29
updated: 2026-11-29
---

Applicazione consumatrice, esterna alla repository
    ├── @htmx-server/core
    ├── @htmx-server/adapter-express ──→ core + Express
    ├── @htmx-server/htmx ─────────────→ core
    └── @htmx-server/renderer-pug ─────→ core + Pug

core non dipende dagli altri package.