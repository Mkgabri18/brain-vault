---
title: "Cheat Sheet: Comandi Base del Terminale di Windows"
aliases: ["Comandi Windows Terminal", "CMD PowerShell Cheatsheet"]
tags: ["productivity", "documentation", "external-resource"]
area: "resources"
status: "consolidated"
created: 2026-11-29
updated: 2026-11-29
---

# Cheat Sheet: Comandi Base del Terminale di Windows per Principianti

Questo documento riassume la guida pubblicata su DEV Community da *Tech Webster*, pensata per aiutare chi si avvicina allo sviluppo web, alla programmazione o all'uso avanzato del PC a padroneggiare la riga di comando su Windows.

---

## 1. Introduzione: Cos'è il Terminale e CMD vs PowerShell

Un **terminale** è un'interfaccia testuale che permette di controllare il computer digitando comandi invece di usare il mouse e le finestre grafiche. **[[Windows/windows 11/Terminal|Windows Terminal]]** è l'applicazione moderna che consente di aprire diverse shell in un'unica finestra, tra cui:
* **Command Prompt (CMD):** Lo strumento storico di Windows, più semplice e datato.
* **PowerShell:** Più moderno e potente, supporta funzionalità avanzate di scripting e molti *alias* (abbreviazioni) compatibili con sistemi Linux/macOS (es. `ls`, `cat`, `rm`).

---

## 2. Tabella Comparativa dei 30 Comandi Principali

Di seguito sono elencati i comandi essenziali divisi per categoria, confrontando la sintassi tra **CMD** e **PowerShell**.

