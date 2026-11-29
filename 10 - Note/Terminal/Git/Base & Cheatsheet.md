---
title: "Git — Base & Cheatsheet"
aliases: ["Git Cheatsheet", "Git Base"]
tags: ["git", "devops", "productivity", "documentation"]
area: "development"
status: "evergreen"
created: 2026-11-29
updated: 2026-11-29
---

# Installare GIT

~~~bash
sudo apt install git
~~~


# GIT
es una herramiente que interactua con el SO.
Git utiliza una consola bash con comandos particulares

## Estados de git
1. Working Directory:  WD
2. Staging area:  SA
3. Repository

## Comandos basicos
git init
: Para decir a git que vamos a comenzar atilizar git

git add <file>
: Para pasar el archivo de la Working Area allo staging area

git rm <file>
: Para remover el archivo de la SA

git mv <file>
: Para renombrar el archivo

git status
: Para ver en que estado enta mi archivos

git commit
: Para crear una primer snap de mi progetto
: "-a" incluge el **add**

git push
: Para subir mi codigo a un servidor remoto

git pull
: Si trabajo con otros developer me traigo los cambios

git clone
: Descargo un progecto en un servidor externo

git checkout
: Uno de las utilidades del checkout es para cambiar branch.
: git checkout -  to return to the previous branch
: git checkout -- <file_path> sobrascrive la WA con los datos de ls SA

### TAGS
git tag <tagname>
: Crea el nuovo tag no un nombre
: **git tag -a -m 'messge' <tagname>** para incluir una descripcion

git push origin <tagname>
: para mandarlo al origin (github)
: **git push origin --tags** alternativa para actualizar todos los tags

### STASH
git stash
: Salva los cambios no comiteados

git stash list
: muestra todos los cambios en el stash

git stash show stash@{0}
: Muestra los cambios el un determinado punto del stash en este caso 0

git stash apply
: Aplica los cambios del ultimo stash

git stash apply stash@{0}
: Aplica los cambios de un determinado stash

git stash --include-untracked
: Permite de meter en el stash los file nuevos

git stash pop
: Borra el ultimo stash si no tiene conflictos
: "drop" el ultimo stash

git stash clear
: Borra todo el stash

### CLEAN
git clean --dry-run
: el --dry-run es un flag para ver sin modificar, osea veo lo que borro antes de limpiar la WA
: si lo conjugo con -d ver la carpetas

### RESET
: 3 tipos de reset -> soft ,  mixed ( default) , hard
: `git reset --soft HEAD~` especifica el comit precedente desde la repo y lo copy en la SA
: `git reset --hard HEAD~` especifica el comit precedente desde la repo y lo copy en la SA y la WA ( pierdo datos en la WA)


## Terminal
es un terminal donde puedo ejecutar comandos unix.
### comandos
ls
: muestra las carpetas i files en el directorio actual

pwd
: muestra la ruta de la carpeta donde me encuentro.


## Inicio proyecto
1. **git init** para crear mi proyecto en git dentro la carpeta donde voy a colocar mis archivos
2. **git add**  para añadir mis archivos al staging are, puedo elegir con __*__ todos los archivos o __nome file__ si elijo un solo archivo.
3. **git status** controlo en que estadio estan mis archivos.
4. Si es la primera vez mejor definir la email y nombre de mis commit.
5. **git config --global user.email "gabriel136@hotmail.it"** 
6. ** git config --global user.name "gabriel carrasco"
7. **git commit -m "primer comit"** asi paso mis archivos de la staging area al repositorio
8. **git log** con este comanto obtengo informacione sobre mi ultimo commit.
9.  Si tengo cambios para descartar ejecuto **git checkout -- _file_**
10. Estando en el working area puedo ver las diferencias apenas añadidas con **git diff _file_**
11.  La primera vez me pide la cuenta de usuario che uso en mi repositorio remoto con **git push origin master** subo mi proyecto al server.
12. Si trabajo con otros desarrolladores tengo que descargarme las otras modificas **git pull origin master**. 



## Git ignore
Se crea un file para indicar todos las carpetas o files que no quiero mandar en commit

## Mas de Git

### add + commit
: el comando `git commit -am "message"` hace la funcion de add + commit, pero funciona solo para los archivos modificados, si añado files tengo que hacer los comandos separados.

### Borrar cambios
**singulo file**
El comando `git checkout file_name` resetea todos los cambios de un file modificado.

**limpiar branch**
El comando `git checkout -f` resetea todo los cambion del branch en la working area

**staging area**
El comando `git restore --staged file_name` quita de la *staging area* los cambios del file especificado.

### Viaje en el tiempo
Puedo visualizar cualquier punto del proyecto mediante `git checkout #hash` donde el *#hash* es el identificativo de cada commit.

### LOGS
**mas info**
El comando `git log --raw` nos da mas informacion sobre cada commit
Pareciso al `git show <commit> --stat`

Preferido
: `git log --oneline --all --graph --decorate`
: muestro todos los **log** de todos los branch en una sola linea graficamente decorada.

Busqueda en los logs
: `git log --grep=<word>` 
: hace una busqueda entre los logs con el <word> en su mensaje
: puede conbinarse con --author 

Nombre log file
:`git log --name-only --oneline`
:Muestra solo los nombres de los log en cada commit

## RENAME BRANCH LOCAL/REMOTE
```bash
# Names of things - allows you to copy/paste commands
old_name=feature/old
new_name=feature/new
remote=origin

# Rename the local branch to the new name
git branch -m $old_name $new_name

# Delete the old branch on remote
git push $remote --delete $old_name

# Or shorter way to delete remote branch [:]
git push $remote :$old_name

# Prevent git from using the old name when pushing in the next step.
# Otherwise, git will use the old upstream name instead of $new_name.
git branch --unset-upstream $new_name

# Push the new branch to remote
git push $remote $new_name

# Reset the upstream branch for the new_name local branch
git push $remote -u $new_name
```


TRICK
-------
-   `git add -A`  stages  **all changes**
    
-   `git add .`  stages new files and modifications,  **without deletions**
    
-   `git add -u`  stages modifications and deletions,  **without new files**

![Enter image description here](https://i.stack.imgur.com/KwOLu.jpg)

**Long-form flags:**

-   `git add -A`  is equivalent to  `git add --all`
-   `git add -u`  is equivalent to  `git add --update`

#### GIT AMEND
`git commit --amend` es un shortcut para poder agregar algo en el ultimo comit !!!!  

###   REMOTE
**Add origin**
````shell
git remote add origin <http:origin>
````

**Verify origin**
`git remote -v`  mostra l'origin della mia repository

### Comprare 2 branch
Comparazione con i triple dot ...
`git diff branch1...branch2`
Fa risaltare file e modifiche del branch2 

`git diff branch1...branch2 --stat`
Fa risaltare solo i file modificati nel branch2.

`git log branch1...branch2`
Risalta i commit con tutti i dati differenti nel branch2

`git log --oneline --graph --decorate --abbrev-commit branch1..branch2`
Risalta solo commit e messaggio nel branch2

`git log --oneline --graph --decorate --all`
mostra graficamente differenza di commit di tutti i branch