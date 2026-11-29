---
title: "Weather in Terminal (wttr.in)"
aliases: ["wttr.in", "Weather CLI"]
tags: ["productivity", "documentation"]
area: "resources"
status: "evergreen"
created: 2026-11-29
updated: 2026-11-29
---

# Weather in terminal
Avere il meteo nel terminale

## Installazione
**Ubuntu**
```bash
sudo apt install lolcat
```
**Manjaro**
```bash
sudo pacman -S lolcat
```

**Uso basico**
Comando basico
```bash
curl wttr.in
```
Ritorna il meteo della città del provider, nel mio caso *Galliate*


**Località a scelta**
Posso definire la località agiungendo al ***comando basico***  + /"location"
es: `curl wttr.in/Milan`

**Rainbow decoration**
Posso personalizzare colorando la tabella del meteo
`curl wttr.in/Milan | lolcat -a -d 5`

### Options

Usando `/:help` ottengo più informazioni

**Meteo attuale**
Tra le varie opzioni posso richiedere il meteo attuali con `?0qp`
es: `curl wttr.in/Milan?0qp`

**Meteo oggi**
Cambiando il parametro 0 in 1 ottengo il meteo dell'intera giornata.
es: `curl wttr.in/Milan?1qp`
