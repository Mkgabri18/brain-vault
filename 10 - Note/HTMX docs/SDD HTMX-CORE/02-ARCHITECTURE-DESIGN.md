---
title: "HTMX Server v2.0 — Architecture Design"
aliases: ["02-ARCHITECTURE-DESIGN", "HTMX Server Architecture"]
tags: ["typescript", "nodejs", "backend", "database", "documentation"]
area: "architecture"
status: "in-progress"
created: 2026-10-13
updated: 2026-11-29
---

# HTMX Server v2.0 — Architecture Design

* Versione documento: 0.5.0-draft.1
* Stato: Accepted (allineato a 01-CORE-SPEC 2.0.0-draft.8)
* Data: 2026-10-13
* Package: `@htmx-server/core`
* Documento normativo: `[[01-CORE-SPEC|01-CORE-SPEC.md]]` (2.0.0-draft.8)
* Piano: `[[tasks|tasks.md]]` · Note: `[[03-FUTURE-NOTES|03-FUTURE-NOTES.md]]`

Novità rispetto a 0.4.0-draft.2: React rimosso e sostituito da un runtime JSX server-only
del core; RLS resa fail-closed con condizioni esplicite; cancellazione delle query specificata;
migrazioni non transazionali; bulk tramite Alpine; garanzie anti-XSS ridimensionate.

---

## 1. Scopo e rapporto con la specifica

`01-CORE-SPEC` definisce **cosa** garantire; questo documento **come** è organizzato.
Le firme normative sono solo nella spec.

**Consumer di riferimento:** dashboard e CRM. Tabelle paginate, form con validazione,
multi-tenant con RLS, mutazioni massive tramite componenti Alpine.

---

## 2. Principi

1. **Libreria, non framework.** Nessun lifecycle proprietario né singleton di richiesta.
2. **Funzioni libere** che ricevono `req`/`res` o restituiscono middleware.
3. **Core agnostico rispetto al dominio.** Il tenant ID è una stringa opaca passata come parametro bind.
4. **Sicuro per default, non per magia.** L'escape è predefinito, ma la semantica degli attributi
   `hx-*`/`x-*` richiede regole proprie (ATTR-01). La configurazione insicura fallisce all'avvio.
5. **L'ordine dei controlli è verificato a runtime.**
6. **Dipendenze minime.** Nessun framework UI: il runtime JSX è parte del core.
7. **htmx è il client**; Alpine CSP gestisce lo stato UI locale e le mutazioni bulk.
8. **I confini tra moduli sono verificati da un test.**
9. **Nessun dettaglio interno al client.**

---

## 3. Decisioni architetturali (ADR)

### ADR-01 — Express 5 e TypeScript strict
Express 5 come peer obbligatoria; TypeScript strict con `verbatimModuleSyntax`.
Props e viste sono tipizzate a compile-time; la sicurezza dei valori resta compito di
runtime JSX, lint e `assertSecureHtml`.

### ADR-02 — Routing agnostico
`route()`/`mountRoutes()` impongono media type, OPTIONS 204 e protezione dei metodi mutanti.
`application/json` è ammesso solo su `POST`.

### ADR-03 — API a funzioni libere
Una sola funzione di rendering, `renderTsx`, con `document` e `fragment` come funzioni lazy.

### ADR-04 — Runtime JSX server-only al posto di React
**Decisione.** Il core include `jsx-runtime` (circa 300 righe) che produce stringhe `Html` con brand.

**Motivi.**
* React per il solo SSR porta idratazione, hook, streaming e un ciclo di aggiornamenti
  che non usiamo.
* Il rendering sincrono a stringa permette di gestire gli errori prima degli header (VIEW-06).
* Possedere il runtime permette di bloccare gli URL pericolosi (ESC-02), validare i nomi
  di attributo e rendere `trustedHtml` l'unico canale di HTML grezzo (ESC-03).
* Alternative valutate: `@kitajs/html` (escape dei figli non predefinito, richiede l'attributo
  `safe` e un plugin TS) e `hono/jsx` (dipendenza più ampia del necessario).
  **[da verificare per le versioni correnti]**

**Costi.** Manteniamo il runtime noi e non c'è ecosistema di componenti. Accettabile, perché
la UI è HTML più htmx e Alpine.

**Configurazione consumer:** `"jsx": "react-jsx"`, `"jsxImportSource": "@htmx-server/core"`.
Il nome dell'opzione TypeScript contiene "react" ma non implica alcuna dipendenza da React.

