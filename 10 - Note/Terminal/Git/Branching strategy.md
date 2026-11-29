---
title: "Documentazione della Strategia di Branching Git del Team"
aliases: ["Git Branching Strategy"]
tags: ["git", "devops", "documentation"]
area: "development"
status: "consolidated"
created: 2026-11-29
updated: 2026-11-29
---

# Documentazione della Strategia di Branching Git del Team

Questo documento descrive la strategia di branching Git che il nostro team seguirà per garantire un flusso di lavoro di sviluppo stabile, collaborativo e ben organizzato.


## 1. Branch Principali 
* **`main` (o `master`)** : 
	* Rappresenta la **versione stabile e corrente in produzione**. 
	* Qualsiasi commit su questo branch è considerato rilasciabile. 
	* Le modifiche arrivano su `main` **esclusivamente tramite Pull Request** da un branch di sviluppo di rilascio (`devtest-vX.Y.*`) o da un branch di hotfix (`LMA-<numero-ticket>`).
    * Le **hotfix** vengono sviluppate su un branch dedicato staccato da `main`, testate e poi mergiate direttamente in `main` per un rilascio urgente.



## 2. Branch di Sviluppo per Versione/Sprint (`devtest-vX.Y.*`)

* Creato staccando da `main` all'inizio di ogni nuovo ciclo di sviluppo (versione o sprint). Esempio: `devtest-v1.0.*`, `devtest-v1.1.*`.
* Serve come **branch di integrazione** per tutte le feature e le correzioni sviluppate durante lo sprint/versione.
* Tutti i branch di feature e fix vengono mergiati in questo branch per il testing e la validazione collettiva.
* Al termine dello sprint/versione e dopo i test, viene creata una **Pull Request** per mergere questo branch in `main` per il rilascio.


## 3. Branch di Feature and Fix(`LMA-*`)

* **Obiettivo:** Sviluppo isolato delle modifiche richieste dai ticket (identificati con il prefisso `LMA`). Ogni ticket di sviluppo avviene su un branch dedicato.
* **Creazione:** I branch di funzionalità sono creati staccando dal branch `main` e seguono la **convenzione di naming**`LMA-<numero-ticket>`.
* **Sviluppo:** Lavorare sulle modifiche del ticket, con commit regolari. Mantenere i branch focalizzati su un singolo ticket.
* **Integrazione:** Mergiare il branch `LMA-*` nel branch di sviluppo corrente (`devtest-vX.Y.*`) una volta completato e testato.
* **Ciclo di Vita:** Dopo il merge e la chiusura del ticket, eliminare il branch localmente e remotamente per mantenere pulita la repository:
    ```bash
    git branch -d LMA-<numero-ticket>-<descrizione-breve>
    git push origin --delete LMA-<numero-ticket>-<descrizione-breve>
    ```


## 4. Branch di Hotfix (`LMA-*`)

* **Scopo:** Risoluzione urgente di bug critici nella versione in produzione (`main`). Un branch dedicato per ogni hotfix.
* **Origine:** Creati direttamente dal commit di `main` corrispondente alla release in produzione, seguendo la **naming convention** `LMA-<numero-ticket>`.
* **Attività:** Implementare la correzione specifica per il bug critico, con commit mirati.
* **Destinazione (Merge Primario):** Creare una **Pull Request** per mergere questo branch nel branch `main` per un rilascio immediato in produzione.
* **Destinazione (Integrazione Sviluppo):** Integrare anche nel branch di sviluppo attivo (`devtest-vX.Y.*`) tramite merge da `main` o cherry-pick del commit dell'hotfix.
* **Pulizia:** Considerare l'eliminazione del branch dopo il merge in `main` e in `devtest`.

## Flusso di Rilascio Normale

