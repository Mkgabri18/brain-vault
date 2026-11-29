---
title: "uv — Guida Pratica per Python e Django"
aliases: ["Uso UV", "Python uv"]
tags: ["backend", "devops", "productivity", "documentation"]
area: "development"
status: "consolidated"
created: 2026-11-29
updated: 2026-11-29
---

# uv — Guida pratica per Python e Django

  

> Guida operativa per installare e utilizzare **uv** come toolchain moderna per Python, con un approccio familiare a chi proviene da Node.js/npm.

## 1. Cos'è uv

**uv** è un toolchain manager per Python sviluppato da Astral. Riunisce in un unico strumento diverse responsabilità che normalmente richiederebbero strumenti separati:

- gestione delle versioni di Python
- creazione e gestione dei virtual environment
- installazione e risoluzione delle dipendenze
- lockfile
- gestione dei progetti
- esecuzione dei comandi nel contesto del progetto
- installazione di CLI tools
- esecuzione temporanea di tool
- workspace e monorepo


### Mental model per chi conosce Node.js

  

| Node.js | Python + uv |
|---|---|
| `node` | `uv python` |
| `npm init` | `uv init` |
| `package.json` | `pyproject.toml` |
| `package-lock.json` | `uv.lock` |
| `npm install` | `uv sync` |
| `npm install axios` | `uv add requests` |
| `npm uninstall axios` | `uv remove requests` |
| `npm run test` | `uv run pytest` |
| `npx prettier` | `uvx ruff` |
| `npm install -g ...` | `uv tool install ...` |
| `node_modules/` | `.venv/` |
  

> Le equivalenze non sono perfette, ma sono un ottimo modello mentale iniziale.

---

# 2. Installazione

## 2.1 Windows

PowerShell:
```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Dopo l'installazione, riaprire il terminale.

Verificare:
```powershell
uv --version
```
## 2.2 macOS / Linux

```bash
curl  -LsSf  https://astral.sh/uv/install.sh  |  sh
```

Riaprire il terminale e verificare:
```bash
uv  --version
```

## 2.3 Aggiornare uv

```bash
uv  self  update
```

> Per istruzioni aggiornate e metodi alternativi di installazione consultare la documentazione ufficiale di uv.

---

# 3. Gestione delle versioni Python

Uno dei vantaggi principali di uv è poter gestire direttamente le versioni di Python necessarie ai progetti.

## 3.1 Vedere le versioni disponibili

```bash
uv  python  list
```

## 3.2 Installare una versione

Per esempio:

```bash
uv  python  install  3.12
```

Oppure:

```bash
uv  python  install  3.13
```

## 3.3 Verificare le versioni installate

```bash
uv  python  list  --only-installed
```

## 3.4 Impostare la versione per un progetto

All'interno della directory del progetto:

```bash
uv  python  pin  3.12
```

Questo crea o aggiorna:

```text
.python-version
```

Esempio:

```text
.python-version
```

  

contenente:

```text
3.12
```

### Perché è utile

Puoi avere:

```text
project-a/
└── .python-version → 3.12

project-b/
└── .python-version → 3.13
```


senza dover gestire manualmente il cambio di versione.

---

# 4. Creare un nuovo progetto

Creare una directory e inizializzare il progetto:

```bash
uv  init  my-project
cd  my-project

