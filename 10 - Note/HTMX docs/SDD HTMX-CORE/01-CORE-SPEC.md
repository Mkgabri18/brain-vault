---
title: "HTMX Server v2.0 — Core API Specification"
aliases: ["01-CORE-SPEC", "HTMX Server Core Spec"]
tags: ["typescript", "nodejs", "backend", "database", "documentation"]
area: "architecture"
status: "in-progress"
created: 2026-10-02
updated: 2026-11-29
---

# HTMX Server v2.0 — Core API Specification

* Versione documento: 2.0.0-draft.8
* Stato: Accettato con requisiti provvisori (§32)
* Data di accettazione baseline: 2026-10-02; revisione draft.8: 2026-10-13
* Package: @htmx-server/core
* Profili: secure-browser-v1, api-json-v1 (ATTIVO, solo per client web via Alpine)
* Linguaggio: TypeScript strict
* Integrazione HTTP: Express 5
* Runtime: Node.js LTS (engines >= 24; matrice nel manifest)
* Rendering: runtime JSX server-only del core (`@htmx-server/core/jsx-runtime`). **React non è usato.**
* Persistenza: PostgreSQL tramite `pg`
* Client browser: HTMX 2.0.8; Alpine.js CSP Build (ALPINE-01)
* Client supportati: solo browser web
* Documenti correlati: [[02-ARCHITECTURE-DESIGN|02-ARCHITECTURE-DESIGN.md]] (non normativo); [[03-FUTURE-NOTES|03-FUTURE-NOTES.md]] (non normativo)

Novità di draft.8 (AMD-28…AMD-35, dettaglio in §33):
deadline unificata a 15 s; tenant impostato con `set_config` parametrizzato; RLS fail-closed
con policy di riferimento, FORCE RLS e ruolo non proprietario; cancellazione query e ROLLBACK
specificati; migrazioni non transazionali; runtime JSX proprio al posto di React; operazioni bulk
via Alpine; riformulazione delle garanzie anti-XSS; catalogo errori riallineato.

## 1. Scopo e autorità del documento

Questo documento è la specifica normativa della libreria `@htmx-server/core`
e sostituisce draft.1–draft.7. Le firme pubbliche sono definite solo qui; gli altri
documenti citano gli ID.

**Nota di completezza.** Le sezioni marcate **[DA REINTEGRARE da draft.7]** contengono requisiti
non modificati da draft.8 il cui testo va riportato integralmente prima di passare a Verified.
Finché mancano, `scripts/trace.mjs` DEVE segnalarle come errore.

Il documento definisce: confini, contratti pubblici, isolamento, profilo HTTP/HTMX, sicurezza,
pipeline, errori, rendering JSX e persistenza PostgreSQL, responsabilità, deployment, accettazione.
Non definisce regole di business, ruoli applicativi o un modello universale di tenant.

La presenza di un requisito o di un test non prova che sia implementato o verificato.
Le affermazioni marcate **[da verificare]** dipendono da comportamenti di terze parti non ancora
confermati da test nel progetto.

## 2. Linguaggio normativo e lifecycle dei requisiti

### 2.1 Termini
DEVE, NON DEVE, DOVREBBE, PUÒ secondo l'uso consueto.

### 2.2 Responsabili
CORE (libreria), APP (consumer, componenti JSX, adapter, build), DEPLOY (Node, proxy, TLS,
database, distribuzione). Un gruppo con più responsabili richiede le evidenze di ciascuno.

### 2.3 Stati
Proposed, Accepted, Implemented, Verified, Deprecated. Le modifiche di draft.8 sono Accepted
con le riserve dei gate di §32.

### 2.4 Tracciabilità
Ogni requisito implementato ha: ID, responsabile, precondizioni, comportamento positivo e di errore,
enforcement, test, limitazioni note. Le deroghe riportano motivazione, rischio residuo,
responsabile e condizione di revisione.

## 3. Livelli di conformità

### CONF-01 — Core-conformant
Implementa i contratti core, supera i test, dichiara moduli e adapter, pubblica API e manifest.
La conformità del nucleo è verificabile senza installare `pg`.

### CONF-02 — Application-conformant
Usa una release core conforme, rispetta i contratti di composizione, verifica componenti JSX,
browser e session adapter, implementa le proprie policy RLS (TX-03), supera i test applicativi.

### CONF-03 — Deployment-conformant
Distribuisce una build conforme, verifica Node, proxy, TLS e ruoli database (DB-03),
protegge asset, database e secrets, supera i test end-to-end.

### CONF-04 — Dichiarazione di conformità
[DA REINTEGRARE da draft.7]

## 4. Obiettivi e non-obiettivi

### SCOPE-01 — Libreria indipendente dal dominio
Applicazioni server-rendered con HTMX e JSX; single o multi-tenant; con o senza autenticazione.
Il profilo `api-json-v1` serve solo alle mutazioni massive originate dal client web tramite
componenti Alpine (BULK-01).

### SCOPE-02 — Non-obiettivi
Nessun lifecycle proprietario, ORM, decorator, Router esteso o query builder.
Nessuna dipendenza da React.

