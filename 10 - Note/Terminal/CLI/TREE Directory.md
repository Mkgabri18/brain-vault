---
title: "TREE — Visualizzazione Struttura Directory"
aliases: ["tree", "TREE Directory"]
tags: ["devops", "productivity", "documentation"]
area: "resources"
status: "consolidated"
created: 2026-11-29
updated: 2026-11-29
---

# TREE

Terminal tool  para ver la ramificacion del file system

```bash
sudo apt-get install tree
```
En las distribuciones de linux lite **tree** ya esta instalado

## Ejecutar tree
En la terminal ejecuto simplemente `tree` para ver toda la ramificacion de esta carpeta.
Consejo: posicionarse primero en la carpeta requerida y depues ejecutar **tree**.

Similmente como con el comando `ls` que para visualizar los archivos escondidos uso *-a *
para mostrar en la ramificacion todos los archivos escondidos uso 
```bash
tree -a
```


## Especificar niveles
Puedo definir el nivel de carpetas visualizadas con `-L <num>` donde num es el numero de niveles que quiero visualizar.

```bash
tree -L 3
```

N.B. puedo combinar los comandos.
ej: `tree -a L 3` para ver los primeros 3 niveles con archivos escondidos

## Navegacion comoda
Normalmente el cmd tree me muestra toooda la lista de carpetas y archivos, però si esta lista es muy larga puedo visualizar una parte a la ves.
```bash
tree | less
```
con la flecha abajo visualizo otras partes de la lista

## Permisos
Cada carpeta y archivo tiene permisos de acceso  ( [drwxr-xr-x]  Pictures ).
Para ver estos permisos
```bash
tree -p
```

## Espacio en memoria
Puedo ademas ver el espacio en memoria que ocupa cada carpeta y archivo
```bash
tree -h
```
con `-h` veo el espacio ocupado en KB, MB, GB 

## Derechos de autor
Tree me permite ver quien es el creador del archivo o carpeta
```bash
tree -u
```

## Orden
Por defecto la lista viene mostrada en orden alfabetico, però puedo revertir la lista 
```bash
tree -r
```

## Cartelle prima
Puedo visualizar las carpetas antes que los archivos
```bash
tree --dirsfirst
```