### Navigazione e Gestione Cartelle
| Azione | Comando CMD | Comando PowerShell | Note |
| :--- | :--- | :--- | :--- |
| **Mostra file e cartelle** | `dir` | `dir` oppure `Get-ChildItem` (alias: `ls`) | Mostra il contenuto della directory corrente. |
| **Mostra file nascosti** | `dir /a` | `Get-ChildItem -Force` | Utile per vedere file come `.git` o `.env`. |
| **Entra in una cartella** | `cd nomecartella` | `cd nomecartella` | Sposta il percorso nella cartella indicata. |
| **Torna indietro** | `cd ..` | `cd ..` | Sale di un livello nella gerarchia delle cartelle. |
| **Vai alla directory principale** | `cd \` | `cd \` | Porta alla radice del disco (es. `C:\`). |
| **Mostra percorso attuale** | `cd` | `pwd` oppure `Get-Location` | Indica esattamente in quale cartella ti trovi. |
| **Crea una nuova cartella** | `mkdir nomecartella` | `mkdir nomecartella` | Crea una singola directory. |
| **Crea più cartelle** | `mkdir dir1 dir2 dir3` | `mkdir dir1, dir2, dir3` | Nota la virgola richiesta in PowerShell. |

### Gestione File
| Azione | Comando CMD | Comando PowerShell | Note |
| :--- | :--- | :--- | :--- |
| **Crea un file vuoto** | `type nul > file.txt` | `ni file.txt` oppure `New-Item file.txt` | Sintassi completamente diversa tra le due shell. |
| **Crea un file con testo** | `echo Testo > file.txt` | `"Testo" > file.txt` | Scrive una stringa all'interno del nuovo file. |
| **Leggi contenuto file** | `type file.txt` | `Get-Content file.txt` (alias: `cat`) | Stampa il testo del file direttamente nel terminale. |
| **Rinomina file/cartella** | `ren vecchio.txt nuovo.txt` | `Rename-Item vecchio.txt nuovo.txt` | Cambia nome all'elemento. |
| **Copia un file** | `copy file.txt backup.txt` | `Copy-Item file.txt backup.txt` | Duplica un singolo file. |
| **Copia una cartella** | `xcopy dir1 dir2 /E /I` | `Copy-Item dir1 dir2 -Recurse` | Copia la cartella con tutto il suo contenuto. |
| **Sposta file/cartella** | `move file.txt cartella` | `Move-Item file.txt cartella` | Sposta l'elemento in un'altra destinazione. |
| **Elimina un file** | `del file.txt` | `rm file.txt` oppure `Remove-Item file.txt` | **Attenzione:** non passa dal Cestino. |
| **Elimina cartella vuota** | `rmdir nomecartella` | `Remove-Item nomecartella` | Funziona solo se la directory è vuota. |
| **Elimina cartella piena** | `rmdir /s nomecartella` | `Remove-Item nomecartella -Recurse` | **Pericolo:** elimina cartella e tutti i file interni. |

### Utilità, Sistema e Rete
| Azione | Comando CMD | Comando PowerShell | Note |
| :--- | :--- | :--- | :--- |
| **Pulisci schermo** | `cls` | `cls` (oppure `Ctrl + L`) | Svuota la cronologia visiva del terminale. |
| **Cronologia comandi** | `doskey /history` | `history` oppure `Get-History` | Mostra i comandi digitati nella sessione attuale. |
| **Apri in Esplora File** | `start .` | `start .` | Apre la cartella corrente nell'interfaccia grafica. |
| **Apri file nel Blocco Note** | `notepad file.txt` | `notepad file.txt` | Apre o crea il file con Notepad. |
| **Apri cartella in VS Code** | `code .` | `code .` | Richiede che VS Code sia aggiunto al PATH. |
| **Controlla indirizzo IP** | `ipconfig` | `ipconfig` | Mostra IP, gateway e dettagli di rete. |
| **Testa connessione** | `ping google.com` | `ping google.com` | Verifica la raggiungibilità di un server/sito. |
| **Info di sistema** | `systeminfo` | `systeminfo` | Mostra dettagli su OS, CPU, RAM e avvio. |
| **Processi in esecuzione** | `tasklist` | `tasklist` | Elenca tutti i programmi attivi in memoria. |
| **Termina un processo** | `taskkill /IM app.exe /F` | `taskkill /IM app.exe /F` | Chiude forzatamente un programma bloccato. |
| **Trova percorso comando** | `where nomecomando` | `where nomecomando` | Es. `where git` o `where python`. |
| **Versione strumenti** | `strumento --version` | `strumento --version` | Es. `node --version`, `git --version`. |

---

## 3. I 10 Comandi Essenziali per Iniziare

Se sei alle prime armi, l'autore consiglia di memorizzare prima di tutto questi comandi di uso quotidiano:
1. `dir` (mostra contenuto)
2. `cd nomecartella` (entra nella cartella)
3. `cd ..` (torna indietro)
4. `mkdir nomecartella` (crea cartella)
5. `ni nomefile.txt` (crea file in PowerShell)
6. `cls` (pulisce lo schermo)
7. `del nomefile.txt` (elimina file in CMD)
8. `rm nomefile.txt` (elimina file in PowerShell)
9. `history` (cronologia in PowerShell)
10. `start .` (apre la cartella in Esplora File)

---

## 4. Consigli di Sicurezza e Buone Pratiche

* **Controlla sempre dove ti trovi:** Prima di eliminare file o cartelle, usa `cd` (in CMD) o `pwd` (in PowerShell) per verificare il percorso corrente.
* **Cautela con i comandi di eliminazione:** I file cancellati da terminale (`del`, `rm`, `rmdir /s`) vengono eliminati in modo permanente senza passare dal Cestino.
* **Usa le virgolette per gli spazi:** Se il nome di un file o di una cartella contiene spazi, racchiudilo tra virgolette (es. `cd "Nuova Cartella"`).
* **Sfrutta il tasto `Tab`:** Digita le prime lettere di un file o cartella e premi `Tab` per l'autocompletamento, riducendo gli errori di battitura.

---

## 5. Esercizio Pratico Consigliato

Puoi testare subito i comandi eseguendo questa sequenza:
1. Crea una cartella di prova ed entraci:
   ```text
   mkdir terminal-practice
   cd terminal-practice
   ```
2. Crea un file e inserisci del testo:
   ```text
   echo Hello Terminal > notes.txt
   ```
3. Leggi il contenuto del file:
   ```text
   type notes.txt
   ```
4. Torna alla cartella precedente ed elimina l'ambiente di test:
   ```text
   cd ..
   rmdir /s terminal-practice
   ```