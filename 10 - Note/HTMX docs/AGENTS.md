---
title: "Istruzioni per gli agenti — HTMX Server v2"
aliases: ["HTMX Server Agents", "AGENTS.md"]
tags: ["ai-agents", "typescript", "backend", "testing", "documentation"]
area: "projects"
status: "consolidated"
created: 2026-11-29
updated: 2026-11-29
---

# Istruzioni per gli agenti — HTMX Server v2

## 1. Missione

Implementare e mantenere `@htmx-server/core` rispettando i contratti
normativi del progetto, con modifiche piccole, verificabili e indipendenti
dal dominio applicativo.

Obiettivi principali:

- correttezza osservabile;
- isolamento tra richieste;
- sicurezza dei confini HTTP e browser;
- API TypeScript strict;
- lifecycle esplicito delle risorse;
- evidenze riproducibili;
- separazione tra libreria, applicazione e deployment.

Non massimizzare il numero di funzionalità implementate in una singola
sessione. Preferire incrementi completi a implementazioni estese ma parziali.

## 2. Fonti e autorità

Prima di modificare codice:

1. Individuare e leggere `[[01-CORE-SPEC|01-CORE-SPEC.md]]`.
2. Leggere `[[02-ARCHITECTURE-DESIGN|02-ARCHITECTURE-DESIGN.md]]`, se presente.
3. Leggere manifest di compatibilità, configurazione del package,
   script, test e istruzioni locali pertinenti.
4. Individuare l'implementazione esistente del componente interessato.

`01-CORE-SPEC.md` è la fonte normativa dei contratti della libreria.

Questo file definisce il metodo di lavoro dell'agente:
non sostituisce, amplia o modifica la specifica.

Il documento di architettura descrive le scelte implementative.
Se contraddice la specifica, segnalare il conflitto prima di procedere
sul comportamento interessato.

Codice e test esistenti sono evidenze dello stato del progetto,
non autorizzazioni a violare i requisiti.

Non creare copie concorrenti della specifica.
Non modificare requisiti o test per far apparire conforme
un'implementazione incompatibile.

Non presumere il contenuto di documenti mancanti.

## 3. Stato dei requisiti

Rispettare gli stati:

- Proposed
- Accepted
- Implemented
- Verified
- Deprecated

Non promuovere autonomamente una baseline da Proposed ad Accepted.
L'approvazione della baseline richiede una decisione esplicita.

È possibile implementare una baseline Proposed quando richiesto,
ma il risultato deve essere identificato come implementazione
di requisiti ancora proposti.

Non dichiarare Verified un requisito sulla sola base della presenza
del codice o di un test non eseguito.

Distinguere sempre:

- implementazione presente;
- test presenti;
- test eseguiti;
- test superati;
- verifiche non effettuate;
- limitazioni e deroghe.

Una build verde non dimostra conformità applicativa o di deployment.

## 4. Metodo di lavoro

Per ogni task non banale:

### Prima delle modifiche

- Identificare requisiti normativi e acceptance test pertinenti.
- Distinguere responsabilità CORE, APP e DEPLOY.
- Esaminare i file interessati e le convenzioni esistenti.
- Proporre un piano breve con perimetro e verifiche.
- Evidenziare ambiguità che cambiano API, sicurezza o comportamento HTTP.

### Durante le modifiche

- Implementare un incremento coerente e limitato.
- Aggiungere test dei percorsi positivi e negativi.
- Verificare cleanup e comportamento in caso di errore.
- Evitare refactoring estranei al task.
- Non indebolire test, controlli o tipi per ottenere una build verde.
- Non introdurre API speculative o astrazioni non necessarie.

### Dopo le modifiche

- Eseguire gli script pertinenti disponibili nel repository.
- Controllare diff, export e dipendenze introdotte.
- Aggiornare la tracciabilità secondo le convenzioni del progetto.
- Riportare risultati e verifiche mancanti.

Se l'ambiente non consente un test, dichiararlo.
Non presentare un comando suggerito come un comando eseguito.

## 5. Gestione delle ambiguità

Non inventare comportamenti pubblici mancanti.

Quando una decisione influenza sicurezza, compatibilità o contratto:

1. Citare i requisiti coinvolti.
2. Descrivere l'ambiguità e il suo impatto.
3. Proporre la soluzione minima e le alternative rilevanti.
4. Richiedere conferma se la scelta cambia la baseline.
5. Proseguire solo sulle parti indipendenti dalla decisione.

Per scelte interne reversibili, seguire le convenzioni esistenti
e documentare brevemente l'assunzione.

Non considerare automaticamente "più restrittivo" equivalente
a "conforme": rifiutare input validi può violare il contratto.

Punti da controllare quando pertinenti:

- configurazione e composizione di query parser, target e authority;
- API e avvio della deadline dopo il parsing del body;
- mapping degli errori core verso status HTTP;
- percorso CSRF delle applicazioni senza sessioni;
- comportamento browser degli errori HTMX;
- composizione dei middleware che dipendono dal contesto.

Questa lista non modifica la specifica e può diventare superata
dopo decisioni normative esplicite.

## 6. Confini architetturali

Il core è una libreria, non un framework applicativo.

Non introdurre:

- concetti di business, ruoli o tenant universali;
- `BaseService`;
- `BaseTenantRepository`;
- `DIContainer`;
- `getService()`;
- service locator;
- decorator di routing;
- sottoclassi di `express.Router`;
- query builder proprietari;
- autenticazione o session store universali;
- filtri tenant automatici.

Usare composizione esplicita ed `express.Router()`.

Il contesto applicativo è opaco al core.
La presenza di un'identità o di un `tenantId` non autorizza un'operazione.

Policy, repository scoped, mapping di dominio e audit di business
rimangono responsabilità del consumer.

Non introdurre singleton che conservino:

- identità corrente;
- tenant corrente;
- view model corrente;
- transazione corrente della richiesta.

Configurazione e risorse condivise devono avere lifecycle esplicito.

## 7. TypeScript, package e dipendenze

- Usare TypeScript strict.
- La distribuzione iniziale è ESM.
- Preservare i subpath definiti dalla specifica.
- Verificare le dichiarazioni pubbliche con consumer test indipendenti.
- Non presumere supporto CommonJS.
- Usare `unknown` ai confini non validati.
- Evitare `any`, cast non sicuri e soppressioni del compilatore.
- Validare a runtime ciò che attraversa confini non fidati.

I tipi non sostituiscono i controlli runtime.

Pug e better-sqlite3 sono adapter opzionali:

- peer dependency opzionali;
- installazione esplicita da parte del consumer;
- nessun import runtime dal root o da `/http`;
- diagnostica comprensibile quando l'adapter richiesto non è disponibile.

Gli import non devono:

- avviare server;
- aprire database;
- richiedere la lettura di `process.env`;
- installare listener globali;
- modificare un'app Express globale.

Prima di aggiungere una dipendenza, valutarne:

- necessità;
- compatibilità ESM e TypeScript;
- manutenzione e superficie di sicurezza;
- impatto sui subpath opzionali;
- compatibilità con il manifest.

Non inventare versioni testate, hash, benchmark o risultati di audit.
Non usare `latest` come dichiarazione di compatibilità.

## 8. HTTP e parsing

Applicare i controlli al confine corretto:

- parser Node;
- boundary prima di Express;
- middleware;
- reverse proxy;
- browser.

Non attribuire a un middleware controlli che devono avvenire prima
della normalizzazione o del routing.

In particolare:

- usare `rawHeaders` quando necessario per riconoscere duplicati;
- conservare il request-target originale;
- non correggere silenziosamente target ambigui;
- chiudere la connessione in caso di framing ambiguo;
- non usare `insecureHTTPParser`;
- non fidarsi indiscriminatamente degli header forwarded;
- non troncare silenziosamente input o collezioni.

Rispettare i limiti e gli status della specifica senza sostituirli
con valori scelti per comodità.

`JSON.parse()` da solo non rileva chiavi duplicate.
`express.json()` da solo non soddisfa l'intero contratto del parser.

I parser devono verificare:

- UTF-8;
- limiti durante la lettura;
- media type, charset e content encoding;
- duplicati JSON dopo decoding delle escape;
- profondità e numero di membri JSON;
- preservazione dei valori ripetuti di form e query;
- assenza di prototype pollution.