### ADR-05 — [DA REINTEGRARE da 0.4.0-draft.2]
### ADR-06 — [DA REINTEGRARE da 0.4.0-draft.2]
### ADR-07 — Varianti di frammento e `Vary` [DA REINTEGRARE da 0.4.0-draft.2] (citato da TODO-17)

### ADR-08 — Alpine.js CSP Build
Alpine CSP gestisce menu, modali, selezioni e invio bulk. Componenti registrati con `Alpine.data`
in file statici; nel markup solo identificatori (ALPINE-01). `x-html` e `x-init` vietati.
La build CSP elimina `eval`, ma non rende sicuro iniettare dati utente in una direttiva:
per questo vale ATTR-01.

### ADR-09 — PostgreSQL, RLS e cancellazione
1. **Asincronicità.** Le query non bloccano l'event loop. La cancellazione richiede però un meccanismo
   esplicito, perché `pg` non accetta `AbortSignal`: `statement_timeout` locale alla transazione
   più `pg_cancel_backend` su una connessione separata (ABORT-03).
2. **RLS.** Tenant impostato dall'executor con `set_config('app.current_tenant', $1, true)`.
   È efficace solo con FORCE RLS, un ruolo runtime non proprietario e senza `BYPASSRLS`, e una
   policy fail-closed (TX-03, DB-03). `openPostgres` verifica il ruolo all'avvio.
3. **Query fuori transazione.** `queryGlobal` esiste solo per dati non di tenant. Sulle tabelle
   con RLS restituisce 0 righe per costruzione della policy.

### ADR-10 — Ordine della pipeline imposto dal codice
`assertPipelineOrder` verifica che l'handler non giri senza context, security headers e CSRF.

### ADR-11 — Handler tipizzato [DA REINTEGRARE da 0.4.0-draft.2] (citato da TODO-04)

### ADR-12 — Provenienza sul modello Django
`Referrer-Policy: same-origin`; Origin, poi Referer; token CSRF sempre obbligatorio,
in header `X-CSRF-Token` per JSON e HTMX.

### ADR-13 — Bulk tramite Alpine, non `json-enc`
htmx non serializza JSON da solo. Invece di un'estensione aggiuntiva, il componente Alpine
`bulkSelection` invia `fetch` JSON e notifica htmx con un evento, che ricarica il frammento.
Vantaggi: un asset in meno, CSRF in header naturale, risposta JSON tipizzata.
Svantaggio: logica in JS statico; resta comunque coperta da CSP e test browser.

### ADR-14 — Migrazioni su connessione dedicata
Il lock di sessione su una connessione fuori dal pool supporta anche le migrazioni
`no-transaction` (CONCURRENTLY). `pg_advisory_xact_lock` è stato scartato perché
non copre le istruzioni fuori transazione.

---

## 4. Albero dei file

```
htmx-server/
├─ package.json
├─ tsconfig.json / tsconfig.build.json
├─ eslint.config.js              # incl. no-restricted-imports su /jsx/unsafe
├─ eslint-rules/                 # no-dynamic-directive-attrs
├─ compat/manifest.json
├─ scripts/  manifest.mjs  trace.mjs  spec-version.mjs
├─ src/
│  ├─ index.ts
│  ├─ errors.ts
│  ├─ internal/                  # request-state.ts, pipeline.ts
│  ├─ config/index.ts
│  ├─ logging/
│  ├─ node/
│  ├─ jsx/
│  │  ├─ jsx-runtime.ts          # jsx, jsxs, Fragment, tipo Html, JSX namespace
│  │  ├─ escape.ts               # escape testo/attributi, validazione nomi
│  │  ├─ url-policy.ts           # ESC-02
│  │  └─ unsafe.ts               # trustedHtml (ESC-03)
│  ├─ alpine/index.ts            # ident, xData, xOn, xBind
│  ├─ http/
│  │  ├─ request-context.ts  deadline.ts
│  │  ├─ body-parser/            # form.ts, json.ts
│  │  ├─ render.ts               # renderTsx
│  │  └─ problem/
│  ├─ htmx/                      # client-config.ts, response-headers.ts, local-url.ts
│  ├─ security/                  # headers, origin, csrf, rate-limit
│  ├─ routing/
│  ├─ database/
│  │  ├─ postgres/               # executor.ts, transaction.ts, cancel.ts, role-check.ts
│  │  └─ migrations/             # runner.ts, modes.ts, recovery.ts
│  └─ testing/                   # assertSecureHtml, assertPipelineOrder, assertRlsEnforced
├─ client/
│  ├─ assets.lock.json           # htmx, @alpinejs/csp (SRI)
│  ├─ components/bulk-selection.js
│  └─ README.md
├─ examples/
│  ├─ public-app/                # vertical slices JSX
│  └─ session-postgres/          # CAS con INSERT ... ON CONFLICT DO UPDATE WHERE
├─ test/  unit/ integration/ raw-socket/ browser/ consumer-types/ corpora/ fixtures/
└─ docs/
```

