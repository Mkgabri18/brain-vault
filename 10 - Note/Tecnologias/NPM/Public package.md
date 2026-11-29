---
title: "Pubblicare la Tua Libreria su npm"
aliases: ["Publish npm Package", "npm Public Package"]
tags: ["nodejs", "devops", "documentation", "external-resource"]
area: "development"
status: "consolidated"
created: 2026-11-29
updated: 2026-11-29
---

# Pubblicare la Tua Libreria su npm

**Prerequisiti:**

* Avere un account su [npmjs.com](https://www.npmjs.com/).
* Node.js e npm installati sul sistema (verificabili con `node -v` e `npm -v`).
* Un file `package.json` ben configurato nella root del progetto della libreria.

**Passaggi per la Pubblicazione:**

1.  **Prepara il tuo `package.json`:**
    * `name`: Nome univoco su npm (considera un prefisso con il tuo username npm, es. `@iltuonome/mia-libreria`).
    * `version`: Iniziare con `1.0.0` seguendo il Semantic Versioning (semver).
    * `description`: Breve descrizione della libreria.
    * `main`: Percorso al file principale buildato (es. `./dist/dom-toolkit-js.js`).
    * `scripts`: Definisci script utili come `build`, `test`.
    * `author`: I tuoi dati (nome, email, URL).
    * `license`: La licenza (es. `MIT`).
    * `keywords`: Parole chiave per la ricerca su npm.
    * `repository`: URL del repository Git.
    * `bugs`: URL per segnalare bug.
    * `peerDependencies` (se necessario): Dipendenze che l'utente dovrebbe già avere.
    * `devDependencies`: Dipendenze per lo sviluppo.

2.  **Crea un file `.npmignore` (opzionale, raccomandato):**
    * Specifica file e cartelle da escludere dal pacchetto npm (es. `node_modules`, cartelle di build temporanee, sorgenti non necessari).
    * Assicurati che la cartella contenente il bundle definito in `main` non sia ignorata.

3.  **Builda la tua libreria per la produzione:**
    * Esegui lo script di build definito in `package.json`: `npm run build`.
    * Verifica che il file di output (es. in `dist`) sia presente.

4.  **Autenticati su npm:**
    * Esegui `npm login` nel terminale e inserisci le tue credenziali.

5.  **Pubblica la tua libreria:**
    * Naviga nella root del progetto e esegui `npm publish`.

6.  **Verifica la pubblicazione:**
    * Cerca la tua libreria su [npmjs.com](https://www.npmjs.com/).

**Dopo la Pubblicazione:**

* **Aggiornamenti:** Aggiorna la `version` in `package.json` prima di ripubblicare.
* **Tag:** Usa i tag per pubblicare versioni pre-release (`npm publish --tag beta`).
* **Documentazione (README.md):** Crea un file `README.md` con istruzioni di installazione e utilizzo.
* **Manutenzione:** Rispondi ai bug report e mantieni la libreria aggiornata.

**Consigli da Programmatore Esperto:**

* **Test Completi:** Assicurati che la libreria sia ben testata prima della pubblicazione.
* **Documentazione Chiara:** Fornisci una documentazione esaustiva.
* **Versioning Semantico:** Segui rigorosamente le convenzioni di semver.
* **Licenza Open Source:** Scegli una licenza appropriata.
* **Automazione (CI/CD):** Considera l'automazione del build, test e pubblicazione.
