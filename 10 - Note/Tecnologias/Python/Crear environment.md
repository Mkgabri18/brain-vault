---
title: "Crear Ambiente de Desarrollo en Python (venv)"
aliases: ["Python venv", "Crear environment"]
tags: ["backend", "devops", "documentation"]
area: "development"
status: "in-progress"
created: 2026-11-29
updated: 2026-11-29
---

# Como crean un ambiente de desarrollo

Trabajo en la carpeta con un ambiente de desarrollo aislado

```
python3 -m venv env
```
con el comando creo una carpera **env** la cual contiene todos los modulos de desarrollo.

## Activar en ambiente de desarrollo
Ovviamente tengo que activar el ambiente para trabajar en el
```
source env/bin/activate
```

## Instalacione necesarias
- pip3 install flask
- pip3 install flask-restful

## Mapear requirements
Sirve un archivo que memorize las versiones de los modulos instalados, asì que creo un archivo *requirements.txt*
```
pip freeze --local > requirements.txt
```

### Instalar requirements
Si estoy desarrollando con alguien mas, tengo que hacer importar el archivo asì
```
pip install -r requiments.txt
```

### Instalar Lint para python
Un simple lint para python, como ESLint
```
pip3 install flake8
```

## Note Correlate

- [[Uso pipenv]] — Gestione dipendenze Python con Pipenv
- [[Uso UV]] — Gestione moderna di Python e dipendenze con uv
- [[Django start]] — Avvio di un nuovo progetto Django

