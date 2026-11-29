---
title: "Guida e Configurazione API Mock Server con Bruno"
aliases: ["Bruno Mock Server", "API Bruno"]
tags: ["api", "testing", "git", "backend", "documentation"]
area: "development"
status: "consolidated"
created: 2026-11-29
updated: 2026-11-29
---

📌 Introduzione e Filosofia Architetturale

**Bruno** è un client API open-source (Licenza MIT) alternativo a Postman, caratterizzato da un approccio **Git-First**.

- **Perché è ideale a livello architetturale:** Invece di salvare i dati su un cloud proprietario, Bruno memorizza le collezioni di API in cartelle locali come file di testo semplici (`.bru`).
- **Integrazione Git:** Puoi inserire la cartella delle API direttamente nel repository del codice del tuo progetto. Il team può tracciare modifiche, gestire branch e fare review dei test e dei mock esattamente come fa per il codice sorgente.

---

⚙️ Il Flusso di Lavoro (Workflow) dei Mock

In Bruno, il Mock Server non legge direttamente una richiesta vuota; legge gli **Examples** (Esempi) associati a quella richiesta. Il flusso lineare per esporre un endpoint mockato è:

text

```
[Richiesta HTTP] ➔ [Salvataggio Risposta come Example] ➔ [Sincronizzazione Mock Server]
```

Usa il codice con cautela.

---

🛠️ Guida Passo-Passo per Configurare il Mock Server

1. Creare la Richiesta e Salvare l'Esempio (Response Example)

Prima di attivare il server, devi indicare a Bruno cosa rispondere quando riceve una chiamata HTTP.

- **Metodo A (Da una chiamata reale esistente):**
    1. Esegui la richiesta (es. una `GET`) premendo il pulsante arancione **Send**.
    2. Nel pannello dei risultati di destra (Response), clicca sulla voce **"Save response"**.
    3. Assegna un nome all'esempio (es. `risposta_successo`) e conferma.
- **Metodo B (Manuale, senza server reale):**
    1. Nella scheda della tua richiesta, vai sulla tab interna **Examples** (accanto a _Headers/Body_).
    2. Clicca su **Add Example**, assegna un nome e compila manualmente lo `Status` (es. 200) e il `Body` in formato JSON.

⚠️ **IMPORTANTE:** Dopo aver creato l'esempio, ricordati sempre di salvare l'intera richiesta generale nel workspace premendo **`Ctrl + S`** (Windows) o **`Cmd + S`** (Mac).

2. Attivare e Collegare il Mock Server

3. Nella barra laterale sinistra di Bruno, clicca sul pulsante **`+`** accanto alla voce **Mock Servers**.
4. Configura i parametri nella finestra popup:
    - **Name:** Inserisci il nome del server (es. `Mocks_Sviluppo`).
    - **Source:** Imposta tassativamente su **Collection** e seleziona la tua cartella di API dal menu a tendina _(se lasci "Standalone", il server sarà vuoto e isolato)_.
5. Clicca su **Create**.

6. Sincronizzare gli Endpoint e Risolvere il Bottone Disabilitato

Se il pulsante **Sync with Examples** è grigio o disabilitato, verifica queste tre condizioni:

- **Server in esecuzione:** Se il server è già avviato, clicca sul pulsante rosso **Stop Server**. Non puoi sincronizzare nuove rotte mentre il motore locale è attivo.
- **Verifica la Sorgente:** Clicca sull'ingranaggio delle impostazioni (**Settings**) del mock server e assicurati che _Source_ sia impostato sul nome della tua Collection e non su _Standalone_.
- **Presenza di Esempi:** Verifica che la richiesta abbia effettivamente un esempio valido e salvato nella sua scheda _Examples_.

Quando tutto è corretto, clicca su **Sync with Examples**: l'endpoint (es. `get_files`) apparirà immediatamente nella lista delle **Responses**.

---

💡 Esempio Pratico: Regole di Matching Avanzate

Immaginiamo di voler testare il comportamento del frontend sull'endpoint `/api/v1/users/:id` simulando sia l'utente trovato che l'errore, senza modificare il codice di backend.

Configurazione degli Esempi (Scenari)

All'interno della stessa richiesta `GET`, creiamo due diversi esempi:

- **Scenario 1 (Nome: `User_Esistente`)**
    - **Status:** `200 OK`
    - **Body (JSON):**
        
        json
        
        ```
        {
          "id": 42,
          "name": "Mario Rossi",
          "role": "admin"
        }
        ```
        
        Usa il codice con cautela.
        
- **Scenario 2 (Nome: `User_Non_Trovato`)**
    - **Status:** `404 Not Found`
    - **Body (JSON):**
        
        json
        
        ```
        {
          "error": "User not found",
          "code": "USER_NOT_FOUND"
        }
        ```
        
        Usa il codice con cautela.
        

Impostazione delle Regole Logiche (Rules)

Nella dashboard del tuo Mock Server, seleziona i singoli esempi per definire quale risposta restituire in base ai dati di input:

1. Seleziona l'esempio `User_Esistente`, vai nella sezione **Rules** e imposta:
    - **Type:** `Path Parameter`
    - **Parameter Name:** `id`
    - **Condition:** `Equals`
    - **Value:** `42`  
        _(Logica: Se l'ID nell'URL è 42, rispondi con i dati di Mario Rossi)._
2. Seleziona l'esempio `User_Non_Trovato`, vai nella sezione **Rules** e imposta:
    - **Type:** `Path Parameter`
    - **Parameter Name:** `id`
    - **Condition:** `Not Equals`
    - **Value:** `42`  
        _(Logica: Per qualsiasi altro ID cercato, restituisci l'errore 404)._

---

⚡ Funzionalità per il Testing Professionale

- **Simulazione della Latenza (Global Delay):** Nella dashboard del mock server, imposta il campo **Global Delay (ms)** su un valore come `1500` (1.5 secondi). Questo permette di testare la stabilità del frontend, l'attivazione dei caricamenti grafici (loader/spinner) e la gestione dei timeout di rete.
- **Request Log:** Il server include un pannello di logging in tempo reale che registra le ultime 500 chiamate ricevute sul server locale (es. di default su `http://localhost:4000`), permettendo di fare un debug immediato dei payload inviati dalla tua applicazione.

---