```

La struttura iniziale può essere simile a:

```text
my-project/
├── .gitignore
├── .python-version
├── README.md
├── main.py
└── pyproject.toml
```

Il file principale del progetto è:

```text
pyproject.toml
```
È l'equivalente concettuale più vicino a:

```text
package.json
```

nel mondo Node.js.

---


# 5. Aggiungere dipendenze

## 5.1 Installare una dipendenza

```bash
uv  add  requests
```

Per esempio, Django:
 
```bash
uv  add  django
```
  
uv aggiorna il progetto e il lockfile.

  

## 5.2 Installare una versione specifica
  
```bash
uv  add  "django>=5.2"
```
  
Oppure:
  
```bash
uv  add  "django==5.2.6"
```
  
## 5.3 Rimuovere una dipendenza
  
```bash
uv  remove  requests
```
  
---
  
# 6. `pyproject.toml`
  
Dopo aver aggiunto Django potresti avere una configurazione simile:
 
```toml
[project]
name = "my-django-project"
version = "0.1.0"
description = "Django project"
requires-python = ">=3.12"
dependencies = [
"django>=5.2",
]
```
  
Il `pyproject.toml` descrive ciò che il progetto richiede.
  
Il file:
  
```text
uv.lock
```
  
contiene invece la risoluzione delle dipendenze utilizzata per ottenere un ambiente riproducibile.
  
---
  
# 7. Il lockfile `uv.lock`
  
Quando utilizzi uv, il lockfile è:
  
```text
uv.lock
```
  
È analogo, come concetto, a:
 
```text
package-lock.json
```
 
in npm.
 
È consigliato versionarlo con Git:
  
```bash
git  add  pyproject.toml  uv.lock
git  commit  -m  "chore: configure project dependencies"
```
  
Il vantaggio è poter ricreare lo stesso ambiente su:
  
- macchina locale
- macchina di un collega
- CI/CD
- Codespaces
- container
- server
  ---
  
# 8. Creare e sincronizzare l'ambiente
  
Il virtual environment normalmente utilizzato da uv è:
  
```text
.venv/
```
  
Per sincronizzare il progetto:
  
```bash
uv  sync
```
  
uv si occupa di allineare l'ambiente alle dipendenze definite dal progetto e dal lockfile.
  
Non è necessario installare manualmente ogni dipendenza con `pip`.
 
---
  
# 9. Eseguire comandi con `uv run`
  
Uno dei comandi più importanti:
  
```bash
uv  run  <comando>
```
  
Esempio:
 
```bash
uv  run  python  main.py
```
  
Oppure:
  
```bash
uv  run  pytest
```
 
Oppure:
  
```bash
uv  run  python  manage.py  runserver
```
  
Il vantaggio è che il comando viene eseguito nel contesto del progetto.
  
In molti casi non è quindi necessario fare manualmente:
  
```bash
source  .venv/bin/activate
```
  
o, su Windows:
  
```powershell
.venv\Scripts\activate
```
  
---
  
# 10. Creare un progetto Django
  
Un workflow semplice:
  
```bash
uv  init  my-django-project
cd  my-django-project
```
  
Impostare Python:
  
```bash
uv  python  pin  3.12
```
  
Aggiungere Django:
  
```bash
uv  add  django
```
  
Verificare Django:
  
```bash
uv  run  django-admin  --version
```
  
Creare il progetto Django:
  
```bash
uv  run  django-admin  startproject  config  .
```
  
La struttura sarà simile a:
  
```text
my-django-project/
├── .venv/
├── .python-version
├── pyproject.toml
├── uv.lock
├── manage.py
└── config/
├── __init__.py
├── settings.py
├── urls.py
├── asgi.py
└── wsgi.py
```
  
Avviare il server:
  
```bash
uv  run  python  manage.py  runserver
```
  
---
  
# 11. Gestire le app Django
  
Creare una nuova app:
  
```bash
uv  run  python  manage.py  startapp  users
```
  
Esempio:
  
```text
my-django-project/
├── config/
├── users/
│ ├── migrations/
│ ├── admin.py
│ ├── apps.py
│── models.py
│ ├── tests.py
│ └── views.py
├── manage.py
├── pyproject.toml
└── uv.lock
```
  
---
  
# 12. Migrazioni Django
  
Creare le migrazioni:
  
```bash
uv  run  python  manage.py  makemigrations
```
  
Applicarle:
  
```bash
uv  run  python  manage.py  migrate
```
  
Controllare lo stato:
  
```bash
uv  run  python  manage.py  showmigrations
```
  
---
  
# 13. Test con pytest
  
Aggiungere pytest:
  
```bash
uv  add  --dev  pytest
```
  
Eseguire:
  
```bash
uv  run  pytest
```
  
Una possibile struttura:
  
```text
tests/
├── __init__.py
├── test_users.py
└── ...
```
  
> Per Django può essere utile aggiungere anche plugin specifici per l'integrazione con pytest-Django.
  
---
  
# 14. Linting e formatting con Ruff
  
Ruff è uno dei tool principali dell'ecosistema Python moderno.
  
Può essere installato come dipendenza di sviluppo:
  
```bash
uv  add  --dev  ruff
```
  
Esegui il lint:
  
```bash
uv  run  ruff  check  .
```
  
Formatta il codice:
  
```bash
uv  run  ruff  format  .
```
  
---
  
# 15. `uvx`: l'equivalente concettuale di `npx`
  
`uvx` permette di eseguire un tool Python senza installarlo permanentemente nel progetto.
  
Esempio:
  
```bash
uvx  ruff  check  .
```
 
Questo è concettualmente simile a:
  
```bash
npx  prettier  .
```
  
o:
  
```bash
npx  eslint  .
```
  
nel mondo Node.js.
  
È particolarmente utile per tool occasionali.
  
---
  
# 16. Installare CLI tools permanentemente
  
Se vuoi avere un tool disponibile globalmente:
  
```bash
uv  tool  install  ruff
```
  
Dopo l'installazione:
 
```bash
ruff  check  .
```
  
Il tool viene mantenuto in un ambiente isolato rispetto ai progetti Python.
  
Questo evita di contaminare il progetto con dipendenze che servono solamente come CLI.
  
---
  
# 17. Script Python standalone
  
uv può essere utilizzato anche per piccoli script.
  
Esempio:
  
```text
scripts/
└── cleanup.py
```
  
Puoi utilizzare uv per gestire le dipendenze necessarie allo script senza trasformarlo necessariamente in un progetto completo.
  
Questo è particolarmente utile per:
  
- utility interne
- script di automazione
- migrazioni
- data processing
- piccoli tool DevOps
- script personali
  
---
  
# 18. Workflow quotidiano
  
Una volta configurato il progetto, il workflow quotidiano può essere molto semplice.
  
## Clonare un progetto
  
```bash
git  clone  <repository>
cd  <repository>
```
  
## Sincronizzare l'ambiente
  
```bash
uv  sync
```
  
## Avviare Django
  
```bash
uv  run  python  manage.py  runserver
```
  
## Aggiungere una libreria
  
```bash
uv  add  requests
```
 
## Rimuovere una libreria
  
```bash
uv  remove  requests
```
  
## Eseguire i test
  
```bash
uv  run  pytest
```
  
## Controllare il codice
  
```bash
uv  run  ruff  check  .
```
  
## Formattare
  
```bash
uv  run  ruff  format  .
```
  
---
  
# 19. Workflow Git consigliato
  
I file importanti da versionare sono generalmente:
  
```text
pyproject.toml
uv.lock
.python-version
```
  
Il virtual environment invece non va versionato:
 
```text
.venv/
```
  
Un `.gitignore` tipico:
  
```gitignore
.venv/
__pycache__/
*.py[cod]
.pytest_cache/
.ruff_cache/
.env
```
  
---
  
# 20. Workflow per un nuovo sviluppatore
  
Un nuovo sviluppatore dovrebbe poter fare:
  
```bash
git  clone  <repository>
cd  <repository>
uv  sync
uv  run  python  manage.py  migrate
uv  run  python  manage.py  runserver
```
  
L'obiettivo è evitare una procedura del tipo:
  
```text
Install Python
↓
Configurare Python version
↓
Creare venv
↓
Attivare venv
↓
Installare pip
↓
Installare requirements
↓
Capire quale versione installare
↓
Configurare tool globali
↓
...