Non consumare il body con middleware precedenti al parser previsto.

I test diretti su Express non certificano framing, proxy o traduzione
HTTP/2 verso HTTP/1.1.

## 9. Contesto, deadline e cleanup

Ogni richiesta deve avere un contesto distinto.

Rispettare:

- binding applicativo singolo;
- errore quando il contesto è assente;
- errore quando il binding richiesto manca;
- clock monotono per la durata;
- request ID esterni accettati solo secondo il contratto;
- nessun log dei request ID scartati.

`Readonly` non è un isolamento runtime profondo.
WeakMap e garbage collection non sostituiscono il cleanup.

Timer, listener, stream e connessioni devono essere rilasciati
nei percorsi di successo, errore e disconnessione.

Non interpretare la normale conclusione di `req` come client abort.

La deadline applicativa è cooperativa:
non garantisce interruzione di rendering o query sincrone.

Distinguere esito business, transazione e trasporto.

## 10. HTMX, rendering e cache

Gli header HTMX selezionano rappresentazioni:
non concedono autorizzazioni.

Rispettare la validazione rigorosa dei booleani e dei duplicati.
History restore seleziona il documento.

I template sono scelti da codice fidato.
Non usare header o input utente come nomi di template.

- Nessuna query durante il rendering.
- Nessun view model condiviso tra richieste.
- Nessun dato personale in `app.locals`.
- Nessuno script nei frammenti.
- Nessun costrutto HTMX che richieda eval.
- JavaScript e CSS applicativi esterni.

Non presumere che un frammento di errore venga automaticamente
visualizzato da HTMX: verificare il flusso browser previsto.

Sul percorso `renderHtml()`:

- applicare sempre il merge corretto di `Vary`;
- rispettare il vincolo monotono `requireNoStore()`;
- imporre no-store nei casi prescritti;
- verificare Set-Cookie prima dell'invio effettivo degli header;
- non emettere ETag o Last-Modified;
- non produrre 304;
- non inviare body per HEAD;
- rispettare finish, close e disconnessioni.

Non abilitare compressione dell'HTML dinamico nel profilo iniziale.

CSP e `allowScriptTags: false` non sono sanitizer HTML.
Il rich text richiede una policy applicativa separata.

## 11. Provenienza, CSRF e sessioni

Non sostituire il controllo CSRF con:

- SameSite;
- CORS;
- Fetch Metadata;
- soli controlli Origin/Referer.

Applicare congiuntamente i controlli previsti dalla specifica.

Il token CSRF deve essere:

- generato con CSPRNG;
- canonico;
- validato prima del confronto timing-safe;
- presentato tramite una sola sorgente ammessa;
- assente da URL e log.

Non inizializzare token durante una mutazione invalida.
Gli errori dello store non devono diventare falsa validazione.

Il core non crea implicitamente una sessione.

Gli adapter consumer devono garantire nello store:

- inizializzazione atomica;
- verifica della generazione corrente;
- compare-and-swap nelle transizioni;
- impossibilità di ricreare sessioni revocate;
- assenza di cookie obsoleti dal concorrente perdente.

Un mutex di processo non dimostra coordinamento tra repliche.

Non ruotare il token a ogni richiesta.
Non ritentare automaticamente una mutazione dopo cambio identità.

## 12. Redirect, errori e logging

I redirect devono attraversare il validatore locale completo.
Non sostituirlo con un controllo `startsWith("/")`.

Preservare idempotenza e corpus dei casi codificati.
Non riflettere la destinazione in HTML di risposta.

Gli errori pubblici devono rispettare `HttpProblem`.
Non serializzare direttamente Error, stack, cause o oggetti request.

- Validare i risultati dei mapper.
- Usare fallback sicuro se mapper o renderer falliscono.
- Evitare ricorsione sul mapper fallito.
- Delegare quando gli header sono già stati inviati.
- Non tentare una seconda risposta su socket chiuso.

I log core usano messaggi statici e campi ammessi.
Non registrare body, cookie, token, SQL, parametri o URL sensibili.

Il serializer sicuro non deve invocare getter o `toJSON` arbitrari.
Verificare cicli, profondità e limiti dimensionali.