---

## 5. Confini tra moduli

| Modulo | Può importare |
|---|---|
| `errors`, `internal` | nulla |
| `config`, `logging` | `errors` |
| `node` | `errors`, `logging` |
| `jsx` | `errors` |
| `alpine` | `errors` |
| `htmx` | `errors`, `internal`, `jsx` (type-only) |
| `http` | `errors`, `logging`, `htmx`, `internal`, `jsx` |
| `security` | `errors`, `internal`, `http` |
| `routing` | `errors`, `http`, `htmx`, `security` |
| `database/*` | `errors`, `logging`, peer `pg` |
| `testing` | tutto, più `parse5` |

`jsx/unsafe` è importabile solo da `testing` all'interno del core.

---

## 6. Flusso di una richiesta

| # | Passo | Modulo | Ambito | Stadio |
|---|---|---|---|---|
| 0 | Framing (400/408/414/431) | `node` | conn | — |
| 1 | Contesto tecnico (signal) | `http` | G | registra `context` |
| 2 | Security header | `security` | G | richiede `context`; registra `securityHeaders` |
| 3 | Authority, `htmxGuard` | `http`/`htmx` | G | registra `authority`, `htmx` |
| 4 | Limiter IP | `security` | G | registra `ipLimit` |
| 5 | Gate di stadi, OPTIONS 204 | `routing` | R | richiede 1–4 |
| 6 | `htmx: "required"` → 400 `HTMX_REQUIRED` | `routing` | R | — |
| 7 | Body parser (urlencoded / json) | `http` | R | registra `bodyParsed` |
| 8 | Deadline **15 s** | `http` | R | — |
| 9 | Slot `afterBody`: sessione | consumer | R | — |
| 10 | Provenienza e CSRF | `security` | R | richiede `bodyParsed` |
| 11 | Slot `middleware`: policy, risoluzione tenantId | consumer | R | — |
| 12 | Handler → `db.transaction({ signal, tenantId }, …)` → `renderTsx` | consumer | R | richiede `securityHeaders` |
| 13 | 404 / error handler | `http` | G | — |

---

## 7. Esempi

### 7.1 Layout

```tsx
import { htmxConfigMeta, clientScriptAttributes } from "@htmx-server/core/htmx";

export function RootLayout(props: { csrfToken: string; children: Html }) {
  return (
    <html lang="it">
      <head>
        <meta name="htmx-config" content={htmxConfigMeta({ swapErrorStatuses: [422] })} />
        <meta name="csrf-token" content={props.csrfToken} />
        <script {...clientScriptAttributes("htmx")} defer />
        <script {...clientScriptAttributes("alpine-csp")} defer />
        <script {...clientScriptAttributes("app-components")} defer />
      </head>
      <body hx-headers={JSON.stringify({ "X-CSRF-Token": props.csrfToken })}>
        {props.children}
      </body>
    </html>
  );
}
```

Il token compare in un attributo escapato; è un dato del server, non dell'utente.
`renderTsx` aggiunge `<!DOCTYPE html>`.

### 7.2 Alpine in JSX e bulk

```tsx
export function CustomerTable(props: { rows: readonly Customer[] }) {
  return (
    <section x-data="bulkSelection" data-endpoint="/api/customers/bulk-delete">
      <button type="button" x-on:click="submit" x-bind:disabled="isEmpty">Elimina selezionati</button>
      <table hx-get="/customers/table" hx-trigger="items-changed from:body" hx-swap="outerHTML">
        {props.rows.map((c) => (
          <tr>
            <td><input type="checkbox" value={c.id} x-on:change="toggle" /></td>
            <td>{c.name}</td>
          </tr>
        ))}
      </table>
    </section>
  );
}
```

```js name=client/components/bulk-selection.js
document.addEventListener("alpine:init", () => {
  Alpine.data("bulkSelection", () => ({
    ids: new Set(),
    get isEmpty() { return this.ids.size === 0; },
    toggle(e) { e.target.checked ? this.ids.add(e.target.value) : this.ids.delete(e.target.value); },
    async submit() {
      const token = document.querySelector('meta[name="csrf-token"]').content;
      const res = await fetch(this.$el.closest("[data-endpoint]").dataset.endpoint, {
        method: "POST",
        credentials: "same-origin",
        headers: { "Content-Type": "application/json", "X-CSRF-Token": token },
        body: JSON.stringify({ ids: [...this.ids] }),
      });
      if (res.ok) { this.ids.clear(); document.body.dispatchEvent(new CustomEvent("items-changed")); }
    },
  }));
});
```

