---
title: "Guida Pratica: Installazione e Uso di WordPress nel Browser"
aliases: ["WordPress Playground", "WordPress Portfolio"]
tags: ["frontend", "database", "documentation", "external-resource"]
area: "development"
status: "consolidated"
created: 2026-11-29
updated: 2026-11-29
---

# Guida Pratica: Installazione e Uso di WordPress nel Browser

  

Questa documentazione fornisce una procedura passo-passo per avviare, configurare e utilizzare l'ambiente di sviluppo gratuito **WordPress Playground** direttamente dal proprio browser web, finalizzato alla creazione di un sito portfolio.

  

---

  

## Fase 1: Avvio dell'Ambiente Sandbox

  

WordPress Playground esegue un'istanza reale di WordPress all'interno del browser sfruttando la tecnologia WebAssembly (WASM). Non richiede server esterni o installazioni locali.

  

1. **Accesso alla Piattaforma:** Apri il browser web e naviga su [playground.wordpress.net](https://playground.wordpress.net).
2. **Caricamento:** Attendi alcuni secondi la configurazione automatica del database SQLite e dei file core.
3. **Verifica Interfaccia:** Identifica la **Bacheca** (pannello di amministrazione sulla sinistra) e l'anteprima del sito web.

  

*Nota di sicurezza: Questo ambiente è temporaneo. Se aggiorni la pagina (F5) o chiudi la scheda del browser, tutte le modifiche verranno rimosse.*

  

---

  

## Fase 2: Configurazione Iniziale e Tema

  

Per un sito di tipo Portfolio è fondamentale adottare un layout visivo pulito che metta in risalto immagini e progetti.

  

1. **Navigazione Temi:** Nel menu laterale sinistro, fai clic su **Aspetto** > **Temi**.

2. **Ricerca:** Seleziona il pulsante **Aggiungi nuovo tema** situato nella parte superiore della schermata.

3. **Filtro:** Digita la parola chiave `Portfolio` nella barra di ricerca.

4. **Attivazione:** Scegli un tema adatto (es. *Archeo*, *Ona*), clicca su **Installa** e successivamente su **Attiva**.

  

---

  

## Fase 3: Struttura delle Pagine Core

  

Un portfolio standard necessita di un'architettura informativa minima composta da tre pagine statiche principali.

  

1. **Creazione Pagina:** Vai su **Pagine** > **Aggiungi nuova pagina**.

2. **Assegnazione Titolo:** Inserisci il nome della pagina nell'editor (es. `Home`).

3. **Pubblicazione:** Clicca sul pulsante blu **Pubblica** in alto a destra, quindi conferma nuovamente su **Pubblica**.

4. **Ripetizione:** Ripeti la medesima procedura per creare le pagine `I miei lavori` e `Contatti`.

  

---

  

## Fase 4: Impostazione della Pagina Iniziale Statica

  

Di default, WordPress è configurato per mostrare gli ultimi articoli del blog nella pagina principale. È necessario forzare il sistema a mostrare la pagina Home appena creata.

  

1. **Impostazioni di Lettura:** Nel menu sinistro, seleziona **Impostazioni** > **Lettura**.

2. **Tipo di Visualizzazione:** Sotto la voce *La pagina iniziale mostra*, spunta l'opzione **Una pagina statica**.

3. **Assegnazione:**

   * Accanto a *Pagina iniziale*, seleziona **Home** dal menu a tendina.

   * *(Opzionale)* Accanto a *Pagina articoli*, seleziona una pagina Blog se intendi scriverne uno.

4. **Salvataggio:** Scorri fino in fondo alla pagina e clicca su **Salva le modifiche**.

  

---

  

## Fase 5: Inserimento dei Contenuti e Galleria Progetti

  

La gestione dei contenuti in WordPress avviene tramite l'editor a blocchi (Gutenberg).

  

1. **Apertura Editor:** Vai su **Pagine** > **Tutte le pagine** e seleziona **Modifica** sotto la voce `I miei lavori`.

2. **Inserimento Blocco:** Fai clic sull'icona **+** (Aggiungi blocco) in alto a sinistra o all'interno dell'area di testo.

3. **Selezione Galleria:** Cerca il blocco **Galleria** e selezionalo.

4. **Caricamento Media:** Clicca su **Carica** per selezionare file multimediali dal tuo computer, oppure trascinali direttamente nell'area indicata.

5. **Didascalie e Metadati:** Seleziona le singole immagini per aggiungere titoli o brevi testi descrittivi del progetto.

6. **Aggiornamento:** Clicca su **Aggiorna** in alto a destra per salvare lo stato della pagina.

  

---

  

## Fase 6: Esportazione del Lavoro (Backup)

  

Poiché WordPress Playground cancella i dati alla chiusura del browser, è fondamentale esportare il lavoro per non perderlo.

  

1. **Strumenti di Playground:** Individua la barra di controllo del Playground (solitamente situata nella parte superiore o inferiore del browser, esterna all'interfaccia standard di WordPress).

2. **Download File:** Clicca sull'icona di download o sulla voce **Download ZIP**.

3. **Ripristino futuro:** Per riprendere il lavoro in una sessione successiva, basterà aprire nuovamente il Playground e trascinare il file `.zip` salvato all'interno del browser.