---
title: "CMUS Player — Guida e Comandi"
aliases: ["CMUS", "cmus player"]
tags: ["productivity", "documentation", "external-resource"]
area: "resources"
status: "consolidated"
created: 2026-11-29
updated: 2026-11-29
---

# CMUS Player

Cmus es un reproductor musical para terminal. [cmus wiki](https://cmus.github.io/)
Github Project: [cmus](https://github.com/cmus/cmus)

### Como instalar
Para Arch linux:
```bash
sudo pacman -S cmus  #instalar
cmus  # start cmus
```

Para Ubuntu
```bash
sudo apt-get install cmus
```

## Import
Una vez abierto **cmus** para agregar musica, con <kbd>5</kbd> pasas a la modalidad busqueda. En cada carpeta que se quiera agregar, seleccionarla y con <kbd>a</kbd> se importarà la carpeta sin copiarla.

## Keys
<kbd>c</kbd> se pausa/play
<kbd>=></kbd> / <kbd><=</kbd> se avanza y retraza de 10 segundos
<kbd>z</kbd> / <kbd>b</kbd> track anterior / track siguiente

 # Istruciones para CMUS
 
 Con **:** se puede a empezar a ejecutar los comandos
 
 
 ## Agregar musica
 Con **:add path** se accede a una carpeta o un file 
 
 **path**
 : /home/gabriel/Music/  con este path accedo a mi musica en mi pc
 
 
 ## Reproducir/stop
 Con **tab** paso de la columna de las carpetas a la lista de la musica
 
 Una ves en la columna musica con <kbd>Enter</kbd> inicio la reproduccion y 
 con <kbd>c</kbd> pauso la musica
 
 En la reproduccion con la tecla <kbd>x</kbd> reinicio la musica
 
 Conla tecla <kbd>v</kbd> paro la musica (**stop**)

Con <kbd>+</kbd> se sube el volumen de un 10%
Con <kbd>-</kbd> se baja el volumen de un 10% 
 
 ## Borrar
 Con **:clear** para borrar toda la lista de carpetas de musica
 Con <kbd>del</kbd> puedo borrar solo un album de mi lista de reproduccion
 
 ## Teclas reproducion
 
 ### Navegacion
 En la lista de musicas navego con las teclas <kbd>up</kbd> y <kbd>down</kbd>
 alternativamente puedo utilizar <kbd>k</kbd> y <kbd>j</kbd>
 
 ### Avance
 En reproduccion puedo avanzar con <kbd>right</kbd> y retroceder con <kbd>left</kbd>
 alternativamente puedo utilizar <kbd>l</kbd> y <kbd>h</kbd>
 
 ### Next/Prev
 En reproduccion puedo ir a la siguiente musica con <kbd>b</kbd> y
 retroceder de cancion con <kbd>z</kbd>
 
 ## Modos CMUS
 
 <kbd>1</kbd> modo reproductor
 <kbd>2</kbd> toda la musica importada
 <kbd>3</kbd> playlist
 <kbd>4</kbd> cola de reproduccion
 <kbd>5</kbd> navegador de carpetar
 <kbd>6</kbd> filtor de musica
 <kbd>7</kbd> lista de los comandos
 
 
 ## Manuel CMUS
 de la terminal con man cmus puedo ver el manual de CMUS
 
 ## Personalizar
 **:colorscheme color**