---
title: "HTMX Server v2.0 — Note future, dubbi e TODO"
aliases: ["03-FUTURE-NOTES", "HTMX Server Backlog"]
tags: ["typescript", "nodejs", "backend", "devops", "documentation"]
area: "projects"
status: "in-progress"
created: 2026-10-13
updated: 2026-11-29
---

# HTMX Server v2.0 — Note future, dubbi e TODO

- Stato: non normativo
- Data: 2026-10-13
- Collegato a: `[[01-CORE-SPEC|01-CORE-SPEC.md]]` (2.0.0-draft.8), `[[02-ARCHITECTURE-DESIGN|02-ARCHITECTURE-DESIGN.md]]` (0.5.0-draft.1), `[[tasks|tasks.md]]`

Le affermazioni marcate **[da verificare]** non sono confermate da prove.

---

## A. Topologia di deploy

PostgreSQL rende **possibile** lo scaling orizzontale, ma non è ancora **sicuro**: il limiter e le
sessioni in memoria non sono condivisi. Fino a TODO-12 vale GATE-03 (una replica).

- **Caddy o nginx?** Da decidere (TODO-07). Il proxy deve rifiutare Content-Length duplicati,
  CL+TE, Host duplicati, obs-fold e tradurre HTTP/2→1.1 senza ambiguità (FRAME-02/03). Va dimostrato
  con test raw socket attraverso il proxy reale.
- **Pool di connessioni.** Il pool `pg` è per processo: repliche × `maxPoolSize` ≤ `max_connections` meno
  il margine riservato. Con PgBouncer **solo in transaction mode** il tenant funziona, perché
  `set_config(..., true)` è locale alla transazione. Le migrazioni devono invece connettersi
  **direttamente** al database (MIG-01). La cancellazione `pg_cancel_backend` attraverso PgBouncer
  colpisce il backend reale **[da verificare]**.
- **`trust proxy`.** Allowlist per CIDR della rete Docker (PROXY-01).
- **Compressione.** Mai sull'HTML dinamico (CACHE-05).
- **Timeout.** Proxy ≥ Node; catena deadline 15 s < request 30 s < client htmx 35 s (LIMIT-02).
- **Limiter in memoria.** Da sostituire con uno store condiviso per più repliche (TODO-12).
- **Header di provenienza.** Il proxy non rimuove Origin, Referer, Sec-Fetch-* e non sovrascrive
  `Referrer-Policy` (PROXY-02, SEC-02).

---

## B. HTML ricco degli utenti (fuori dal primo rilascio)

Il runtime JSX escapa tutto ciò che non è `Html`. L'unico canale di HTML grezzo è `trustedHtml()`
in `/jsx/unsafe` (ESC-03), limitato dal lint ai file in allowlist.

Design previsto:
1. il testo (Markdown preferibile) è convertito e sanificato lato server con un parser AST e un'allowlist
   di tag e attributi; **tutti** gli attributi `hx-*`, `x-*`, `data-hx-*`, `on*` e `style` vengono rimossi;
2. il sanitizer restituisce il tipo nominale `SafeHtml`;
3. un unico file `SafeHtml.tsx`, l'unico in allowlist, chiama `trustedHtml(content)` e accetta
   solo `SafeHtml`;
4. CORE-AT-34 verifica che l'allowlist contenga solo quel file.

Anche il Markdown produce HTML: ricade nello stesso percorso, non è un'alternativa più sicura in sé.

- [ ] **TODO-01** Decidere se il CRM ha bisogno di formattazione e in quale forma.
- [ ] **TODO-02** Se sì: sanitizer, tipo `SafeHtml`, componente, test contro mXSS, DOM clobbering, attributi `hx-*`/`x-*`.

---

## C. Esigenze di dashboard e CRM