L'endpoint si legge da `data-endpoint` (un dato, non un'espressione) e il nome del metodo
in `x-on:click` è un identificatore statico.

### 7.3 Transazione con tenant

```ts
const rows = await db.transaction(
  { signal: ctx.signal, tenantId: session.tenantId, requireTenant: true },
  (tx) => tx.query<Customer>("SELECT id, name FROM customers ORDER BY name LIMIT 50"),
);
```

Nessun `WHERE tenant_id`: lo filtra la policy. Il filtro funziona solo se valgono le condizioni di DB-03.

---

## 8. Sicurezza: punti di attenzione

- **XSS, testo e attributi.** Escape predefinito del runtime JSX. Copre l'interpolazione,
  non la semantica.
- **XSS, semantica.** URL bloccati nel runtime (ESC-02); `hx-*`/`x-*` solo statici o da helper
  (ATTR-01) con lint e `assertSecureHtml`; spread su elementi intrinseci solo da helper.
- **HTML grezzo.** Solo `trustedHtml` in `/jsx/unsafe`, limitato da lint a un file in allowlist.
- **RLS.** Fail-closed solo con FORCE RLS, ruolo non proprietario senza `BYPASSRLS` e policy
  `NULLIF(current_setting(..., true), '')`. Ruolo verificato all'avvio; `assertRlsEnforced` nei test.
- **Injection nel contesto tenant.** Solo `set_config` con parametro bind.
- **Cancellazione.** Barriera dopo l'abort; connessione distrutta se lo stato è incerto.
- **JSON.** Parser strict (duplicati, profondità, `__proto__`); CSRF solo in header.
- **Scaling.** Limiter in memoria: una replica sola fino a TODO-12 (GATE-03).

---

## 9. Dipendenze

| Categoria | Pacchetto | Uso |
|---|---|---|
| peer obbligatoria | `express` ^5 | HTTP |
| peer opzionale | `pg` | `/database/*` |
| peer opzionale | `zod` | consumer, via `SchemaLike` |
| peer opzionale | `parse5` | `/testing` |
| dev | `typescript`, `supertest`, `playwright`, `eslint`, `testcontainers` (PG) | build e test |
| asset client | htmx 2.0.8, `@alpinejs/csp` | `client/` |

---

## 10. Strategia di test

| Livello | Cosa verifica |
|---|---|
| Unit | runtime JSX (escape, nomi, URL), parser JSON, redirect, CSRF, helper Alpine |
| Integrazione (PG reale) | RLS positiva e negativa, verifica del ruolo, injection su tenantId, cancellazione con `pg_sleep`, ROLLBACK fallito → connessione distrutta |
| Raw socket | framing, duplicati, slow headers |
| Processi distinti | runner di migrazione concorrenti, recupero da CONCURRENTLY fallito, CAS di sessione |
| Browser | CSP senza violazioni, Alpine, HTMX, flusso bulk |
| Lint/consumer types | `/jsx/unsafe` fuori allowlist, `hx-*`/`x-*` dinamici, attributi `x-on:*` tipizzati |

---

## 11. Build e CI

* Immagine Debian slim; nessun modulo nativo richiesto (`pg` puro JS).
* CI: typecheck strict, lint con regole custom, test PG (PostgreSQL ≥ 14 in container),
  Playwright su tre browser.

---

## 12. Modifiche recepite in `01-CORE-SPEC` (draft.8)

Vedi spec §33, AMD-28…AMD-35.

---

## 13. Rischi aperti

| # | Rischio / assunzione | Chiusura |
|---|---|---|
| R1 | Alpine CSP senza violazioni nei casi limite | G-ALPINE, Task 7 |
| R2 | Dimensionamento del pool PG sotto carico htmx | TODO-09 |
| R3 | HTML ricco degli utenti | 03-FUTURE-NOTES §B |
| R4 | `client.processID` e `pg_cancel_backend` con la versione di `pg` fissata | Task 8 |
| R5 | Supporto TypeScript ad attributi JSX con namespace (`x-on:click`) | Task 3, consumer-types |
| R6 | Grammatica delle direttive accettata dalla versione fissata di Alpine CSP | Task 7 |
| R7 | Manutenzione del runtime JSX proprio (corpora XSS) | Continuo |