### SCOPE-03 — Proprietà applicative
Identità, ruoli, query di business, policy RLS, ciclo di vita dei dati.

## 5. Threat model

### THREAT-01 — Minacce considerate

| Minaccia | Controlli previsti |
|---|---|
| Sito cross-origin malevolo | CSRF, provenienza, cookie, policy browser |
| Utente autenticato malevolo | Validazione, policy applicative, RLS PostgreSQL (TX-03) |
| Header o URL manipolati | Parsing rigoroso, controlli end-to-end |
| Testo o valori di attributo non escapati | Escape predefinito del runtime JSX (ESC-01) |
| Dati utente che pilotano HTMX o Alpine | Regola ATTR-01, lint, `assertSecureHtml` (HX-06) |
| URL con schema pericoloso | Blocco nel runtime JSX (ESC-02) |
| Consumo eccessivo di risorse | Limiti, deadline, cancellazione query, rate limiting |

L'escape di JSX **non** protegge dal significato di un attributo. Un valore escapato
correttamente in `hx-get`, `hx-vals`, `x-data` o `x-on:*` può comunque attivare un comportamento
malevolo se proviene da dati utente. Questi casi sono coperti da ATTR-01, non da ESC-01.

## 6. Confini e modello di isolamento

### ISO-01 — Isolamento delle richieste
Contesto distinto per richiesta. Nessun singleton con identità o transazioni aperte.

### ISO-02 — Contesto opaco
Il core non interpreta ruoli o identità. Il tenant ID è trattato come stringa opaca
e passato a PostgreSQL solo come parametro bind (TX-02).

### ISO-03 — Isolamento dati
Lo scope è imposto da tre livelli, tutti obbligatori per un'applicazione multi-tenant:

1. RLS PostgreSQL con le condizioni di TX-03 e DB-03 (barriera a livello database);
2. policy di autorizzazione applicative;
3. repository scoped.

L'RLS protegge dall'omissione di un predicato `WHERE` **solo se** valgono tutte queste condizioni:
la tabella ha `FORCE ROW LEVEL SECURITY`, il ruolo applicativo non è proprietario, non è
superuser e non ha `BYPASSRLS`, la policy è fail-closed come in TX-03. In caso contrario
l'RLS viene ignorata in silenzio.

### ISO-04 — Cleanup
Connessioni, transazioni, timer e stream hanno lifecycle esplicito legato ad `AbortSignal` (ABORT-03).

## 7. Package, subpath e compatibilità

### PKG-01 — Export

| Subpath | Contenuto |
|---|---|
| `@htmx-server/core` | Errori e tipi fondamentali |
| `/config` | Configurazione validata |
| `/logging` | Logger e serializzazione sicura |
| `/node` | Boundary HTTP/1.1 e configurazione server |
| `/http` | Contesto, deadline, parser (form, JSON), `renderTsx` |
| `/htmx` | Header HTMX, redirect, asset client, `htmxConfigMeta` |
| `/alpine` | Helper tipizzati per attributi Alpine (ALPINE-02) |
| `/jsx-runtime`, `/jsx-dev-runtime` | Runtime JSX server-only (VIEW-03) |
| `/jsx/unsafe` | `trustedHtml()`: unico punto di emissione HTML grezzo (ESC-03) |
| `/security` | CSRF, provenienza, limiter |
| `/database/postgres` | Executor PostgreSQL con RLS e cancellazione |
| `/database/migrations` | Runner migrazioni |
| `/routing` | Descrittori di route |
| `/testing` | `assertSecureHtml`, `assertPipelineOrder`, verifica RLS |

### PKG-02 — Dipendenze
`express` ^5 è peer dependency obbligatoria. `pg`, `zod` e `parse5` sono opzionali.
`react` e `react-dom` **non** sono dipendenze.

## 8. Errori fondamentali e configurazione

### ERROR-01 — Catalogo

```ts
export type CoreErrorCode =
  | "CONFIG_INVALID"
  | "INPUT_INVALID"
  | "BODY_INVALID"
  | "REQUEST_CONTEXT_MISSING"
  | "HTTP_HEADERS_INVALID"
  | "HTTP_TARGET_INVALID"
  | "HTTP_LIMIT_EXCEEDED"
  | "MEDIA_TYPE_UNSUPPORTED"
  | "HTMX_REQUIRED"
  | "CSRF_INVALID"
  | "SESSION_STORE_UNAVAILABLE"
  | "REDIRECT_INVALID"
  | "PIPELINE_ORDER_INVALID"
  | "RATE_LIMITED"
  | "RENDER_FAILED"
  | "UNSAFE_URL"
  | "REQUEST_DEADLINE_EXCEEDED"
  | "DATABASE_UNAVAILABLE"
  | "POSTGRES_CONNECTION_FAILED"
  | "RLS_CONTEXT_MISSING"
  | "RLS_ROLE_UNSAFE"
  | "TRANSACTION_ABORTED"
  | "TRANSACTION_NESTED"
  | "MIGRATION_CONFLICT"
  | "MIGRATION_LOCK_TIMEOUT"
  | "MIGRATION_PARTIAL";
```

