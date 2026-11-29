
# Grub rescue
Durante la instalacion de linux pueden pasar cosas que hagan borrar el grub, osea el menu de seleccion de los OS.

## Listo las particiones
```
grub rescue > ls
```

me vienen listadas las particiones donde se puede encontrar el filesystem
pruebo con todas las particiones, con el siguente comando:
```
ls <particions>
```

## Particion con FileSystem
ej: (hd0,msdos2)
**seteo el root**
```
set root=(hd0,msdos2)
```

## Seteo el prefix
```
set prefix=(hd0,msdos2)/boot/grub
```

## La insmode
ejecuto el comando:
```
insmod normal
```

## Ahora listo
Desde ahora puedo ver el menu de grub

Apenas entro en el sistema tengo que actualizar el grub desde terminal.
```
sudo update-grub
```

## Ultimo step
```
sudo grub-install /dev/sda
```




