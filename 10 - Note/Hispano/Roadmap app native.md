---
title: "Roadmap App Native (Drupal Headless + React Native)"
aliases: ["Roadmap App Native", "Drupal JSON:API React Native"]
tags: ["frontend", "backend", "react", "api", "documentation"]
area: "projects"
status: "in-progress"
created: 2026-11-29
updated: 2026-11-29
---

- **Fase 1: Configurazione Backend (Drupal):** Modellazione dei dati (Content Types), attivazione dei moduli JSON:API/REST e sicurezza (CORS).
- **Fase 2: Sviluppo Frontend (React Native):** Configurazione dell'architettura dell'app, creazione dei componenti dell'interfaccia utente (UI) e gestione dello stato.
- **Fase 3: Integrazione e Autenticazione:** Connessione alle API, gestione del login (OAuth2/JWT) e caching dei dati per l'utilizzo offline.
- **Fase 4: Test e Deploy:** Ottimizzazione delle performance, beta testing (TestFlight/Google Play Console) e pubblicazione sugli store.


### Step 1: Abilitare le API su Drupal

Per trasformare Drupal in un CMS _headless_ (decoupled), devi esporre i contenuti sotto forma di dati JSON strutturati. Il metodo più efficiente e moderno è utilizzare il modulo core **JSON:API**.

1. Attivare i moduli Core

Accedi al pannello di amministrazione di Drupal (`/admin/modules`) e abilita i seguenti moduli nativi:

- **JSON:API**: Espone automaticamente tutti i tuoi contenuti (nodi, tassonomie, utenti) tramite endpoint standardizzati.
- **Serialization**: Modulo richiesto per tradurre i dati di Drupal in formato JSON.

2. Configurare i permessi

Vai su `/admin/people/permissions` e verifica che i ruoli utente (es. utenti anonimi o autenticati) abbiano i permessi per visualizzare i contenuti estratti tramite le API (_"Access Trends"_, _"View published articles"_, ecc.).

3. Configurare il CORS (Cross-Origin Resource Sharing)

Poiché la tua app React Native invierà richieste HTTP da un'origine diversa rispetto al dominio di Drupal, devi autorizzare queste chiamate modificando il file di configurazione del server.

1. Apri il file `sites/default/services.yml` (se non esiste, copia `default.services.yml`).
2. Trova o aggiungi la sezione `cors.config` e impostala in questo modo:
    
    yaml
    
    ```
    parameters:
      cors.config:
        enabled: true
        allowedHeaders: ['*']
        allowedMethods: ['GET', 'POST', 'PUT', 'DELETE', 'OPTIONS']
        allowedOrigins: ['*'] # In produzione, sostituisci * con il dominio specifico se necessario
        exposedHeaders: false
        maxAge: false
        supportsCredentials: true
    ```
    
    Usa il codice con cautela.
    
1. Svuota la cache di Drupal (`drush cr` o da interfaccia grafica).



### Step 2: Impostare React Native

Per lo sviluppo dell'app, il modo più rapido e scalabile per iniziare è utilizzare **Expo**, che semplifica la gestione delle dipendenze, dei test e dell'ambiente di sviluppo.

1. Inizializzare il progetto

Apri il terminale sul tuo computer ed esegui il comando per creare una nuova applicazione:

bash

```
npx create-expo-app@latest MiaAppDrupal --template blank
cd MiaAppDrupal
```

Usa il codice con cautela.

2. Installare le librerie fondamentali

Per far comunicare l'app con Drupal e gestire la navigazione tra le schermate, installa i pacchetti necessari:

bash

```
# Per le chiamate HTTP (in alternativa al fetch nativo)
npx expo install axios

# Per la navigazione tra le schermate dell'app (Expo Router)
npx expo install expo-router react-native-safe-area-context react-native-screens react-native-gesture-handler
```

Usa il codice con cautela.

3. Configurare la struttura delle cartelle

Organizza il codice per mantenere il progetto scalabile e pulito:

text

```
MiaAppDrupal/
├── app/                  # Cartella per le schermate (Expo Router)
│   ├── index.js          # Schermata principale (Home)
│   └── dettagli.js       # Schermata di dettaglio del contenuto
├── src/
│   ├── services/
│   │   └── api.js        # Configurazione di Axios e chiamate a Drupal
│   └── components/       # Componenti UI riutilizzabili (es. Card, Loader)
└── package.json
```

Usa il codice con cautela.

4. Impostare il client API (`src/services/api.js`)

Crea un file centralizzato per gestire l'URL di base di Drupal, evitando di doverlo riscrivere in ogni componente:

javascript

```
import axios from 'axios';

const drupalClient = axios.create({
  baseURL: 'https://il-tuo-sito-drupal.com', // Sostituisci con l'URL del tuo Drupal
  headers: {
    'Accept': 'application/vnd.api+json',
    'Content-Type': 'application/vnd.api+json',
  },
  timeout: 10000, // Chiude la chiamata se il server non risponde entro 10 secondi
});

export default drupalClient;
```

Usa il codice con cautela.

Qual è il **core business** o la funzione principale della tua app (es. un catalogo di prodotti, un blog di notizie, un'area riservata per utenti)? Se vuoi, possiamo definire insieme la **struttura esatta degli endpoint JSON:API** che dovrai richiamare.