| Codice | Stato HTTP | Origine |
|---|---|---|
| `INPUT_INVALID` | 422 | `parseInput` |
| `BODY_INVALID` | 400 | PARSE-02, PARSE-03 |
| `HTMX_REQUIRED` | 400 | VIEW-06, route `htmx: "required"` |
| `UNSAFE_URL` | 500 (`INTERNAL_ERROR` al client) | ESC-02 |
| `REQUEST_DEADLINE_EXCEEDED` | 503 | ABORT-01 |
| `DATABASE_UNAVAILABLE` | 503 | pool esaurito o chiuso (sostituisce `DATABASE_BUSY`/`DATABASE_CLOSED`) |
| `RLS_CONTEXT_MISSING` | 500 | TX-02 |
| `RLS_ROLE_UNSAFE` | avvio fallito | DB-03 |
| `TRANSACTION_ABORTED` | 503 | TX-01, ABORT-03 |
| `TRANSACTION_NESTED` | 500 | TX-01 |
| `MIGRATION_PARTIAL` | avvio fallito | MIG-04 |

### CFG-01 — Parsing
Validazione schema-agnostic tramite `SchemaLike<T>`, senza coercizioni implicite.

## 9. Logging e diagnostica

### LOG-01 — [DA REINTEGRARE da draft.7]

### LOG-04 — Redazione
Vengono redatti header sensibili, token, credenziali e tenant ID nei messaggi d'errore SQL.
Query e body sono conservati se non contengono chiavi sensibili, per consentire l'audit.

## 10. Request context

### CTX-01 — API
Contesto basato su `AbortSignal`. Il segnale si attiva per: deadline (ABORT-01), disconnessione
del client prima di `finish` (ABORT-02), shutdown del server.

## 11. Composizione Express e Node

### ROUTE-01 — Descrittori e montaggio

```ts
export type RouteMediaType =
  | "application/x-www-form-urlencoded"
  | "application/json"; // solo api-json-v1, solo POST
```

`application/json` è ammesso solo su route `POST` che lo dichiarano in `accepts` (PARSE-04).

### PIPE-01, PIPE-02 — Ordine della pipeline
[DA REINTEGRARE da draft.7]. Ordine di riferimento: framing → context → security headers →
authority/htmx → limiter IP → gate di stadi → OPTIONS 204 → `htmx: "required"` → body parser →
deadline → sessione → provenienza/CSRF → middleware consumer (tenant) → handler.

### FRAME-01..03, TARGET-01 — Boundary Node
[DA REINTEGRARE da draft.7]

## 12. [DA REINTEGRARE da draft.7]

## 13. Limiti, metodi e parsing

### LIMIT-02 — Catena dei timeout
Valori normativi:

| Timeout | Valore |
|---|---|
| Deadline cooperativa della richiesta (ABORT-01) | **15 s** |
| `server.requestTimeout` Node | 30 s |
| `server.headersTimeout` Node | 10 s |
| `server.keepAliveTimeout` Node | 5 s |
| Timeout client htmx (`htmx.config.timeout`) | 35 s |
| Timeout proxy | ≥ i corrispondenti valori Node |

Vincolo: deadline 15 s < request 30 s < client 35 s. Il valore della deadline è configurabile
solo verso il basso. Nei test PUÒ essere ridotto (es. 50 ms) tramite opzione esplicita.

### PARSE-01 — API
Parser selezionati in base a `accepts` della route.

### PARSE-02 — JSON (api-json-v1)
Accettato solo se la route dichiara `accepts: ["application/json"]` e il metodo è `POST`.

* Rifiuto ricorsivo delle chiavi `__proto__`, `constructor`, `prototype`; gli oggetti risultanti
  hanno prototipo `null`.
* Limiti: 65.536 byte, profondità 16, 2.000 chiavi/elementi totali.
* Chiavi duplicate (confrontate dopo la decodifica delle escape JSON) → 400 `BODY_INVALID`.
* Il body JSON NON DEVE contenere il token CSRF (CSRF-02); un campo `_csrf` viene ignorato,
  non usato come token.

### PARSE-03 — Form e query
Massimo 50 coppie in query, 100 in form, 8 KB per valore. Superamento → 400 `BODY_INVALID`
(form) o 414/400 (query) secondo FRAME.

### PARSE-04 — Operazioni massive
Le operazioni massive NON DEVONO usare `DELETE` né la query string. Usano `POST` su un endpoint
dedicato (es. `/api/items/bulk-delete`) con `accepts: ["application/json"]` e sono invocate
da un componente Alpine (BULK-01).

## 14. [DA REINTEGRARE da draft.7]

## 15. HTMX e client side (Alpine.js)

### ALPINE-01 — Profilo Alpine.js (CSP Build)
* Si usa solo `@alpinejs/csp`, versione fissata in `client/assets.lock.json` con SRI.
* Ogni comportamento è registrato con `Alpine.data(name, factory)` in file JS statici serviti
  da `'self'`. Nessuno script inline.