```
  
---
  
# 21. CI/CD
  
In una pipeline CI è possibile utilizzare uv per creare rapidamente l'ambiente del progetto.
  
Il concetto è:
  
```text
Git repository
│
▼
pyproject.toml
│
▼
uv.lock
│
▼
uv sync
│
▼
test / lint / build
```
  
Esempio concettuale:
  
```bash
uv  sync  --locked
uv  run  pytest
uv  run  ruff  check  .
```
  
L'opzione `--locked` è particolarmente utile in CI perché permette di verificare che il lockfile non debba essere modificato.
  
---
  

# 22. Docker
  
Anche nei container uv può essere utilizzato per creare l'ambiente Python.
  
Un approccio tipico è:
  
```text
Dockerfile
│
├── install uv
├── copy pyproject.toml
├── copy uv.lock
├── uv sync
└── run application
```
  
Il lockfile rende il processo riproducibile e la cache Docker può essere sfruttata per evitare di reinstallare le dipendenze uando cambia solamente il codice applicativo.
  
---
  
# 23. Workspace e monorepo
  
Per progetti più grandi uv supporta workspace.
 
Un esempio:
  
```text
backend/
├── pyproject.toml
├── uv.lock
│
├── apps/
│ ├── api/
│ │ └── pyproject.toml
│ │
│ └── worker/
│ └── pyproject.toml
│
└── packages/
├── domain/
│ └── pyproject.toml
│
└── shared/
└── pyproject.toml
```
  
È utile quando il backend cresce e diventa necessario separare:
  
- API
- worker
- domain logic
- librerie condivise
- package interni
  
Per un piccolo progetto Django non è necessario introdurre subito questa complessità.
  
---
  
# 24. Migrazione da `pip` / `requirements.txt`
  
Se trovi un progetto esistente che utilizza:
  
```text
requirements.txt
venv/
pip
```
  
non è necessario convertirlo immediatamente.
  
Puoi iniziare utilizzando uv come sostituto più veloce dell'interfaccia pip:
  
```bash
uv  pip  install  ...
```
  
Successivamente, se il progetto lo consente, puoi passare al modello project-based:
  
```text
requirements.txt
↓
pyproject.toml
↓
uv.lock
↓
uv sync
```
  
Per un progetto aziendale già avviato, questa migrazione va valutata insieme al team e alla pipeline CI/CD.
  
---
  
# 25. Comandi essenziali
  
Questa è la cheat sheet da ricordare.
  
### Python
  
```bash
uv  python  list
uv  python  install  3.12
uv  python  pin  3.12
```
  
### Progetto
  
```bash
uv  init
uv  sync
uv  lock
```
  
### Dipendenze
  
```bash
uv  add  django
uv  add  requests
uv  add  --dev  pytest
uv  remove  requests
```
  
### Esecuzione
  
```bash
uv  run  python  script.py
uv  run  pytest
uv  run  python  manage.py  runserver
```
  
### Tool
  
```bash
uvx  ruff
uv  tool  install  ruff
```
  
### Aggiornamento
  
```bash
uv  lock  --upgrade
```
 
---
  
# 26. Modello mentale finale
  
Pensa a uv come a un unico livello sopra il runtime Python:
  
```text
uv
│
┌─────────────┼─────────────┐
│ │ │
▼ ▼ ▼
Python Project Tools
│ │ │
│ ├── pyproject.toml
│ ├── uv.lock
│ └── .venv
│
└── .python-version
```
  
Il ciclo principale diventa:
  
```text
uv init
↓
uv python pin
↓
uv add
↓
pyproject.toml
↓
uv.lock
↓
uv sync
↓
uv run
```
  
## I 10 comandi da imparare per primi
  
```bash
uv  python  install  3.12
uv  python  pin  3.12

 
uv  init
uv  add  django
uv  remove  django
  
uv  sync
uv  run  python  ...
uv  run  pytest
  
uvx  ruff
uv  tool  install  ruff
```
  
---
  
# 27. Riferimenti
  
Documentazione ufficiale:
  
https://docs.astral.sh/uv/
  
Guide ufficiali:
  
- https://docs.astral.sh/uv/getting-started/features/
- https://docs.astral.sh/uv/guides/projects/
- https://docs.astral.sh/uv/concepts/projects/
- https://docs.astral.sh/uv/concepts/tools/
- https://docs.astral.sh/uv/pip/
  
---
  
## Nota finale
  
Per chi proviene da Node.js/npm, il modo più efficace di imparare uv non è memorizzare decine di comandi.
  
Il modello da interiorizzare è:
  
```text
Python version
↓
uv
↓
Project definition
(pyproject.toml)
↓
Dependency resolution
(uv.lock)
↓
Environment
(.venv)
↓
Execution
(uv run)
```
  
In questo modo uv diventa il punto centrale della toolchain Python, analogamente a come npm è spesso il punto centrale della toolchain Node.js.
