---
title: "Analisi di un incidente WSL: rallentamenti, picchi di I/O e perdita delle connessioni Remote"
aliases: ["WSL Incident Analysis", "WSL2 DNS Networking Issue"]
tags: ["devops", "nodejs", "react", "documentation"]
area: "development"
status: "consolidated"
created: 2026-11-29
updated: 2026-11-29
---

# Analisi di un incidente WSL: rallentamenti, picchi di I/O e perdita delle connessioni Remote

## Sintesi

Su una workstation di sviluppo basata su Windows 11 e WSL2 si è manifestato un degrado delle prestazioni che compariva circa una volta al giorno. Durante l'evento si osservavano:

- forte attività del processo `vmmemWSL.exe`;
- aumento dell'I/O disco;
- perdita della connessione da parte di VS Code Remote e Cursor;
- risposta lenta della VM Linux;
- necessità di attendere o riavviare l'ambiente per recuperare la piena operatività.

L'analisi è stata condotta in più fasi, partendo dall'ipotesi di insufficienza di memoria fino all'identificazione di anomalie legate alla configurazione di rete e DNS di WSL.

---

## Ambiente coinvolto

Caratteristiche principali dell'ambiente:

- Windows 11
- WSL2
- VS Code Remote
- Cursor
- Docker
- Node.js / React
- Sviluppo web con server di sviluppo locale

Configurazione iniziale di WSL:

```ini
[wsl2]
memory=3GB
processors=6
localhostForwarding=true
networkingMode=mirrored
autoMemoryReclaim=gradual
vmIdleTimeout=60000
```

---

## Sintomi osservati

Durante gli episodi di degrado:

1. `vmmemWSL.exe` mostrava elevata attività disco.
2. VS Code Remote perdeva la connessione alla distribuzione Linux.
3. Cursor perdeva il collegamento con il server remoto.
4. Le operazioni filesystem diventavano lente.
5. Il ripristino richiedeva diversi minuti.

---

## Prima fase: verifica delle risorse

### CPU

Verifiche con `top` e `vmstat`:

```text
CPU idle: circa 97-99%
```

Conclusione:

- la CPU non era il collo di bottiglia;
- nessun processo stava saturando i core disponibili.

### Memoria

Verifica con `free -h`:

```text
Mem: 2.8 GiB total
1.4 GiB used
1.4 GiB available

Swap: 1.0 GiB total
42 MiB used
```

Non risultavano condizioni di Out Of Memory né utilizzo importante della swap.

### Paging

I dati raccolti tramite `vmstat` mostravano attività di:

```text
swap-in (si)
swap-out (so)
```

con valori non trascurabili.

Questo suggeriva che il kernel Linux stesse effettuando operazioni di reclaim e paging della memoria.

---

## Prima ipotesi: memoria insufficiente

Con un carico composto da:

- VS Code Remote;
- Cursor;
- Node.js;
- TypeScript Server;
- Docker;

il limite:

```ini
memory=3GB
```

è stato considerato probabilmente sottodimensionato.

### Azione eseguita

Aggiornamento della configurazione:

```ini
memory=8GB
```

seguito da:

```powershell
wsl --shutdown
```

Successivamente WSL ha esposto circa 8 GB di memoria disponibili.

---

## Seconda fase: analisi approfondita

Dopo l'aumento di memoria:

- l'utilizzo RAM appariva corretto;
- la swap risultava inutilizzata;
- il filesystem non era sotto pressione;
- Docker non mostrava container attivi responsabili del problema.

Sono stati inoltre identificati numerosi oggetti temporanei nella root:

```text
/wslXXXXXX
```

Le verifiche hanno mostrato che:

- erano directory vuote;
- occupavano pochi KB;
- erano create da processi root;
- non erano la causa del degrado prestazionale.

---

## Evidenza decisiva: errori DNS e networking

L'analisi dei log (`dmesg` e `journalctl`) ha evidenziato centinaia di messaggi simili a:

```text
WSL ERROR: CheckConnection: getaddrinfo() failed
WSL ERROR: connect() failed: 101
```

In aggiunta compariva ripetutamente:

```text
WARNING: /etc/resolv.conf updating disabled in /etc/wsl.conf
```

Configurazione rilevata:

`/etc/wsl.conf`

```ini
[network]
generateResolvConf=false
```

`/etc/resolv.conf`

```text
nameserver 8.8.8.8
nameserver 8.8.4.4
```

Contestualmente nel file `.wslconfig` era presente:

```ini
networkingMode=mirrored
```

---

## Interpretazione

WSL utilizzava una configurazione ibrida:

- rete gestita tramite modalità mirrored;
- DNS gestiti manualmente;
- aggiornamento automatico di `resolv.conf` disabilitato.

Questa combinazione può causare problemi di risoluzione DNS, soprattutto in presenza di VPN, policy aziendali, proxy o cambi di rete.

I continui tentativi di verifica della connettività producevano errori ripetuti e attività anomala del sottosistema WSL.

---

## Correzioni applicate

### Memoria

Aumento da:

```ini
memory=3GB
```

a:

```ini
memory=8GB
```

### DNS

Valutata la rimozione di:

```ini
generateResolvConf=false
```

per consentire a WSL di gestire automaticamente il file `resolv.conf`.

### Monitoraggio

Strumenti individuati per future diagnosi:

```bash
htop
iotop
dmesg -T
journalctl
vmstat
```

---

## Lezioni apprese

1. Un limite RAM troppo basso può amplificare i problemi di sviluppo con Node.js e IDE remoti.
2. Un elevato I/O di `vmmemWSL.exe` non implica necessariamente un problema di disco fisico.
3. Gli errori DNS possono manifestarsi come degrado generale delle prestazioni.
4. Le directory temporanee create da WSL non devono essere considerate automaticamente la causa del problema.
5. L'analisi dei log di sistema è stata determinante per individuare l'origine dell'anomalia.

---

## Comandi utili per future indagini

```bash
free -h
ps aux --sort=-rss | head -20
sudo iotop -oPa
vmstat 1 10
dmesg -T | tail -100
journalctl -p err -b
```

---

## Riferimenti tecnici

- Microsoft Learn - Windows Subsystem for Linux (WSL)
- Microsoft Learn - WSL configuration (.wslconfig e wsl.conf)
- Microsoft Learn - Networking in WSL
- Linux man pages: resolv.conf(5)
- Linux man pages: vmstat(8)
- Linux man pages: proc(5)

Questa analisi mostra come un problema inizialmente attribuito alla memoria sia stato progressivamente ricondotto a una combinazione di configurazione delle risorse e gestione della connettività DNS all'interno di WSL.