* I valori delle direttive nel markup DEVONO essere **identificatori o percorsi di proprietà**
  (es. `toggle`, `open`, `selection.count`). La policy del progetto vieta espressioni, chiamate
  con argomenti, operatori e letterali, anche se la build CSP di Alpine ne accetta un
  sottoinsieme **[da verificare per la versione fissata]**.
* `x-html` è vietato. Anche `x-init` è vietato perché esegue codice all'inizializzazione:
  la logica di avvio va in `init()` del componente registrato.
* La build CSP non usa `eval()`/`new Function()` ed è quindi compatibile con SEC-03
  **[da verificare in G-ALPINE]**. Questo non rende sicuri i valori delle direttive: vedi ATTR-01.

### ALPINE-02 — Sintassi Alpine in JSX
JSX non accetta `@` e `:` come prefisso. Nei componenti si usano solo le forme estese:

| Alpine (HTML) | JSX |
|---|---|
| `@click="toggle"` | `x-on:click="toggle"` |
| `@submit.prevent="save"` | `x-on:submit.prevent="save"` |
| `:class="classes"` | `x-bind:class="classes"` |
| `:disabled="busy"` | `x-bind:disabled="busy"` |
| `x-data="dropdown"` | `x-data="dropdown"` |

Il modulo `/alpine` fornisce helper tipizzati che restituiscono oggetti da spargere, utili quando
il nome dell'attributo è costruito dal codice:

```ts
export type AlpineIdent = string & { readonly __alpineIdent: unique symbol };
export declare function ident<const S extends string>(name: S): AlpineIdent; // valida /^[A-Za-z_$][\w$]*(\.[A-Za-z_$][\w$]*)*$/
export declare function xData(component: AlpineIdent): { "x-data": string };
export declare function xOn(event: string, handler: AlpineIdent, modifiers?: readonly string[]): Record<`x-on:${string}`, string>;
export declare function xBind(attr: string, prop: AlpineIdent): Record<`x-bind:${string}`, string>;
```

Il runtime JSX tipizza `x-*` e `hx-*` con chiavi template literal (`` `x-on:${string}` ``,
`` `hx-${string}` ``). La resa dei nomi con `:` dipende dal supporto TypeScript ai nomi di
attributo con namespace **[da verificare in `test/consumer-types`]**; se non regge, gli helper
diventano la forma obbligatoria.

### BULK-01 — Operazioni massive dal client
htmx non serializza body JSON senza estensioni. Le operazioni massive sono implementate così:

1. un componente Alpine registrato (es. `bulkSelection`) mantiene la selezione degli ID;
2. l'invio usa `fetch(url, { method: "POST", credentials: "same-origin", headers: { "Content-Type": "application/json", "X-CSRF-Token": token }, body: JSON.stringify({ ids }) })`;
3. il token si legge da `<meta name="csrf-token">`, mai da un attributo interpolato in un'espressione;
4. il server risponde `200` JSON `{ "affected": n }` oppure `422` con `{ errors: [{ path, code }] }`;
5. al successo il componente emette un evento DOM (es. `items-changed`) e la tabella si ricarica
   con `hx-trigger="items-changed from:body"`;
6. CSP: `connect-src 'self'`.

L'estensione htmx `json-enc` non è usata.

### HX-04 — Configurazione browser
Configurazione HTMX iniettata con `<meta name="htmx-config">` generato da `htmxConfigMeta()`,
incluse le regole `responseHandling` per `swapErrorStatuses`.

### ATTR-01 — Attributi che pilotano il comportamento
Valgono per `hx-*`, `x-*`, `data-hx-*`:

* i valori DEVONO essere letterali scritti dallo sviluppatore o prodotti da helper del core
  (`ident`, `localUrl`, `htmxConfigMeta`);
* `hx-get/post/put/patch/delete` DEVONO essere percorsi locali (`/...`, non `//`) prodotti
  da `localUrl()`;
* `hx-vals`, `hx-headers`, `hx-on*` con prefisso `js:` sono vietati; `hx-on*` è vietato del tutto
  (incompatibile con SEC-03);
* lo spread `{...obj}` su elementi intrinseci è ammesso solo con oggetti restituiti da helper del core;
* enforcement: regola ESLint `@htmx-server/no-dynamic-directive-attrs` (APP) e `assertSecureHtml` (CORE).

### HX-05 — [DA REINTEGRARE da draft.7]

### HX-06 — Validazione HTML (`assertSecureHtml`)
Sull'HTML finale (documento o frammento) rifiuta:
* `<script>` senza `src` o con `src` non in allowlist;
* attributi `on*`, `hx-on*`, `x-html`, `x-init`;
* URL con schema diverso da `http`, `https`, `mailto`, `tel` o relativo in `href`, `src`,
  `action`, `formaction`, `hx-get/post/put/patch/delete`;
* `hx-*` con URL non locale;
* valori `x-*` che non rispettano la grammatica di ALPINE-01;
* `hx-vals`/`hx-headers` con prefisso `js:`.

