---
title: "@htmx-server/core — Documentazione Operativa TDAD"
aliases: ["HTMX-SERVER-TDAD-SPEC-v2", "TDAD Spec v2"]
tags: ["typescript", "nodejs", "testing", "ai-agents", "documentation"]
area: "projects"
status: "consolidated"
created: 2026-11-29
updated: 2026-11-29
---

# `@htmx-server/core` — Documentazione Operativa TDAD (Test-Driven Agent Development)

* **Versione Specifica:** 2.1.0 (Baseline Operativa Consolidata)
* **Pacchetto:** `@htmx-server/core`
* **Stack & Runtime:** Node.js LTS (`engines >= 24`), TypeScript `strict` (`verbatimModuleSyntax`), Express `^5`, PostgreSQL (`pg`), HTMX `2.0.8`, Alpine.js CSP Build (`@alpinejs/csp`). **Zero dipendenze React.**
* **Approccio:** Test-Driven Agent Development (TDAD) con contratti tipizzati espliciti, invarianti di sicurezza fail-closed e gate oggettivi.

---

## 1. Regole Operative per l'Agente (TDAD Protocol)

Questo documento è l'unica fonte di verità per lo sviluppo di `@htmx-server/core`. L'agente opererà seguendo il ciclo **Red → Green → Refactor** sotto questi vincoli:

1. **Test-First Obbligatorio:** Per ogni task, scrivere prima i test (unit, integration su PostgreSQL reale via Testcontainers, raw-socket, browser Playwright, consumer-types) associati agli ID `[CORE-AT-xx]` prima del codice di produzione.
2. **Divieto di Test-Cheating:** È severamente vietato alterare, indebolire o skippare asserzioni di test esistenti per far passare la suite. È vietato usare mock per PostgreSQL nei test di integrazione RLS, cancellazione query e migrazioni.
3. **Nessun Side-Effect all'Import:** L'importazione di qualsiasi subpath di `@htmx-server/core` non deve avviare timer, connessioni, listener o letture su disco.
4. **Definition of Done (DoD) Meccanica:** Un task è chiuso solo se passano contemporaneamente:
   * `npm run typecheck` (`tsc --noEmit` in modalità strict);
   * `npm run lint` (incluse le regole custom anti-XSS e import boundaries);
   * `node scripts/trace.mjs` (verifica che ogni requisito della matrice abbia almeno un test corrispondente e nessun placeholder incompleto);
   * Tutti i test del task e dei task precedenti.

---

## 2. Obiettivi, Confini e Threat Model

