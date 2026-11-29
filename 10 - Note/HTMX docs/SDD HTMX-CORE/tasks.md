---
title: "HTMX Server v2.0 — Tabella di marcia ed esecuzione (AI Execution Plan)"
aliases: ["HTMX Server Tasks", "AI Execution Plan"]
tags: ["typescript", "nodejs", "testing", "database", "documentation"]
area: "projects"
status: "in-progress"
created: 2026-11-29
updated: 2026-11-29
---

# Tabella di marcia ed esecuzione (AI Execution Plan)

* Riferimenti: `[[01-CORE-SPEC|01-CORE-SPEC.md]]` (2.0.0-draft.8), `[[02-ARCHITECTURE-DESIGN|02-ARCHITECTURE-DESIGN.md]]` (0.5.0-draft.1), `[[03-FUTURE-NOTES|03-FUTURE-NOTES.md]]`
* Runtime: Node.js LTS (engines >= 24), TypeScript strict, Express 5, npm. **Nessuna dipendenza React.**
* Convenzione test: ogni test riporta nel titolo l'ID (es. `[CORE-AT-66]`). `scripts/trace.mjs`
  fallisce se un ID della matrice §27 non ha test **o** se la spec contiene sezioni `[DA REINTEGRARE]`.
* Definition of Done: contratto documentato, errori tipizzati, test passati, typecheck strict,
  nessun side-effect all'import.

## Decisioni attive (draft.8)

| Tema | Decisione |
|---|---|
| Database | PostgreSQL (`pg`); tenant con `set_config($1, true)`; RLS fail-closed (FORCE, ruolo non proprietario) |
| Cancellazione | `statement_timeout` locale + `pg_cancel_backend`; connessione distrutta se il ROLLBACK fallisce |
| Rendering | Runtime JSX server-only del core; escape predefinito; controllo URL; `trustedHtml` in allowlist |
| Client | HTMX 2.0.8 + Alpine CSP; solo identificatori nelle direttive; niente `x-html`/`x-init` |
| Bulk | Componente Alpine con `fetch` POST JSON, CSRF in header |
| Deadline | 15 s (configurabile verso il basso; ridotta solo nei test) |
| Deploy | Una replica fino a TODO-12 |

## Gate

| Gate | Implementazione | Chiusura | Test |
|---|---|---|---|
| G-EXPRESS | Task 1 | Task 1 | CORE-AT-66, 79, 81, 100 |
| G-HTMX | Task 2, 3, 6 | Task 7 | CORE-AT-93, 95, 96, 97, 98 |
| G-ALPINE | Task 7 | Task 7 | CORE-AT-90, 91 |
| G-RLS | Task 8 | Task 8 | CORE-AT-103, 104, 105 |

## Milestone

| Milestone | Task | Obiettivo |
|---|---|---|
| M1 | 0, 1, 2, 3 | Core HTTP, HTMX, runtime JSX; app base GET |
| M2 | 4, 5, 6 | Deadline, parser form/JSON, provenienza/CSRF |
| M3 | 7, 8 | Alpine CSP e bulk, PostgreSQL/RLS, migrazioni, sessioni CAS |
| M4 | 9 | Proxy, E2E, conformità, rilascio |

---

## Checklist

- [ ] **Task 0: Foundation & Guardrails**
  - `package.json` ESM con `exports` (PKG-01), inclusi `./jsx-runtime`, `./jsx-dev-runtime`, `./jsx/unsafe`, `./alpine`. `engines >=24`.
  - `peerDependenciesMeta`: `express` obbligatorio; `pg`, `zod`, `parse5` opzionali. Nessun `react`.
  - `tsconfig.json` strict, `verbatimModuleSyntax`, `jsx: react-jsx`, `jsxImportSource: @htmx-server/core`.
  - `src/errors.ts` con il catalogo di ERROR-01 (draft.8).
  - `src/internal/request-state.ts`, `pipeline.ts`.
  - ESLint: `no-restricted-imports` su `@htmx-server/core/jsx/unsafe` (allowlist vuota di default); regola `no-dynamic-directive-attrs` (ATTR-01).
  - `scripts/trace.mjs` con controllo `[DA REINTEGRARE]`.
  - *Accettazione:* CORE-AT-01, 02, 60, 89.

- [ ] **Task 1: Core HTTP & Routing**
  - 1.1 Logger compatibile pino con redazione (LOG-04).
  - 1.2 `createNodeBoundary` (FRAME-01, TARGET-01) e timeout LIMIT-02.
  - 1.3 `createRequestContextAccess` con `AbortSignal` (CTX-01).
  - 1.4 `HttpProblemError`, `coreErrorMapper` (tabella ERROR-01); fallback in testo semplice se il rendering fallisce.
  - 1.5 `createSecurityHeaders` (SEC-02, SEC-03 con `connect-src 'self'`).
  - 1.6 `mountRoutes()` con l'ordine PIPE-01; `application/json` solo su POST.
  - *Chiusura G-EXPRESS.*
  - *Accettazione:* CORE-AT-03, 04, 05, 06, 10, 12, 47, 48, 50, 52, 53, 54, 61, 62, 64, 65, 66, 70, 77, 79, 81, 94, 100, 101.

- [ ] **Task 2: HTMX Context**
  - `inspectHtmx(req)` (rawHeaders, duplicati → 400).
  - `selectHtmlRepresentation`, `htmxGuard()`.
  - `normalizeLocalRedirect`, `redirectToLocal`, `localUrl()` (ATTR-01).
  - `htmxConfigMeta({ swapErrorStatuses })`.
  - *Accettazione:* CORE-AT-07, 08, 09, 32, 33, 43, 44, 45, 80, 84, 86, 87.