Il controllo è un'asserzione di test: non sostituisce ATTR-01 né il lint.

## 16. Rendering e cache (JSX)

### VIEW-01 — API

```ts
import type { Request, Response } from "express";
import type { Html } from "@htmx-server/core/jsx-runtime";

export interface TsxView {
  readonly status?: number;
  readonly cache?: "no-store" | "revalidate";
  readonly document?: () => Html;
  readonly fragment: () => Html;
}

export declare function renderTsx(req: Request, res: Response, view: TsxView): void;
```

`document` e `fragment` sono funzioni: si valuta solo il ramo selezionato.

### VIEW-03 — Runtime JSX server-only
* Il core fornisce `jsx`, `jsxs`, `Fragment` in `/jsx-runtime`. Il consumer configura
  `"jsx": "react-jsx"` e `"jsxImportSource": "@htmx-server/core"`.
* `JSX.Element` è `Html`, una stringa con brand nominale. Il rendering è **sincrono**:
  niente stream, niente componenti async, niente hook, niente idratazione.
  I dati si caricano nell'handler prima del rendering.
* Componenti organizzati in vertical slice dal consumer.

### ESC-01 — Escape predefinito
* Ogni figlio `string`/`number` è escapato (`& < > " '`). Ogni valore di attributo è escapato
  e racchiuso tra doppi apici.
* Solo i valori di tipo `Html` (prodotti dal runtime stesso o da `trustedHtml`, ESC-03) sono inseriti
  senza escape.
* `null`, `undefined`, `false` non producono output; `true` produce un attributo booleano.
* L'escape garantisce che il dato resti testo o valore di attributo. **Non** garantisce che il
  valore sia sicuro per la semantica dell'attributo: per questo valgono ESC-02 e ATTR-01.
* Nomi di attributi e tag sono validati (`/^[a-zA-Z][a-zA-Z0-9:._-]*$/`); un nome non valido → `RENDER_FAILED`.

### ESC-02 — Attributi URL
Il runtime verifica `href`, `src`, `action`, `formaction`, `poster`, `cite` e `hx-get/post/put/patch/delete`.
Gli schemi ammessi sono `http`, `https`, `mailto`, `tel` e i percorsi relativi, dopo la rimozione di
spazi e caratteri di controllo e la normalizzazione delle maiuscole. In ogni altro caso
il runtime lancia `UNSAFE_URL`.

### ESC-03 — HTML grezzo nominale
* L'unica funzione che produce `Html` da una stringa arbitraria è `trustedHtml()` in `/jsx/unsafe`.
* La regola ESLint `no-restricted-imports` vieta `/jsx/unsafe` ovunque, tranne nei file elencati
  nell'allowlist del consumer (previsto: il solo modulo `SafeHtml`, vedi 03-FUTURE-NOTES §B).
* Il test CORE-AT-34 verifica che l'allowlist non sia stata estesa senza revisione.
* Non esiste `dangerouslySetInnerHTML`: il runtime rifiuta la prop con `RENDER_FAILED`.

### VIEW-06 — `renderTsx`
* Seleziona `document` per navigazione diretta, history restore o richiesta boosted; altrimenti `fragment`.
* Se serve `document` ma non è fornito → 400 `HTMX_REQUIRED`.
* Il documento è preceduto da `<!DOCTYPE html>`.
* Il rendering avviene completamente prima di scrivere gli header: un'eccezione produce la
  risposta d'errore standard, mai HTML parziale.
* Imposta `Cache-Control` e unisce `Vary: HX-Request` agli altri valori.

## 17. [DA REINTEGRARE da draft.7]

## 18. Security header e cookie

### SEC-02 — Referrer-Policy
[DA REINTEGRARE da draft.7] (`same-origin`).

### SEC-03 — CSP
Produzione: `default-src 'none'; script-src 'self'; script-src-attr 'none'; style-src 'self'; connect-src 'self'; img-src 'self'; form-action 'self'; base-uri 'none'; frame-ancestors 'none'`.
Senza `unsafe-eval` né `unsafe-inline`. Gli upload di utenti non sono serviti dall'origine degli script.

## 19. Provenienza e CSRF

### ORIGIN-01 — [DA REINTEGRARE da draft.7]
Origin se presente, altrimenti Referer same-origin; il token CSRF resta sempre obbligatorio.

### CSRF-02 — Sorgenti del token
* Header `X-CSRF-Token`: obbligatorio per `application/json` e per le richieste HTMX.
* Campo top-level `_csrf`: solo per `application/x-www-form-urlencoded`.
* Nel body JSON il token non è mai accettato.

### CSRF-05 — [DA REINTEGRARE da draft.7]

## 20–23. [DA REINTEGRARE da draft.7]

## 24. Disconnessioni e deadline

### ABORT-01 — Deadline
`createDeadline({ budgetMs: 15_000 })`. Alla scadenza il segnale del contesto va in abort con
causa `REQUEST_DEADLINE_EXCEEDED`. Se la risposta non è iniziata, si risponde 503.

