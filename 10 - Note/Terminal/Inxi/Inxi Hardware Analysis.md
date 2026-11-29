---
title: "Inxi — Analisi Hardware e Sistema su Linux"
aliases: ["Inxi Hardware Analysis", "Inxi"]
tags: ["devops", "documentation", "external-resource"]
area: "resources"
status: "consolidated"
created: 2026-11-29
updated: 2026-11-29
---

# Reconocimiento HW
En Linux utilizo **inxi** para obtener todos los datos de mi sistema y del hardware

La fuente es: [inxi tool](https://mauriziosiagri.wordpress.com/2017/07/03/inxi-tools-per-accedere-alle-informazioni-di-sistema/)

### Intalacion de inxi
```bash
sudo apt install inxi
```

Una vez instalado *inxi* puedo obtener los datos de mi ordenador con:
```bash
inxi -F
```

con diferentes combinaciones  puedo obtener singularmente cada informacion de mi sistema.

### Basic commands
| inxi | description |
|--|--|
| -S | System |
| -M | Machine |
| -C | CPU |
| -G | Graphics |
| -A | Audio |
| -N | Network |
| -D | Drivers |
| -P | Partitions |
| -b | basics cmd S-M-C-G-N-D-I|

### Combinate cmd
| inxi | description|
|--|--|
| -t c | first 5 process consume CPU|
| -t m | first 5 process consume memory|
| -t c10| first 10 process consume CPU|


## Manual
Usa este comando para abrir el manual
```bash
man inxi
```