- [ ] **Task 3: Runtime JSX e rendering**
  - `src/jsx/jsx-runtime.ts`: `jsx`, `jsxs`, `Fragment`, tipo `Html`, namespace `JSX` con attributi `` `hx-${string}` `` e `` `x-${string}` ``.
  - Escape di testo e attributi, validazione dei nomi, rifiuto di `dangerouslySetInnerHTML` (ESC-01).
  - `url-policy.ts` (ESC-02): normalizzazione e allowlist degli schemi.
  - `jsx/unsafe.ts`: `trustedHtml` (ESC-03).
  - `src/alpine`: `ident`, `xData`, `xOn`, `xBind` (ALPINE-02). Test in `consumer-types` su `x-on:click` e `x-bind:class` (R5).
  - `renderTsx` (VIEW-06): lazy document/fragment, `<!DOCTYPE html>`, rendering completo prima degli header, `HTMX_REQUIRED`, cache e `Vary`.
  - `assertSecureHtml` (HX-06) con parse5.
  - `examples/public-app` a vertical slice.
  - *Accettazione:* CORE-AT-11, 23, 26, 27, 28, 29, 30, 31, 35, 82, 83, 102, 106, 111.

- [ ] **Task 4: Abort e deadline**
  - `createDeadline({ budgetMs: 15_000 })`, solo riducibile; abort con causa `REQUEST_DEADLINE_EXCEEDED` (ABORT-01).
  - Disconnessione prima di `finish` → abort (ABORT-02).
  - Esportare il tempo residuo (`ctx.remainingMs()`) per `statement_timeout`.
  - *Accettazione:* CORE-AT-55, 56, 75, 78. (CORE-AT-104 si chiude nel Task 8.)

- [ ] **Task 5: Body parsing**
  - URL-encoded: 100 coppie, 8 KB per valore (PARSE-03).
  - JSON `api-json-v1` (PARSE-02): 64 KB, profondità 16, 2.000 elementi, chiavi duplicate → `BODY_INVALID`, rifiuto di `__proto__`/`constructor`/`prototype`, oggetti a prototipo null.
  - `accepts: ["application/json"]` solo su POST (PARSE-04).
  - *Accettazione:* CORE-AT-49, 67, 68, 95 (lato server).

- [ ] **Task 6: Provenienza e CSRF**
  - ORIGIN-01; `createCsrfProtection` con header obbligatorio per JSON/HTMX e `_csrf` solo nei form (CSRF-02).
  - Rate limiting in memoria (GATE-03).
  - *Accettazione:* CORE-AT-13, 14, 15, 16, 38, 39, 40, 41, 51, 69, 72, 88, 98 (lato server).

- [ ] **Task 7: Client, Alpine e bulk (chiusura G-HTMX, G-ALPINE)**
  - `clientScriptAttributes()` con SRI; `assets.lock.json` con htmx 2.0.8 e `@alpinejs/csp` fissati.
  - `client/components/bulk-selection.js` (BULK-01).
  - Endpoint di esempio `POST /api/customers/bulk-delete` con risposta `{ affected }` / 422.
  - Playwright su Chromium, Firefox, WebKit: nessuna violazione CSP; `x-html`/`x-init` fanno fallire la CI; flusso bulk end-to-end; token CSRF aggiornato dopo `HX-Redirect`.
  - Verificare la grammatica delle direttive accettata da Alpine CSP (R6).
  - *Accettazione:* CORE-AT-34, 36, 37, 74, 76, 90, 91, 92, 93, 95, 96, 97, 98, 110.

- [ ] **Task 8: PostgreSQL, RLS, migrazioni, sessioni (chiusura G-RLS)**
  - `openPostgres` asincrona con verifica del ruolo (DB-03 → `RLS_ROLE_UNSAFE`).
  - `transaction(options, work)` (TX-01): niente nesting, `BEGIN`, `set_config('statement_timeout', $1, true)`, `set_config('app.current_tenant', $1, true)`, `COMMIT`/`ROLLBACK`.
  - Cancellazione (ABORT-03): connessione di cancel separata, `pg_cancel_backend(pid)`, barriera post-abort, mappatura 57014, ROLLBACK con timeout di 2 s, `release(err)` se fallisce (R4).
  - `queryGlobal` per i dati non di tenant.
  - `assertRlsEnforced` e migrazione di esempio con la policy di TX-03.
  - Runner delle migrazioni (MIG-01/02/04): connessione dedicata, `pg_try_advisory_lock` con timeout, modalità `no-transaction`, `MIGRATION_PARTIAL`, rimozione degli indici INVALID.
  - `examples/session-postgres`: CAS con `INSERT ... ON CONFLICT DO UPDATE WHERE`.
  - *Accettazione:* CORE-AT-17, 18, 19, 20, 21, 22, 42, 57, 58, 59, 71, 103, 104, 105, 107, 108, 109.

- [ ] **Task 9: Release gate e proxy**
  - Configurazione di riferimento Caddy o nginx (TODO-07): HTTP/2→1.1, HSTS, niente compressione dell'HTML dinamico, timeout ≥ LIMIT-02.
  - Test E2E raw socket attraverso il proxy.
  - Reintegrare tutte le sezioni `[DA REINTEGRARE]` della spec e del design.
  - Dichiarazione di conformità (CONF-04), con GATE-03 se TODO-12 è ancora aperto.
  - *Accettazione:* CORE-AT-24, 25, 46, 63, 73.