### ABORT-02 — Disconnessione
La chiusura della connessione prima di `finish` mette il segnale in abort con causa
`client_disconnected`; nessuna risposta viene scritta.

### ABORT-03 — Cancellazione delle query PostgreSQL
`pg` non accetta un `AbortSignal`. L'executor implementa la cancellazione così:

1. **Limite lato server.** All'apertura di ogni transazione esegue
   `SELECT set_config('statement_timeout', $1, true)` con il tempo residuo della deadline
   (minimo 1 ms). Se il processo Node non risponde, PostgreSQL interrompe comunque la query.
2. **Cancellazione attiva.** Su abort del segnale, se una query è in corso sulla connessione,
   l'executor apre una connessione separata (fuori dal pool applicativo) e invia
   `SELECT pg_cancel_backend($1)` con il PID del backend (`client.processID`)
   **[da verificare con la versione di `pg` fissata]**.
3. **Barriera.** Dopo l'abort l'executor non invia più query applicative su quella connessione:
   ogni chiamata successiva a `tx.query` rifiuta con `TRANSACTION_ABORTED`. In questo modo
   una cancellazione in ritardo non può colpire una query diversa.
4. La query in corso termina con SQLSTATE `57014`, che l'executor mappa a `TRANSACTION_ABORTED`
   con la causa originale (deadline o disconnessione).

Comportamento del ROLLBACK:

| Caso | Azione |
|---|---|
| `ROLLBACK` completato entro 2 s | La connessione torna al pool |
| `ROLLBACK` fallito, in timeout o con connessione in stato sconosciuto | La connessione viene **distrutta** (`release(err)`), mai riusata |
| Cancellazione non riuscita (connessione di cancel non disponibile) | Fa fede `statement_timeout`; la connessione viene distrutta al termine |
| Errore fatale di rete durante la transazione | Connessione distrutta; `POSTGRES_CONNECTION_FAILED` |

In tutti i casi la promise di `transaction()` rifiuta e nessun `COMMIT` viene inviato dopo l'abort.

## 25. PostgreSQL executor, RLS e transazioni

### DB-01 — API

```ts
export interface PostgresExecutor {
  query<T>(sql: string, parameters?: readonly unknown[]): Promise<readonly T[]>;
}

export interface TransactionExecutor extends PostgresExecutor {
  readonly kind: "transaction";
  readonly signal: AbortSignal;
}

export interface TransactionOptions {
  readonly signal: AbortSignal;          // dal RequestContext
  readonly tenantId?: string;            // obbligatorio se requireTenant
  readonly requireTenant?: boolean;      // default: valore di PostgresOptions.multiTenant
  readonly readOnly?: boolean;
}

export interface PostgresDatabase {
  transaction<T>(options: TransactionOptions, work: (tx: TransactionExecutor) => Promise<T>): Promise<T>;
  /** Solo per query senza dati di tenant (health check, cataloghi globali). */
  queryGlobal<T>(sql: string, parameters?: readonly unknown[], signal?: AbortSignal): Promise<readonly T[]>;
  close(): Promise<void>;
}

export interface PostgresOptions {
  readonly connectionString: string;
  readonly maxPoolSize?: number;
  readonly multiTenant: boolean;
  readonly rollbackTimeoutMs?: number;   // default 2000
}

export declare function openPostgres(options: PostgresOptions): Promise<PostgresDatabase>;
```

`openPostgres` è asincrona perché esegue la verifica di DB-03.

### DB-02 — Pool
Pool basato su `pg`. Pool esaurito oltre il tempo di attesa o database chiuso → `DATABASE_UNAVAILABLE`.

### DB-03 — Ruolo applicativo (DEPLOY, verificato da CORE)
* Le migrazioni girano con un ruolo proprietario delle tabelle (es. `app_owner`).
* L'applicazione si connette con un ruolo distinto (es. `app_runtime`) che è `NOSUPERUSER`,
  `NOBYPASSRLS` e non è proprietario delle tabelle con RLS.
* Con `multiTenant: true`, `openPostgres` esegue
  `SELECT rolsuper, rolbypassrls FROM pg_roles WHERE rolname = current_user`;
  se uno dei due è `true` fallisce con `RLS_ROLE_UNSAFE`.

### TX-01 — Transazione
1. Rifiuta il nesting (`TRANSACTION_NESTED`).
2. Se `signal` è già in abort, rifiuta subito con `TRANSACTION_ABORTED`.
3. Acquisisce una connessione ed esegue `BEGIN` (`BEGIN READ ONLY` se `readOnly`).
4. Imposta `statement_timeout` (ABORT-03) e, se presente, il tenant (TX-02).
5. Esegue `work(tx)`.
6. Successo e segnale non in abort → `COMMIT`.
7. Errore o abort → `ROLLBACK` secondo la tabella di ABORT-03.

### TX-02 — Contesto tenant
Il tenant è impostato dall'executor, non dal consumer, come prima istruzione dopo `BEGIN`:

