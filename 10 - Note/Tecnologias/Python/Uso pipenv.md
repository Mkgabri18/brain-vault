---
title: "Comenzar a Utilizar Pipenv"
aliases: ["Uso pipenv", "Python Pipenv"]
tags: ["backend", "devops", "documentation"]
area: "development"
status: "consolidated"
created: 2026-11-29
updated: 2026-11-29
---

# Comenzar a utilizar pipenv
En un proyecto *python* puedo tener un entorno para **desarrollo** y uno para **produccion** .
Si quiero inicilizar este tipo de entornos tengo que asegurarme de tener instalado pip y pipenv:
```bash
sudo pacman -S python-pip
pip install pipenv
```

nb. Enversione de linux basadas en Ubuntu uso `apt-get install`

## Creacion del entorno de desarrollo
Dentro la carpeta del proyecto tengo che crear file que memoriza todos los moddulos che utilizo.
```bash
pipenv shell
```
equivale al `nm init` en JS + NPM
Puedo verificar la activacion del entorno virtual tambien en la consola donde al inicio se muestra el nombre del proyecto.

## Gestion de modulos

### Instalacion de modulos
Despues de la creacion del entorno puedo installar los modulos necesarios para mi proyecto; buscando por interner puedo encontar como instalar los modulos.
ej. si necesito el modulo **coloarama**  `pip install colorama`
en la version con mi entorno 
```bash
pipenv install <modulo>
```

Para instalar modulos solo en el entorno de **desarrollo**
```bash
pipenv install <modulos> --dev
```

### Desintalar modulos
Igualmente puedo desinstalar modulos solo en el entorno.
```bash
pipenv uninstall <modulo>
```

### Requerimientos
Si quiero ver todos los modulos instalados.
```bash
pipenv lock -r
```
-r estaria por *--requirement*


### Instalacion de modulos deste requirement
Otra forma de instalar modulos es crear un file *requirements.txt* y listar todos los modulos necesarios, luego si deseo instalarlos.
```bash
pipenv install -r requirements.txt
```
Si deseo actualizar cambios del modulos simplemente hago
```bash
pipenv install
```

### Despliegue 
```bash
pip lock
```
con este comendo simplemente actualizo el file *pipfile.lock* en modo che el despliege se facilite.
El *Piplife.lock* contiene la description de lo modules incluida la versions de instalacion, que muchas veces no esta en el file *Pipfile* asi que si deseo instalar los modulos ignorando el pipfile
```bash
pipenv install --ignore-pipfile
```

## Note Correlate

- [[Uso UV]] — Alternativa moderna e veloce a Pipenv
- [[Crear environment]] — Creazione base di virtualenv con venv
- [[Django start]] — Inizializzazione di un progetto Django
