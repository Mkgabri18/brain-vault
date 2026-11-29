---
title: "Specifica Architetturale: HTMX-Core Framework"
aliases: ["HTMX-Core Framework Spec"]
tags: ["nodejs", "backend", "frontend", "documentation"]
area: "architecture"
status: "draft"
created: 2026-11-29
updated: 2026-11-29
---

# Specifica Architetturale: HTMX-Core Framework

## 1. Visione del Progetto
Creare un framework Node.js minimale, iper-veloce e type-safe ottimizzato nativamente per applicazioni htmx. Il framework deve astrarre la gestione degli header HTTP di htmx e facilitare il rendering di componenti HTML parziali.

## 2. Requisiti Core (Criteri di Accettazione)
- **Zero Client-Side JS Obbligatorio:** Il framework deve incoraggiare lo sviluppo 100% Hypermedia-driven.
- **Isolamento htmx:** Deve includere un middleware integrato che analizza gli header `HX-Request`, `HX-Trigger`, `HX-Target` e fornisca utility nel contesto di risposta (es. `res.renderPartial()` vs `res.renderPage()`).
- **Component Architecture:** Supporto nativo a funzioni JS che restituiscono stringhe HTML (Template Literals purificati) con escape automatico dei caratteri per prevenire XSS.
- **Routing Semantico:** Supporto a rotte REST che rispondono in modo differenziato se la richiesta arriva da htmx o da una navigazione browser standard (Deep Linking).

## 3. Vincoli Tecnici
- **Runtime:** Node.js (versione >= 20.x). No dipendenze pesanti.
- **Pattern:** Architettura a Middleware basata sugli standard HTTP nativi (o sopra un engine minimale come Vanilla Node `http` o `Fastify`).

## Note Correlate

- [[01-CORE-SPEC]] — Specifica normativa evoluta di `@htmx-server/core`
- [[Dependencies map]] — Mappa delle dipendenze tra i package del framework