```sql
SELECT set_config('app.current_tenant', $1, true);  -- $1 parametro bind; true = locale alla transazione
```

* `SET LOCAL ... = $1` NON DEVE essere usato: `SET` non accetta parametri bind e
  porterebbe alla concatenazione di stringhe.
* `tenantId` deve essere una stringa non vuota di massimo 128 caratteri; altrimenti
  `RLS_CONTEXT_MISSING`.
* Se `requireTenant` è vero e `tenantId` manca, la transazione non viene aperta: `RLS_CONTEXT_MISSING`.
* Essendo locale alla transazione, il valore non sopravvive al rilascio della connessione
  ed è compatibile con PgBouncer in transaction mode.

### TX-03 — Policy RLS di riferimento (APP)
Ogni tabella con dati di tenant DEVE avere:

```sql
ALTER TABLE customers ENABLE ROW LEVEL SECURITY;
ALTER TABLE customers FORCE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON customers
  USING      (tenant_id = NULLIF(current_setting('app.current_tenant', true), '')::uuid)
  WITH CHECK (tenant_id = NULLIF(current_setting('app.current_tenant', true), '')::uuid);
```

Comportamento fail-closed:
* contesto non impostato: `current_setting(..., true)` restituisce NULL o stringa vuota,
  `NULLIF` produce NULL e il confronto non è mai vero. Le letture restituiscono 0 righe;
  le scritture falliscono per `WITH CHECK`;
* contesto non valido per il tipo: il cast fallisce e la query va in errore.

Il modulo `/testing` fornisce `assertRlsEnforced(db, table)`: senza tenant non deve vedere righe
né scrivere, con il tenant A non deve vedere le righe di B.

## 26. Migrazioni PostgreSQL

### MIG-01 — Lock
* Il runner usa una **connessione dedicata** aperta direttamente sul database (non dal pool
  applicativo, non tramite PgBouncer in transaction mode), con il ruolo proprietario (DB-03).
* Acquisisce `pg_try_advisory_lock(<chiave costante>)` in un ciclo fino a `lockTimeoutMs`
  (default 60 s); alla scadenza → `MIGRATION_LOCK_TIMEOUT`.
* Il lock di sessione è necessario perché alcune migrazioni non possono stare in una transazione
  (MIG-02). Viene rilasciato con `pg_advisory_unlock` e in ogni caso alla chiusura della connessione.
* Una migrazione già applicata con checksum diverso → `MIGRATION_CONFLICT`.

### MIG-02 — Modalità delle migrazioni
Ogni file dichiara la modalità nella prima riga:

| Intestazione | Esecuzione |
|---|---|
| (nessuna) — default | `BEGIN` … `COMMIT` insieme alla registrazione nella tabella `schema_migrations` |
| `-- htmx-server:no-transaction` | Fuori transazione, **una sola istruzione per file** |

Casi che richiedono `no-transaction`:
* `CREATE INDEX CONCURRENTLY`, `DROP INDEX CONCURRENTLY`, `REINDEX ... CONCURRENTLY`;
* `ALTER TYPE ... ADD VALUE` quando il valore va usato in una migrazione successiva. Da PostgreSQL 12
  l'istruzione è ammessa in transazione, ma il nuovo valore non è utilizzabile prima del commit.
  La regola del progetto è: l'aggiunta del valore sta in un file a sé, chi la usa in un file successivo;
* `VACUUM` e altre istruzioni che PostgreSQL rifiuta dentro un blocco di transazione.

Le migrazioni `no-transaction` DEVONO essere idempotenti (es. `CREATE INDEX CONCURRENTLY IF NOT EXISTS`,
`ALTER TYPE ... ADD VALUE IF NOT EXISTS`).

### MIG-04 — Errori e recupero
* Lock non ottenuto → `MIGRATION_LOCK_TIMEOUT`.
* Migrazione transazionale fallita → `ROLLBACK` completo, DDL compreso; nessuna registrazione.
* Migrazione `no-transaction` fallita → nessun rollback possibile. Il runner registra lo stato
  `failed` e si ferma con `MIGRATION_PARTIAL`. All'avvio successivo:
  * per `CREATE INDEX CONCURRENTLY`, il runner cerca indici con `pg_index.indisvalid = false`
    con il nome dichiarato e li elimina con `DROP INDEX CONCURRENTLY IF EXISTS` prima di riprovare;
  * negli altri casi riesegue l'istruzione, che è idempotente.
* Il runner non avvia l'applicazione finché c'è una migrazione in stato `failed`.

## 27. Matrice di accettazione

C = CORE; A = APP; D = DEPLOY. Sono riportate le righe nuove o modificate in draft.8.
**[DA REINTEGRARE da draft.7]**: tutte le altre righe CORE-AT-01…102 citate in `tasks.md`.