Non dichiarare sicuro uno stack grezzo dopo una semplice regex.

Usare segreti sentinella nei test di redazione.

## 13. SQLite e migrazioni

better-sqlite3 è sincrono.

Non affermare che AbortSignal:

- interrompa una query;
- annulli una callback sincrona;
- revochi un commit già concluso.

Le transazioni devono:

- usare BEGIN IMMEDIATE;
- rifiutare nesting;
- usare esclusivamente l'executor scoped;
- rifiutare l'executor ordinario durante la callback;
- rifiutare callback async e risultati thenable;
- invalidare l'executor dopo commit o rollback;
- non ritentare automaticamente la callback.

Se rollback fallisce, preservare la diagnostica dei due errori
e impedire il riuso della connessione.

Nelle callback transazionali non inserire HTTP, email, timer,
hashing password o altri effetti esterni.

Non esporre il driver nativo.
Non abilitare estensioni SQLite.

SQL fidato non significa SQL sottoposto a sandbox.
Non presentare regex o controlli CI come isolamento SQL completo.

Le migrazioni devono usare:

- connessione dedicata;
- lock transazionale;
- rilettura della cronologia dopo il lock;
- checksum calcolato dai contenuti reali;
- verifica del prefisso compatibile;
- atomicità dell'intero batch pendente;
- chiusura esplicita della connessione.

Non eseguire migrazioni durante richieste HTTP.
Testare concorrenza con processi distinti e database su file.

## 14. Strategia di test

Associare i test ai requisiti e agli ID `CORE-AT-*` pertinenti.
Seguire le convenzioni già presenti per nomi e tracciabilità.

Scegliere il livello che dimostra realmente il comportamento:

- unit: parser, redirect, mapping, serializzazione;
- integration: Express e SQLite reale temporaneo;
- raw socket: framing, duplicati, timeout e chiusura;
- browser: HTMX, CSP, history, logout e CSRF;
- processi distinti: migrazioni concorrenti;
- deployment: proxy, TLS, forwarded header e compressione;
- consumer TypeScript: export, generics e adapter opzionali.

I mock aiutano i test unitari, ma non sostituiscono le verifiche
di protocollo, browser, driver o concorrenza reale.

Per limiti numerici testare, dove applicabile:

- sotto il limite;
- esattamente al limite;
- sopra il limite.

Per risorse con lifecycle verificare anche:

- fallimento iniziale;
- fallimento parziale;
- disconnessione;
- cleanup;
- uso dopo chiusura.

Se un test esistente è errato rispetto alla specifica,
documentare il conflitto prima di correggerlo.

## 15. Operazioni che richiedono conferma

Chiedere conferma prima di:

- cambiare un contratto pubblico o una baseline normativa;
- introdurre deroghe di sicurezza;
- promuovere la baseline ad Accepted;
- eseguire migrazioni su database non temporanei;
- modificare secrets o configurazioni di produzione;
- pubblicare package o avviare deployment;
- cancellare dati o riscrivere la storia Git;
- modificare sostanzialmente la matrice di compatibilità.

Non sovrascrivere modifiche dell'utente.
Non eseguire operazioni distruttive per "ripulire" l'ambiente.

## 16. Definition of Done del task

Un task è completo quando, per il suo perimetro:

- il comportamento corrisponde alla specifica;
- API ed errori sono coerenti;
- percorsi negativi e cleanup sono coperti;
- test pertinenti e typecheck sono stati eseguiti;
- export e dipendenze opzionali restano corretti;
- non sono introdotti side effect all'import;
- documentazione e tracciabilità sono aggiornate;
- limiti e verifiche mancanti sono dichiarati.

Non dichiarare completa una release sulla base di un singolo task.

## 17. Resoconto finale

Al termine di ogni task riportare sinteticamente:

1. Modifiche effettuate.
2. Requisiti e acceptance test interessati.
3. Verifiche eseguite e relativi esiti.
4. Verifiche non eseguite e motivazione.
5. Decisioni aperte, rischi e limitazioni.

Non inventare esiti positivi.
Non nascondere test falliti.
Non usare "sicuro", "conforme" o "verificato" senza precisare
il perimetro e le evidenze.