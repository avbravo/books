# AÑADIR USUARIOS
    
##Añadir usuario
sudo adduser <nombre-usuario>

## Ver los grupos

groups

Por ejemplo genera

desarrollador adm cdrom sudo dip plugdev lpadmin lxd sambashare docker


## Copiar esos grupos y separalos por coma y de un espacio y coloque el nuevo usuario que acaba de crear
Ejecute
sudo usermod -aG adm,cdrom,sudo,dip,plugdev,lpadmin,lxd,sambashare,docker <nombre-usuario>


---
## Ver los grupos del usuario

groups <nombre-usuario>


## ID de usuario, grupo principal y grupos secundarios:

id avbravo
uid=1001(avbravo) gid=1001(avbravo) grupos=1001(avbravo),4(adm),24(cdrom),27(sudo),30(dip),46(plugdev),122(lpadmin),134(lxd),135(sambashare),137(docker)


---
## Ver los usuarios

cut -d: -f1 /etc/passwd