| ID | Resp. | Scenario e risultato |
|---|---|---|
| CORE-AT-17 | C | Una scrittura fallita nella transazione causa ROLLBACK di tutte le precedenti |
| CORE-AT-34 | A | Import di `/jsx/unsafe` fuori allowlist e prop `dangerouslySetInnerHTML` falliscono lint/render |
| CORE-AT-49 | C | `application/json` accettato solo con `accepts` e `POST`; limiti applicati |
| CORE-AT-67 | C | Chiavi JSON duplicate, comprese quelle equivalenti dopo le escape, → 400 `BODY_INVALID` |
| CORE-AT-79 | C | [DA REINTEGRARE da draft.7] |
| CORE-AT-81 | C | [DA REINTEGRARE da draft.7] |
| CORE-AT-82 | C | Payload avversari in testo e attributi sono escapati; nomi di attributo non validi → `RENDER_FAILED` |
| CORE-AT-90 | A/D | HTMX + Alpine CSP Build senza violazioni CSP né `unsafe-eval` (G-ALPINE) |
| CORE-AT-91 | C/A | `assertSecureHtml` rifiuta `x-html`, `x-init`, `hx-on*`, valori `x-*` fuori grammatica, `hx-*` non locali |
| CORE-AT-95 | C/A | Bulk POST JSON da componente Alpine: senza `X-CSRF-Token` → 403; token nel body ignorato |
| CORE-AT-103 | C/A | Con RLS: senza tenant 0 righe e scrittura rifiutata; tenant A non vede B; ruolo con `BYPASSRLS` → `RLS_ROLE_UNSAFE` |
| CORE-AT-104 | C | Deadline (budget di test ridotto) su `pg_sleep`: query cancellata, ROLLBACK, `TRANSACTION_ABORTED`; con ROLLBACK forzato a fallire la connessione è distrutta |
| CORE-AT-105 | C | `tenantId` con caratteri SQL (`'; DROP ...`) è trattato come valore: nessuna injection |
| CORE-AT-106 | C | Il runtime JSX rifiuta `javascript:`, `JaVaScRiPt:`, `java\tscript:` e `data:` negli attributi URL (`UNSAFE_URL`) |
| CORE-AT-107 | C | Migrazione `CREATE INDEX CONCURRENTLY` fallita: `MIGRATION_PARTIAL`, indice INVALID rimosso e ripreso al riavvio |
| CORE-AT-108 | C | `ALTER TYPE ADD VALUE` e il suo uso in file separati vengono applicati in sequenza |
| CORE-AT-109 | C | Due runner concorrenti: uno solo applica, l'altro attende o va in `MIGRATION_LOCK_TIMEOUT` |
| CORE-AT-110 | A | Lint `no-dynamic-directive-attrs` rifiuta `hx-get={userValue}` e `x-on:click={expr}` non letterali |
| CORE-AT-111 | C | `renderTsx`: un'eccezione nel componente produce la risposta d'errore senza HTML parziale; il documento inizia con `<!DOCTYPE html>` |

## 28–31. [DA REINTEGRARE da draft.7]

## 32. Requisiti provvisori e gate

### GATE-01 — Baseline
Aggiornata per draft.8.

### GATE-02 — Gate

| Gate | Implementazione | Chiusura | Test |
|---|---|---|---|
| G-EXPRESS | Task 1 | Task 1 | CORE-AT-66, 79, 81, 100 |
| G-HTMX | Task 2, 3, 6 | Task 7 | CORE-AT-93, 95, 96, 97, 98 |
| G-ALPINE | Task 7 | Task 7 | CORE-AT-90, 91 |
| G-RLS | Task 8 | Task 8 | CORE-AT-103, 104, 105 |

**G-ALPINE**, in Chromium, Firefox e WebKit:
1. HTMX e Alpine CSP funzionano con SEC-03 senza violazioni segnalate;
2. `x-html` o `x-init` inseriti in un componente fanno fallire la CI;
3. il flusso bulk di BULK-01 funziona end-to-end con CSRF in header.

### GATE-03 — Vincolo di deploy provvisorio
Finché TODO-12 (store condiviso per limiter e sessioni) non è chiuso, il deployment conforme
prevede **una sola replica**.

## 33. Modifiche recepite in draft.8

| ID | Modifica |
|---|---|
| AMD-28 | Deadline unificata a 15 s; catena LIMIT-02 resa esplicita |
| AMD-29 | Tenant impostato con `set_config($1)`; `setTenantContext` sostituito da `TransactionOptions.tenantId` |
| AMD-30 | RLS fail-closed: FORCE RLS, ruolo non proprietario, policy di riferimento, `RLS_ROLE_UNSAFE` |
| AMD-31 | Cancellazione query (`statement_timeout` + `pg_cancel_backend`) e gestione del ROLLBACK |
| AMD-32 | Migrazioni: connessione dedicata, modalità `no-transaction`, `MIGRATION_PARTIAL` |
| AMD-33 | React rimosso; runtime JSX server-only con escape predefinito, controllo URL, `trustedHtml` nominale |
| AMD-34 | Garanzie anti-XSS riformulate; ATTR-01; `assertSecureHtml` esteso |
| AMD-35 | Bulk via componenti Alpine (BULK-01); sintassi Alpine in JSX (ALPINE-02); catalogo errori riallineato |