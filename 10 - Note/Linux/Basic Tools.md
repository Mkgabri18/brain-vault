---
title: "Linux — App per Sviluppo Web e Basic Tools"
aliases: ["Linux Basic Tools", "Dev Setup Linux"]
tags: ["devops", "git", "nodejs", "documentation"]
area: "resources"
status: "in-progress"
created: 2026-11-29
updated: 2026-11-29
---

# App para desarrollo web

### min browser

32bit

```bash
$ wget -c https://github.com/minbrowser/min/releases/download/v1.5.1/min_1.5.1_i386.deb
$ sudo dpkg -i min_1.5.1_i386.deb
```

64 bit

```bash
$ wget -c https://github.com/minbrowser/min/releases/download/v1.5.1/min_1.5.1_amd64.deb
$ sudo dpkg -i min_1.5.1_amd64.deb
```



### Intalar NVM

**NVM** es el manager de instalacion de versiones de node

Instalo **nvm** 

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.35.3/install.sh | bash
```
despues- actualizo mis variables de ambiente

```bash
source ~/.bashrc
```

instal la ultima version de **Nodejs**   - *no funciona en 32bit* 

```bash
nvm install node

```

Versiones estables en 32 bit

~~~bash
nvm install 6.2
nvm install 8.17
~~~



Para verificar versione instaladas

~~~bash
nvm ls
~~~



## Instalar GIT

~~~bash
$ sudo apt install git
~~~



## Instalar editores

### Instalar VSCODE desde snap

**SNAP** es un administrador de paquetes, desde el cual puedo instalar  vscode

~~~bash
sudo apt install snapd
~~~

Instalar VScode - *solo para 64bit*

~~~bash
sudo snap install --classic code
~~~

### Instalar Brackets

```bash
sudo snap install brackets --classic
```

### Instalar Atom
For 32bit
Install
```bash
sudo add-apt-repository ppa:webupd8team/atom
sudo apt-get update
sudo apt-get install atom
```

Remove
```bash
sudo apt-get remove atom
sudo add-apt-repository --remove ppa:webupd8team/atom
```

### Intalar Vim

**Vim** es un editor de consola, como para el mensaje de los commits

~~~bash
sudo apt install vim
~~~








