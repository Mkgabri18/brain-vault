---
title: "Guida al Collegamento tra Antigravity MCP e Chrome DevTools"
aliases: ["Antigravity MCP Chrome", "Chrome DevTools MCP"]
tags: ["mcp", "ai-agents", "frontend", "testing", "documentation"]
area: "ai-engineering"
status: "consolidated"
created: 2026-11-29
updated: 2026-11-29
---

# Guida al Collegamento tra Antigravity MCP e Chrome DevTools

Questa guida descrive i passaggi dettagliati per configurare e integrare il server **Model Context Protocol (MCP)** di **Chrome DevTools** con l'ecosistema **Google Antigravity 2.0** all'interno di VS Code, abilitando funzionalità avanzate di debugging e testing agentico.

---

## 1. Prerequisiti su Google Chrome

Per consentire ad Antigravity di connettersi e pilotare le tue sessioni di navigazione esistenti, è fondamentale attivare il debug remoto sul browser.

1. Apri **Google Chrome**.
2. Digita nella barra degli indirizzi: `chrome://inspect` e premi Invio.
3. Assicurati che l'opzione **"Discover network targets"** sia attiva.
4. Per avviare Chrome con la porta di debug remoto abilitata (standard `9222`), chiudi tutte le istanze di Chrome e riavvialo da terminale con il seguente comando:
   * **macOS:** `/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --remote-debugging-port=9222`
   * **Windows:** `start chrome --remote-debugging-port=9222`
   * **Linux:** `google-chrome --remote-debugging-port=9222`

---

## 2. Configurazione del Server MCP in Antigravity

Il motore agentico di Antigravity gestisce i server MCP tramite un file di configurazione JSON centralizzato.

1. Apri **VS Code**.
2. Accedi all'**Agent Panel** di Antigravity posizionato in alto a destra.
3. Clicca sull'icona con i tre puntini (`...`) e seleziona **Manage MCP Servers**, poi clicca su **View raw config**.
4. Se preferisci agire da terminale, apri direttamente il file di configurazione globale:
   * Percorso: `~/.gemini/antigravity/mcp_config.json`
5. Inserisci il blocco di configurazione per `chrome-devtools-mcp` all'interno dell'oggetto `mcpServers`:

```json
{
  "mcpServers": {
    "chrome-devtools-mcp": {
      "command": "npx",
      "args": [
        "-y",
        "chrome-devtools-mcp@latest",
        "--remote-port=9222",
        "--autoConnect"
      ]
    }
  }
}
```

6. Salva il file. Antigravity ricaricherà automaticamente il server MCP in background.

> 💡 **Alternativa da CLI:** Se utilizzi l'interfaccia a riga di comando di Antigravity, puoi installare il plugin digitando direttamente nel terminale integrato:
> `/plugin install chrome-devtools-plugin`

---

## 3. Esempi Pratici di Utilizzo (Prompt per l'Agente)

Una volta completato il collegamento, puoi interagire con il browser usando il linguaggio naturale direttamente nella chat di Antigravity (`agy`). Di seguito sono riportati i casi d'uso più comuni ed efficaci.

### A. Ispezione della Console ed Error Hunting
Invece di cercare manualmente l'origine di un blocco dell'applicazione, delega l'analisi dei log a Gemini.

* **Prompt da usare:**
  > *"Analizza la mia scheda di Chrome attiva su http://localhost:3000. Controlla se ci sono errori JavaScript o eccezioni non gestite nella console di DevTools. Se trovi un errore correlato al componente `UserProfile`, individua il file nel workspace e applica la correzione."*

### B. Debug delle Richieste di Rete (Network Panel)
Ideale per intercettare problemi con le API, risposte HTTP errate o blocchi dovuti alle policy CORS.

* **Prompt da usare:**
  > *"Fai un'ispezione sul pannello Network di Chrome DevTools mentre navigo sulla dashboard locale. Trova l'ultima chiamata API fallita (stato 4xx o 5xx), analizza il payload di risposta JSON e spiegami perché il frontend non riesce a parsare i dati."*

### C. Audit di Accessibilità (a11y) con Lighthouse
Sfrutta la visione multimodale combinata con gli strumenti di ispezione del DOM di Chrome.

* **Prompt da usare:**
  > *"Avvia un controllo di accessibilità tramite DevTools sulla pagina di checkout corrente. Cerca elementi con contrasto di colore insufficiente o pulsanti privi di etichette ARIA. Modifica direttamente il codice HTML/JSX nei miei file sorgente per portarli in conformità con lo standard WCAG."*

### D. Profiling delle Prestazioni (Core Web Vitals)
Identifica i colli di bottiglia nel rendering causati da script pesanti o immagini non ottimizzate.

* **Prompt da usare:**
  > *"Avvia una sessione di Performance Tracing tramite DevTools sulla landing page. Identifica il momento esatto in cui avviene il Largest Contentful Paint (LCP) e suggerisci come ottimizzare il caricamento dei componenti React coinvolti per ridurre il tempo di blocco totale (TBT)."*

---

## 4. Riepilogo dei Comandi Rapidi

| Obiettivo | Strumento DevTools Sottostante | Azione dell'Agente Antigravity |
| :--- | :--- | :--- |
| **Risoluzione Bug** | Console Log & Sorgenti | Legge l'errore, mappa lo stack trace sui file locali e corregge il bug. |
| **Ispezione API** | Network Tab | Analizza header, payload e risposte per allineare i tipi di dato. |
| **Ottimizzazione UI** | Elements Tab & Lighthouse | Corregge la struttura del DOM, gli stili CSS o l'albero di accessibilità. |
| **Performance** | Performance & Memory Profiler | Identifica memory leak e colli di bottiglia nelle funzioni JavaScript lunghe. |