### 2.1 Scopo e Non-Obiettivi (`SCOPE-01..03`)
* **Scopo:** Libreria backend server-rendered per applicazioni web (dashboard, CRM, gestionali) single o multi-tenant con HTMX e Alpine CSP. Supporta i profili `secure-browser-v1` e `api-json-v1` (quest'ultimo riservato alle mutazioni massive invocate da componenti Alpine).
* **Non-Obiettivi:** Nessun framework proprietario, ORM, query builder, decorator, router complesso, gestione storage sessioni applicativo o dipendenza da React.
* **Responsabilità Applicativa (Consumer):** Storage delle sessioni utente (es. su PostgreSQL) e caricamento nello slot `afterBody`, autenticazione/ruoli applicativi, risoluzione `tenantId` nello slot `middleware`, query di business, definizione delle policy RLS sulle tabelle di dominio e ciclo di vita dei dati.

### 2.2 Threat Model (`THREAT-01`)
| Minaccia | Meccanismo di Difesa |
| :--- | :--- |
| **Cross-Origin / CSRF** | Validazione `Origin`/`Referer` (`ORIGIN-01`), token CSRF obbligatorio in header `X-CSRF-Token` per HTMX/JSON o campo `_csrf` per form (`CSRF-02`), cookie `SameSite=Lax`/`Strict` + `HttpOnly` + `Secure`. |
| **Privilege Escalation / Cross-Tenant** | Isolamento a 3 livelli (`ISO-03`): policy RLS PostgreSQL fail-closed con `FORCE ROW LEVEL SECURITY` e ruolo non proprietario (`TX-03`, `DB-03`), `ctx.setTenantId` validato UUID e immutabile dopo lo stadio 11, repository scoped. |
| **HTTP Request Smuggling / Framing** | Rifiuto di header `Content-Length` duplicati, `CL+TE`, `Host` duplicati, `obs-fold` e target malformati al boundary Node/Proxy (`FRAME-01..03`, `TARGET-01`). |
| **XSS da Testo/Attributi** | Escape HTML contestuale predefinito nel runtime JSX (`ESC-01`) e validazione rigorosa degli schemi URL (`ESC-02`, inclusa esclusione di `//` e `/\`). |
| **XSS Semantico (HTMX / Alpine)** | Divieto di espressioni dinamiche o dati utente in `hx-*` / `x-*` (`ATTR-01`), divieto assoluto di `x-html`, `x-init`, `hx-on*`, `js:`, lint custom e `assertSecureHtml` (`HX-06`). |
| **DoS / Exhaustion Risorse** | Limiti stretti su header, query string (50 coppie), form (100 coppie, 8 KB/valore), JSON (64 KB, profondità 16, 2.000 elementi), rate limiter IP, deadline cooperativa 15 s con `statement_timeout` e `pg_cancel_backend` (`ABORT-03`). |

### 2.3 Livelli di Conformità (`CONF-01..04`)
* **`CONF-01` (Core):** Implementa i contratti pubblici, supera i test core (verificabile anche senza `pg` installato per i moduli non-DB), rispetta i confini di import e pubblica `compat/manifest.json`.
* **`CONF-02` (Application):** Usa una release core conforme, supera il lint custom, verifica l'HTML con `assertSecureHtml`, applica RLS fail-closed sulle tabelle di dominio (`assertRlsEnforced`) e supera i test applicativi.
* **`CONF-03` (Deployment):** Esegue su Node LTS conforme dietro reverse proxy verificato (HTTP/2→1.1, HSTS, no compressione su HTML dinamico), con ruolo DB `NOSUPERUSER` + `NOBYPASSRLS` non proprietario e secrets protetti.
* **`CONF-04` (Dichiarazione di Conformità):** File `compat/manifest.json` generato da `scripts/manifest.mjs` che attesta versione specifica, profili attivi, versioni client fissate (SRI SHA-384), matrice runtime e limiti operativi attivi (incluso il vincolo mono-replica `GATE-03` finché non è adottato uno store condiviso).

---

## 3. Architettura, Moduli e Confini (`PKG-01..02`)

### 3.1 Export Pubblici e Dipendenze
* **Peer dependency obbligatoria:** `express` (`^5.0.0`).
* **Peer dependencies opzionali:** `pg`, `zod`, `parse5`.
* **Dev/Client dependencies bloccate:** `htmx.org` (`2.0.8`), `@alpinejs/csp` (vendored localmente in `client/vendor/` tramite `scripts/sync-assets.mjs` con hash SRI `sha384` in `client/assets.lock.json`).
* **Vietate:** `react`, `react-dom`.

| Subpath | Contenuto Esportato |
| :--- | :--- |
| `@htmx-server/core` | Errori (`CoreError`, `CoreErrorCode`), `SchemaLike<T>`, tipi base |
| `/config` | `parseConfig`, `ConfigFieldSpec` (validazione schema-agnostic senza coercizioni implicite, `CFG-01`) |
| `/logging` | `createLogger`, `Logger` (compatibile Pino) con redazione automatica (`LOG-01..04`) |
| `/node` | `createNodeBoundary`, `NodeBoundaryOptions` (framing HTTP/1.1, target validation, timeout server `LIMIT-02`) |
| `/http` | `createRequestContextAccess`, `RequestContext`, `createDeadline`, `parseFormBody`, `parseJsonBody`, `parseInput`, `renderTsx`, `TsxView`, `HttpProblemError`, `coreErrorMapper` |
| `/htmx` | `inspectHtmx`, `htmxGuard`, `selectHtmlRepresentation`, `redirectToLocal`, `normalizeLocalRedirect`, `localUrl`, `htmxConfigMeta`, `clientScriptAttributes` |
| `/alpine` | `ident`, `xData`, `xOn`, `xBind` (`ALPINE-02`) |
| `/jsx-runtime`, `/jsx-dev-runtime` | `jsx`, `jsxs`, `Fragment`, tipo `Html`, namespace `JSX` (`VIEW-03`) |
| `/jsx/unsafe` | `trustedHtml()` — unico punto di emissione HTML grezzo (`ESC-03`) |
| `/security` | `createSecurityHeaders`, `verifyOrigin`, `createCsrfProtection`, `createIpRateLimiter` |
| `/routing` | `route`, `mountRoutes`, `RouteDefinition`, `HttpMethod` (`ROUTE-01`, `PIPE-01`) |
| `/database/postgres` | `openPostgres`, `OpenPostgresOptions`, `PostgresDatabase`, `TransactionExecutor`, `TransactionOptions` (`DB-01..03`, `TX-01..03`, `ABORT-03`) |
| `/database/migrations` | `runMigrations`, `MigrationOptions` (`MIG-01..04`) |
| `/testing` | `assertSecureHtml`, `assertPipelineOrder`, `assertRlsEnforced` |

### 3.2 Matrice dei Confini tra Moduli (Import Boundaries)
Un test architetturale verifica l'AST/grafo degli import in `src/`:
* `errors`, `internal` → importano **nulla** (solo built-in Node).
* `config`, `logging`, `jsx`, `alpine` → importano solo `errors`.
* `node` → importa solo `errors`, `logging`.
* `htmx` → importa `errors`, `internal`, `jsx` (solo `import type`).
* `http` → importa `errors`, `logging`, `htmx`, `internal`, `jsx`.
* `security` → importa `errors`, `internal`, `http`.
* `routing` → importa `errors`, `http`, `htmx`, `security`.
* `database/*` → importa `errors`, `logging`, `internal` (solo lettura `RequestContext` per `tenantId`/`signal`), peer `pg`.
* `testing` → importa qualsiasi modulo interno + `parse5`.
* `jsx/unsafe` → all'interno del core può essere importato **solo** da `testing`.

---

## 4. Contratti Tecnici, Firme Pubbliche e Invarianti di Sicurezza

### 4.1 Catalogo Errori (`ERROR-01`)
Tutti gli errori strutturati estendono `CoreError` con `code: CoreErrorCode`, `statusCode: number`, `expose: boolean` e `cause?: unknown`.

```ts
export type CoreErrorCode =
  | "CONFIG_INVALID"             // 500 (startup fail)
  | "INPUT_INVALID"              // 422 - Errore validazione schema applicativo (parseInput)
  | "BODY_INVALID"               // 400 - Payload form/query/JSON malformato o oltre limiti
  | "REQUEST_CONTEXT_MISSING"    // 500 - Pipeline invocata fuori da RequestContext
  | "HTTP_HEADERS_INVALID"       // 400 - Header duplicati o malformati (es. HX-Request multiplo)
  | "HTTP_TARGET_INVALID"        // 400 - Path traversal, null byte, schemi non validi nel target
  | "HTTP_LIMIT_EXCEEDED"        // 413 / 414 / 431 - Superamento soglie byte/header/URI
  | "MEDIA_TYPE_UNSUPPORTED"     // 415 - Content-Type non dichiarato in route.accepts
  | "HTMX_REQUIRED"              // 400 - Route htmx:"required" chiamata senza HX-Request o senza document
  | "ORIGIN_INVALID"             // 403 - Origin/Referer mancante o cross-origin su metodo mutante
  | "CSRF_INVALID"               // 403 - Token CSRF mancante o non valido
  | "SESSION_STORE_UNAVAILABLE"  // 503 - Backend sessioni applicativo non raggiungibile
  | "REDIRECT_INVALID"           // 500 - Tentativo di redirect verso URL esterno o non locale
  | "PIPELINE_ORDER_INVALID"     // 500 - Middleware eseguiti nell'ordine errato o violazione slot RequestContext
  | "RATE_LIMITED"               // 429 - Superamento soglia limiter IP
  | "RENDER_FAILED"              // 500 - Nome tag/attributo non valido o prop proibita in JSX
  | "UNSAFE_URL"                 // 500 (al client: INTERNAL_ERROR) - Schema URL pericoloso in JSX
  | "REQUEST_DEADLINE_EXCEEDED"  // 503 - Scadenza budget 15 s
  | "DATABASE_UNAVAILABLE"       // 503 - Pool esaurito o chiuso
  | "POSTGRES_CONNECTION_FAILED" // 503 - Errore di rete fatale su connessione PG
  | "RLS_CONTEXT_MISSING"        // 500 - tenantId assente/non-UUID con requireTenant: true
  | "RLS_ROLE_UNSAFE"            // 500 (startup fail) - Ruolo DB è SUPERUSER o ha BYPASSRLS
  | "TRANSACTION_ABORTED"        // 503 - Transazione interrotta da deadline, client disconnect o errore SQL
  | "TRANSACTION_NESTED"         // 500 - Tentativo di aprire una transazione dentro un'altra
  | "MIGRATION_CONFLICT"         // 500 (startup fail) - Checksum file diverso da schema_migrations
  | "MIGRATION_LOCK_TIMEOUT"     // 500 (startup fail) - Advisory lock non acquisito entro timeout
  | "MIGRATION_PARTIAL";         // 500 (startup fail) - Migrazione no-transaction fallita a metà
```

### 4.2 Contratti e Firme delle API Pubbliche

```ts
// --- @htmx-server/core (index.ts) ---
export interface SchemaLike<T> {
  safeParse(input: unknown):
    | { success: true; data: T }
    | { success: false; issues: ReadonlyArray<{ path: PropertyKey[]; message: string }> };
}

// --- @htmx-server/core/config ---
export interface ConfigFieldSpec<T> {
  readonly required?: boolean;
  readonly default?: T;
  readonly parse: (raw: string) => T; // Nessuna coercizione implicita ammessa
}
export function parseConfig<S extends Record<string, ConfigFieldSpec<unknown>>>(
  env: Record<string, string | undefined>,
  schema: S
): { readonly [K in keyof S]: ReturnType<S[K]["parse"]> };

// --- @htmx-server/core/node ---
export interface NodeBoundaryOptions {
  readonly allowedHosts: readonly string[];
  readonly maxHeaderSizeBytes?: number;   // default: 8192
  readonly headersTimeoutMs?: number;     // default: 10_000 (invariante < requestTimeoutMs)
  readonly keepAliveTimeoutMs?: number;   // default: 5_000
  readonly requestTimeoutMs?: number;     // default: 30_000
  readonly deadlineMs?: number;           // default: 15_000 (configurabile solo <= 15_000)
}
export function createNodeBoundary(
  app: import("express").Express,
  options: NodeBoundaryOptions
): import("node:http").Server;

// --- @htmx-server/core/http ---
export interface RequestContext<TSession = unknown> {
  readonly requestId: string;
  readonly signal: AbortSignal;
  readonly session: TSession | undefined;
  readonly tenantId: string | undefined;
  remainingMs(): number;
  setSession(session: TSession): void;   // Invocabile SOLO nello stadio 9 (afterBody)
  setTenantId(tenantId: string): void;   // Invocabile SOLO nello stadio 11 (middleware), single-write, UUID stretto
}
export function createRequestContextAccess<TSession = unknown>(): {
  get(): RequestContext<TSession>;
  tryGet(): RequestContext<TSession> | undefined;
};
export function parseInput<T>(schema: SchemaLike<T>, raw: unknown): T; // Lancia INPUT_INVALID (422)

// --- @htmx-server/core/security ---
export interface CsrfOptions {
  readonly secret: string | Uint8Array;
  readonly getSessionId?: (req: import("express").Request) => string | undefined;
  readonly cookieName?: string; // default: "__Host-csrf"
}
export function createCsrfProtection(options: CsrfOptions): {
  issueToken(req: import("express").Request, res: import("express").Response): string;
  middleware(): import("express").RequestHandler;
};
export interface RateLimitOptions {
  readonly windowMs: number;
  readonly maxRequests: number;
  readonly trustProxy?: boolean; // default: false
}
export function createIpRateLimiter(options: RateLimitOptions): import("express").RequestHandler;

// --- @htmx-server/core/routing ---
export type HttpMethod = "GET" | "POST" | "PUT" | "PATCH" | "DELETE";
export interface RouteDefinition<TMethod extends HttpMethod = HttpMethod> {
  readonly method: TMethod;
  readonly path: string;
  readonly htmx?: "required" | "optional" | "forbidden";
  readonly accepts?: TMethod extends "POST"
    ? readonly ("application/x-www-form-urlencoded" | "application/json")[]
    : readonly "application/x-www-form-urlencoded"[];
  readonly maxBodyBytes?: number;
  readonly deadlineMs?: number; // <= 15_000
  readonly afterBody?: readonly import("express").RequestHandler[];
  readonly middleware?: readonly import("express").RequestHandler[];
  readonly handler: import("express").RequestHandler;
}
export function route<M extends HttpMethod>(def: RouteDefinition<M>): RouteDefinition<M>;
export function mountRoutes(
  router: import("express").Router,
  routes: readonly RouteDefinition[],
  deps: {
    readonly csrf: ReturnType<typeof createCsrfProtection>;
    readonly logger: import("../logging/index.js").Logger;
  }
): void;

// --- @htmx-server/core/database/postgres ---
export interface OpenPostgresOptions {
  readonly connectionString: string;
  readonly multiTenant: boolean;
  readonly maxPoolSize?: number;          // default: 10
  readonly acquireTimeoutMs?: number;     // default: 5_000
  readonly rollbackTimeoutMs?: number;    // default: 2_000
}
export interface TransactionOptions {
  readonly readOnly?: boolean;
  readonly requireTenant?: boolean;       // default: true se multiTenant: true
  readonly tenantIdOverride?: string;     // Ammesso solo fuori da RequestContext HTTP (es. worker/CLI)
}
export function openPostgres(options: OpenPostgresOptions): Promise<PostgresDatabase>;

// --- @htmx-server/core/database/migrations ---
export interface MigrationOptions {
  readonly connectionString: string;      // Deve usare ruolo app_owner
  readonly directory: string;
  readonly lockTimeoutMs?: number;        // default: 60_000
}
export function runMigrations(options: MigrationOptions): Promise<{
  readonly applied: readonly string[];
  readonly skipped: readonly string[];
}>;
```

### 4.3 Logging e Redazione (`LOG-01..04`)
* Logger strutturato JSON compatibile con Pino (`info`, `warn`, `error`, `debug`, `child`).
* **Redazione obbligatoria (`LOG-04`):** Offusca (`[REDACTED]`) header `authorization`, `cookie`, `set-cookie`, `x-csrf-token`, `proxy-authorization`, campi body/query che matchano `/password|secret|token|csrf|api_?key|credential/i` e il valore di `tenantId` nei messaggi d'errore PostgreSQL. Conserva invece struttura di query e parametri non sensibili per diagnosticare errori 400/422.

### 4.4 Boundary Node, Framing e Catena Timeout (`FRAME-01..03`, `TARGET-01`, `LIMIT-02`)
* **`FRAME-01..03`:** Il boundary HTTP/1.1 rifiuta immediatamente (`400 Bad Request` e chiusura socket) richieste con: `Transfer-Encoding` e `Content-Length` contemporanei, `Content-Length` multipli con valori discordanti, `Host` mancante o duplicato, header con caratteri di controllo o `obs-fold`.
* **`TARGET-01`:** Rifiuta (`400 HTTP_TARGET_INVALID`) URI contenenti null byte (`%00`), sequenze di path traversal non normalizzate (`/../`), backslash (`\`) o URI assoluti su richieste origin-form.
* **`LIMIT-02` (Catena Timeout):**
  * Deadline cooperativa richiesta (`ABORT-01`): **15.000 ms** (configurabile *solo* verso il basso; riducibile nei test es. a `50 ms`).
  * `server.headersTimeout` Node: **10.000 ms**.
  * `server.keepAliveTimeout` Node: **5.000 ms**.
  * `server.requestTimeout` Node: **30.000 ms**.
  * Timeout client HTMX (`htmx.config.timeout`): **35.000 ms**.
  * Reverse proxy (Caddy/nginx): tutti i timeout `>=` ai corrispondenti valori Node.
  * *Invariante:* `15 s (deadline) < 30 s (Node request) < 35 s (HTMX client)`.

### 4.5 Pipeline della Richiesta, Sessioni e Tenant (`PIPE-01..02`, `ROUTE-01`, `ISO-03`)
Ogni richiesta attraversa stadi tracciati in `RequestState` (su `AsyncLocalStorage`). `assertPipelineOrder` verifica che ogni stadio trovi registrati i prerequisiti:

| Ordine | Stadio | Ambito | Garanzia / Controllo |
| :--- | :--- | :--- | :--- |
| **0** | Node Boundary (`node`) | Socket | Framing HTTP/1.1, target URI, timeout socket |
| **1** | `context` (`http`) | Globale | Crea `RequestContext` con `AbortController` collegato a `req`/`res` `close` prima di `finish` (`ABORT-02`) |
| **2** | `securityHeaders` (`security`) | Globale | Imposta CSP (`SEC-03`), `Referrer-Policy: same-origin` (`SEC-02`), `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Cross-Origin-Opener-Policy: same-origin` |
| **3** | `authority` & `htmx` (`http`/`htmx`) | Globale | Valida `Host` contro allowlist; parsa `HX-Request`, `HX-Boosted`, `HX-History-Restore-Request`, `HX-Target` (header duplicati → `400 HTTP_HEADERS_INVALID`) |
| **4** | `ipLimit` (`security`) | Globale | Rate limiter IP in memoria (mono-replica fino a store condiviso, `GATE-03`) |
| **5** | `stageGate` & `OPTIONS` (`routing`) | Route | Verifica esecuzione stadi 1–4; risponde `204 No Content` a `OPTIONS` |
| **6** | `htmxGuard` (`htmx`) | Route | Se `htmx: "required"` e `HX-Request !== "true"` → `400 HTMX_REQUIRED` |
| **7** | `deadline` (`http`) | Route | Avvia timer deadline (default 15 s) e espone `ctx.remainingMs()` (`ABORT-01`) |
| **8** | `bodyParser` (`http`) | Route | Verifica `Content-Type` contro `route.accepts` (`415 MEDIA_TYPE_UNSUPPORTED`). Valida limiti query string e parsa form (`PARSE-03`) o JSON (`PARSE-02`). Registra `bodyParsed` |
| **9** | `afterBody` (Consumer slot) | Route | Caricamento sessione applicativa (es. da cookie `HttpOnly` su PG) e chiamata a `ctx.setSession(...)`. Se lo store sessioni è irraggiungibile → `503 SESSION_STORE_UNAVAILABLE` |
| **10** | `originAndCsrf` (`security`) | Route | Su metodi mutanti (`POST`, `PUT`, `PATCH`, `DELETE`): verifica `ORIGIN-01` e `CSRF-02` (vincolato all'ID sessione se autenticata) |
| **11** | `middleware` (Consumer slot) | Route | Autorizzazione applicativa e chiamata unica a `ctx.setTenantId(uuid)` (validazione UUID stretta; chiamate fuori stadio 11 o ripetute → `500 PIPELINE_ORDER_INVALID`) |
| **12** | `handler` (Consumer) | Route | Verifica finale `assertPipelineOrder`, apre `db.transaction` (che legge `ctx.tenantId`), chiama `renderTsx` o risponde JSON bulk |
| **13** | `errorHandler` (`http`) | Globale | `coreErrorMapper`: mappa `CoreError` in Problem Details / HTML / JSON (per `api-json-v1`), fallback `text/plain` se il render fallisce |

### 4.6 Parsing dei Dati (`PARSE-01..04`)
* **Query string (`PARSE-03`):** Max **50 coppie**, max **8 KB** per valore. Superamento → `400 BODY_INVALID` / `414 HTTP_LIMIT_EXCEEDED`.
* **Form URL-Encoded (`PARSE-03`):** `application/x-www-form-urlencoded`, max **100 coppie**, max **8 KB** per valore. Superamento → `400 BODY_INVALID`.
* **JSON (`PARSE-02` — `api-json-v1`):** Ammesso **solo** su route `POST` che dichiarano `accepts: ["application/json"]` (`PARSE-04`).
  * Dimensione massima: **65.536 byte** (64 KB); profondità massima: **16**; nodi/elementi totali massimi: **2.000**.
  * Rifiuto ricorsivo delle chiavi `__proto__`, `constructor`, `prototype` (`400 BODY_INVALID`); tutti gli oggetti risultanti sono creati con `Object.create(null)`.
  * Rilevamento chiavi duplicate anche dopo decodifica delle escape unicode JSON (`\u0061` == `a`) → `400 BODY_INVALID`.
  * Il campo `_csrf` nel body JSON è **ignorato** e non può validare il CSRF.

### 4.7 Provenienza, CSRF e Security Headers (`SEC-02..03`, `ORIGIN-01`, `CSRF-02..05`)
* **CSP (`SEC-03`):**
  ```text
  default-src 'none'; script-src 'self'; script-src-attr 'none'; style-src 'self'; connect-src 'self'; img-src 'self'; form-action 'self'; base-uri 'none'; frame-ancestors 'none'
  ```
  Nessun `unsafe-inline` né `unsafe-eval`. Gli upload utente non devono essere serviti dallo stesso origin degli script.
* **`Referrer-Policy` (`SEC-02`):** `same-origin`.
* **Provenienza (`ORIGIN-01`):** Per richieste mutanti (`POST`, `PUT`, `PATCH`, `DELETE`), verifica l'header `Origin` contro l'origin atteso del server; se `Origin` è assente, verifica `Referer` (deve essere same-origin). Se entrambi assenti o non corrispondenti → `403 ORIGIN_INVALID`. Il controllo provenienza è **aggiuntivo**, non sostituisce il token CSRF.
* **Token CSRF (`CSRF-02`):**
  * Token legato alla sessione autenticata tramite `getSessionId(req)` (oppure double-submit HMAC firmato legato a cookie `HttpOnly` se pre-login).
  * Richieste HTMX (`HX-Request: true`) o `application/json`: token obbligatorio nell'header **`X-CSRF-Token`**.
  * Form standard (`application/x-www-form-urlencoded` senza `HX-Request`): token nel campo top-level **`_csrf`**.
  * Confronto sempre a tempo costante (`crypto.timingSafeEqual`). Mancanza o mismatch → `403 CSRF_INVALID`.
* **Rotazione CSRF su Login/Logout (`CSRF-05`):** Al cambio di privilegio (cambio ID sessione al login/logout), il token precedente diventa invalido. Poiché `hx-boost` non aggiorna `<head>`, login e logout via HTMX devono usare `redirectToLocal(res, url)` (`200 OK` con header `HX-Redirect`), forzando una navigazione completa che ricarica `<meta name="csrf-token">` e `<body hx-headers="...">`.

### 4.8 Runtime JSX, Escape, URL Policy e HTML Sicuro (`VIEW-01..06`, `ESC-01..03`, `ATTR-01`, `HX-04..06`)
* **Runtime JSX (`VIEW-03`):** Esporta `jsx`, `jsxs`, `Fragment` in `@htmx-server/core/jsx-runtime`. `JSX.Element` è `Html` (`string & { readonly __htmlBrand: unique symbol }`). Rendering **100% sincrono**, zero hook, zero componenti async, zero `dangerouslySetInnerHTML` (lancia `RENDER_FAILED`).
* **Escape (`ESC-01`):** Tutti i figli `string` e `number` e tutti i valori di attributo subiscono escape (`&`, `<`, `>`, `"`, `'`). `null`, `undefined`, `false` non emettono nulla; `true` emette attributo booleano. I nomi di tag e attributi devono rispettare `/^[a-zA-Z][a-zA-Z0-9:._-]*$/` (altrimenti `RENDER_FAILED`).
* **Controllo URL (`ESC-02`):** Su `href`, `src`, `action`, `formaction`, `poster`, `cite` e `hx-get/post/put/patch/delete`, il runtime rimuove caratteri di controllo e spazi iniziali, normalizza in minuscolo e ammette **solo** schemi `http:`, `https:`, `mailto:`, `tel:` o percorsi relativi (`/foo`, `./bar`, `#hash`, `?q=1`, escludendo protocol-relative `//evil.com` e `/\evil.com`). Qualsiasi altro schema (`javascript:`, `data:`, `vbscript:`) o protocol-relative lancia `UNSAFE_URL` (mappato a `500 INTERNAL_ERROR` verso il client).
* **HTML Grezzo (`ESC-03`):** L'unica API che converte una `string` arbitraria in `Html` è `trustedHtml()` in `@htmx-server/core/jsx/unsafe`. Bloccata via ESLint (`no-restricted-imports`) con allowlist vuota di default (nel consumer consentita solo nel modulo dedicato `SafeHtml.tsx` dopo sanificazione AST).
* **Rendering (`renderTsx`, `VIEW-01`, `VIEW-06`):**
  ```ts
  export interface TsxView {
    readonly status?: number;
    readonly cache?: "no-store" | "revalidate"; // default: "no-store"
    readonly document?: () => Html;
    readonly fragment: () => Html;
  }
  ```
  * Valuta `fragment()` se `HX-Request === "true"` e `HX-Boosted !== "true"` e `HX-History-Restore-Request !== "true"`; altrimenti valuta `document()` (preceduto da `<!DOCTYPE html>`). Se `document` serve ma non è definito → `400 HTMX_REQUIRED`.
  * L'intera stringa HTML viene generata in memoria **prima** di inviare status o header HTTP: qualsiasi eccezione produce una risposta di errore pulita, mai HTML troncato.
  * Imposta sempre `Vary: HX-Request` (unendolo a eventuali `Vary` esistenti) e `Cache-Control: no-store` (o `no-cache, must-revalidate` per `"revalidate"`).
* **Redirect Locali (`REDIR-02`):** `localUrl()` e `redirectToLocal(res, url)` accettano solo path relativi che iniziano con `/` (e non `//` né `/\`). Se `HX-Request === "true"`, `redirectToLocal` risponde `200` con header `HX-Redirect`; altrimenti `302 Found` con `Location`.
* **Direttive HTMX, Asset Vendored & Alpine (`ALPINE-01..02`, `ATTR-01`, `BULK-01`, `HX-06`):**
  * Solo `htmx.org` (`2.0.8`) e `@alpinejs/csp` copiati da `node_modules` in `client/vendor/` tramite `scripts/sync-assets.mjs`, che calcola l'hash SRI `sha384` e scrive `client/assets.lock.json`. `clientScriptAttributes()` legge `assets.lock.json` una volta in memoria all'avvio.
  * Nel markup JSX, i valori di `x-*` devono essere esclusivamente identificatori o property path (`/^[A-Za-z_$][\w$]*(\.[A-Za-z_$][\w$]*)*$/`), validati dall'helper `ident()`. Vietati `x-html`, `x-init`, `hx-on*`, `hx-vals`/`hx-headers` con `js:`.
  * La regola ESLint `@htmx-server/no-dynamic-directive-attrs` vieta espressioni dinamiche nei valori di `hx-*`, `x-*`, `data-hx-*` e limita lo spread `{...props}` su elementi intrinseci ai soli oggetti prodotti dagli helper del core (`xData`, `xOn`, `xBind`).
  * Operazioni bulk (`BULK-01`): componente Alpine `bulkSelection` invia `fetch` `POST` JSON con `X-CSRF-Token` letto da `<meta name="csrf-token">`, il server risponde `200 { affected: number }` o `422 { errors }`, il client emette un `CustomEvent` (es. `items-changed`) e la tabella HTMX si ricarica via `hx-trigger="items-changed from:body"`.

### 4.9 PostgreSQL, RLS, Cancellazione Query e Migrazioni (`DB-01..03`, `TX-01..03`, `ABORT-03`, `MIG-01..04`)
* **Verifica Ruolo all'Avvio (`DB-03`):** Se `multiTenant: true`, `openPostgres` interroga `pg_roles` per `current_user`. Se `rolsuper = true` oppure `rolbypassrls = true`, l'avvio fallisce immediatamente con `RLS_ROLE_UNSAFE`. Le tabelle di dominio devono essere create dal ruolo proprietario delle migrazioni (`app_owner`), diverso dal ruolo runtime (`app_runtime`).
* **Transazione e Contesto Tenant (`TX-01`, `TX-02`):**
  * Rifiuta transazioni annidate (`TRANSACTION_NESTED`) o con `signal.aborted === true` (`TRANSACTION_ABORTED`).
  * Se `multiTenant: true` e `requireTenant !== false`, legge `tenantId` dal `RequestContext` attivo (o da `tenantIdOverride` solo fuori contesto HTTP). Valida il formato UUID canonico (`^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$` case-insensitive, normalizzato lowercase); se assente o invalido lancia `RLS_CONTEXT_MISSING` prima di toccare il pool.
  * Esegue `BEGIN` (o `BEGIN READ ONLY`), poi `SELECT set_config('statement_timeout', $1, true)` (con `Math.max(1, ctx.remainingMs())`) e, se `tenantId` è presente, `SELECT set_config('app.current_tenant', $1, true)`. Mai usare `SET LOCAL` con concatenazione stringhe.
* **Policy RLS Fail-Closed (`TX-03`):**
  ```sql
  ALTER TABLE <tabella> ENABLE ROW LEVEL SECURITY;
  ALTER TABLE <tabella> FORCE ROW LEVEL SECURITY;
  CREATE POLICY tenant_isolation ON <tabella>
    USING (tenant_id = NULLIF(current_setting('app.current_tenant', true), '')::uuid)
    WITH CHECK (tenant_id = NULLIF(current_setting('app.current_tenant', true), '')::uuid);
  ```
* **Cancellazione Attiva Query (`ABORT-03`):**
  1. `statement_timeout` transazionale garantisce l'interruzione lato PG anche se Node è bloccato.
  2. Al trigger di `signal.abort` mentre una query è attiva, l'executor apre una connessione dedicata fuori pool ed esegue `SELECT pg_cancel_backend($1)` usando `client.processID`.
  3. **Barriera post-abort:** Dopo l'abort, qualsiasi chiamata successiva a `tx.query` rifiuta immediatamente con `TRANSACTION_ABORTED` senza toccare la rete.
  4. L'errore PG `57014` (`query_canceled`) viene mappato a `TRANSACTION_ABORTED`.
  5. **Gestione `ROLLBACK`:** Se `ROLLBACK` completa entro `rollbackTimeoutMs` (default **2.000 ms**), la connessione rientra nel pool; se va in timeout, fallisce o la cancellazione non è confermata, la connessione viene **distrutta** (`client.release(err)`) e mai riusata.
* **Migrazioni (`MIG-01..04`):**
  * Connessione diretta dedicata (mai tramite PgBouncer in transaction mode) con ruolo `app_owner` e session lock `pg_try_advisory_lock(key)` entro `lockTimeoutMs` (default **60.000 ms** → `MIGRATION_LOCK_TIMEOUT`).
  * Default: esecuzione transazionale (`BEGIN ... COMMIT` + insert in `schema_migrations`).
  * Intestazione `-- htmx-server:no-transaction`: esecuzione fuori transazione di **una sola istruzione idempotente** per file (es. `CREATE INDEX CONCURRENTLY IF NOT EXISTS`, `ALTER TYPE ... ADD VALUE IF NOT EXISTS`).
  * Se una migrazione `no-transaction` fallisce, viene registrata come `failed` e il runner lancia `MIGRATION_PARTIAL` bloccando l'avvio dell'app. Al riavvio successivo, in caso di `CREATE INDEX CONCURRENTLY`, il runner rimuove eventuali indici con `pg_index.indisvalid = false` (`DROP INDEX CONCURRENTLY IF EXISTS`) prima di ritentare.

---

## 5. Piano di Esecuzione TDAD & Matrice di Accettazione

L'agente deve eseguire i task in ordine strettamente sequenziale (0 → 7), chiudendo ogni **Gate** prima di procedere alla milestone successiva. Ogni task dipende esclusivamente da moduli già chiusi nei task precedenti.

### Riepilogo Gate di Qualità
* **`G-EXPRESS` (Fine Task 3):** Framing HTTP/1.1 raw socket, deadline/abort, body parser strict, CSRF/Origin, security headers, ispezione HTMX e ordine pipeline 1–13 verificati end-to-end.
* **`G-HTMX` (Fine Task 5):** `renderTsx` (`document` vs `fragment`, `Vary`), redirect locali (`HX-Redirect`), gestore errori `422` swap e flow completo verificati.
* **`G-ALPINE` (Fine Task 5):** Test Playwright su **Chromium, Firefox e WebKit**: zero violazioni CSP (`SEC-03`), `x-html`/`x-init` bloccano la CI, flusso bulk JSON (`BULK-01`) funzionante end-to-end.
* **`G-RLS` (Fine Task 6):** Test su **PostgreSQL reale** (Testcontainers Docker): isolamento tenant fail-closed UUID, verifica ruolo `RLS_ROLE_UNSAFE`, cancellation con `pg_sleep`, distruzione connessione su `ROLLBACK` fallito e recovery migrazioni.

---

### Task 0 — Foundation, Contratti Pubblici & Guardrails
* **Deliverable:** `package.json` (ESM, `exports` per tutti i subpath di `PKG-01`, `engines: { node: ">=24" }`), `tsconfig.json` (`strict: true`, `verbatimModuleSyntax: true`, `jsx: "react-jsx"`, `jsxImportSource: "@htmx-server/core"`), `src/errors.ts` (`ERROR-01`), `src/config/index.ts` (`parseConfig`), `src/internal/request-state.ts`, `src/internal/pipeline.ts`, `src/internal/uuid.ts`, regole ESLint (`no-restricted-imports` su `/jsx/unsafe` e `@htmx-server/no-dynamic-directive-attrs`), `scripts/trace.mjs`, `scripts/manifest.mjs`.
* **Test di Accettazione:**
  * `[CORE-AT-01]` Tutti i subpath dichiarati in `package.json` si risolvono e si importano senza side-effect né errori runtime.
  * `[CORE-AT-02]` Nessuna dipendenza diretta o transitiva da `react` o `react-dom`; il nucleo non-DB si importa senza `pg` installato.
  * `[CORE-AT-03]` Configurazione invalida (`parseConfig`) fallisce all'avvio con `CONFIG_INVALID` senza coercizioni implicite.
  * `[CORE-AT-60]` Test AST sui moduli in `src/` conferma il pieno rispetto della matrice dei confini di import (§3.2).
  * `[CORE-AT-89]` `scripts/trace.mjs` fallisce con exit code != 0 se un ID `[CORE-AT-xx]` della tabella non ha un test corrispondente nella suite.

### Task 1 — Logging, Node Boundary, Security Headers & Rate Limiter
* **Deliverable:** `src/logging/` (`createLogger`, `LOG-01..04`), `src/node/` (`createNodeBoundary`, `FRAME-01..03`, `TARGET-01`, `LIMIT-02`), `src/http/request-context.ts` (`createRequestContextAccess`), `src/http/problem.ts` (`HttpProblemError`, `coreErrorMapper`), `src/security/headers.ts` (`createSecurityHeaders`), `src/security/rate-limit.ts` (`createIpRateLimiter`).
* **Test di Accettazione:**
  * `[CORE-AT-04]` Il logger redige `Authorization`, `Cookie`, `X-CSRF-Token`, campi password/secret e `tenantId` nei messaggi SQL, mantenendo visibili i dettagli diagnostici non sensibili.
  * `[CORE-AT-05]` Raw socket: richieste con `Content-Length` duplicati o `Transfer-Encoding` + `Content-Length` ricevono `400` e chiusura immediata della connessione.
  * `[CORE-AT-06]` Raw socket: URI con null byte (`%00`), path traversal o backslash ricevono `400 HTTP_TARGET_INVALID`.
  * `[CORE-AT-10]` I timeout del server Node rispettano `headersTimeout` (10 s) < `requestTimeout` (30 s) e `keepAliveTimeout` (5 s).
  * `[CORE-AT-12]` `RequestContext` è isolato per richiesta tramite `AsyncLocalStorage`; nessuna contaminazione tra richieste concorrenti (`ISO-01`).
  * `[CORE-AT-47]` `coreErrorMapper` mappa ogni `CoreErrorCode` allo status HTTP corretto; se il rendering dell'errore fallisce, emette fallback `text/plain` sicuro senza stack trace.
  * `[CORE-AT-48]` `createSecurityHeaders` imposta CSP `SEC-03`, `Referrer-Policy: same-origin` (`SEC-02`), `X-Content-Type-Options: nosniff` e `frame-ancestors 'none'`.
  * `[CORE-AT-79]` Il limiter IP (`createIpRateLimiter`) restituisce `429 RATE_LIMITED` al superamento della soglia configurata per finestra temporale.
  * `[CORE-AT-81]` Gli header di security vengono applicati anche alle risposte di errore generate dai middleware successivi (400, 403, 422, 500).

### Task 2 — Deadline Cooperativa, Body Parsing Strict & Provenienza/CSRF
* **Deliverable:** `src/http/deadline.ts` (`createDeadline`, disconnessione client `ABORT-02`, `ctx.remainingMs()`), `src/http/body-parser/query.ts`, `src/http/body-parser/form.ts`, `src/http/body-parser/json.ts`, `src/http/parse-input.ts` (`parseInput`), `src/security/origin.ts` (`verifyOrigin`), `src/security/csrf.ts` (`createCsrfProtection`).
* **Test di Accettazione:**
  * `[CORE-AT-13]` Richieste `GET`/`HEAD`/`OPTIONS` non richiedono token CSRF; `POST`/`PUT`/`PATCH`/`DELETE` senza token ricevono `403 CSRF_INVALID`.
  * `[CORE-AT-14]` Richiesta mutante con `Origin` cross-origin (o senza `Origin` e con `Referer` cross-origin o assente) riceve `403 ORIGIN_INVALID` anche se il token CSRF è valido.
  * `[CORE-AT-15]` Richiesta `POST` HTMX (`HX-Request: true`) o `application/json` accetta il token **solo** nell'header `X-CSRF-Token` (un campo `_csrf` nel body JSON viene ignorato e fallisce con `403 CSRF_INVALID`).
  * `[CORE-AT-16]` Form tradizionale `application/x-www-form-urlencoded` (non HTMX) accetta il token nel campo top-level `_csrf`.
  * `[CORE-AT-38]` Il confronto dei token CSRF utilizza `crypto.timingSafeEqual` e gestisce lunghezze diverse senza eccezioni non catturate.
  * `[CORE-AT-49]` `parseJsonBody` accetta payload validi su route `POST` con `accepts: ["application/json"]`, imposta prototipo `null` su tutti gli oggetti e rifiuta payload > 65.536 byte, profondità > 16 o > 2.000 nodi con `400 BODY_INVALID`.
  * `[CORE-AT-55]` `createDeadline` imposta il budget default a `15_000 ms`; permette override solo verso valori inferiori e rifiuta valori `> 15_000 ms` con `CONFIG_INVALID`.
  * `[CORE-AT-56]` Alla scadenza della deadline, `ctx.signal.aborted` diventa `true` con `reason` `REQUEST_DEADLINE_EXCEEDED` e il server risponde `503` (se gli header non sono ancora stati inviati).
  * `[CORE-AT-67]` `parseJsonBody` rifiuta con `400 BODY_INVALID` oggetti con chiavi duplicate (anche se una chiave usa escape unicode es. `{"a":1,"\u0061":2}`) e chiavi `__proto__`, `constructor`, `prototype`.
  * `[CORE-AT-68]` `parseFormBody` rifiuta payload URL-encoded con > 100 coppie o valori > 8 KB con `400 BODY_INVALID`; `parseInput` mappa errori di validazione schema a `422 INPUT_INVALID`.
  * `[CORE-AT-75]` Se il client chiude prematuramente il socket prima di `finish`, `ctx.signal` va in abort con causa `client_disconnected` senza tentare di scrivere una risposta.
  * `[CORE-AT-78]` `ctx.remainingMs()` decresce monotonicamente fino a `0` al trascorrere del tempo della richiesta.
  * `[CORE-AT-112]` Query string con > 50 coppie o valori > 8 KB viene rifiutata con `400 BODY_INVALID` / `414 HTTP_LIMIT_EXCEEDED`.

### Task 3 — HTMX Context, Navigation & Routing Pipeline (Chiude `G-EXPRESS`)
* **Deliverable:** `src/htmx/` (`inspectHtmx`, `htmxGuard`, `selectHtmlRepresentation`, `normalizeLocalRedirect`, `redirectToLocal`, `localUrl`, `htmxConfigMeta`), `src/routing/` (`route`, `mountRoutes`, `PIPE-01` stadi 1–13, enforcement slot `setSession` nello stadio 9 e `setTenantId` single-write UUID nello stadio 11).
* **Test di Accettazione:**
  * `[CORE-AT-07]` `inspectHtmx` rileva correttamente `HX-Request`, `HX-Boosted`, `HX-History-Restore-Request` e `HX-Target`.
  * `[CORE-AT-08]` Header `HX-Request` o `HX-Target` duplicati nella richiesta causano `400 HTTP_HEADERS_INVALID`.
  * `[CORE-AT-09]` `htmxGuard()` su una route con `htmx: "required"` rifiuta richieste browser dirette senza `HX-Request: true` con `400 HTMX_REQUIRED`.
  * `[CORE-AT-32]` `localUrl()` e `redirectToLocal()` accettano percorsi `/app/items?p=1` e rifiutano `https://evil.com`, `//evil.com`, `/\evil.com` e `javascript:alert(1)` con `REDIRECT_INVALID`.
  * `[CORE-AT-33]` `redirectToLocal()` emette `200 OK` + header `HX-Redirect` se `HX-Request: true`, e `302 Found` + `Location` per navigazione standard.
  * `[CORE-AT-43]` `selectHtmlRepresentation` sceglie `fragment` per richieste HTMX standard, e `document` per navigazione diretta, `HX-Boosted: true` o `HX-History-Restore-Request: true`.
  * `[CORE-AT-50]` Richieste `OPTIONS` su route registrate rispondono `204 No Content` con gli header consentiti.
  * `[CORE-AT-52]` `mountRoutes` rifiuta la registrazione di `accepts: ["application/json"]` su metodi diversi da `POST` con `CONFIG_INVALID`.
  * `[CORE-AT-53]` Un `Content-Type` non dichiarato in `route.accepts` produce `415 MEDIA_TYPE_UNSUPPORTED`.
  * `[CORE-AT-54]` Una route non trovata passa al gestore `404` standard senza esporre dettagli interni.
  * `[CORE-AT-66]` `assertPipelineOrder` lancia `PIPELINE_ORDER_INVALID` se un handler viene eseguito saltando `context`, `securityHeaders` o `originAndCsrf`.
  * `[CORE-AT-80]` `htmxConfigMeta()` genera JSON valido per `<meta name="htmx-config">` includendo `timeout: 35000` e `responseHandling` per `swapErrorStatuses` (es. 422).
  * `[CORE-AT-100]` La pipeline completa esegue tutti gli stadi 1–13 nell'ordine normativo `PIPE-01`.
  * `[CORE-AT-113]` Chiamare `ctx.setTenantId` fuori dallo stadio 11 (`middleware`) o due volte nella stessa richiesta lancia `500 PIPELINE_ORDER_INVALID`; passare un `tenantId` non-UUID lancia `500 RLS_CONTEXT_MISSING`.

### Task 4 — Runtime JSX Server-Only, Alpine Helpers & Rendering
* **Deliverable:** `src/jsx/` (`jsx-runtime.ts`, `jsx-dev-runtime.ts`, `escape.ts`, `url-policy.ts`, `unsafe.ts`), `src/alpine/index.ts` (`ident`, `xData`, `xOn`, `xBind`), `src/http/render.ts` (`renderTsx`), `src/testing/assert-secure-html.ts` (`assertSecureHtml`).
* **Test di Accettazione:**
  * `[CORE-AT-11]` `jsx` / `jsxs` / `Fragment` producono stringhe con brand nominale `Html`; valori `null`, `undefined`, `false` sono omessi; `true` produce attributo booleano.
  * `[CORE-AT-23]` `renderTsx` imposta `Vary: HX-Request` (preservando eventuali valori `Vary` preesistenti) e `Cache-Control: no-store` di default.
  * `[CORE-AT-26]` `renderTsx` su navigazione diretta quando `view.document` è omesso lancia `400 HTMX_REQUIRED`.
  * `[CORE-AT-27]` `trustedHtml()` in `/jsx/unsafe` marca una stringa come `Html` senza escape; passare `dangerouslySetInnerHTML` a un elemento JSX lancia `RENDER_FAILED`.
  * `[CORE-AT-28]` `ident()` accetta identificatori e property path validi (`toggle`, `selection.count`) e rifiuta espressioni (`count + 1`, `alert(1)`, `'str'`).
  * `[CORE-AT-29]` Test `consumer-types` (`tsc --noEmit`): elementi JSX accettano attributi `x-on:click`, `x-bind:disabled`, `hx-get` e gli helper `xData`, `xOn`, `xBind` tipizzati.
  * `[CORE-AT-82]` Payload avversari (`<script>`, `" onclick="`, `'`, `&`) in figli e attributi sono escapati (`ESC-01`); nomi di tag/attributi invalidi lanciano `RENDER_FAILED`.
  * `[CORE-AT-83]` `assertSecureHtml` accetta output conforme e rifiuta `<script>` inline, `on*`, `hx-on*`, `x-html`, `x-init`, `hx-vals` con `js:` e `x-*` con espressioni non letterali.
  * `[CORE-AT-106]` Il runtime JSX rifiuta `javascript:`, `JaVaScRiPt:`, `java	script:`, `data:text/html,...` e URL protocol-relative (`//evil.com`, `/\evil.com`) in `href`, `src`, `action`, `formaction`, `hx-get/post/put/patch/delete` lanciando `UNSAFE_URL` (mappato a `500 INTERNAL_ERROR` verso il client).
  * `[CORE-AT-111]` `renderTsx` antepone `<!DOCTYPE html>` ai documenti; se un componente lancia un'eccezione a metà albero, non viene scritto alcun byte HTML parziale sulla risposta e scatta il error handler standard.

### Task 5 — Client Assets, Alpine CSP & E2E Multi-Browser (Chiude `G-HTMX`, `G-ALPINE`)
* **Deliverable:** `scripts/sync-assets.mjs` (copia `htmx.org` 2.0.8 e `@alpinejs/csp` da `node_modules` in `client/vendor/` e calcola SHA-384), `client/assets.lock.json`, `clientScriptAttributes()`, `client/components/bulk-selection.js` (`BULK-01`), app di riferimento `examples/public-app/` (con route `POST /api/customers/bulk-delete` e login/logout HTMX), suite Playwright su Chromium, Firefox e WebKit.
* **Test di Accettazione:**
  * `[CORE-AT-34]` ESLint fallisce se un file fuori dall'allowlist importa `@htmx-server/core/jsx/unsafe`.
  * `[CORE-AT-36]` `clientScriptAttributes()` legge `client/assets.lock.json` in memoria all'avvio ed emette `src` locale (`/vendor/...`) e attributo `integrity` `sha384-...` corrispondente.
  * `[CORE-AT-90]` *(Browser E2E - Chromium, Firefox, WebKit)* Pagina completa con HTMX 2.0.8 e `@alpinejs/csp` esegue interazioni UI senza alcuna violazione CSP (`securitypolicyviolation` listener = 0 eventi) né errori console.
  * `[CORE-AT-91]` `assertSecureHtml` e CI falliscono immediatamente se un componente introduce `x-html` o `x-init`.
  * `[CORE-AT-93]` *(Browser E2E)* Form con errore di validazione `422` esegue lo swap del frammento con i messaggi d'errore grazie a `htmxConfigMeta({ swapErrorStatuses: [422] })`.
  * `[CORE-AT-95]` *(Browser E2E)* Il componente Alpine `bulkSelection` seleziona righe, invia `POST /api/customers/bulk-delete` con `Content-Type: application/json` e header `X-CSRF-Token`, riceve `{ affected }`, emette `items-changed` e ricarica la tabella HTMX.
  * `[CORE-AT-96]` *(Browser E2E)* Navigazione con `hx-boost="true"` carica il frammento e aggiorna la history senza ricaricare gli script nel `<head>`.
  * `[CORE-AT-97]` *(Browser E2E)* History restore (`HX-History-Restore-Request: true`) riceve il `document` completo dal server.
  * `[CORE-AT-98]` *(Browser E2E)* Login/logout via HTMX con `redirectToLocal` forza il reload completo (`HX-Redirect`), rigenerando il token CSRF in `<meta name="csrf-token">` e permettendo le mutazioni successive (`CSRF-05`).
  * `[CORE-AT-110]` ESLint `@htmx-server/no-dynamic-directive-attrs` rifiuta `hx-get={dynamicUrl}`, `x-on:click={dynamicFn}` e spread non autorizzati `{...unknownProps}`.

### Task 6 — PostgreSQL, RLS Fail-Closed, Cancellazione Query & Migrazioni (Chiude `G-RLS`)
* **Deliverable:** `src/database/postgres/` (`executor.ts`, `transaction.ts`, `cancel.ts`, `role-check.ts`), `src/database/migrations/` (`runner.ts`, `modes.ts`, `recovery.ts`), `src/testing/assert-rls-enforced.ts`, `examples/session-postgres/` (pattern canonico di caricamento sessione su PG nello slot `afterBody` con gestione `SESSION_STORE_UNAVAILABLE`).
* **Test di Accettazione (su PostgreSQL reale via Testcontainers Docker):**
  * `[CORE-AT-17]` Un errore SQL o applicativo a metà di `db.transaction` esegue `ROLLBACK` annullando tutte le scritture precedenti della stessa transazione.
  * `[CORE-AT-18]` Il tentativo di aprire una transazione annidata (`tx` dentro `tx`) lancia `TRANSACTION_NESTED`.
  * `[CORE-AT-19]` Una transazione aperta con `readOnly: true` rifiuta qualsiasi `INSERT`/`UPDATE`/`DELETE` a livello PostgreSQL.
  * `[CORE-AT-20]` Quando il pool `pg` è saturo oltre `acquireTimeoutMs` o chiuso, `db.transaction` rifiuta con `DATABASE_UNAVAILABLE`.
  * `[CORE-AT-103]` Con `multiTenant: true`: `openPostgres` fallisce con `RLS_ROLE_UNSAFE` se il ruolo ha `SUPERUSER` o `BYPASSRLS`; a runtime, senza `tenantId` validato UUID (`requireTenant: true`) lancia `RLS_CONTEXT_MISSING`; query con `tenantId = A` non vedono né modificano righe di `tenantId = B` (`assertRlsEnforced`).
  * `[CORE-AT-104]` Una query lunga (`SELECT pg_sleep(5)`) eseguita con deadline di test `50 ms` viene cancellata attivamente (`pg_cancel_backend` / `statement_timeout`), esegue `ROLLBACK` e rifiuta con `TRANSACTION_ABORTED`; se il `ROLLBACK` fallisce o va in timeout, la connessione viene distrutta (`release(err)`) e non rientra nel pool.
  * `[CORE-AT-105]` Passare un `tenantId` contenente payload SQL injection (`'; DROP TABLE customers; --`) viene respinto dalla validazione UUID (`RLS_CONTEXT_MISSING`) prima del DB e, anche a livello executor, `set_config('app.current_tenant', $1, true)` usa esclusivamente parametri bind `$1`.
  * `[CORE-AT-107]` Una migrazione `-- htmx-server:no-transaction` con `CREATE INDEX CONCURRENTLY` che fallisce lascia stato `failed` e blocca l'avvio con `MIGRATION_PARTIAL`; al riavvio successivo il runner rimuove l'indice `INVALID` e completa la migrazione.
  * `[CORE-AT-108]` Due file di migrazione consecutivi (`ALTER TYPE ... ADD VALUE` in `no-transaction` seguito dal suo utilizzo in una migrazione successiva) vengono applicati correttamente in sequenza.
  * `[CORE-AT-109a]` Due processi runner avviati contemporaneamente competono sul session advisory lock: il secondo attende e scade con `MIGRATION_LOCK_TIMEOUT` allo scadere di `lockTimeoutMs`.
  * `[CORE-AT-109b]` Una migrazione modificata dopo l'applicazione (checksum diverso in `schema_migrations`) lancia `MIGRATION_CONFLICT` bloccando l'avvio.
  * `[CORE-AT-114]` Un errore di rete fatale su connessione PG viene mappato a `503 POSTGRES_CONNECTION_FAILED`; l'irraggiungibilità dello store sessioni in `afterBody` produce `503 SESSION_STORE_UNAVAILABLE`.

### Task 7 — Reverse Proxy, E2E Raw Socket & Release Gate (`CONF-04`)
* **Deliverable:** Configurazione di riferimento Caddy/nginx (`docs/proxy-reference/`), test raw socket E2E attraverso il proxy Docker reale, generazione finale di `compat/manifest.json` tramite `scripts/manifest.mjs` (`CONF-04`).
* **Test di Accettazione:**
  * `[CORE-AT-24]` Attraverso il reverse proxy reale (HTTP/2 → HTTP/1.1), richieste malformate (CL duplicato, CL+TE) vengono respinte e gli header `Origin`, `Referer` e `Referrer-Policy: same-origin` restano intatti.
  * `[CORE-AT-25]` Le risposte HTML dinamiche servite attraverso il proxy non vengono compresse (`Content-Encoding` assente) e rispettano i timeout `>= LIMIT-02`.
  * `[CORE-AT-46]` Test di carico con richieste concorrenti multi-tenant verificano assenza di leak tra connessioni del pool e rispetto della deadline cooperativa.
  * `[CORE-AT-63]` `npm run build && npm run typecheck && npm run lint && node scripts/trace.mjs && npm test` passa con zero errori e genera `compat/manifest.json` valido.

---

## 6. Decisioni Rimandate Post-v2.0 (Fuori Scope Primo Rilascio)

Le seguenti funzionalità sono esplicitamente escluse dalla v2.0 e non devono essere implementate dall'agente salvo apertura di un task dedicato:
1. **Multi-replica / Store condiviso (`GATE-03`):** Rate limiter e session store in memoria vincolano il deploy v2.0 a **1 replica**. L'adozione di PostgreSQL/Redis come store condiviso per il limiter è rimandata.
2. **HTML ricco inserito dagli utenti:** Richiederà una pipeline separata di parsing AST server-side con allowlist stretta (rimozione totale di `hx-*`, `x-*`, `on*`, `style`) e tipo nominale `SafeHtml` come unico consumer in allowlist di `trustedHtml()`.
3. **Profili Upload Multipart e Download/Streaming > 15 s:** Richiedono origin separato per gli asset caricati (`SEC-03`) e job asincroni o profili di streaming dedicati fuori dal budget standard di 15 s.
4. **Compatibilità HTMX 4 (`secure-browser-v2`):** La baseline v2.0 fissa HTMX `2.0.8`.