1.  **Inizio Sprint/Versione:** Staccare un nuovo branch di sviluppo da `main`: `git checkout -b devtest-vX.Y.* main`.
2.  **Sviluppo Feature/Fix:** Ogni sviluppatore crea un branch (`feature-*` o `fix-*`) da `main` e lavora sulla propria attività.
3.  **Merge in `devtest`:** Una volta completata e testata localmente, ogni feature/fix branch viene mergiato nel branch di sviluppo corrente (`devtest-vX.Y.*`).
    * **Opzione Preferita:** Utilizzare una **Pull Request (PR)** per il merge, consentendo la revisione del codice prima dell'integrazione.
    * **Merge Diretto:** In contesti più piccoli o per fix minori, un merge diretto (`git checkout devtest-vX.Y.*; git merge --no-ff feature-nome`) può essere appropriato. L'opzione `--no-ff` crea sempre un commit di merge, mantenendo la storia del branch della feature.
4.  **Testing e Validazione:** Il team testa e valida collettivamente le modifiche integrate nel branch `devtest-vX.Y.*`.
5.  **Rilascio:** Al termine dello sprint/versione e dopo l'approvazione:
	* Creare una **Pull Request** con il branch sorgente `devtest-vX.Y.*` e il branch di destinazione `main`. 
	* Dopo la revisione e l'approvazione della PR, eseguire il merge in `main`. 
	* Creare un tag per la release: `git tag -a vX.Y.Z -m "Rilascio versione X.Y.Z"`. 
	* Inviare le modifiche e il tag a remoto: `git push origin main --tags`.

## Gestione degli Hotfix

1. **Identificazione Issue Urgente in Produzione (`main`).** 
2. **Creazione Branch Hotfix:** Staccare un branch direttamente dal commit di `main` che corrisponde alla versione in produzione: `git checkout -b LMA-<numero-ticket-hotfix> main`. 
3. **Sviluppo e Test Hotfix:** Sviluppare e testare la correzione **solo per il bug critico** nel branch `LMA-<numero-ticket-hotfix>`. 
4. **Merge Hotfix in `main`:** 
	* Creare una **Pull Request** con il branch sorgente `LMA-<numero-ticket-hotfix>` e il branch di destinazione `main`. 
	* Dopo la revisione e l'approvazione della PR, eseguire il merge in `main`. 
	* Creare un nuovo tag di release per l'hotfix: `git tag -a vA.B.D -m "Rilascio hotfix per [descrizione del bug]"`. 
	* Inviare le modifiche e il tag a remoto: `git push origin main --tags`.
5.  **Integrazione Hotfix nel Branch di Sviluppo Corrente (`devtest-vX.Y.*`):**
    * Passare al branch di sviluppo: `git checkout devtest-vX.Y.*`.
    * **Opzione Preferita (Merge):** Mergi il branch `main` (che ora contiene l'hotfix) nel branch di sviluppo: `git merge main`. Questo porta tutta la cronologia e le modifiche di `main` nel branch di sviluppo. Potrebbe richiedere la risoluzione di conflitti.
    * **Opzione Alternativa (Cherry-Pick - Usare con Cautela):** Se si desidera portare solo il commit specifico dell'hotfix ed evitare potenziali altri cambiamenti da `main`, si può usare `cherry-pick`: `git cherry-pick <hash-del-commit-di-merge-dell-hotfix-su-main>`. Prestare attenzione alla potenziale duplicazione di commit e alla storia meno lineare.
    * Inviare le modifiche al branch di sviluppo remoto: `git push origin devtest-vX.Y.*`.

## Linee Guida Generali

* **Mantenere i branch di feature e fix il più piccoli e focalizzati possibile.**
* **Comunicare con il team** quando si creano, si mergiano o si eliminano branch.
* **Risolvere i conflitti di merge con attenzione** e, se necessario, chiedere aiuto.
* **Seguire le convenzioni di naming dei branch** in modo coerente.
* **Non fare rebase su branch condivisi** (`main` o `devtest-vX.Y.*`) a meno che non si sia assolutamente certi delle implicazioni e ci sia un accordo con il team. Il rebase riscrive la storia e può causare problemi agli altri sviluppatori.

Questa documentazione dovrebbe fornire una guida chiara e strutturata per la gestione della nostra strategia di branching Git, coprendo sia il flusso di rilascio normale che la gestione degli hotfix. Assicuriamoci che tutti i membri del team comprendano e seguano queste linee guida per un flusso di lavoro efficiente.

## Note Correlate

- [[Base & Cheatsheet]] — Comandi fondamentali e cheatsheet Git
- [[Migrar Repo]] — Cambio del repository remoto origin