| Tema | Nota | Stato |
|---|---|---|
| **Operazioni bulk** | Componente Alpine + `fetch` POST JSON, CSRF in header, ricarica htmx via evento (BULK-01) | Progettato; verifica in G-ALPINE |
| **Validazione form** | 422 con `swapErrorStatuses` (HX-04) | Previsto |
| **Multi-tenant** | RLS fail-closed (TX-02/03, DB-03) | Progettato; verifica in G-RLS |
| **Sessione scaduta durante htmx** | `redirectToLocal` (200 + `HX-Redirect`, REDIR-02) | TODO-15 |
| **Login/logout via htmx** | `redirectToLocal`; token CSRF non aggiornato da boost (CSRF-05) | Previsto |
| **Aggiornamenti periodici** | Limiter, deadline, scadenza sessione; niente SSE/WebSocket | Tarare il limiter |
| **Tabelle grandi** | Paginazione obbligatoria; massimo 50 coppie in query | Nessun impatto |
| **Export CSV/PDF** | La deadline di 15 s scatta: serve un profilo download o un job in background | TODO-11 |
| **Upload** | Multipart non implicito; origine separata (SEC-03) | TODO-10 |
| **Errori di schema** | 422 `INPUT_INVALID` con `path` e `code`; messaggi localizzati nel componente | Previsto |

---

## D. Rischi di dipendenza

- **htmx 4.** Possibili cambi su CSP e risposte: profilo `secure-browser-v2` (COMPAT-03, TODO-19).
- **Alpine CSP.** Dipendiamo dalla build CSP e dalla sua grammatica delle espressioni; la versione
  va fissata e ritestata a ogni aggiornamento (R6).
- **Runtime JSX proprio.** Niente rischio di deprecazioni React, ma la manutenzione di
  escape e controllo URL è nostra: corpora XSS in CI (R7).
- **`pg`.** API di cancellazione e `processID` da fissare con la versione (R4).
- **Node.** Aggiornare la matrice CI con il nuovo LTS di ottobre (Node 26) **[da verificare la data]**.

---

## E. Backlog

Priorità: **P1** prima di M2, **P2** prima del rilascio, **P3** quando serve.

| ID | Descrizione | Prio | Dove |
|---|---|---|---|
| TODO-01..02 | HTML ricco: decisione, sanitizer, `SafeHtml` | P3 | §B |
| TODO-04 | Handler Express tipizzato `({ req, res, ctx, htmx }) => …` | P1 | ADR-11 |
| TODO-07 | Caddy o nginx; configurazione di riferimento e test raw socket | P2 | Task 9 |
| TODO-09 | Tuning del pool PG e decisione su PgBouncer (transaction mode) | P2 | §A |
| TODO-10 | Profilo upload | P3 | §C |
| TODO-11 | Profilo download/streaming o job in background | P3 | §C |
| TODO-12 | Store condivisi (limiter, sessioni) per più repliche; rimuove GATE-03 | P2 | §A |
| TODO-13 | Multi-origine / domini personalizzati (ORIGIN-02) | P3 | §A |
| TODO-14 | Accessibilità degli swap htmx (focus, `aria-live`) | P2 | §C |
| TODO-15 | `requireLogin` per sessione scaduta in htmx | P2 | §C |
| TODO-16 | Costo della history disabilitata sulle viste pesanti | P3 | §C |
| TODO-17 | `HX-Target` per varianti di frammento, solo con un caso reale (con `Vary`) | P3 | ADR-07 |
| TODO-19 | Spike htmx 4 (`secure-browser-v2`) | P2 | §D |
| TODO-21 | SBOM, provenienza della build, registry privato | P2 | Task 9 |
| TODO-22 | OpenTelemetry/`traceparent` | P3 | LOG-01 |
| TODO-27 | Pubblicare `eslint-rules` come pacchetto `@htmx-server/eslint-plugin` | P2 | ATTR-01 |

*Chiusi: TODO 08, 18, 20, 23, 24, 25, 26 (adozione di PostgreSQL, JSX, Alpine e api-json-v1).*